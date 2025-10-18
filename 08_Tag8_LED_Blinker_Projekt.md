# Tag 8: LED-Blinker erstes Projekt
## Vollständiges FPGA-Projekt von HDL bis Hardware

### 🎯 Lernziele
- Komplettes FPGA-Projekt strukturieren und verwalten
- Erweiterte LED-Patterns implementieren
- Debugging-Techniken für Hardware anwenden
- Project-Management für FPGA-Entwicklung

### 📚 Projektarchitektur

#### Projekt-Struktur
```
led_blinker_project/
├── src/
│   ├── blinker_top.v          # Top-level module
│   ├── clock_divider.v        # Clock management
│   ├── pattern_generator.v    # LED patterns
│   └── button_debouncer.v     # Input processing
├── constraints/
│   └── ulx3s.lpf             # Pin assignments
├── sim/
│   ├── blinker_tb.v          # Testbenches
│   └── pattern_tb.v
├── build/
│   └── (generated files)
├── docs/
│   ├── README.md
│   └── user_guide.md
└── Makefile                  # Build automation
```

### 🔧 Erweiterte LED-Blinker Implementation

#### Top-Level Module
```verilog
// src/blinker_top.v
module blinker_top(
    input clk,                 // 25 MHz system clock
    input [6:1] btn,          // 6 buttons (excluding power button)
    input [3:0] sw,           // 4 DIP switches  
    output [7:0] led          // 8 LEDs
);

// Internal signals
wire clk_1hz, clk_fast;
wire [6:1] btn_clean;
wire [3:0] pattern_select;
wire [7:0] pattern_out;

// Clock generation
clock_divider clk_div(
    .clk_in(clk),
    .clk_1hz(clk_1hz),
    .clk_fast(clk_fast)
);

// Button debouncing
genvar i;
generate
    for (i = 1; i <= 6; i = i + 1) begin : debounce_gen
        button_debouncer btn_db(
            .clk(clk),
            .btn_in(btn[i]),
            .btn_out(btn_clean[i])
        );
    end
endgenerate

// Pattern selection logic
assign pattern_select = sw;

// Pattern generator
pattern_generator pg(
    .clk_slow(clk_1hz),
    .clk_fast(clk_fast),
    .pattern_sel(pattern_select),
    .btn_trigger(btn_clean),
    .led_out(pattern_out)
);

// Output assignment
assign led = pattern_out;

endmodule
```

#### Clock Divider mit Multiple Outputs
```verilog
// src/clock_divider.v
module clock_divider(
    input clk_in,         // 25 MHz input
    output clk_1hz,       // 1 Hz output
    output clk_fast       // ~6 Hz output
);

reg [24:0] counter;

always @(posedge clk_in) begin
    counter <= counter + 1;
end

// Clock outputs
assign clk_1hz = counter[24];     // 25MHz / 2^25 ≈ 0.75 Hz
assign clk_fast = counter[21];    // 25MHz / 2^22 ≈ 6 Hz

endmodule
```

