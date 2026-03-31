//@version=5
indicator("Fail to Return (FTR) [Real Life Examples]", shorttitle="FTR [RTM]", overlay=true, max_lines_count=500, max_boxes_count=500, max_labels_count=500)

// ========================
// ⚙️ SETTINGS
// ========================
grp_algo    = "Algorithm"
length      = input.int(20, "Barrier Sensitivity", minval=2, group=grp_algo, tooltip="Length to identify Support/Resistance barriers")
detect_n    = input.int(40, "Max Active Zones", minval=1, maxval=50, group=grp_algo)
max_atr_mult = input.float(3.0, "Max Zone Height (xATR)", minval=0.1, group=grp_algo, tooltip="Filter out zones that are too tall (price range > N * ATR)")

grp_filters = "Candle Filters (Hollow/Empty check)"
filter_base_empty = input.bool(true, "Strict Base Filter", group=grp_filters, tooltip="Invalidate FTR if the Base candle itself is Empty (Close > Open)")
filter_pre_empty  = input.bool(true, "Strict Pre-Base Filter", group=grp_filters, tooltip="Invalidate FTR if the 3 candles BEFORE the Base are Empty")
filter_post_empty = input.bool(true, "Strict Post-Base Filter", group=grp_filters, tooltip="Invalidate FTR if the 3 candles AFTER the Base are Empty")

grp_vis     = "Visuals"
bull_css    = input.color(color.new(color.blue, 80), "Bullish Zone", group=grp_vis)
bull_border = input.color(color.blue, "Bullish Border", group=grp_vis)


grp_zone    = "Zone Metrics"
use_body    = input.bool(true, "Use Candle Body Only", group=grp_zone, tooltip="Draw zone based on candle body instead of full range")

// ========================
// 🧠 LOGIC & TYPES
// ========================

// Helper to identify "Empty" (Hollow) candle at specific offset
// Offset is relative to current bar (0 = current, 1 = previous, etc.)
is_empty(int off) =>
    close[off] > open[off]

type FTRSetup
    float   barrierPrice    
    int     barrierIndex    
    bool    engulfed        
    float   peakPrice       // Rolling High after break
    float   baseLow         // Lowest point during retrace
    float   baseHigh        // Top of base candle
    int     baseIndex       
    bool    isRetracing     // State: Are we in a pullback?
    bool    confirmed       
    box     ftrBox          
    bool    active          

var FTRSetup[] bullSetups = array.new<FTRSetup>()


// ========================
// 1. IDENTIFY BARRIERS
// ========================
ph = ta.pivothigh(high, length, length)
atr_val = ta.atr(14)

// Filter: Ignore "Empty" (Hollow) candles where Close > Open
// Used for the Barrier pivot itself
pivot_is_empty = close[length] > open[length]

if not na(ph) and not pivot_is_empty
    // Init new Resistance Barrier
    array.push(bullSetups, FTRSetup.new(ph, bar_index[length], false, ph, na, na, na, false, false, na, true))


// Cleanup
if array.size(bullSetups) > detect_n
    array.shift(bullSetups)


// ========================
// 2. BULLISH FTR LOGIC
// ========================
bool ftr_alert_trigger = false

