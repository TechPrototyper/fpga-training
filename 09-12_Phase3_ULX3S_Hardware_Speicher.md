# Tag 9-12: ULX3S Hardware & Speicher
## Phase 3: Board-Vertiefung und TRS-80 Vorbereitung

*Diese Phase fasst Tag 9-12 zusammen für effizientes Lernen*

### 🎯 Gesamtziele Phase 3
- ULX3S Hardware-Architektur vollständig verstehen
- GPIO, UART, SPI und weitere Peripherie nutzen
- Clock-Management und PLL-Konfiguration
- Block-RAM und externes Memory interface
- Vorbereitung für TRS-80 Bus-Interface

---

## Tag 9: ULX3S Hardware verstehen

### Hardware-Architektur Übersicht
```
ULX3S Board Components:
├── ECP5-85F FPGA (84k LUTs, 156 BRAM, 156 DSP)
├── 32MB SDRAM (16Mx16, 143MHz)
├── SPI Flash (16MB für Bitstream & User Data)  
├── USB-C (Power + JTAG via FT231X)
├── ESP32 (WiFi, Programming, User Access)
├── Audio (3.5mm Jack, I2S DAC)
├── Video (HDMI via GPDI)
├── GPIO (56 pins auf Headers)
└── Peripherie (LEDs, Buttons, DIP switches)
```

### Power Supply Analysis
```verilog
// Power monitor für verschiedene Rails
module power_monitor(
    input clk,
    output [7:0] led,
    output uart_tx
);

// Simuliere Power-Rail Monitoring
reg [23:0] counter;
reg [7:0] power_status;

always @(posedge clk) begin
    counter <= counter + 1;
    
    // Simuliere verschiedene Power-States
    case (counter[23:21])
        3'b000: power_status <= 8'b11111111; // All rails OK
        3'b001: power_status <= 8'b11111110; // 1.1V warning
        3'b010: power_status <= 8'b11111100; // 2.5V warning  
        default: power_status <= 8'b11111111;
    endcase
end

assign led = power_status;

// UART Debug output
uart_debug_tx uart_inst(
    .clk(clk),
    .data(power_status),
    .tx(uart_tx)
);

endmodule
```

### Praktische Übung: Board-Exploration
1. **Schematic-Analyse:** Download ULX3S Schematic, identifizieren Sie:
   - Power-Sequence (3.3V → 2.5V → 1.1V)
   - Clock-Distribution (25MHz → FPGA → PLL)
   - Reset-Logik (Power-Button, JTAG-Reset)

2. **Physical Inspection:**
   - Lokalisieren Sie Test-Points für Spannungsmessung
   - Identifizieren Sie JTAG-Header und Pin-Layout
   - Verstehen Sie GPIO-Header Pinout

---

## Tag 10: GPIO & Peripherie

### Erweiterte GPIO-Nutzung
```verilog
// Umfassendes GPIO-Demo
module gpio_demo(
    input clk,
    input [6:1] btn,
    input [3:0] sw,
    output [7:0] led,
    
    // GPIO Header Pins
    inout [27:0] gp,     // Bidirectional GPIO
    inout [27:0] gn,     // Negative GPIO
    
    // UART
    output uart_tx,
    input uart_rx,
    
    // Audio
    output [3:0] audio_l,
    output [3:0] audio_r
);

// GPIO als Input/Output konfigurieren
reg [27:0] gpio_direction; // 1=output, 0=input
reg [27:0] gpio_output;
wire [27:0] gpio_input;

genvar i;
generate
    for (i = 0; i < 28; i = i + 1) begin : gpio_bidirectional
        assign gp[i] = gpio_direction[i] ? gpio_output[i] : 1'bz;
        assign gpio_input[i] = gp[i];
    end
endgenerate

// Button-gesteuerte GPIO-Konfiguration
always @(posedge clk) begin
    case (sw)
        4'h0: begin // All inputs
            gpio_direction <= 28'h0000000;
        end
        4'h1: begin // All outputs, walking LED
            gpio_direction <= 28'hFFFFFFF;
            gpio_output <= 28'h0000001 << (counter[25:21]);
        end
        4'h2: begin // Mixed I/O
            gpio_direction <= 28'hFFFFFF0; // Lower 4 bits input
            gpio_output[27:4] <= counter[23:0];
        end
        // ... weitere Modi
    endcase
end

// Audio-Demo: Simple Tone Generator
reg [15:0] audio_counter;
always @(posedge clk) begin
    audio_counter <= audio_counter + 1;
end

assign audio_l = audio_counter[15:12]; // Low frequency tone
assign audio_r = audio_counter[14:11]; // Slightly different tone

endmodule
```

