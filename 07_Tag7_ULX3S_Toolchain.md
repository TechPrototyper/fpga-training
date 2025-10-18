# Tag 7: ULX3S Toolchain Setup
## Open-Source FPGA-Entwicklungsumgebung einrichten

### 🎯 Lernziele
- Yosys, nextpnr und openFPGALoader installieren
- ULX3S-spezifische Constraints verstehen
- Ersten FPGA-Build durchführen
- Debugging der Toolchain

### 📚 Toolchain-Übersicht

#### Die Open-Source FPGA-Pipeline
```
Verilog/VHDL Code
       ↓
   Yosys (Synthesis)
   - Logic Optimization
   - Technology Mapping
       ↓
  nextpnr (Place & Route)
  - LUT/FF Assignment
  - Wire Routing
       ↓
 openFPGALoader (Programming)
 - Bitstream Generation
 - FPGA Configuration
```

#### Toolchain-Komponenten
- **Yosys:** Synthesis (HDL → Netlist)
- **nextpnr:** Place & Route (Netlist → Bitstream)
- **openFPGALoader:** Programming (Bitstream → FPGA)
- **Project Trellis:** ECP5-spezifische Database

### 🔧 Installation

#### Linux (Ubuntu/Debian)
```bash
# Update package list
sudo apt update

# Install dependencies
sudo apt install build-essential clang bison flex \
    libreadline-dev gawk tcl-dev libffi-dev git \
    graphviz xdot pkg-config python3 python3-pip \
    libboost-system-dev libboost-python-dev \
    libboost-filesystem-dev zlib1g-dev cmake

# Install from repositories (if available)
sudo apt install yosys nextpnr-ecp5 openFPGALoader

# OR build from source (latest versions):

# Yosys
git clone https://github.com/YosysHQ/yosys.git
cd yosys
make config-clang
make -j$(nproc)
sudo make install
cd ..

# Project Trellis (ECP5 support)
git clone --recursive https://github.com/YosysHQ/prjtrellis.git
cd prjtrellis/libtrellis
cmake -DCMAKE_INSTALL_PREFIX=/usr/local .
make -j$(nproc)
sudo make install
cd ../..

# nextpnr
git clone https://github.com/YosysHQ/nextpnr.git
cd nextpnr
cmake -DARCH=ecp5 -DCMAKE_INSTALL_PREFIX=/usr/local .
make -j$(nproc)
sudo make install
cd ..

# openFPGALoader
git clone https://github.com/trabucayre/openFPGALoader.git
cd openFPGALoader
mkdir build && cd build
cmake ..
make -j$(nproc)
sudo make install
```

#### macOS
```bash
# Install Homebrew (if not already installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install tools
brew install yosys nextpnr-ecp5 openfpgaloader

# Install additional dependencies
brew install boost cmake libftdi libusb
```

#### Windows (WSL2 empfohlen)
```bash
# Enable WSL2 and install Ubuntu
# Then follow Linux instructions above

# Alternative: Use MSYS2
# Download from https://www.msys2.org/
# Install packages with pacman
```

### 🔧 ULX3S-spezifische Konfiguration