if array.size(bullSetups) > 0
    for i = 0 to array.size(bullSetups) - 1
        s = array.get(bullSetups, i)
        
        if s.active
            // --- STEP 1: ENGULF ---
            if not s.engulfed
                if close > s.barrierPrice
                    s.engulfed := true
                    s.peakPrice := high
                    // Init to impossible value so we don't capture the breakout candle
                    s.baseLow := 1000000.0 
                    s.baseHigh := na
                    s.baseIndex := na
                    s.isRetracing := false
            
            // --- STEP 2, 3 & 4: TRACKING & CONFIRMATION ---
            else if not s.confirmed
                // 1. CHECK CONFIRMATION FIRST (Are we breaking the peak?)
                bool confirmedNow = false
                
                // Track zone height for the filter
                float current_height = (s.baseHigh - s.baseLow)
                
                // Confirmation Condition: Breakdown of Peak AND Valid Base Index
                if close > s.peakPrice and not na(s.baseIndex) and (current_height <= atr_val * max_atr_mult)
                    // --- VALIDATION FILTERS ---
                    // We calculate offsets relative to the CURRENT bar (bar_index)
                    int base_offset = bar_index - s.baseIndex
                    
                    bool valid = true
                    
                    // A. Base Candle Filter
                    if filter_base_empty and is_empty(base_offset)
                        valid := false
                        
                    // B. Pre-Base Filter (3 candles before base)
                    if valid and filter_pre_empty
                        // baseIndex-1, baseIndex-2, baseIndex-3
                        // Offsets: base_offset+1, base_offset+2, base_offset+3
                        if is_empty(base_offset + 1) and is_empty(base_offset + 2) and is_empty(base_offset + 3)
                            valid := false
                            
                    // If everything passed, we Confirm
                    if valid
                        s.confirmed := true
                        confirmedNow := true
                        ftr_alert_trigger := true
                        s.ftrBox := box.new(
                             left = s.baseIndex, 
                             top = s.baseHigh, 
                             right = bar_index + 10, 
                             bottom = s.baseLow, 
                             border_color = bull_border, 
                             bgcolor = bull_css, 
                             text = "FTR", 
                             text_size = size.tiny, 
                             text_color = color.new(bull_border, 20)
                             )
                    else
                        // Invalidated by filters -> Deactivate
                        s.active := false

                // 2. IF NOT CONFIRMED (and still Active), UPDATE STATE
                if not confirmedNow and s.active
                    // Update Peak (The highest point reached)
                    if high > s.peakPrice
                        s.peakPrice := high
                        s.isRetracing := false 
                    
                    // Identify Retrace start
                    if high < s.peakPrice
                        s.isRetracing := true
                    
                    // Track Base ONLY if we are retracing
                    if s.isRetracing
                        // RESTORED OLD LOGIC:
                        // We only track the lowest point if it is a FILLED (Bearish) candle.
                        // We ignore Green/Empty candles for the base definition.
                        if low <= s.baseLow and close <= open
                            s.baseLow := low
                            // Calculate Top of Zone (Body or High)
                            float top_limit = use_body ? math.max(open, close) : high
                            s.baseHigh := top_limit
                            s.baseIndex := bar_index
            
            // --- MAINTENANCE (For Confirmed Zones) ---
            else 
                if not na(s.ftrBox)
                    box.set_right(s.ftrBox, bar_index + 5)
                
                    // --- POST-BASE FILTER ---
                    // Check the 3 candles immediately AFTER the Base
                    if filter_post_empty
                        // We need baseIndex + 3 to exist
                        if bar_index >= (s.baseIndex + 3)
                            // Calculate offset to base
                            int base_offset = bar_index - s.baseIndex
                            // Need base-1 (next candle), base-2, base-3? 
                            // No, History is `close[offset]`.
                            // Base is at `close[base_offset]`.
                            // Next candle is `close[base_offset - 1]`.
                            // Next next is `close[base_offset - 2]`.
                            // Next next next is `close[base_offset - 3]`.
                            
                            // Check if they are ALL empty
                            // CAREFUL: Ensure offsets are valid (>= 0)
                            if (base_offset - 3) >= 0
                                bool all_post_empty = is_empty(base_offset - 1) and is_empty(base_offset - 2) and is_empty(base_offset - 3)
                                if all_post_empty
                                    // Invalidate!
                                    s.active := false
                                    box.delete(s.ftrBox)
                                    s.ftrBox := na

                // Fail condition (Price breaks below base)
                if close < s.baseLow
                    s.active := false
                    if not na(s.ftrBox)
                        box.set_bgcolor(s.ftrBox, color.new(color.gray, 90))
                        box.set_border_color(s.ftrBox, color.new(color.gray, 60))


// ========================
// 4. DASHBOARD
// ========================
var table dash = table.new(position.top_right, 2, 2, border_width=1, frame_color=color.gray, border_color=color.gray, bgcolor=color.new(color.gray, 90))

if barstate.islast
    int cnt_bull = 0

    // Count Active Confirmed Zones
    if array.size(bullSetups) > 0
        for i = 0 to array.size(bullSetups) - 1
            if (array.get(bullSetups, i)).active and (array.get(bullSetups, i)).confirmed
                cnt_bull += 1
                
    // Header
    table.cell(dash, 0, 0, "FTR Status", text_color=color.white, bgcolor=color.gray)
    table.cell(dash, 1, 0, "Active", text_color=color.white, bgcolor=color.gray)
    
    // Bullish Row
    table.cell(dash, 0, 1, "Demand", text_color=bull_border, bgcolor=color.new(bull_css, 80))
    table.cell(dash, 1, 1, str.tostring(cnt_bull), text_color=color.white)


// ========================
// 5. ALERT (для Webhook / уведомлений)
// ========================
alertcondition(ftr_alert_trigger, title="FTR Bullish Confirmed", message="FTR Demand zone подтверждена на {{ticker}} {{interval}}")