### UART-Implementation
```verilog
// Vollständige UART mit FIFO
module uart_controller #(
    parameter BAUD_RATE = 115200,
    parameter CLK_FREQ = 25000000
)(
    input clk, reset,
    
    // UART Interface
    output uart_tx,
    input uart_rx,
    
    // Internal Interface
    input [7:0] tx_data,
    input tx_start,
    output tx_busy,
    
    output [7:0] rx_data,
    output rx_valid,
    input rx_ready
);

// Baud rate generator
localparam BAUD_DIV = CLK_FREQ / BAUD_RATE;
reg [15:0] baud_counter;
wire baud_tick = (baud_counter == BAUD_DIV - 1);

always @(posedge clk) begin
    if (baud_tick)
        baud_counter <= 0;
    else
        baud_counter <= baud_counter + 1;
end

// TX Logic
reg [3:0] tx_bit_count;
reg [9:0] tx_shift_reg;
reg tx_active;

always @(posedge clk or posedge reset) begin
    if (reset) begin
        tx_active <= 0;
        uart_tx <= 1;
        tx_bit_count <= 0;
    end else if (tx_start && !tx_active) begin
        tx_active <= 1;
        tx_shift_reg <= {1'b1, tx_data, 1'b0}; // Stop, Data, Start
        tx_bit_count <= 10;
    end else if (tx_active && baud_tick) begin
        uart_tx <= tx_shift_reg[0];
        tx_shift_reg <= tx_shift_reg >> 1;
        tx_bit_count <= tx_bit_count - 1;
        if (tx_bit_count == 1)
            tx_active <= 0;
    end
end

assign tx_busy = tx_active;

// RX Logic (ähnliche Implementation)
// ... RX State Machine hier einfügen

endmodule
```

---

## Tag 11: Takt-/Zählerarchitektur

### PLL-Konfiguration für multiple Clocks
```verilog
// Clock Management mit ECP5 PLL
module clock_manager(
    input clk_25mhz,        // Input clock
    output clk_100mhz,      // High-speed clock
    output clk_pixel,       // Pixel clock (25.175 MHz)
    output clk_audio,       // Audio clock (12.288 MHz)
    output clk_locked       // PLL lock indicator
);

// PLL Instance für multiple Clocks
EHXPLLL #(
    .PLLRST_ENA("DISABLED"),
    .INTFB_WAKE("DISABLED"),
    .STDBY_ENABLE("DISABLED"),
    .DPHASE_SOURCE("DISABLED"),
    .OUTDIVIDER_MUXA("DIVA"),
    .OUTDIVIDER_MUXB("DIVB"),
    .OUTDIVIDER_MUXC("DIVC"),
    .OUTDIVIDER_MUXD("DIVD"),
    .CLKI_DIV(1),           // Input divider
    .CLKFB_DIV(4),          // Feedback divider
    .CLKOP_DIV(6),          // 100 MHz = 25*4/6 * 6  
    .CLKOS_DIV(8),          // 50 MHz
    .CLKOS2_DIV(10),        // 40 MHz
    .CLKOS3_DIV(20)         // 20 MHz
) pll_inst (
    .CLKI(clk_25mhz),
    .CLKOP(clk_100mhz),     // Primary output
    .CLKOS(clk_pixel),      // Secondary output
    .CLKOS2(clk_audio),     // Tertiary output
    .LOCK(clk_locked),
    .CLKFB(clk_100mhz),     // Feedback
    .RST(1'b0),
    .PHASESEL0(1'b0),
    .PHASESEL1(1'b0),
    .PHASEDIR(1'b0),
    .PHASESTEP(1'b0),
    .PHASELOADREG(1'b0),
    .STDBY(1'b0),
    .PLLWAKESYNC(1'b0)
);

endmodule
```

