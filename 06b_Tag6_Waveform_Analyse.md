# Tag 6b: Waveform-Analyse und Timing-Diagramme
## Professionelle Signal-Analyse mit GTKWave und Co.

### 🎯 Lernziele
- GTKWave wie ein Profi nutzen
- Timing-Diagramme lesen und interpretieren
- Logic-Analyzer Daten analysieren
- Setup/Hold-Verletzungen erkennen

### 📚 Waveform Viewer Grundlagen

#### Was ist ein Waveform Viewer?
Ein Waveform Viewer ist das "digitale Oszilloskop" für HDL-Simulation - er zeigt Signalverläufe über die Zeit wie in Hardware-Service-Handbüchern.

**Typische Darstellung:**
```
clk      ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐
         │ │ │ │ │ │ │ │ │ │
         └─┘ └─┘ └─┘ └─┘ └─┘

reset    ┌───┐
         │   │
         └───┘───────────────

enable   ────┐       ┌───────
             │       │
             └───────┘

data[7:0] ──X─valid─X─valid─X─
```

### 🔧 GTKWave Masterclass

#### Erweiterte VCD-Generierung
```verilog
module comprehensive_testbench;
    // Signals
    reg clk, reset, enable;
    reg [7:0] data_in;
    wire [7:0] data_out;
    wire valid, ready;
    
    // DUT
    my_design dut(.*);
    
    // Enhanced VCD dumping
    initial begin
        $dumpfile("comprehensive.vcd");
        
        // Dump all signals at all hierarchy levels
        $dumpvars(0, comprehensive_testbench);
        
        // Dump specific internal signals
        $dumpvars(1, dut.internal_state_machine);
        $dumpvars(2, dut.datapath.registers);
        
        // Limit dump size (optional)
        $dumplimit(1000000); // 1MB limit
        
        // Stop dumping at specific time
        #50000 $dumpoff;
        #55000 $dumpon;  // Resume dumping
    end
    
    // Signal change monitoring
    always @(data_out) begin
        $display("Time %0t: data_out changed to %h", $time, data_out);
    end
    
    // Hierarchical signal access
    wire [3:0] internal_counter = dut.control_unit.counter;
    wire fsm_state = dut.control_unit.current_state;
    
endmodule
```

#### GTKWave Power-User Features

**1. Signal Grouping und Hierarchy**
```
# GTKWave save file (.gtkw)
[*]
[*] GTKWave Analyzer v3.3.104
[*]
@28
testbench.clk
testbench.reset
@200
-Clock Domain
@28
testbench.enable
testbench.valid
testbench.ready
@200
-Control Signals
@22
testbench.data_in[7:0]
testbench.data_out[7:0]
@200
-Data Signals
@28
testbench.dut.internal_state[2:0]
@200
-Internal States
```

**2. Custom Time Formatting**
- **ns/µs/ms scaling**
- **Custom time units**
- **Delta cycle visualization**

**3. Signal Interpretation**
```
# Analog view für PWM-Signale
# Enumeration für State Machines:
IDLE=000 LOAD=001 EXEC=010 DONE=011

# Bus interpretation
Address Bus [15:0] als Hex
Data Bus [7:0] als Signed Decimal
```

### 🔬 Timing-Analyse Techniken

#### Setup/Hold Time Analysis
```verilog
// Test für Setup/Hold Violations
module timing_test;
    reg clk, data;
    reg [7:0] test_data;
    
    // Verschiedene Setup-Zeiten testen
    initial begin
        clk = 0;
        forever #5 clk = ~clk; // 10ns period
    end
    
    // Setup time test
    initial begin
        $dumpfile("timing_test.vcd");
        $dumpvars(0, timing_test);
        
        #100;
        
        // Test 1: Adequate setup time (5ns)
        test_data = 8'hAA;
        #5 clk = 1; #5 clk = 0;
        
        // Test 2: Marginal setup time (1ns) 
        #4;
        test_data = 8'h55;
        #1 clk = 1; #5 clk = 0;
        
        // Test 3: Setup violation (simultaneous)
        test_data = 8'h33;
        clk = 1; #5 clk = 0;
        
        $finish;
    end
    
    // Monitor für Timing-Violations
    always @(posedge clk) begin
        $display("Time %0t: Captured data = %h", $time, test_data);
    end
    
endmodule
```