#### Pattern Generator mit Multiple Modi
```verilog
// src/pattern_generator.v
module pattern_generator(
    input clk_slow,              // Slow clock for patterns
    input clk_fast,              // Fast clock for effects
    input [3:0] pattern_sel,     // Pattern selection
    input [6:1] btn_trigger,     // Button triggers
    output reg [7:0] led_out     // LED output
);

// Pattern state registers
reg [7:0] shift_pattern;
reg [2:0] knight_rider_pos;
reg knight_rider_dir;
reg [7:0] binary_count;
reg [7:0] random_state;

// LFSR for pseudo-random patterns
wire feedback = random_state[7] ^ random_state[5] ^ random_state[4] ^ random_state[3];

always @(posedge clk_slow) begin
    // Update pattern states
    binary_count <= binary_count + 1;
    random_state <= {random_state[6:0], feedback};
    
    // Knight Rider position update
    if (knight_rider_dir) begin
        if (knight_rider_pos == 7) begin
            knight_rider_dir <= 0;
            knight_rider_pos <= 6;
        end else begin
            knight_rider_pos <= knight_rider_pos + 1;
        end
    end else begin
        if (knight_rider_pos == 0) begin
            knight_rider_dir <= 1;
            knight_rider_pos <= 1;
        end else begin
            knight_rider_pos <= knight_rider_pos - 1;
        end
    end
end

// Fast clock effects
always @(posedge clk_fast) begin
    shift_pattern <= {shift_pattern[6:0], shift_pattern[7]};
end

// Pattern selection and output
always @(*) begin
    case (pattern_sel)
        4'h0: led_out = 8'b10101010;                    // Static pattern
        4'h1: led_out = binary_count;                   // Binary counter
        4'h2: led_out = 8'b00000001 << knight_rider_pos; // Knight Rider
        4'h3: led_out = shift_pattern;                  // Rotating pattern
        4'h4: led_out = random_state;                   // Pseudo-random
        4'h5: led_out = {8{clk_fast}};                 // All blink fast
        4'h6: led_out[7:0] = {btn_trigger, 2'b00};     // Button display
        4'h7: led_out = ~binary_count;                 // Inverted counter
        4'h8: led_out = binary_count & random_state;   // AND combination
        4'h9: led_out = binary_count | random_state;   // OR combination
        4'hA: led_out = binary_count ^ random_state;   // XOR combination
        4'hB: begin // Breathing effect
            case (binary_count[4:2])
                3'b000: led_out = 8'b00000000;
                3'b001: led_out = 8'b00011000;
                3'b010: led_out = 8'b00111100;
                3'b011: led_out = 8'b01111110;
                3'b100: led_out = 8'b11111111;
                3'b101: led_out = 8'b01111110;
                3'b110: led_out = 8'b00111100;
                3'b111: led_out = 8'b00011000;
            endcase
        end
        default: led_out = pattern_sel[3:0] << 4 | pattern_sel[3:0];
    endcase
end

endmodule
```

#### Button Debouncer
```verilog
// src/button_debouncer.v
module button_debouncer #(
    parameter DEBOUNCE_TIME = 500000  // 20ms at 25MHz
)(
    input clk,
    input btn_in,
    output reg btn_out
);

reg btn_sync;
reg [$clog2(DEBOUNCE_TIME)-1:0] counter;

always @(posedge clk) begin
    btn_sync <= btn_in;
    
    if (btn_sync == btn_out) begin
        counter <= 0;
    end else begin
        counter <= counter + 1;
        if (counter >= DEBOUNCE_TIME-1) begin
            btn_out <= btn_sync;
            counter <= 0;
        end
    end
end

endmodule
```

### 🔧 Praktische Übungen

#### Übung 8.1: Vollständiger Projekt-Build
```makefile
# Erweiterte Makefile
PROJECT = blinker_top
TOP_MODULE = blinker_top

# Source files
VERILOG_SOURCES = src/blinker_top.v \
                  src/clock_divider.v \
                  src/pattern_generator.v \
                  src/button_debouncer.v

CONSTRAINTS = constraints/ulx3s.lpf

# Build directory
BUILD_DIR = build

# Tools
YOSYS = yosys
NEXTPNR = nextpnr-ecp5
OPENLOADER = openFPGALoader
IVERILOG = iverilog
VVP = vvp
GTKWAVE = gtkwave

# FPGA Configuration
DEVICE = 85k
PACKAGE = CABGA381

.PHONY: all clean prog sim view report help

all: $(BUILD_DIR)/$(PROJECT).bit

# Create build directory
$(BUILD_DIR):
	mkdir -p $(BUILD_DIR)

# Synthesis
$(BUILD_DIR)/$(PROJECT).json: $(VERILOG_SOURCES) | $(BUILD_DIR)
	$(YOSYS) -q -p "synth_ecp5 -top $(TOP_MODULE) -json $@" $^

# Place & Route
$(BUILD_DIR)/$(PROJECT).config: $(BUILD_DIR)/$(PROJECT).json $(CONSTRAINTS)
	$(NEXTPNR) --$(DEVICE) --package $(PACKAGE) --json $< \
		--lpf $(CONSTRAINTS) --textcfg $@ --quiet

# Bitstream generation
$(BUILD_DIR)/$(PROJECT).bit: $(BUILD_DIR)/$(PROJECT).config
	ecppack --quiet $< $@

# Programming
prog: $(BUILD_DIR)/$(PROJECT).bit
	$(OPENLOADER) -b ulx3s $<

# Simulation
sim: sim/$(PROJECT)_tb.vvp
	$(VVP) $<

sim/$(PROJECT)_tb.vvp: sim/$(PROJECT)_tb.v $(VERILOG_SOURCES)
	$(IVERILOG) -o $@ $^

# View waveforms
view: sim/$(PROJECT)_tb.vcd
	$(GTKWAVE) $< &

# Generate reports
report: $(BUILD_DIR)/$(PROJECT).json $(CONSTRAINTS)
	$(NEXTPNR) --$(DEVICE) --package $(PACKAGE) --json $< \
		--lpf $(CONSTRAINTS) --report $(BUILD_DIR)/$(PROJECT)_report.txt

# Cleanup
clean:
	rm -rf $(BUILD_DIR)/ sim/*.vvp sim/*.vcd

help:
	@echo "Available targets:"
	@echo "  all     - Build complete project"
	@echo "  prog    - Program FPGA"
	@echo "  sim     - Run simulation"
	@echo "  view    - View waveforms"
	@echo "  report  - Generate reports"
	@echo "  clean   - Clean build files"
```