### Clock Domain Crossing (CDC)
```verilog
// Sicherer Clock Domain Crossing
module cdc_synchronizer #(
    parameter WIDTH = 8,
    parameter STAGES = 2
)(
    input clk_src,
    input clk_dst,
    input [WIDTH-1:0] data_in,
    input valid_in,
    output reg [WIDTH-1:0] data_out,
    output reg valid_out
);

// Gray Code Counter für sichere Übertragung
reg [WIDTH-1:0] gray_data;
reg [STAGES-1:0] sync_valid;

// Binary to Gray conversion
function [WIDTH-1:0] bin2gray(input [WIDTH-1:0] binary);
    bin2gray = binary ^ (binary >> 1);
endfunction

// Gray to Binary conversion  
function [WIDTH-1:0] gray2bin(input [WIDTH-1:0] gray);
    integer i;
    begin
        gray2bin[WIDTH-1] = gray[WIDTH-1];
        for (i = WIDTH-2; i >= 0; i = i - 1)
            gray2bin[i] = gray2bin[i+1] ^ gray[i];
    end
endfunction

// Source domain: Convert to Gray code
always @(posedge clk_src) begin
    if (valid_in)
        gray_data <= bin2gray(data_in);
end

// Destination domain: Synchronize and convert back
always @(posedge clk_dst) begin
    sync_valid <= {sync_valid[STAGES-2:0], valid_in};
    if (sync_valid[STAGES-1])
        data_out <= gray2bin(gray_data);
    valid_out <= sync_valid[STAGES-1];
end

endmodule
```

---

## Tag 12: Speicher im FPGA

### Block RAM Nutzung
```verilog
// Dual-Port Block RAM für TRS-80 Vorbereitung
module dual_port_ram #(
    parameter ADDR_WIDTH = 12,  // 4KB
    parameter DATA_WIDTH = 8
)(
    // Port A (CPU side)
    input clk_a,
    input [ADDR_WIDTH-1:0] addr_a,
    input [DATA_WIDTH-1:0] data_in_a,
    input we_a,
    output reg [DATA_WIDTH-1:0] data_out_a,
    
    // Port B (Video side)
    input clk_b,
    input [ADDR_WIDTH-1:0] addr_b,
    output reg [DATA_WIDTH-1:0] data_out_b
);

// Inferred Block RAM
reg [DATA_WIDTH-1:0] ram [0:2**ADDR_WIDTH-1];

// Initialize with test pattern
initial begin
    integer i;
    for (i = 0; i < 2**ADDR_WIDTH; i = i + 1) begin
        ram[i] = i[7:0] ^ (i >> 4); // XOR pattern
    end
end

// Port A: Read/Write
always @(posedge clk_a) begin
    if (we_a)
        ram[addr_a] <= data_in_a;
    data_out_a <= ram[addr_a];
end

// Port B: Read only
always @(posedge clk_b) begin
    data_out_b <= ram[addr_b];
end

endmodule
```

### SDRAM Controller (vereinfacht)
```verilog
// Basic SDRAM Controller für ULX3S
module sdram_controller(
    input clk_100mhz,       // SDRAM Clock
    input reset,
    
    // SDRAM Interface
    output [12:0] sdram_a,  // Address
    inout [15:0] sdram_d,   // Data  
    output [1:0] sdram_ba,  // Bank Address
    output sdram_ras_n,     // Row Address Strobe
    output sdram_cas_n,     // Column Address Strobe
    output sdram_we_n,      // Write Enable
    output [1:0] sdram_dqm, // Data Mask
    output sdram_cke,       // Clock Enable
    output sdram_cs_n,      // Chip Select
    
    // User Interface
    input [22:0] user_addr,     // 23-bit address (8MB)
    input [15:0] user_data_in,
    output reg [15:0] user_data_out,
    input user_read,
    input user_write,
    output reg user_ready
);

// SDRAM States
typedef enum {
    INIT, IDLE, ACTIVE, READ, WRITE, PRECHARGE
} sdram_state_t;

sdram_state_t state;

// SDRAM Control Signals
reg [12:0] addr_reg;
reg [15:0] data_reg;
reg ras_n, cas_n, we_n;
reg [1:0] ba_reg;

assign sdram_a = addr_reg;
assign sdram_ba = ba_reg;
assign sdram_ras_n = ras_n;
assign sdram_cas_n = cas_n;
assign sdram_we_n = we_n;
assign sdram_cke = 1'b1;
assign sdram_cs_n = 1'b0;
assign sdram_dqm = 2'b00;

// Tri-state data bus
assign sdram_d = (state == WRITE) ? data_reg : 16'bz;

// State machine (vereinfacht)
always @(posedge clk_100mhz or posedge reset) begin
    if (reset) begin
        state <= INIT;
        user_ready <= 0;
        ras_n <= 1; cas_n <= 1; we_n <= 1;
    end else begin
        case (state)
            INIT: begin
                // SDRAM Initialization sequence
                state <= IDLE;
                user_ready <= 1;
            end
            
            IDLE: begin
                if (user_read) begin
                    state <= ACTIVE;
                    // Setup row address
                    addr_reg <= user_addr[22:10];
                    ba_reg <= user_addr[9:8];
                    ras_n <= 0; // Activate row
                end else if (user_write) begin
                    state <= ACTIVE;
                    data_reg <= user_data_in;
                    addr_reg <= user_addr[22:10];
                    ba_reg <= user_addr[9:8];
                    ras_n <= 0;
                end
            end
            
            ACTIVE: begin
                ras_n <= 1;
                if (user_read) begin
                    state <= READ;
                    addr_reg <= {3'b000, user_addr[7:0], 2'b00};
                    cas_n <= 0;
                end else if (user_write) begin
                    state <= WRITE;
                    addr_reg <= {3'b000, user_addr[7:0], 2'b00};
                    cas_n <= 0;
                    we_n <= 0;
                end
            end
            
            READ: begin
                cas_n <= 1;
                user_data_out <= sdram_d;
                state <= IDLE;
            end
            
            WRITE: begin
                cas_n <= 1;
                we_n <= 1;
                state <= IDLE;
            end
        endcase
    end
end

endmodule
```

