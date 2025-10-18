# Tag 6: Simulation und Testbenches
## Professionelle HDL-Simulation und Verification

### 🎯 Lernziele
- Icarus Verilog und GTKWave installieren und nutzen
- Komplexe Testbenches mit Assertions schreiben
- Waveform-Analyse für Debugging
- Coverage-basierte Verification verstehen

### 📚 Simulation Tools Setup

#### Icarus Verilog Installation
```bash
# Ubuntu/Debian
sudo apt install iverilog gtkwave

# macOS
brew install icarus-verilog gtkwave

# Windows (using MSYS2)
pacman -S mingw-w64-x86_64-iverilog
```

#### Grundlegende Simulation
```verilog
// counter.v - Design
module counter(
    input clk, reset, enable,
    output reg [7:0] count
);
    always @(posedge clk or posedge reset) begin
        if (reset) count <= 0;
        else if (enable) count <= count + 1;
    end
endmodule

// counter_tb.v - Testbench
module counter_tb;
    reg clk, reset, enable;
    wire [7:0] count;
    
    counter dut(.clk(clk), .reset(reset), .enable(enable), .count(count));
    
    // Clock generation
    initial begin
        clk = 0;
        forever #5 clk = ~clk;
    end
    
    // Test sequence
    initial begin
        $dumpfile("counter.vcd");
        $dumpvars(0, counter_tb);
        
        reset = 1; enable = 0;
        #20 reset = 0;
        #10 enable = 1;
        #200 enable = 0;
        #20 $finish;
    end
endmodule
```

#### Simulation ausführen
```bash
# Compile and simulate
iverilog -o counter_sim counter.v counter_tb.v
vvp counter_sim

# View waveforms
gtkwave counter.vcd
```

### 🔧 Praktische Übungen

#### Übung 6.1: UART Transmitter mit Testbench
```verilog
module uart_tx #(
    parameter BAUD_RATE = 9600,
    parameter CLK_FREQ = 25000000
)(
    input clk, reset,
    input start, 
    input [7:0] data,
    output reg tx,
    output reg busy
);
    localparam BAUD_DIV = CLK_FREQ / BAUD_RATE;
    
    reg [15:0] baud_counter;
    reg [3:0] bit_counter;
    reg [9:0] shift_reg;
    
    typedef enum {IDLE, START, DATA, STOP} state_t;
    state_t state;
    
    always @(posedge clk or posedge reset) begin
        if (reset) begin
            state <= IDLE;
            tx <= 1;
            busy <= 0;
            baud_counter <= 0;
            bit_counter <= 0;
        end else begin
            case (state)
                IDLE: begin
                    tx <= 1;
                    busy <= 0;
                    if (start) begin
                        shift_reg <= {1'b1, data, 1'b0};
                        state <= START;
                        busy <= 1;
                        baud_counter <= BAUD_DIV - 1;
                        bit_counter <= 10;
                    end
                end
                
                default: begin // START, DATA, STOP
                    if (baud_counter == 0) begin
                        tx <= shift_reg[0];
                        shift_reg <= shift_reg >> 1;
                        bit_counter <= bit_counter - 1;
                        baud_counter <= BAUD_DIV - 1;
                        
                        if (bit_counter == 1)
                            state <= IDLE;
                    end else begin
                        baud_counter <= baud_counter - 1;
                    end
                end
            endcase
        end
    end
endmodule
```

#### Übung 6.2: Advanced Testbench Patterns
```verilog
module uart_tx_tb;
    parameter CLK_FREQ = 1000000; // Fast clock for simulation
    parameter BAUD_RATE = 100000; // Fast baud for simulation
    
    reg clk, reset, start;
    reg [7:0] data;
    wire tx, busy;
    
    uart_tx #(.CLK_FREQ(CLK_FREQ), .BAUD_RATE(BAUD_RATE)) 
        dut(.*);
    
    // Clock generation
    initial begin
        clk = 0;
        forever #5 clk = ~clk; // 100 MHz
    end
    
    // Test task
    task send_byte(input [7:0] byte_data);
        begin
            @(posedge clk);
            data <= byte_data;
            start <= 1;
            @(posedge clk);
            start <= 0;
            wait(!busy);
            $display("Sent byte: 0x%02h", byte_data);
        end
    endtask
    
    // Test sequence
    initial begin
        $dumpfile("uart_tx.vcd");
        $dumpvars(0, uart_tx_tb);
        
        reset = 1;
        start = 0;
        data = 0;
        #100;
        reset = 0;
        #50;
        
        // Send test data
        send_byte(8'h55); // 01010101 pattern
        send_byte(8'hAA); // 10101010 pattern  
        send_byte(8'h00); // All zeros
        send_byte(8'hFF); // All ones
        
        #1000;
        $finish;
    end
    
    // Monitor UART output
    reg [7:0] received_data;
    reg [3:0] bit_count;
    reg receiving;
    
    always @(negedge tx) begin
        if (!receiving) begin
            receiving = 1;
            bit_count = 0;
            #(CLK_FREQ/BAUD_RATE/2); // Wait to center of start bit
        end
    end
    
    always @(posedge clk) begin
        if (receiving) begin
            if (bit_count < 8) begin
                received_data[bit_count] <= tx;
                bit_count <= bit_count + 1;
            end else begin
                receiving <= 0;
                $display("Received byte: 0x%02h", received_data);
            end
        end
    end
endmodule
```