#### Constraints File (ulx3s.lpf)
```
# ULX3S Constraints für ECP5-85F
LOCATE COMP "clk" SITE "G2";
IOBUF PORT "clk" PULLMODE=NONE IO_TYPE=LVCMOS33;
FREQUENCY PORT "clk" 25 MHZ;

# LEDs
LOCATE COMP "led[0]" SITE "B2";
LOCATE COMP "led[1]" SITE "C2";  
LOCATE COMP "led[2]" SITE "C1";
LOCATE COMP "led[3]" SITE "D2";
LOCATE COMP "led[4]" SITE "D1";
LOCATE COMP "led[5]" SITE "E2";
LOCATE COMP "led[6]" SITE "E1";
LOCATE COMP "led[7]" SITE "H3";
IOBUF PORT "led[0]" PULLMODE=NONE IO_TYPE=LVCMOS33 DRIVE=4;
IOBUF PORT "led[1]" PULLMODE=NONE IO_TYPE=LVCMOS33 DRIVE=4;
IOBUF PORT "led[2]" PULLMODE=NONE IO_TYPE=LVCMOS33 DRIVE=4;
IOBUF PORT "led[3]" PULLMODE=NONE IO_TYPE=LVCMOS33 DRIVE=4;
IOBUF PORT "led[4]" PULLMODE=NONE IO_TYPE=LVCMOS33 DRIVE=4;
IOBUF PORT "led[5]" PULLMODE=NONE IO_TYPE=LVCMOS33 DRIVE=4;
IOBUF PORT "led[6]" PULLMODE=NONE IO_TYPE=LVCMOS33 DRIVE=4;
IOBUF PORT "led[7]" PULLMODE=NONE IO_TYPE=LVCMOS33 DRIVE=4;

# Buttons
LOCATE COMP "btn[1]" SITE "R1"; # Fire1
LOCATE COMP "btn[2]" SITE "T1"; # Fire2
LOCATE COMP "btn[3]" SITE "R18"; # Up
LOCATE COMP "btn[4]" SITE "V1"; # Down
LOCATE COMP "btn[5]" SITE "U1"; # Left
LOCATE COMP "btn[6]" SITE "H16"; # Right
IOBUF PORT "btn[1]" PULLMODE=UP IO_TYPE=LVCMOS33;
IOBUF PORT "btn[2]" PULLMODE=UP IO_TYPE=LVCMOS33;
IOBUF PORT "btn[3]" PULLMODE=UP IO_TYPE=LVCMOS33;
IOBUF PORT "btn[4]" PULLMODE=UP IO_TYPE=LVCMOS33;
IOBUF PORT "btn[5]" PULLMODE=UP IO_TYPE=LVCMOS33;
IOBUF PORT "btn[6]" PULLMODE=UP IO_TYPE=LVCMOS33;

# DIP Switches
LOCATE COMP "sw[0]" SITE "H2";
LOCATE COMP "sw[1]" SITE "K3";
LOCATE COMP "sw[2]" SITE "G3";
LOCATE COMP "sw[3]" SITE "F2";
IOBUF PORT "sw[0]" PULLMODE=UP IO_TYPE=LVCMOS33;
IOBUF PORT "sw[1]" PULLMODE=UP IO_TYPE=LVCMOS33;
IOBUF PORT "sw[2]" PULLMODE=UP IO_TYPE=LVCMOS33;
IOBUF PORT "sw[3]" PULLMODE=UP IO_TYPE=LVCMOS33;
```

#### Makefile für Build-Automatisierung
```makefile
# ULX3S Build Configuration
PROJECT = blinky
SOURCES = blinky.v
CONSTRAINTS = ulx3s.lpf

# Tool Configuration
YOSYS = yosys
NEXTPNR = nextpnr-ecp5
OPENLOADER = openFPGALoader

# FPGA Configuration  
DEVICE = 85k
PACKAGE = CABGA381

.PHONY: all clean prog

all: $(PROJECT).bit

# Synthesis
$(PROJECT).json: $(SOURCES)
	$(YOSYS) -p "synth_ecp5 -top $(PROJECT) -json $@" $^

# Place & Route
$(PROJECT).config: $(PROJECT).json $(CONSTRAINTS)
	$(NEXTPNR) --$(DEVICE) --package $(PACKAGE) \
		--json $< --lpf $(CONSTRAINTS) --textcfg $@

# Bitstream Generation
$(PROJECT).bit: $(PROJECT).config
	ecppack $< $@

# Programming
prog: $(PROJECT).bit
	$(OPENLOADER) -b ulx3s $<

# Report Generation
report: $(PROJECT).json $(CONSTRAINTS)
	$(NEXTPNR) --$(DEVICE) --package $(PACKAGE) \
		--json $< --lpf $(CONSTRAINTS) --report $(PROJECT)_report.txt

# Cleanup
clean:
	rm -f *.json *.config *.bit *_report.txt

# Help
help:
	@echo "Available targets:"
	@echo "  all     - Build bitstream"
	@echo "  prog    - Program FPGA"
	@echo "  report  - Generate timing report"
	@echo "  clean   - Clean build files"
```