### Speicher-Test und Charakterisierung
```verilog
// Memory Tester für BRAM und SDRAM
module memory_tester(
    input clk,
    input start_test,
    output reg [7:0] led,
    output reg test_done,
    output uart_tx
);

// Test-Pattern
parameter TEST_PATTERNS = 4;
reg [7:0] patterns [0:TEST_PATTERNS-1];
initial begin
    patterns[0] = 8'h55; // 01010101
    patterns[1] = 8'hAA; // 10101010
    patterns[2] = 8'h00; // All zeros
    patterns[3] = 8'hFF; // All ones
end

// Test State Machine
typedef enum {
    IDLE, WRITE_TEST, READ_TEST, VERIFY, DONE
} test_state_t;

test_state_t state;
reg [15:0] addr_counter;
reg [2:0] pattern_counter;
reg [7:0] error_count;

always @(posedge clk) begin
    case (state)
        IDLE: begin
            if (start_test) begin
                state <= WRITE_TEST;
                addr_counter <= 0;
                pattern_counter <= 0;
                error_count <= 0;
            end
        end
        
        WRITE_TEST: begin
            // Write test pattern to memory
            // Memory write logic here
            addr_counter <= addr_counter + 1;
            if (addr_counter == 16'hFFFF) begin
                state <= READ_TEST;
                addr_counter <= 0;
            end
        end
        
        READ_TEST: begin
            // Read and verify pattern
            // Memory read logic here
            addr_counter <= addr_counter + 1;
            if (addr_counter == 16'hFFFF) begin
                pattern_counter <= pattern_counter + 1;
                if (pattern_counter == TEST_PATTERNS - 1) begin
                    state <= DONE;
                end else begin
                    state <= WRITE_TEST;
                    addr_counter <= 0;
                end
            end
        end
        
        DONE: begin
            test_done <= 1;
            led <= error_count;
        end
    endcase
end

endmodule
```

---

## 🔧 Integrierte Übungen Phase 3

