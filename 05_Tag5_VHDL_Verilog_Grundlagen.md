# Tag 5: VHDL/Verilog Grundlagen
## Hardware Description Languages für FPGA-Design

### 🎯 Lernziele
Nach diesem Tag können Sie:
- Den Unterschied zwischen Software- und Hardware-Programmierung verstehen
- Grundlegende Verilog/VHDL Syntax anwenden
- Einfache kombinatorische und sequentielle Schaltungen beschreiben
- Online-Simulatoren für HDL-Code nutzen

### 📚 Theoretische Grundlagen

#### HDL vs. Software Programming

**Fundamentaler Unterschied:**
- **Software:** Sequential execution, one instruction at a time
- **Hardware:** Concurrent execution, everything happens simultaneously

**Paradigmenwechsel:**
```
Software Thinking:          Hardware Thinking:
if (condition) {     →      assign output = condition ? 
    output = 1;                    1'b1 : 1'b0;
} else {                   // Always concurrent!
    output = 0;
}
```

#### Verilog Grundlagen

**Module Structure:**
```verilog
module module_name(
    input wire clk,           // Clock input
    input wire reset,         // Reset input  
    input wire [7:0] data_in, // 8-bit input bus
    output reg [7:0] data_out // 8-bit output register
);

// Internal signals
wire intermediate;
reg [3:0] counter;

// Combinatorial logic
assign intermediate = data_in[0] & data_in[1];

// Sequential logic
always @(posedge clk or posedge reset) begin
    if (reset) begin
        counter <= 4'b0000;
        data_out <= 8'h00;
    end else begin
        counter <= counter + 1;
        data_out <= {counter, data_in[3:0]};
    end
end

endmodule
```

**Datentypen:**
- **wire:** Kombinatorische Verbindung (wie ein Draht)
- **reg:** Speicher-Element (kann in always-Blöcken zugewiesen werden)
- **integer:** Für Simulationen und Parameter
- **parameter:** Konstanten

**Bit-Vektoren:**
```verilog
wire [7:0] byte_signal;     // 8-bit wide
wire [15:0] word_signal;    // 16-bit wide
wire single_bit;            // 1-bit (default)

// Bit-selection
assign lower_nibble = byte_signal[3:0];   // Bits 3,2,1,0
assign upper_nibble = byte_signal[7:4];   // Bits 7,6,5,4
assign msb = word_signal[15];             // Most significant bit
```

#### VHDL Grundlagen

**Entity/Architecture Concept:**
```vhdl
-- Entity declaration (interface)
entity counter is
    port (
        clk      : in  std_logic;
        reset    : in  std_logic;
        enable   : in  std_logic;
        count    : out std_logic_vector(7 downto 0)
    );
end entity counter;

-- Architecture (implementation)  
architecture behavioral of counter is
    signal count_reg : unsigned(7 downto 0);
begin
    process(clk, reset)
    begin
        if reset = '1' then
            count_reg <= (others => '0');
        elsif rising_edge(clk) then
            if enable = '1' then
                count_reg <= count_reg + 1;
            end if;
        end if;
    end process;
    
    count <= std_logic_vector(count_reg);
end architecture behavioral;
```

**VHDL vs. Verilog Comparison:**

| Feature | Verilog | VHDL |
|---------|---------|------|
| **Syntax** | C-like, concise | Pascal-like, verbose |
| **Types** | Weak typing | Strong typing |
| **Case Sensitivity** | Yes | No |
| **Industry** | US, Asia | Europe, Aerospace |
| **Learning Curve** | Easier start | Steeper, but safer |

#### Kombinatorische vs. Sequentielle Logik

**Kombinatorisch (Combinational):**
```verilog
// Verilog - assign statement
assign y = (a & b) | (c & d);

// Verilog - always_comb
always_comb begin
    case (select)
        2'b00: output = input_a;
        2'b01: output = input_b;  
        2'b10: output = input_c;
        2'b11: output = input_d;
    endcase
end
```