#### Übung 8.2: Comprehensive Testbench
```verilog
// sim/blinker_tb.v
module blinker_tb;
    reg clk;
    reg [6:1] btn;
    reg [3:0] sw;
    wire [7:0] led;
    
    // DUT instantiation
    blinker_top dut(
        .clk(clk),
        .btn(btn),
        .sw(sw),
        .led(led)
    );
    
    // Clock generation (faster for simulation)
    initial begin
        clk = 0;
        forever #10 clk = ~clk; // 25 MHz -> 50ns period
    end
    
    // Test sequence
    initial begin
        $dumpfile("sim/blinker_tb.vcd");
        $dumpvars(0, blinker_tb);
        
        // Initialize inputs
        btn = 6'b111111; // All buttons released (active low)
        sw = 4'b0000;
        
        // Test different patterns
        repeat(10) @(posedge clk);
        
        $display("Testing Pattern 0: Static");
        sw = 4'h0;
        repeat(100) @(posedge clk);
        
        $display("Testing Pattern 1: Binary Counter");
        sw = 4'h1;
        repeat(1000) @(posedge clk);
        
        $display("Testing Pattern 2: Knight Rider");
        sw = 4'h2;
        repeat(2000) @(posedge clk);
        
        $display("Testing Button Input");
        sw = 4'h6;
        btn[1] = 0; // Press button 1
        repeat(100) @(posedge clk);
        btn[1] = 1; // Release button 1
        repeat(100) @(posedge clk);
        
        $display("Simulation completed");
        $finish;
    end
    
    // Monitor LED changes
    always @(led) begin
        $display("Time %0t: LED = %b (0x%02h)", $time, led, led);
    end
    
    // Pattern verification
    reg [7:0] expected_pattern;
    always @(posedge clk) begin
        case (sw)
            4'h0: expected_pattern = 8'b10101010;
            // Add more pattern checks as needed
        endcase
        
        // Verify after some settling time
        if ($time > 1000) begin // Allow time for initialization
            // Add assertions here for critical patterns
        end
    end
endmodule
```

### 🔬 Vertiefende Experimente

#### Experiment 8.1: Performance Optimierung
```verilog
// Optimierte Version mit Pipeline
module optimized_pattern_generator(
    input clk,
    input [3:0] pattern_sel,
    output reg [7:0] led_out
);

// Pipeline registers
reg [3:0] pattern_sel_r1, pattern_sel_r2;
reg [7:0] pattern_stage1, pattern_stage2;
reg [7:0] counter;

always @(posedge clk) begin
    counter <= counter + 1;
    
    // Pipeline stage 1: Pattern selection
    pattern_sel_r1 <= pattern_sel;
    case (pattern_sel)
        4'h0: pattern_stage1 <= 8'b10101010;
        4'h1: pattern_stage1 <= counter;
        // ... more patterns
        default: pattern_stage1 <= 8'h00;
    endcase
    
    // Pipeline stage 2: Effects and output
    pattern_sel_r2 <= pattern_sel_r1;
    pattern_stage2 <= pattern_stage1;
    
    // Final output with effects
    if (pattern_sel_r2[3]) begin
        led_out <= ~pattern_stage2; // Invert for high patterns
    end else begin
        led_out <= pattern_stage2;
    end
end

endmodule
```