### 🔬 Vertiefende Experimente

#### Experiment 6.1: SPI Interface Simulation
```verilog
module spi_master(
    input clk, reset,
    input start,
    input [7:0] tx_data,
    output reg sclk, mosi, cs_n,
    output reg [7:0] rx_data,
    output reg done
);
    reg [3:0] bit_counter;
    reg [7:0] shift_reg;
    reg active;
    
    always @(posedge clk or posedge reset) begin
        if (reset) begin
            sclk <= 0; mosi <= 0; cs_n <= 1;
            done <= 0; active <= 0;
            bit_counter <= 0;
        end else if (start && !active) begin
            active <= 1;
            cs_n <= 0;
            shift_reg <= tx_data;
            bit_counter <= 8;
            done <= 0;
        end else if (active) begin
            sclk <= ~sclk;
            if (sclk) begin // Rising edge - setup data
                mosi <= shift_reg[7];
                shift_reg <= shift_reg << 1;
            end else begin // Falling edge - sample and count
                bit_counter <= bit_counter - 1;
                if (bit_counter == 1) begin
                    active <= 0;
                    cs_n <= 1;
                    done <= 1;
                end
            end
        end
    end
endmodule
```

#### Experiment 6.2: Memory Interface Testing
```verilog
module memory_controller_tb;
    reg clk, reset;
    reg read_en, write_en;
    reg [15:0] address;
    reg [7:0] write_data;
    wire [7:0] read_data;
    wire ready;
    
    // DUT
    memory_controller dut(.*);
    
    // Test patterns
    reg [7:0] test_pattern [0:255];
    integer i;
    
    initial begin
        // Generate test pattern
        for (i = 0; i < 256; i = i + 1) begin
            test_pattern[i] = i ^ (i >> 4); // XOR pattern
        end
    end
    
    // Write-Read-Compare test
    task test_memory_location(input [15:0] addr, input [7:0] data);
        begin
            // Write
            @(posedge clk);
            address <= addr;
            write_data <= data;
            write_en <= 1;
            @(posedge clk);
            write_en <= 0;
            wait(ready);
            
            // Read
            @(posedge clk);
            read_en <= 1;
            @(posedge clk);
            read_en <= 0;
            wait(ready);
            
            // Compare
            if (read_data !== data) begin
                $error("Memory test failed at addr 0x%04h: expected 0x%02h, got 0x%02h", 
                       addr, data, read_data);
            end else begin
                $display("Memory test passed at addr 0x%04h", addr);
            end
        end
    endtask
endmodule
```

### 📖 Weiterführende Ressourcen

#### Simulation Tools
- **[Icarus Verilog Documentation](http://iverilog.icarus.com/)**
- **[GTKWave User Guide](http://gtkwave.sourceforge.net/)**
- **[Verilator](https://www.veripool.org/verilator/)** - High-performance simulator
- **[GHDL](http://ghdl.free.fr/)** - VHDL simulator

#### Verification Methodology
- **"Writing Testbenches: Functional Verification of HDL Models"** - Bergeron
- **[UVM (Universal Verification Methodology)](https://www.accellera.org/downloads/standards/uvm)**
- **"SystemVerilog for Verification"** - Spear & Tumbush

### ✅ Lernkontrolle

1. **Simulation:** Wie generieren Sie eine VCD-Datei in Icarus Verilog?
2. **Testbenches:** Was ist der Unterschied zwischen `initial` und `always` Blöcken?
3. **Timing:** Wie implementieren Sie realistische Timing-Delays?

**Lösungen:**
1. `$dumpfile("wave.vcd"); $dumpvars(0, testbench);`
2. `initial` läuft einmal, `always` läuft kontinuierlich
3. `#delay` für absolute Zeit, `@(posedge clk)` für synchrone Events

### 🎯 Nächste Schritte
**Vorbereitung für Tag 7:** Installieren Sie die ULX3S Toolchain (Yosys, nextpnr, openFPGALoader)

---
**Zeit-Aufwand:** 3-4 Stunden | **Schwierigkeit:** ⭐⭐⭐☆☆