### 🔧 Praktische Übungen

#### Übung 7.1: Toolchain-Verifikation
```bash
# Test installations
yosys -V
nextpnr-ecp5 --version
openFPGALoader --help

# Test ULX3S detection
openFPGALoader --detect

# Expected output:
# Jtag frequency : requested 6.00MHz   -> real 6.00MHz  
# index 0: idcode 0x41111043 manuf 0x021 part 0x1111 ver 0x4 
# 	manufacturer lattice
# 	family       ECP5
# 	model        LFE5U-85F
# 	package      BGA381
```

#### Übung 7.2: Erstes ULX3S-Projekt
```verilog
// blinky.v - LED Blinker
module blinky(
    input clk,          // 25 MHz clock input
    output [7:0] led    // 8 LEDs
);

// Clock divider for visible blinking
reg [24:0] counter;
always @(posedge clk) begin
    counter <= counter + 1;
end

// LED patterns
assign led[0] = counter[22];    // ~1.5 Hz
assign led[1] = counter[21];    // ~3 Hz  
assign led[2] = counter[20];    // ~6 Hz
assign led[3] = counter[19];    // ~12 Hz
assign led[4] = counter[18];    // ~24 Hz
assign led[5] = counter[17];    // ~48 Hz (barely visible)
assign led[6] = counter[16];    // ~95 Hz (not visible)
assign led[7] = counter[23];    // ~0.75 Hz (slow)

endmodule
```

#### Build und Test
```bash
# Create project directory
mkdir ulx3s_test
cd ulx3s_test

# Copy files
# - blinky.v (Verilog code above)
# - ulx3s.lpf (constraints above)  
# - Makefile (makefile above)

# Build
make

# Program FPGA
make prog

# Verify: LEDs should blink at different rates!
```

#### Übung 7.3: Button-LED Interaction
```verilog
module button_led(
    input clk,
    input [6:1] btn,    // 6 buttons (btn[0] is power)
    input [3:0] sw,     // 4 DIP switches
    output [7:0] led    // 8 LEDs
);

// Button debouncing
reg [6:1] btn_sync;
reg [6:1] btn_debounced;
reg [15:0] debounce_counter [6:1];

genvar i;
generate
    for (i = 1; i <= 6; i = i + 1) begin : btn_debounce
        always @(posedge clk) begin
            btn_sync[i] <= btn[i];
            
            if (btn_sync[i] == btn_debounced[i]) begin
                debounce_counter[i] <= 0;
            end else begin
                debounce_counter[i] <= debounce_counter[i] + 1;
                if (debounce_counter[i][15]) begin
                    btn_debounced[i] <= btn_sync[i];
                end
            end
        end
    end
endgenerate

// LED control logic
reg [7:0] led_state;
always @(posedge clk) begin
    // Direct button to LED mapping
    led_state[5:0] <= ~btn_debounced[6:1]; // Inverted (button pressed = LED on)
    
    // DIP switch controls LED pattern
    case (sw)
        4'b0000: led_state[7:6] <= 2'b00;
        4'b0001: led_state[7:6] <= 2'b01;
        4'b0010: led_state[7:6] <= 2'b10;
        4'b0011: led_state[7:6] <= 2'b11;
        default: led_state[7:6] <= sw[1:0];
    endcase
end

assign led = led_state;

endmodule
```

### 🔬 Vertiefende Experimente

#### Experiment 7.1: Ressourcen-Analyse
```bash
# Detailed synthesis report
yosys -p "synth_ecp5 -top blinky -json blinky.json; stat" blinky.v

# Example output analysis:
# Number of cells:     25
#   TRELLIS_FF        25  <- Flip-flops used
#   TRELLIS_LUT4       8  <- LUTs used  
#   VCC                1
#   GND                1

# Place & Route report
nextpnr-ecp5 --85k --package CABGA381 --json blinky.json \
    --lpf ulx3s.lpf --report detailed_report.txt
```