#### Clock Domain Crossing Analysis
```verilog
module cdc_analysis;
    reg clk_fast, clk_slow;
    reg [7:0] data_fast_domain;
    reg [7:0] data_slow_domain;
    
    // Different clock frequencies
    initial begin
        clk_fast = 0;
        forever #2.5 clk_fast = ~clk_fast; // 200 MHz
    end
    
    initial begin
        clk_slow = 0;
        forever #10 clk_slow = ~clk_slow;  // 50 MHz
    end
    
    // Unsafe CDC (for demonstration)
    always @(posedge clk_slow) begin
        data_slow_domain <= data_fast_domain; // DANGEROUS!
    end
    
    // Safe CDC with synchronizer
    reg [7:0] sync_reg [0:2];
    always @(posedge clk_slow) begin
        sync_reg[0] <= data_fast_domain;
        sync_reg[1] <= sync_reg[0];
        sync_reg[2] <= sync_reg[1];
    end
    
    // Generate test data
    always @(posedge clk_fast) begin
        data_fast_domain <= data_fast_domain + 1;
    end
    
    initial begin
        $dumpfile("cdc_analysis.vcd");
        $dumpvars(0, cdc_analysis);
        #1000;
        $finish;
    end
    
endmodule
```

### 🔧 Praktische Waveform-Analyse

#### Protocol Debugging mit Waveforms
```verilog
// SPI Protocol Analyzer
module spi_protocol_debug;
    reg clk, sclk, mosi, miso, cs_n;
    reg [7:0] tx_data, rx_data;
    reg [3:0] bit_count;
    
    // SPI Master simulation
    task spi_transfer(input [7:0] data);
        integer i;
        begin
            tx_data = data;
            cs_n = 0;
            
            for (i = 7; i >= 0; i = i - 1) begin
                mosi = data[i];
                #10 sclk = 1;
                rx_data[i] = miso; // Sample MISO
                #10 sclk = 0;
            end
            
            cs_n = 1;
            #20; // Inter-frame gap
        end
    endtask
    
    initial begin
        $dumpfile("spi_protocol.vcd");
        $dumpvars(0, spi_protocol_debug);
        
        // Initialize
        clk = 0; sclk = 0; mosi = 0; cs_n = 1;
        miso = 0; // Simulated slave response
        
        #100;
        
        // Send multiple bytes
        spi_transfer(8'hA5);
        spi_transfer(8'h5A);
        spi_transfer(8'h00);
        spi_transfer(8'hFF);
        
        $finish;
    end
    
    // System clock
    always #5 clk = ~clk;
    
    // Simulate slave responses
    always @(negedge sclk) begin
        if (!cs_n) begin
            case (bit_count)
                0: miso = 1;
                1: miso = 0;
                2: miso = 1;
                3: miso = 1;
                // ... pattern
                default: miso = 0;
            endcase
            bit_count = bit_count + 1;
        end else begin
            bit_count = 0;
        end
    end
    
endmodule
```

### 📊 Logic Analyzer Integration

#### PulseView für reale Hardware-Signale
```bash
# Capture von ULX3S GPIO
sigrok-cli --driver fx2lafw --samples 1M --output-format vcd \
    --config samplerate=1MHz --output ulx3s_capture.vcd

# View in GTKWave
gtkwave ulx3s_capture.vcd
```