#### Experiment 8.2: Debugging mit Internal Signals
```verilog
// Debug-Version mit internen Signalen
module blinker_debug(
    input clk,
    input [6:1] btn,
    input [3:0] sw,
    output [7:0] led,
    // Debug outputs
    output debug_clk_1hz,
    output [7:0] debug_counter,
    output [6:1] debug_btn_clean
);

// Expose internal signals for debugging
assign debug_clk_1hz = clk_1hz;
assign debug_counter = binary_count;
assign debug_btn_clean = btn_clean;

// ... rest of implementation identical to blinker_top

endmodule
```

#### Experiment 8.3: Resource Utilization Analysis
```bash
# Detailed resource report
yosys -p "
    read_verilog src/*.v; 
    synth_ecp5 -top blinker_top; 
    stat -top blinker_top;
    abc -lut 4;
    stat -tech ecp5
" > resource_analysis.txt

# Extract key metrics
grep -E "(Number of cells|LUT4|DFF)" resource_analysis.txt
```

### 📖 Projekt-Management

#### Version Control Setup
```bash
# Initialize Git repository
git init
git add .gitignore

# .gitignore content:
build/
*.vcd
*.vvp
*~
.DS_Store

# Add project files
git add src/ constraints/ sim/ Makefile README.md
git commit -m "Initial project setup"
```

#### Continuous Integration
```yaml
# .github/workflows/fpga-build.yml
name: FPGA Build Test

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Install FPGA tools
      run: |
        sudo apt update
        sudo apt install yosys nextpnr-ecp5
    
    - name: Build project
      run: |
        make all
    
    - name: Run simulation
      run: |
        make sim
```

### 🧪 Troubleshooting

#### Häufige Build-Probleme
```bash
# Syntax-Check vor Build
yosys -p "read_verilog src/*.v; hierarchy -check" 

# Pin-Assignment Verifikation
nextpnr-ecp5 --85k --package CABGA381 --dry-run \
    --json build/blinker_top.json --lpf constraints/ulx3s.lpf
```

#### Hardware-Debug Techniken
1. **LED-Debug:** Verwenden Sie LEDs zur Anzeige interner Zustände
2. **Pattern-Test:** Systematische Testsequenzen
3. **Clock-Domain:** Isolieren Sie Clock-Domain Probleme
4. **Reset-Verhalten:** Testen Sie Power-On Reset

### ✅ Lernkontrolle

**Projektstruktur:**
1. Welche Vorteile hat eine modulare FPGA-Projektstruktur?
2. Wie debuggen Sie ein LED-Pattern, das nicht wie erwartet funktioniert?

**Implementation:**
3. Warum verwenden Sie separate Clock-Domains für verschiedene LED-Effekte?
4. Wie implementieren Sie Button-Debouncing effizient?

**Lösungen:**
1. Wartbarkeit, Wiederverwendbarkeit, klare Interfaces, einfaches Testing
2. 1) Simulation prüfen, 2) Interne Signale auf LEDs routen, 3) Pattern isoliert testen
3. Verschiedene Update-Raten, vermeidet Clock-Domain Crossing Probleme
4. Synchroner State-Machine mit Zähler für Debounce-Zeit

### 🎯 Abschluss Phase 2

**Erreichte Meilensteine:**
- ✅ HDL-Grundlagen verstanden
- ✅ Simulation-Workflow etabliert  
- ✅ Toolchain installiert und getestet
- ✅ Erstes funktionierendes FPGA-Projekt

**Vorbereitung für Phase 3:**
- ULX3S Board vollständig funktional
- Alle Tools installiert und getestet
- Grundverständnis für FPGA-Entwicklung vorhanden

---
**Zeit-Aufwand:** 4-6 Stunden | **Schwierigkeit:** ⭐⭐⭐☆☆ | **Praktisch:** 90%

*🎉 Herzlichen Glückwunsch! Sie haben Ihr erstes vollständiges FPGA-Projekt abgeschlossen!*