**Sequentiell (Sequential):**
```verilog
// Clock-edge triggered
always_ff @(posedge clk) begin
    if (reset) begin
        state <= 0;
    end else begin
        state <= next_state;
    end
end

// VHDL equivalent
process(clk, reset)
begin
    if reset = '1' then
        state <= 0;
    elsif rising_edge(clk) then
        state <= next_state;
    end if;
end process;
```

### 🔧 Praktische Übungen

#### Übung 5.1: EDA Playground Setup
**Tool:** [EDA Playground](https://edaplayground.com)

**Account erstellen:**
1. Gehen Sie zu edaplayground.com
2. **Create Account** (kostenlos)
3. **Login** und neues "Playground" erstellen

**Erste Simulation:**
```verilog
// Testbench für AND-Gatter
module and_gate_tb;
    reg a, b;
    wire y;
    
    // DUT (Device Under Test)
    and_gate dut(.a(a), .b(b), .y(y));
    
    initial begin
        $dumpfile("wave.vcd");
        $dumpvars(0, and_gate_tb);
        
        // Test all combinations
        a = 0; b = 0; #10;
        a = 0; b = 1; #10;  
        a = 1; b = 0; #10;
        a = 1; b = 1; #10;
        
        $finish;
    end
    
    // Monitor changes
    initial begin
        $monitor("Time=%0t a=%b b=%b y=%b", $time, a, b, y);
    end
endmodule

// Simple AND gate
module and_gate(
    input a,
    input b, 
    output y
);
    assign y = a & b;
endmodule
```

**Simulation durchführen:**
1. Code in EDA Playground eingeben
2. **Tools & Simulators:** Icarus Verilog 0.9.7
3. **Run** klicken
4. **Waveform** und **Log** analysieren

#### Übung 5.2: 4-Bit Binary Counter
**Aufgabe:** Implementieren Sie einen parametrisierbaren Counter

**Verilog Implementation:**
```verilog
module counter #(
    parameter WIDTH = 4
)(
    input clk,
    input reset,
    input enable,
    output reg [WIDTH-1:0] count,
    output overflow
);

always @(posedge clk or posedge reset) begin
    if (reset) begin
        count <= {WIDTH{1'b0}};  // All zeros
    end else if (enable) begin
        count <= count + 1;
    end
end

// Overflow detection
assign overflow = &count & enable;  // All 1s AND enabled

endmodule
```

**Testbench:**
```verilog
module counter_tb;
    parameter WIDTH = 4;
    
    reg clk, reset, enable;
    wire [WIDTH-1:0] count;
    wire overflow;
    
    // Clock generation
    initial begin
        clk = 0;
        forever #5 clk = ~clk;  // 10 time unit period
    end
    
    // DUT instantiation
    counter #(.WIDTH(WIDTH)) dut (
        .clk(clk),
        .reset(reset),
        .enable(enable),
        .count(count),
        .overflow(overflow)
    );
    
    // Test sequence
    initial begin
        $dumpfile("counter.vcd");
        $dumpvars(0, counter_tb);
        
        // Initialize
        reset = 1;
        enable = 0;
        #20;
        
        // Start counting
        reset = 0;
        enable = 1;
        #200;  // Let it count for a while
        
        // Test overflow
        reset = 1;
        #10;
        reset = 0;
        // Count until overflow
        wait(overflow);
        #20;
        
        $finish;
    end
    
    // Monitor
    always @(posedge clk) begin
        $display("Time=%0t count=%d overflow=%b", $time, count, overflow);
    end
endmodule
```

#### Übung 5.3: Multiplexer (MUX) Design
**Aufgabe:** 4:1 Multiplexer mit verschiedenen Implementierungsformen

**Version 1: Conditional Assignment**
```verilog
module mux4to1_v1(
    input [1:0] sel,
    input [7:0] in0, in1, in2, in3,
    output [7:0] out
);

assign out = (sel == 2'b00) ? in0 :
             (sel == 2'b01) ? in1 :
             (sel == 2'b10) ? in2 :
                              in3;
endmodule
```

**Version 2: Case Statement**
```verilog
module mux4to1_v2(
    input [1:0] sel,
    input [7:0] in0, in1, in2, in3,
    output reg [7:0] out
);

always @(*) begin
    case (sel)
        2'b00: out = in0;
        2'b01: out = in1;
        2'b10: out = in2;  
        2'b11: out = in3;
        default: out = 8'hXX;  // Unknown
    endcase
end
endmodule
```

**Version 3: Gate-Level**
```verilog
module mux4to1_v3(
    input [1:0] sel,
    input [7:0] in0, in1, in2, in3,
    output [7:0] out
);

wire [7:0] and0, and1, and2, and3;
wire sel0_n, sel1_n;

not (sel0_n, sel[0]);
not (sel1_n, sel[1]);

// Generate enable signals for each input
wire en0, en1, en2, en3;
and (en0, sel1_n, sel0_n);  // 00
and (en1, sel1_n, sel[0]);  // 01
and (en2, sel[1], sel0_n);  // 10
and (en3, sel[1], sel[0]);  // 11

// Gate each input
genvar i;
generate
    for (i = 0; i < 8; i = i + 1) begin : bit_mux
        and (and0[i], in0[i], en0);
        and (and1[i], in1[i], en1);
        and (and2[i], in2[i], en2);
        and (and3[i], in3[i], en3);
        or (out[i], and0[i], and1[i], and2[i], and3[i]);
    end
endgenerate

endmodule
```

#### Übung 5.4: State Machine - Traffic Light Controller
**Aufgabe:** Finite State Machine für Ampelsteuerung

**State Diagram:**
```
RED (30 cycles) → RED_YELLOW (5 cycles) → GREEN (25 cycles) → YELLOW (5 cycles) → [loop]
```

**Verilog Implementation:**
```verilog
module traffic_light(
    input clk,
    input reset,
    output reg [2:0] lights  // [red, yellow, green]
);

// State encoding
parameter RED        = 2'b00;
parameter RED_YELLOW = 2'b01;
parameter GREEN      = 2'b10;
parameter YELLOW     = 2'b11;

reg [1:0] state, next_state;
reg [5:0] counter;

// State register
always @(posedge clk or posedge reset) begin
    if (reset) begin
        state <= RED;
        counter <= 0;
    end else begin
        if (counter == 0) begin
            state <= next_state;
            // Load counter for next state
            case (next_state)
                RED:        counter <= 29;  // 30 cycles total
                RED_YELLOW: counter <= 4;   // 5 cycles total
                GREEN:      counter <= 24;  // 25 cycles total
                YELLOW:     counter <= 4;   // 5 cycles total
            endcase
        end else begin
            counter <= counter - 1;
        end
    end
end

// Next state logic
always @(*) begin
    case (state)
        RED:        next_state = (counter == 0) ? RED_YELLOW : RED;
        RED_YELLOW: next_state = (counter == 0) ? GREEN : RED_YELLOW;
        GREEN:      next_state = (counter == 0) ? YELLOW : GREEN;
        YELLOW:     next_state = (counter == 0) ? RED : YELLOW;
        default:    next_state = RED;
    endcase
end

// Output logic
always @(*) begin
    case (state)
        RED:        lights = 3'b100;  // Red only
        RED_YELLOW: lights = 3'b110;  // Red + Yellow
        GREEN:      lights = 3'b001;  // Green only
        YELLOW:     lights = 3'b010;  // Yellow only
        default:    lights = 3'b000;
    endcase
end

endmodule
```

**Erweiterte Testbench:**
```verilog
module traffic_light_tb;
    reg clk, reset;
    wire [2:0] lights;
    
    // Clock generation (fast for simulation)
    initial begin
        clk = 0;
        forever #1 clk = ~clk;
    end
    
    traffic_light dut(
        .clk(clk),
        .reset(reset),
        .lights(lights)
    );
    
    initial begin
        $dumpfile("traffic.vcd");
        $dumpvars(0, traffic_light_tb);
        
        // Reset sequence
        reset = 1;
        #10;
        reset = 0;
        
        // Run for multiple cycles
        #1000;
        
        $finish;
    end
    
    // Monitor state changes
    always @(posedge clk) begin
        $display("Time=%0t lights=%b (R=%b Y=%b G=%b)", 
                 $time, lights, lights[2], lights[1], lights[0]);
    end
endmodule
```

### 🔬 Vertiefende Experimente

#### Experiment 5.1: HDL Synthesis Comparison
**Aufgabe:** Vergleichen Sie verschiedene Codierungsweisen desselben Circuits

**Adder Implementations:**
```verilog
// Version 1: Behavioral
module adder_behavioral(
    input [7:0] a, b,
    output [7:0] sum,
    output carry
);
    assign {carry, sum} = a + b;
endmodule

// Version 2: Structural  
module adder_structural(
    input [7:0] a, b,
    output [7:0] sum,
    output carry
);
    wire [7:0] c;  // Internal carries
    
    // Full adders for each bit
    full_adder fa0(.a(a[0]), .b(b[0]), .cin(1'b0), .sum(sum[0]), .cout(c[0]));
    full_adder fa1(.a(a[1]), .b(b[1]), .cin(c[0]), .sum(sum[1]), .cout(c[1]));
    full_adder fa2(.a(a[2]), .b(b[2]), .cin(c[1]), .sum(sum[2]), .cout(c[2]));
    full_adder fa3(.a(a[3]), .b(b[3]), .cin(c[2]), .sum(sum[3]), .cout(c[3]));
    full_adder fa4(.a(a[4]), .b(b[4]), .cin(c[3]), .sum(sum[4]), .cout(c[4]));
    full_adder fa5(.a(a[5]), .b(b[5]), .cin(c[4]), .sum(sum[5]), .cout(c[5]));
    full_adder fa6(.a(a[6]), .b(b[6]), .cin(c[5]), .sum(sum[6]), .cout(c[6]));
    full_adder fa7(.a(a[7]), .b(b[7]), .cin(c[6]), .sum(sum[7]), .cout(c[7]));
    
    assign carry = c[7];
endmodule

module full_adder(
    input a, b, cin,
    output sum, cout
);
    assign sum = a ^ b ^ cin;
    assign cout = (a & b) | (cin & (a ^ b));
endmodule
```

**Vergleich im Simulator:**
- Funktional identisch?
- Performance-Unterschiede?
- Synthese-Ergebnisse unterschiedlich?

#### Experiment 5.2: Parameterizable Design
**Aufgabe:** Erstellen Sie ein parametrisierbares FIFO

```verilog
module fifo #(
    parameter DATA_WIDTH = 8,
    parameter DEPTH = 16,
    parameter ADDR_WIDTH = $clog2(DEPTH)
)(
    input clk,
    input reset,
    input write_en,
    input read_en,
    input [DATA_WIDTH-1:0] data_in,
    output reg [DATA_WIDTH-1:0] data_out,
    output full,
    output empty
);

// Internal memory
reg [DATA_WIDTH-1:0] memory [0:DEPTH-1];
reg [ADDR_WIDTH:0] write_ptr, read_ptr;  // Extra bit for wrap detection

// Pointer management
always @(posedge clk or posedge reset) begin
    if (reset) begin
        write_ptr <= 0;
        read_ptr <= 0;
    end else begin
        if (write_en && !full)
            write_ptr <= write_ptr + 1;
        if (read_en && !empty)
            read_ptr <= read_ptr + 1;
    end
end

// Memory operations
always @(posedge clk) begin
    if (write_en && !full)
        memory[write_ptr[ADDR_WIDTH-1:0]] <= data_in;
    if (read_en && !empty)
        data_out <= memory[read_ptr[ADDR_WIDTH-1:0]];
end

// Status flags
assign full = (write_ptr[ADDR_WIDTH-1:0] == read_ptr[ADDR_WIDTH-1:0]) && 
              (write_ptr[ADDR_WIDTH] != read_ptr[ADDR_WIDTH]);
assign empty = (write_ptr == read_ptr);

endmodule
```

#### Experiment 5.3: Advanced Testbench Techniques
**Aufgabe:** Implementieren Sie Self-Checking Testbench

```verilog
module advanced_testbench;
    parameter DATA_WIDTH = 8;
    
    reg clk, reset, write_en, read_en;
    reg [DATA_WIDTH-1:0] data_in;
    wire [DATA_WIDTH-1:0] data_out;
    wire full, empty;
    
    // Reference model (simple queue)
    reg [DATA_WIDTH-1:0] reference_queue [0:1000];
    integer write_idx = 0, read_idx = 0;
    
    // DUT instantiation
    fifo #(.DATA_WIDTH(DATA_WIDTH), .DEPTH(16)) dut (.*);
    
    // Clock generation
    initial begin
        clk = 0;
        forever #5 clk = ~clk;
    end
    
    // Stimulus generation
    initial begin
        reset = 1;
        write_en = 0;
        read_en = 0;
        data_in = 0;
        #20;
        reset = 0;
        
        // Random operations
        repeat (1000) begin
            @(posedge clk);
            write_en = $random % 2;
            read_en = $random % 2;
            data_in = $random;
            
            // Update reference model
            if (write_en && !full) begin
                reference_queue[write_idx] = data_in;
                write_idx = write_idx + 1;
            end
            if (read_en && !empty) begin
                // Check data integrity
                if (data_out !== reference_queue[read_idx]) begin
                    $error("Data mismatch! Expected %h, got %h", 
                           reference_queue[read_idx], data_out);
                end
                read_idx = read_idx + 1;
            end
        end
        
        $display("Test completed: %0d errors", error_count);
        $finish;
    end
    
    integer error_count = 0;
    
    // Error tracking
    always @(posedge clk) begin
        if (read_en && !empty && data_out !== reference_queue[read_idx]) begin
            error_count = error_count + 1;
        end
    end
endmodule
```

### 📖 Weiterführende Ressourcen

#### Online-Simulatoren und Tools
- **[EDA Playground](https://edaplayground.com/)** - Online HDL Simulator
- **[HDLBits](https://hdlbits.01xz.net/)** - Verilog Learning Platform  
- **[Digital Circuit Design](https://www.digitalcircuitdesign.com/)** - Circuit Simulator
- **[Icarus Verilog](http://iverilog.icarus.com/)** - Open Source Verilog Simulator

#### Lernmaterialien
- **"Digital Design and Computer Architecture"** - Harris & Harris
- **"Verilog HDL: A Guide to Digital Design"** - Palnitkar
- **"VHDL for Engineers"** - Short & Guardia
- **[Asic-World Verilog Tutorial](http://www.asic-world.com/verilog/index.html)**

#### Video-Tutorials
- **"Verilog Tutorials"** - Nandland (YouTube)
- **"VHDL vs Verilog"** - EEVBlog
- **"Digital Design with FPGAs"** - Ben Eater
- **"HDL Coding Guidelines"** - Intel/Altera

#### Referenz-Dokumentation
- **[IEEE 1364-2005 Verilog Standard](https://ieeexplore.ieee.org/document/1620780)**
- **[IEEE 1076-2008 VHDL Standard](https://ieeexplore.ieee.org/document/4772740)**
- **[SystemVerilog for Design](https://www.springer.com/book/9780387333274)**

### 🧪 Troubleshooting

#### Syntax-Fehler (Common Mistakes)

**Problem:** "Undeclared identifier"
```verilog
// Wrong:
module bad_example(input clk, output led);
    assign led = counter[0];  // counter not declared!
endmodule

// Correct:
module good_example(input clk, output led);
    reg [7:0] counter;
    assign led = counter[0];
endmodule
```

**Problem:** "Cannot assign to wire in procedural block"
```verilog
// Wrong:
wire result;
always @(*) begin
    result = a & b;  // Cannot assign to wire!
end

// Correct:
reg result;
always @(*) begin
    result = a & b;  // OK for reg
end
```

#### Simulation-Probleme

**Problem:** Clock doesn't toggle
```verilog
// Wrong:
initial clk = 0;
always #5 clk = ~clk;  // Missing forever!

// Correct:
initial begin
    clk = 0;
    forever #5 clk = ~clk;
end
```

**Problem:** Race conditions in testbench
```verilog
// Problematic:
always @(posedge clk) data <= new_value;
always @(posedge clk) result <= process(data);  // May use old data!

// Better:
always @(posedge clk) data <= new_value;
always @(posedge clk) result <= process(data_previous);
```

#### Semantic-Fehler

**Problem:** Inferred latches
```verilog
// Creates latch (BAD):
always @(*) begin
    if (condition)
        output = input;
    // Missing else clause!
end

// Correct:
always @(*) begin
    if (condition)
        output = input;
    else
        output = 1'b0;  // Default value
end
```

**Problem:** Blocking vs. Non-blocking assignments
```verilog
// Sequential logic - use non-blocking (<=)
always @(posedge clk) begin
    a <= b;
    c <= a;  // Uses OLD value of a (good for shift register)
end

// Combinational logic - use blocking (=)  
always @(*) begin
    a = b & c;
    d = a | e;  // Uses NEW value of a (combinational chain)
end
```

### ✅ Lernkontrolle

**HDL-Syntax:**

1. **Verilog:** Was ist der Unterschied zwischen `wire` und `reg`?

2. **Assignment:** Wann verwenden Sie `=` vs. `<=` in Verilog?

3. **VHDL:** Wie deklarieren Sie einen 8-Bit Counter in VHDL?

**Design-Patterns:**

4. **State Machine:** Nennen Sie die drei Hauptkomponenten einer FSM.

5. **Testbench:** Wie generieren Sie ein Clock-Signal in einem Testbench?

6. **Debugging:** Ihr Multiplexer funktioniert nicht - welche Checks führen Sie durch?

**Lösungen:**
1. `wire` für kombinatorische Verbindungen, `reg` für Speicher/sequentielle Logik
2. `=` für kombinatorische Logik (blocking), `<=` für sequentielle Logik (non-blocking)
3. `signal count : unsigned(7 downto 0);`
4. State Register, Next State Logic, Output Logic
5. `initial begin clk = 0; forever #5 clk = ~clk; end`
6. 1) Syntax korrekt? 2) Select-Signale richtig? 3) Default-case definiert? 4) Simulation vs. expected?

### 🎯 Nächste Schritte

**Vorbereitung für Tag 6:**
- Installieren Sie **GTKWave** (Waveform Viewer)
- Machen Sie sich mit **Icarus Verilog** Command Line vertraut
- Erstellen Sie **lokales Arbeitsverzeichnis** für Projekte

**Vertiefung HDL:**
- Implementieren Sie einen **UART Transmitter**
- Erstellen Sie eine **Parametrisierbare Memory**
- Experimentieren Sie mit **Generate-Blöcken**

**Mini-Projekt:**
Entwerfen Sie einen **Digital Clock**:
- Sekunden/Minuten/Stunden Counter
- BCD-Dekoder für 7-Segment Display
- Alarm-Funktionalität mit Comparator

---
**Zeit-Aufwand:** 4-5 Stunden | **Schwierigkeit:** ⭐⭐⭐☆☆ | **Code:** 70%

*💡 Tipp: HDL ist fundamental anders als Software - denken Sie parallel und concurrent, nicht sequential!*