#### Mixed Signal Analysis
```verilog
// Kombination von Simulation und realen Daten
module mixed_signal_test;
    // Simulated signals
    reg sim_clk, sim_reset;
    wire [7:0] sim_data;
    
    // Real hardware interface (via VPI)
    wire real_sclk, real_mosi, real_cs;
    
    // Simulation part
    my_spi_controller sim_spi(
        .clk(sim_clk),
        .reset(sim_reset),
        .data_out(sim_data),
        .sclk(real_sclk),    // Connect to real hardware
        .mosi(real_mosi),
        .cs_n(real_cs)
    );
    
    initial begin
        $dumpfile("mixed_signal.vcd");
        $dumpvars(0, mixed_signal_test);
        
        // Also log real hardware signals
        $dumpvars(1, real_sclk, real_mosi, real_cs);
        
        // Test sequence
        sim_reset = 1;
        #100 sim_reset = 0;
        
        // Let it run
        #10000;
        $finish;
    end
    
endmodule
```

### 🎯 Professionelle Waveform-Analyse

#### Signal Measurement Techniques
```
GTKWave Measurement Features:

1. **Time Measurements:**
   - Cursor A/B für Delta-Zeit
   - Edge-to-Edge Timing
   - Period/Frequency Analysis

2. **Value Tracking:**
   - Signal Value History
   - State Change Detection
   - Glitch Detection

3. **Statistical Analysis:**
   - Min/Max Values
   - Average Calculations
   - Duty Cycle Measurement
```

#### Custom Waveform Annotations
```verilog
// Annotated testbench für bessere Dokumentation
module annotated_testbench;
    // ... signals ...
    
    initial begin
        $dumpfile("annotated.vcd");
        $dumpvars(0, annotated_testbench);
        
        // Phase 1: Initialization
        $display("=== PHASE 1: INITIALIZATION ===");
        reset = 1;
        #100 reset = 0;
        
        // Phase 2: Normal Operation  
        $display("=== PHASE 2: NORMAL OPERATION ===");
        enable = 1;
        repeat(10) begin
            @(posedge clk);
            $display("Cycle %0d: data=%h", cycle_count, data_out);
        end
        
        // Phase 3: Error Injection
        $display("=== PHASE 3: ERROR TESTING ===");
        inject_error = 1;
        #50 inject_error = 0;
        
        $finish;
    end
    
endmodule
```

### 📖 Advanced Waveform Features

#### GTKWave Scripting
```tcl
# GTKWave TCL script (load_waves.tcl)
gtkwave::addSignalsFromList [gtkwave::getSignalList]

# Group related signals
gtkwave::setGroupName "Clock Domain" 
gtkwave::addToGroup clk reset

gtkwave::setGroupName "Data Path"
gtkwave::addToGroup data_in data_out valid ready

# Set display format
gtkwave::setDisplayFormat data_in hex
gtkwave::setDisplayFormat data_out binary

# Zoom to interesting region
gtkwave::setMarker 1000
gtkwave::setMarker 2000  
gtkwave::zoomBetweenMarkers
```

#### Integration mit anderen Tools
```bash
# Conversion zwischen Formaten
vcd2fst input.vcd output.fst    # VCD to FST (compressed)
fst2vcd input.fst output.vcd    # FST to VCD

# Waveform comparison
gtkwave file1.vcd file2.vcd     # Side-by-side comparison

# Automated analysis
python analyze_waveform.py input.vcd  # Custom Python analysis
```

### ✅ Waveform-Analyse Checkliste

**Signal-Qualität:**
- [ ] Clean edges (no ringing/overshoot)
- [ ] Proper logic levels
- [ ] Adequate setup/hold times
- [ ] No glitches or metastability

**Timing-Verification:**
- [ ] Clock periods consistent
- [ ] Setup times > 2ns (rule of thumb)
- [ ] Hold times > 1ns
- [ ] No clock skew issues

**Protocol-Compliance:**
- [ ] Correct signal sequences
- [ ] Proper handshaking
- [ ] Valid data windows
- [ ] Error handling works

**System-Integration:**
- [ ] Clock domain crossings safe
- [ ] Reset behavior correct
- [ ] All outputs driven
- [ ] No bus conflicts

---

Das ist genau das Tool, das Sie meinten! GTKWave ist das "digitale Oszilloskop" für FPGA-Entwickler - es zeigt alle Signale zeitlich korreliert wie in Hardware-Service-Handbüchern.

**Zeit-Aufwand:** 2-3 Stunden | **Schwierigkeit:** ⭐⭐⭐☆☆