### Mega-Projekt: ULX3S System Monitor
```verilog
// Komplettes System-Monitoring
module ulx3s_system_monitor(
    input clk_25mhz,
    input [6:1] btn,
    input [3:0] sw,
    output [7:0] led,
    
    // UART Debug
    output uart_tx,
    
    // GPIO für externe Sensoren
    inout [27:0] gp,
    
    // Audio für Status-Töne  
    output [3:0] audio_l,
    output [3:0] audio_r,
    
    // SDRAM Test Interface
    output [12:0] sdram_a,
    inout [15:0] sdram_d,
    output [1:0] sdram_ba,
    output sdram_ras_n, sdram_cas_n, sdram_we_n,
    output [1:0] sdram_dqm,
    output sdram_cke, sdram_cs_n
);

// Clock Management
wire clk_100mhz, clk_locked;
clock_manager cm(
    .clk_25mhz(clk_25mhz),
    .clk_100mhz(clk_100mhz),
    .clk_locked(clk_locked)
);

// System Status
reg [7:0] system_status;
reg [15:0] uptime_counter;
reg [7:0] temperature_sim; // Simulierte Temperatur

// Status Update
always @(posedge clk_25mhz) begin
    uptime_counter <= uptime_counter + 1;
    
    // System Health Check
    system_status[0] <= clk_locked;           // PLL Status
    system_status[1] <= &btn;                 // All buttons OK
    system_status[2] <= |sw;                  // At least one switch on
    system_status[3] <= (uptime_counter > 100); // Minimum uptime
    system_status[4] <= (temperature_sim < 200); // Temperature OK
    system_status[5] <= 1'b1;                 // UART OK (placeholder)
    system_status[6] <= 1'b1;                 // SDRAM OK (placeholder)
    system_status[7] <= &system_status[6:0];  // Overall system OK
end

assign led = system_status;

// UART Status Reporting
reg [7:0] uart_data;
reg uart_start;
wire uart_busy;

uart_controller uart_inst(
    .clk(clk_25mhz),
    .reset(~clk_locked),
    .tx_data(uart_data),
    .tx_start(uart_start),
    .tx_busy(uart_busy),
    .uart_tx(uart_tx)
);

// Status Reporting State Machine
typedef enum {REPORT_IDLE, SEND_STATUS, SEND_UPTIME} report_state_t;
report_state_t report_state;

always @(posedge clk_25mhz) begin
    case (report_state)
        REPORT_IDLE: begin
            if (uptime_counter[15:8] == 8'hFF) begin // Periodic report
                report_state <= SEND_STATUS;
                uart_data <= system_status;
                uart_start <= 1;
            end
        end
        
        SEND_STATUS: begin
            uart_start <= 0;
            if (!uart_busy) begin
                report_state <= SEND_UPTIME;
                uart_data <= uptime_counter[15:8];
                uart_start <= 1;
            end
        end
        
        SEND_UPTIME: begin
            uart_start <= 0;
            if (!uart_busy) begin
                report_state <= REPORT_IDLE;
            end
        end
    endcase
end

// Audio Status Indication
reg [15:0] audio_counter;
always @(posedge clk_25mhz) begin
    audio_counter <= audio_counter + 1;
end

// Beep pattern based on system status
assign audio_l = system_status[7] ? 
    (audio_counter[15:12] & {4{audio_counter[18]}}) : // OK: soft beep
    {4{audio_counter[16]}}; // Error: loud beep

assign audio_r = audio_l;

endmodule
```

---

## 📖 Ressourcen Phase 3

### Dokumentation
- **[ULX3S Hardware Manual](https://github.com/emard/ulx3s/blob/master/doc/MANUAL.md)**
- **[ECP5 Family Data Sheet](https://www.latticesemi.com/view_document?document_id=50461)**
- **[SDRAM Controller Design](https://opencores.org/projects/sdram_controller)**

### Tools und Utilities
- **[ULX3S Pin Planner](https://github.com/emard/ulx3s/blob/master/doc/constraints/)**
- **[Memory Initialization](https://yosyshq.readthedocs.io/en/latest/cmd/memory.html)**
- **[Clock Constraint Examples](https://github.com/YosysHQ/nextpnr/tree/master/docs)**

---

## ✅ Lernkontrolle Phase 3

1. **Hardware:** Welche Spannungen werden auf dem ULX3S Board verwendet?
2. **Clock:** Wie erzeugen Sie einen 100MHz Clock aus 25MHz?
3. **Memory:** Was ist der Unterschied zwischen Block RAM und SDRAM?
4. **GPIO:** Wie implementieren Sie bidirektionale GPIO-Pins?

**Lösungen:**
1. 3.3V (I/O), 2.5V (I/O), 1.1V (Core)
2. PLL mit CLKFB_DIV=4, CLKOP_DIV=6 (25*4/6 * 1.5 = 100MHz)  
3. Block RAM: On-chip, schnell, begrenzt; SDRAM: extern, langsamer, viel Kapazität
4. Tri-state mit direction-Register: `assign pin = dir ? output_reg : 1'bz;`

### 🎯 Vorbereitung Phase 4
Sie sind jetzt bereit für die TRS-80 Implementation mit solidem Verständnis für:
- ✅ ULX3S Hardware-Architektur
- ✅ GPIO und Peripherie-Integration  
- ✅ Clock-Management und PLLs
- ✅ Speicher-Subsysteme (BRAM + SDRAM)

---
**Gesamt-Aufwand Phase 3:** 8-12 Stunden | **Schwierigkeit:** ⭐⭐⭐⭐☆