#### Experiment 7.2: Timing-Analyse
```bash
# Timing-constrained build
nextpnr-ecp5 --85k --package CABGA381 --json blinky.json \
    --lpf ulx3s.lpf --timing-allow-fail --report timing_report.txt

# Check timing report
grep -A 10 "Critical Path" timing_report.txt
```

#### Experiment 7.3: Custom Clock Domain
```verilog
module clock_domains(
    input clk_25mhz,
    output [7:0] led
);

// PLL for custom clock generation  
wire clk_100mhz, clk_locked;

EHXPLLL #(
    .PLLRST_ENA("DISABLED"),
    .INTFB_WAKE("DISABLED"),
    .STDBY_ENABLE("DISABLED"),
    .DPHASE_SOURCE("DISABLED"),
    .CLKI_DIV(1),
    .CLKFB_DIV(4),
    .CLKOP_DIV(6),     // 100 MHz = 25*4/6 * 6  
    .CLKOP_CPHASE(0),
    .FEEDBK_PATH("CLKOP")
) pll_inst (
    .CLKI(clk_25mhz),
    .CLKOP(clk_100mhz),
    .LOCK(clk_locked)
);

// Different counters for different clock domains
reg [25:0] counter_25;
reg [27:0] counter_100;

always @(posedge clk_25mhz) begin
    counter_25 <= counter_25 + 1;
end

always @(posedge clk_100mhz) begin
    if (clk_locked)
        counter_100 <= counter_100 + 1;
end

// LED assignment
assign led[3:0] = counter_25[25:22];    // 25 MHz domain
assign led[7:4] = counter_100[27:24];   // 100 MHz domain

endmodule
```

### 📖 Weiterführende Ressourcen

#### Toolchain-Dokumentation
- **[Yosys Manual](http://www.clifford.at/yosys/documentation.html)**
- **[nextpnr Documentation](https://github.com/YosysHQ/nextpnr)**
- **[openFPGALoader Wiki](https://github.com/trabucayre/openFPGALoader/wiki)**
- **[Project Trellis](https://github.com/YosysHQ/prjtrellis)**

#### ULX3S-spezifische Ressourcen
- **[ULX3S Hardware Repository](https://github.com/emard/ulx3s)**
- **[ULX3S Examples](https://github.com/gojimmypi/ulx3s-examples)**
- **[Radiona ULX3S Documentation](https://radiona.org/ulx3s/)**

### 🧪 Troubleshooting

#### Installation-Probleme
```bash
# Permission errors
sudo usermod -a -G dialout $USER  # Add user to dialout group
sudo udevadm control --reload-rules # Reload udev rules

# Missing libraries
ldd $(which yosys)  # Check dependencies
sudo ldconfig       # Update library cache
```

#### Build-Probleme
- **Syntax Errors:** Überprüfen Sie Verilog-Syntax mit `yosys -p "check"`  
- **Pin Conflicts:** Vergleichen Sie .lpf mit tatsächlicher Hardware
- **Timing Failures:** Reduzieren Sie Clock-Frequenz oder Pipeline hinzufügen

#### Programming-Probleme
```bash
# JTAG Connection issues
openFPGALoader --cable ft232 --detect  # Specific cable
sudo openFPGALoader --detect           # Run as root if needed

# Check USB permissions
lsusb | grep Future    # Find device
# Add udev rules if needed
```

### ✅ Lernkontrolle

1. **Toolchain:** In welcher Reihenfolge arbeiten Yosys, nextpnr und openFPGALoader?
2. **Constraints:** Wozu dient die .lpf-Datei?
3. **Programming:** Wie überprüfen Sie, ob das ULX3S erkannt wird?

**Lösungen:**
1. Yosys (Synthesis), nextpnr (Place&Route), openFPGALoader (Programming)
2. Pin-Zuordnung und I/O-Standards definieren
3. `openFPGALoader --detect`

### 🎯 Nächste Schritte
**Vorbereitung für Tag 8:** Testen Sie alle Builds und stellen Sie sicher, dass ULX3S programmierbar ist

---
**Zeit-Aufwand:** 3-5 Stunden | **Schwierigkeit:** ⭐⭐⭐⭐☆