# Tag 15b: GDB Debug Dongle - Professionelles Z80 Debugging
## Moderne IDE-Integration für FPGA TRS-80 Entwicklung

### 🎯 Lernziele
- GDB Remote Serial Protocol (RSP) implementieren
- Hardware-Breakpoints und Watchpoints in FPGA
- VS Code/CLion Integration für Z80 Debugging
- Real-time Memory/Register Viewer
- Professionelle Debug-Workflows für Retro-Computing

### 📚 GDB Debug-Architektur Überblick

#### Was ist ein GDB Debug Dongle?
Ein **GDB Debug Dongle** implementiert das **GDB Remote Serial Protocol (RSP)** direkt in der FPGA-Hardware und ermöglicht:

**Professional Debug Features:**
- **Hardware Breakpoints** - Exakte Stopp-Punkte ohne Code-Änderung
- **Watchpoints** - Memory/Register Überwachung
- **Single-Step Execution** - Instruction-für-Instruction Debugging  
- **Real-time Register View** - Live CPU-Zustand
- **Memory Inspection** - Vollständiger RAM/ROM Zugriff
- **Call Stack Analysis** - Subroutine-Verfolgung

**IDE Integration:**
- **VS Code** mit C/C++ Extension
- **CLion** für professionelle Entwicklung
- **Eclipse CDT** für größere Projekte
- **Command-Line GDB** für Experten

### 🔧 FPGA GDB Hardware-Architektur

#### GDB Debug-Controller Integration
```verilog
module z80_gdb_debug_controller (
    input  wire        clk,
    input  wire        reset_n,
    
    // Z80 CPU Debug Interface
    input  wire [15:0] cpu_addr,
    input  wire [7:0]  cpu_data_out,
    output wire [7:0]  cpu_data_in,
    input  wire        cpu_rd_n,
    input  wire        cpu_wr_n,
    input  wire        cpu_m1_n,
    input  wire        cpu_mreq_n,
    input  wire        cpu_iorq_n,
    output wire        cpu_wait_n,
    output wire        cpu_halt_request,
    
    // Debug Control Signals
    output wire        debug_break,
    output wire        debug_single_step,
    input  wire        debug_ack,
    
    // GDB Communication Interface (UART)
    input  wire        gdb_rx,
    output wire        gdb_tx,
    
    // Debug Status
    output wire        debug_active,
    output wire [7:0]  debug_status,
    output wire [15:0] debug_pc,
    output wire [7:0]  debug_opcode
);

// GDB Command Processor
gdb_command_processor gdb_proc (
    .clk(clk),
    .reset_n(reset_n),
    
    // UART Interface
    .uart_rx(gdb_rx),
    .uart_tx(gdb_tx),
    
    // CPU Control
    .cpu_halt(cpu_halt_request),
    .cpu_continue(debug_continue),
    .cpu_step(debug_single_step),
    .cpu_pc(debug_pc),
    
    // Memory Access
    .mem_addr(debug_mem_addr),
    .mem_data_in(debug_mem_data_in),
    .mem_data_out(debug_mem_data_out),
    .mem_rd(debug_mem_rd),
    .mem_wr(debug_mem_wr),
    
    // Breakpoint Control
    .bp_addr(breakpoint_addr),
    .bp_enable(breakpoint_enable),
    .bp_hit(breakpoint_hit),
    
    // Register Access
    .reg_select(debug_reg_select),
    .reg_data(debug_reg_data),
    .reg_write(debug_reg_write)
);

// Hardware Breakpoint Unit
hardware_breakpoints bp_unit (
    .clk(clk),
    .reset_n(reset_n),
    
    // CPU Interface
    .cpu_addr(cpu_addr),
    .cpu_m1_n(cpu_m1_n),
    .breakpoint_hit(breakpoint_hit),
    
    // Configuration Interface
    .bp_addr_0(bp_addr[0]),
    .bp_addr_1(bp_addr[1]),
    .bp_addr_2(bp_addr[2]),
    .bp_addr_3(bp_addr[3]),
    .bp_enable_0(bp_enable[0]),
    .bp_enable_1(bp_enable[1]),
    .bp_enable_2(bp_enable[2]),
    .bp_enable_3(bp_enable[3]),
    
    // Status
    .bp_hit_0(bp_hit[0]),
    .bp_hit_1(bp_hit[1]),
    .bp_hit_2(bp_hit[2]),
    .bp_hit_3(bp_hit[3])
);

// Memory Watchpoint Unit
memory_watchpoints wp_unit (
    .clk(clk),
    .reset_n(reset_n),
    
    // CPU Memory Interface
    .cpu_addr(cpu_addr),
    .cpu_data(cpu_data_out),
    .cpu_rd_n(cpu_rd_n),
    .cpu_wr_n(cpu_wr_n),
    .cpu_mreq_n(cpu_mreq_n),
    
    // Watchpoint Configuration
    .wp_addr_0(wp_addr[0]),
    .wp_addr_1(wp_addr[1]),
    .wp_type_0(wp_type[0]), // 0=read, 1=write, 2=access
    .wp_type_1(wp_type[1]),
    .wp_enable_0(wp_enable[0]),
    .wp_enable_1(wp_enable[1]),
    
    // Watchpoint Hits
    .wp_hit(watchpoint_hit),
    .wp_hit_addr(watchpoint_hit_addr),
    .wp_hit_data(watchpoint_hit_data)
);

// Z80 Register Access Unit
z80_register_access reg_access (
    .clk(clk),
    .reset_n(reset_n),
    
    // Debug Interface
    .reg_select(debug_reg_select),
    .reg_data_out(debug_reg_data),
    .reg_data_in(debug_reg_write_data),
    .reg_write(debug_reg_write),
    
    // Z80 CPU Interface (shadow registers)
    .cpu_a(z80_reg_a),
    .cpu_f(z80_reg_f),
    .cpu_b(z80_reg_b),
    .cpu_c(z80_reg_c),
    .cpu_d(z80_reg_d),
    .cpu_e(z80_reg_e),
    .cpu_h(z80_reg_h),
    .cpu_l(z80_reg_l),
    .cpu_sp(z80_reg_sp),
    .cpu_pc(z80_reg_pc),
    .cpu_ix(z80_reg_ix),
    .cpu_iy(z80_reg_iy),
    .cpu_i(z80_reg_i),
    .cpu_r(z80_reg_r)
);

endmodule
```

#### Hardware-Breakpoint Implementation
```verilog
module hardware_breakpoints #(
    parameter NUM_BREAKPOINTS = 4
)(
    input  wire        clk,
    input  wire        reset_n,
    
    // CPU Interface
    input  wire [15:0] cpu_addr,
    input  wire        cpu_m1_n,     // Instruction fetch
    input  wire        cpu_mreq_n,
    output wire        breakpoint_hit,
    
    // Configuration Interface
    input  wire [15:0] bp_addr [0:NUM_BREAKPOINTS-1],
    input  wire        bp_enable [0:NUM_BREAKPOINTS-1],
    input  wire [1:0]  bp_type [0:NUM_BREAKPOINTS-1], // 0=exec, 1=read, 2=write, 3=access
    
    // Hit Status
    output wire        bp_hit [0:NUM_BREAKPOINTS-1],
    output wire [3:0]  bp_hit_id
);

// Breakpoint Comparison Logic
genvar i;
generate
    for (i = 0; i < NUM_BREAKPOINTS; i = i + 1) begin : bp_compare
        reg bp_match;
        
        always @(posedge clk) begin
            if (!reset_n) begin
                bp_match <= 1'b0;
                bp_hit[i] <= 1'b0;
            end else begin
                // Address match detection
                bp_match <= (cpu_addr == bp_addr[i]) && bp_enable[i];
                
                // Type-specific triggering
                case (bp_type[i])
                    2'b00: // Execution breakpoint
                        bp_hit[i] <= bp_match && !cpu_m1_n && !cpu_mreq_n;
                    2'b01: // Read breakpoint  
                        bp_hit[i] <= bp_match && !cpu_rd_n && !cpu_mreq_n;
                    2'b10: // Write breakpoint
                        bp_hit[i] <= bp_match && !cpu_wr_n && !cpu_mreq_n;
                    2'b11: // Access breakpoint (read or write)
                        bp_hit[i] <= bp_match && !cpu_mreq_n;
                endcase
            end
        end
    end
endgenerate

// Global breakpoint hit signal
assign breakpoint_hit = |bp_hit;

// Priority encoder für Hit-ID
always @(*) begin
    bp_hit_id = 4'h0;
    for (integer j = 0; j < NUM_BREAKPOINTS; j = j + 1) begin
        if (bp_hit[j]) begin
            bp_hit_id = j[3:0];
        end
    end
end

endmodule
```

#### Memory Watchpoint System
```verilog
module memory_watchpoints #(
    parameter NUM_WATCHPOINTS = 2
)(
    input  wire        clk,
    input  wire        reset_n,
    
    // CPU Memory Interface
    input  wire [15:0] cpu_addr,
    input  wire [7:0]  cpu_data,
    input  wire        cpu_rd_n,
    input  wire        cpu_wr_n,
    input  wire        cpu_mreq_n,
    
    // Watchpoint Configuration
    input  wire [15:0] wp_addr [0:NUM_WATCHPOINTS-1],
    input  wire [15:0] wp_mask [0:NUM_WATCHPOINTS-1], // Address mask for range
    input  wire [1:0]  wp_type [0:NUM_WATCHPOINTS-1], // 0=read, 1=write, 2=access, 3=value
    input  wire [7:0]  wp_value [0:NUM_WATCHPOINTS-1], // For value watchpoints
    input  wire        wp_enable [0:NUM_WATCHPOINTS-1],
    
    // Watchpoint Hits
    output wire        wp_hit,
    output wire [15:0] wp_hit_addr,
    output wire [7:0]  wp_hit_data,
    output wire [1:0]  wp_hit_id
);

// Watchpoint Hit Logic
genvar i;
generate
    for (i = 0; i < NUM_WATCHPOINTS; i = i + 1) begin : wp_logic
        reg wp_addr_match;
        reg wp_condition_match;
        reg wp_triggered;
        
        always @(posedge clk) begin
            if (!reset_n) begin
                wp_addr_match <= 1'b0;
                wp_condition_match <= 1'b0;
                wp_triggered <= 1'b0;
            end else begin
                // Address range matching
                wp_addr_match <= ((cpu_addr & wp_mask[i]) == (wp_addr[i] & wp_mask[i])) 
                                && wp_enable[i] && !cpu_mreq_n;
                
                // Condition matching based on type
                case (wp_type[i])
                    2'b00: // Read watchpoint
                        wp_condition_match <= wp_addr_match && !cpu_rd_n;
                    2'b01: // Write watchpoint
                        wp_condition_match <= wp_addr_match && !cpu_wr_n;
                    2'b10: // Access watchpoint (read or write)
                        wp_condition_match <= wp_addr_match;
                    2'b11: // Value watchpoint (data equals specific value)
                        wp_condition_match <= wp_addr_match && (cpu_data == wp_value[i]);
                endcase
                
                wp_triggered <= wp_condition_match;
            end
        end
    end
endgenerate

// Global watchpoint hit detection
wire [NUM_WATCHPOINTS-1:0] wp_hit_vector;
generate
    for (i = 0; i < NUM_WATCHPOINTS; i = i + 1) begin : wp_hit_assign
        assign wp_hit_vector[i] = wp_logic[i].wp_triggered;
    end
endgenerate

assign wp_hit = |wp_hit_vector;

// Hit information capture
always @(posedge clk) begin
    if (wp_hit) begin
        wp_hit_addr <= cpu_addr;
        wp_hit_data <= cpu_data;
        // Priority encoder für Hit-ID
        if (wp_hit_vector[0]) wp_hit_id <= 2'b00;
        else if (wp_hit_vector[1]) wp_hit_id <= 2'b01;
    end
end

endmodule
```

### 📡 GDB Remote Serial Protocol Implementation

#### GDB RSP Command Processor
```verilog
module gdb_command_processor (
    input  wire        clk,
    input  wire        reset_n,
    
    // UART Interface (zu Host-PC)
    input  wire        uart_rx,
    output wire        uart_tx,
    
    // CPU Debug Control
    output wire        cpu_halt,
    output wire        cpu_continue,
    output wire        cpu_step,
    input  wire [15:0] cpu_pc,
    input  wire        cpu_halted,
    
    // Memory Access Interface
    output wire [15:0] mem_addr,
    output wire [7:0]  mem_data_out,
    input  wire [7:0]  mem_data_in,
    output wire        mem_rd,
    output wire        mem_wr,
    
    // Register Access
    output wire [3:0]  reg_select,
    input  wire [15:0] reg_data,
    output wire [15:0] reg_write_data,
    output wire        reg_write,
    
    // Breakpoint Control
    output wire [15:0] bp_addr,
    output wire        bp_enable,
    input  wire        bp_hit
);

// UART für GDB Kommunikation
uart_controller #(
    .BAUD_RATE(115200),
    .CLOCK_FREQ(50000000)
) gdb_uart (
    .clk(clk),
    .reset_n(reset_n),
    .tx(uart_tx),
    .rx(uart_rx),
    .tx_data(uart_tx_data),
    .tx_valid(uart_tx_valid),
    .tx_ready(uart_tx_ready),
    .rx_data(uart_rx_data),
    .rx_valid(uart_rx_valid),
    .rx_ready(uart_rx_ready)
);

// GDB Packet Parser
reg [7:0] gdb_state;
reg [7:0] packet_buffer [0:255];
reg [7:0] packet_length;
reg [7:0] packet_checksum;

localparam GDB_IDLE = 0;
localparam GDB_RECEIVE = 1;
localparam GDB_PROCESS = 2;
localparam GDB_RESPOND = 3;

// GDB RSP State Machine
always @(posedge clk) begin
    if (!reset_n) begin
        gdb_state <= GDB_IDLE;
        packet_length <= 0;
    end else begin
        case (gdb_state)
            GDB_IDLE: begin
                if (uart_rx_valid && uart_rx_data == 8'h24) begin // '$' packet start
                    gdb_state <= GDB_RECEIVE;
                    packet_length <= 0;
                    packet_checksum <= 0;
                end
            end
            
            GDB_RECEIVE: begin
                if (uart_rx_valid) begin
                    if (uart_rx_data == 8'h23) begin // '#' packet end
                        gdb_state <= GDB_PROCESS;
                    end else begin
                        packet_buffer[packet_length] <= uart_rx_data;
                        packet_checksum <= packet_checksum + uart_rx_data;
                        packet_length <= packet_length + 1;
                    end
                end
            end
            
            GDB_PROCESS: begin
                process_gdb_command();
                gdb_state <= GDB_RESPOND;
            end
            
            GDB_RESPOND: begin
                if (response_sent) begin
                    gdb_state <= GDB_IDLE;
                end
            end
        endcase
    end
end

// GDB Command Processing Task
task process_gdb_command();
    begin
        case (packet_buffer[0])
            8'h67: begin // 'g' - Get registers
                send_register_packet();
            end
            
            8'h47: begin // 'G' - Set registers  
                set_registers_from_packet();
            end
            
            8'h6D: begin // 'm' - Read memory
                // Format: maddr,length
                read_memory_command();
            end
            
            8'h4D: begin // 'M' - Write memory
                // Format: Maddr,length:data
                write_memory_command();
            end
            
            8'h63: begin // 'c' - Continue execution
                cpu_continue <= 1'b1;
                send_ok_response();
            end
            
            8'h73: begin // 's' - Single step
                cpu_step <= 1'b1;
                send_ok_response();
            end
            
            8'h5A: begin // 'Z' - Insert breakpoint
                // Format: Z0,addr,kind
                insert_breakpoint();
            end
            
            8'h7A: begin // 'z' - Remove breakpoint
                // Format: z0,addr,kind
                remove_breakpoint();
            end
            
            8'h3F: begin // '?' - Query halt reason
                send_halt_reason();
            end
            
            default: begin
                send_empty_response(); // Unsupported command
            end
        endcase
    end
endtask

// Register Packet Generation (Z80 specific)
task send_register_packet();
    reg [7:0] reg_packet [0:31];
    integer i;
    begin
        // Z80 Register order für GDB:
        // A, F, B, C, D, E, H, L, SP, PC, IX, IY, I, R
        
        reg_packet[0] = z80_reg_a[7:0];    // A
        reg_packet[1] = z80_reg_f[7:0];    // F  
        reg_packet[2] = z80_reg_b[7:0];    // B
        reg_packet[3] = z80_reg_c[7:0];    // C
        reg_packet[4] = z80_reg_d[7:0];    // D
        reg_packet[5] = z80_reg_e[7:0];    // E
        reg_packet[6] = z80_reg_h[7:0];    // H
        reg_packet[7] = z80_reg_l[7:0];    // L
        
        // 16-bit registers (little-endian)
        reg_packet[8]  = z80_reg_sp[7:0];  // SP low
        reg_packet[9]  = z80_reg_sp[15:8]; // SP high
        reg_packet[10] = z80_reg_pc[7:0];  // PC low  
        reg_packet[11] = z80_reg_pc[15:8]; // PC high
        reg_packet[12] = z80_reg_ix[7:0];  // IX low
        reg_packet[13] = z80_reg_ix[15:8]; // IX high
        reg_packet[14] = z80_reg_iy[7:0];  // IY low
        reg_packet[15] = z80_reg_iy[15:8]; // IY high
        reg_packet[16] = z80_reg_i[7:0];   // I
        reg_packet[17] = z80_reg_r[7:0];   // R
        
        // Send as hex string
        send_hex_packet(reg_packet, 18);
    end
endtask

// Memory Read Command Handler
task read_memory_command();
    reg [15:0] addr;
    reg [7:0] length;
    reg [7:0] mem_data;
    integer i, j;
    begin
        // Parse address and length from packet
        // Format: mADDR,LENGTH (hex values)
        
        // Extract address (4 hex digits)
        addr = 0;
        for (i = 1; i <= 4; i = i + 1) begin
            addr = (addr << 4) | hex_to_nibble(packet_buffer[i]);
        end
        
        // Skip comma at packet_buffer[5]
        
        // Extract length (2 hex digits) 
        length = 0;
        for (i = 6; i <= 7; i = i + 1) begin
            length = (length << 4) | hex_to_nibble(packet_buffer[i]);
        end
        
        // Read memory and send response
        send_packet_start();
        for (i = 0; i < length; i = i + 1) begin
            mem_addr <= addr + i;
            mem_rd <= 1'b1;
            #1; // Wait for memory read
            mem_rd <= 1'b0;
            
            // Send byte as 2 hex digits
            send_hex_byte(mem_data_in);
        end
        send_packet_end();
    end
endtask

endmodule
```

#### Z80 Register Access Module
```verilog
module z80_register_access (
    input  wire        clk,
    input  wire        reset_n,
    
    // Debug Interface
    input  wire [3:0]  reg_select,
    output reg  [15:0] reg_data_out,
    input  wire [15:0] reg_data_in,
    input  wire        reg_write,
    
    // Z80 CPU Shadow Register Interface
    // Diese müssen vom Z80 Core bereitgestellt werden
    input  wire [7:0]  cpu_a, cpu_f,
    input  wire [7:0]  cpu_b, cpu_c,
    input  wire [7:0]  cpu_d, cpu_e,  
    input  wire [7:0]  cpu_h, cpu_l,
    input  wire [15:0] cpu_sp, cpu_pc,
    input  wire [15:0] cpu_ix, cpu_iy,
    input  wire [7:0]  cpu_i, cpu_r,
    
    // Shadow Register Write-Back
    output reg  [7:0]  shadow_a, shadow_f,
    output reg  [7:0]  shadow_b, shadow_c,
    output reg  [7:0]  shadow_d, shadow_e,
    output reg  [7:0]  shadow_h, shadow_l,
    output reg  [15:0] shadow_sp, shadow_pc,
    output reg  [15:0] shadow_ix, shadow_iy,
    output reg  [7:0]  shadow_i, shadow_r,
    output reg         shadow_write
);

// Z80 Register Map für GDB
localparam REG_A  = 4'h0;
localparam REG_F  = 4'h1;
localparam REG_B  = 4'h2;
localparam REG_C  = 4'h3;
localparam REG_D  = 4'h4;
localparam REG_E  = 4'h5;
localparam REG_H  = 4'h6;
localparam REG_L  = 4'h7;
localparam REG_SP = 4'h8;
localparam REG_PC = 4'h9;
localparam REG_IX = 4'hA;
localparam REG_IY = 4'hB;
localparam REG_I  = 4'hC;
localparam REG_R  = 4'hD;

// Register Read Multiplexer
always @(*) begin
    case (reg_select)
        REG_A:  reg_data_out = {8'h00, cpu_a};
        REG_F:  reg_data_out = {8'h00, cpu_f};
        REG_B:  reg_data_out = {8'h00, cpu_b};
        REG_C:  reg_data_out = {8'h00, cpu_c};
        REG_D:  reg_data_out = {8'h00, cpu_d};
        REG_E:  reg_data_out = {8'h00, cpu_e};
        REG_H:  reg_data_out = {8'h00, cpu_h};
        REG_L:  reg_data_out = {8'h00, cpu_l};
        REG_SP: reg_data_out = cpu_sp;
        REG_PC: reg_data_out = cpu_pc;
        REG_IX: reg_data_out = cpu_ix;
        REG_IY: reg_data_out = cpu_iy;
        REG_I:  reg_data_out = {8'h00, cpu_i};
        REG_R:  reg_data_out = {8'h00, cpu_r};
        default: reg_data_out = 16'h0000;
    endcase
end

// Register Write Logic
always @(posedge clk) begin
    if (!reset_n) begin
        shadow_write <= 1'b0;
    end else begin
        shadow_write <= 1'b0;
        
        if (reg_write) begin
            shadow_write <= 1'b1;
            
            case (reg_select)
                REG_A:  shadow_a  <= reg_data_in[7:0];
                REG_F:  shadow_f  <= reg_data_in[7:0];
                REG_B:  shadow_b  <= reg_data_in[7:0];
                REG_C:  shadow_c  <= reg_data_in[7:0];
                REG_D:  shadow_d  <= reg_data_in[7:0];
                REG_E:  shadow_e  <= reg_data_in[7:0];
                REG_H:  shadow_h  <= reg_data_in[7:0];
                REG_L:  shadow_l  <= reg_data_in[7:0];
                REG_SP: shadow_sp <= reg_data_in;
                REG_PC: shadow_pc <= reg_data_in;
                REG_IX: shadow_ix <= reg_data_in;
                REG_IY: shadow_iy <= reg_data_in;
                REG_I:  shadow_i  <= reg_data_in[7:0];
                REG_R:  shadow_r  <= reg_data_in[7:0];
            endcase
        end
    end
end

endmodule
```

### 💻 VS Code Integration Setup

#### Z80 GDB Configuration
```json
// .vscode/launch.json für Z80 Debugging
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug Z80 on FPGA TRS-80",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/trs80_program.bin",
            "args": [],
            "stopAtEntry": true,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "console": "integratedTerminal",
            "MIMode": "gdb",
            "miDebuggerPath": "/usr/bin/z80-unknown-elf-gdb",
            "miDebuggerServerAddress": "localhost:3333",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                },
                {
                    "description": "Set architecture to Z80",
                    "text": "set architecture Z80",
                    "ignoreFailures": false
                },
                {
                    "description": "Connect to TRS-80 FPGA",
                    "text": "target remote /dev/ttyUSB0",
                    "ignoreFailures": false
                },
                {
                    "description": "Load symbol table",  
                    "text": "symbol-file ${workspaceFolder}/build/trs80_program.elf",
                    "ignoreFailures": true
                },
                {
                    "description": "Set TRS-80 memory map",
                    "text": "set mem inaccessible-by-default off",
                    "ignoreFailures": false
                }
            ],
            "customLaunchSetupCommands": [
                {
                    "text": "monitor reset halt"
                }
            ],
            "targetArchitecture": "z80"
        }
    ]
}
```

#### GDB-Server Konfiguration
```bash
#!/bin/bash
# gdb_server_fpga.sh - GDB Server für FPGA TRS-80

# Serial Port Setup
SERIAL_PORT="/dev/ttyUSB0"
BAUD_RATE="115200"
GDB_PORT="3333"

echo "Starting GDB Server for FPGA TRS-80..."
echo "Serial Port: $SERIAL_PORT"
echo "GDB Port: $GDB_PORT"

# Configure serial port
stty -F $SERIAL_PORT $BAUD_RATE cs8 -cstopb -parenb raw

# Start GDB server bridge
python3 << 'EOF'
import socket
import serial
import threading
import sys

class GDBSerialBridge:
    def __init__(self, serial_port, baud_rate, gdb_port):
        self.serial = serial.Serial(serial_port, baud_rate, timeout=1)
        self.gdb_port = gdb_port
        self.client_socket = None
        
    def start_server(self):
        server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        server.bind(('localhost', self.gdb_port))
        server.listen(1)
        
        print(f"GDB Server listening on port {self.gdb_port}")
        
        while True:
            client, addr = server.accept()
            print(f"GDB client connected from {addr}")
            self.client_socket = client
            
            # Start bidirectional communication threads
            serial_to_gdb = threading.Thread(target=self.serial_to_gdb_thread)
            gdb_to_serial = threading.Thread(target=self.gdb_to_serial_thread)
            
            serial_to_gdb.start()
            gdb_to_serial.start()
            
            serial_to_gdb.join()
            gdb_to_serial.join()
    
    def serial_to_gdb_thread(self):
        while True:
            try:
                data = self.serial.read(1)
                if data and self.client_socket:
                    self.client_socket.send(data)
            except:
                break
    
    def gdb_to_serial_thread(self):
        while True:
            try:
                data = self.client_socket.recv(1024)
                if data:
                    self.serial.write(data)
                else:
                    break
            except:
                break

# Start the bridge
bridge = GDBSerialBridge('/dev/ttyUSB0', 115200, 3333)
bridge.start_server()
EOF
```

#### Z80 Assembly Debug-Info Generation
```python
#!/usr/bin/env python3
# z80_debug_info.py - Generate debug info for Z80 assembly

import sys
import re

class Z80DebugInfo:
    def __init__(self):
        self.symbols = {}
        self.source_lines = {}
        self.current_address = 0x0000
        
    def parse_assembly(self, asm_file):
        """Parse Z80 assembly and extract debug information"""
        with open(asm_file, 'r') as f:
            lines = f.readlines()
        
        for line_no, line in enumerate(lines):
            line = line.strip()
            
            # Skip comments and empty lines
            if not line or line.startswith(';'):
                continue
                
            # ORG directive
            org_match = re.match(r'ORG\s+([0-9A-Fa-f]+)H?', line)
            if org_match:
                self.current_address = int(org_match.group(1), 16)
                continue
                
            # Label definition
            label_match = re.match(r'([A-Za-z_][A-Za-z0-9_]*):?', line)
            if label_match:
                label = label_match.group(1).rstrip(':')
                self.symbols[label] = self.current_address
                print(f"Symbol: {label} = 0x{self.current_address:04X}")
                continue
                
            # Source line mapping
            if line and not line.startswith('.'):
                self.source_lines[self.current_address] = {
                    'file': asm_file,
                    'line': line_no + 1,
                    'source': line
                }
                
                # Estimate instruction length (simplified)
                inst_length = self.estimate_instruction_length(line)
                self.current_address += inst_length
    
    def estimate_instruction_length(self, line):
        """Estimate Z80 instruction length"""
        # This is a simplified estimation
        # Real implementation would need full Z80 instruction parser
        
        if re.match(r'(JP|CALL)\s+', line):
            return 3  # 3-byte instructions
        elif re.match(r'(JR|DJNZ)\s+', line):
            return 2  # 2-byte relative jumps
        elif re.match(r'(LD|ADD|SUB|AND|OR|XOR|CP)\s+', line):
            if ',' in line:
                return 2 if 'HL' in line or 'IX' in line or 'IY' in line else 1
            return 1
        else:
            return 1  # Default single byte
    
    def generate_gdb_script(self, output_file):
        """Generate GDB initialization script"""
        with open(output_file, 'w') as f:
            f.write("# Generated GDB script for Z80 debugging\n")
            f.write("set architecture z80\n")
            f.write("set endian little\n\n")
            
            # Add symbols
            for symbol, address in self.symbols.items():
                f.write(f"# Symbol: {symbol}\n")
                f.write(f"set $${symbol} = 0x{address:04X}\n")
            
            f.write("\n# Useful debugging functions\n")
            f.write("define z80_regs\n")
            f.write("  printf \"A=%02X F=%02X B=%02X C=%02X D=%02X E=%02X H=%02X L=%02X\\n\", $a, $f, $b, $c, $d, $e, $h, $l\n")
            f.write("  printf \"SP=%04X PC=%04X IX=%04X IY=%04X I=%02X R=%02X\\n\", $sp, $pc, $ix, $iy, $i, $r\n")
            f.write("end\n\n")
            
            f.write("define z80_stack\n")
            f.write("  x/8xh $sp\n") 
            f.write("end\n")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: z80_debug_info.py <assembly_file>")
        sys.exit(1)
        
    debug_info = Z80DebugInfo()
    debug_info.parse_assembly(sys.argv[1])
    debug_info.generate_gdb_script("debug_init.gdb")
    
    print(f"Generated debug information for {len(debug_info.symbols)} symbols")
```

### 🔧 CLion Integration für professionelle Entwicklung

#### CLion Toolchain Setup
```cmake
# CMakeLists.txt für Z80 Cross-Compilation
cmake_minimum_required(VERSION 3.20)
project(TRS80_FPGA_Project ASM)

# Z80 Cross-Compiler Toolchain
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR z80)

# Toolchain paths
set(TOOLCHAIN_PREFIX z80-unknown-elf-)
set(CMAKE_C_COMPILER ${TOOLCHAIN_PREFIX}gcc)
set(CMAKE_ASM_COMPILER ${TOOLCHAIN_PREFIX}as)
set(CMAKE_LINKER ${TOOLCHAIN_PREFIX}ld)
set(CMAKE_OBJCOPY ${TOOLCHAIN_PREFIX}objcopy)
set(CMAKE_OBJDUMP ${TOOLCHAIN_PREFIX}objdump)

# Compiler flags for Z80
set(CMAKE_C_FLAGS "-Os -fno-builtin -std=c99")
set(CMAKE_ASM_FLAGS "--defsym __z80=1")

# Linker script for TRS-80 memory layout
set(CMAKE_EXE_LINKER_FLAGS "-T ${CMAKE_SOURCE_DIR}/trs80_memory.ld")

# Source files
file(GLOB ASM_SOURCES "src/*.asm" "src/*.s")
file(GLOB C_SOURCES "src/*.c")

# Executable target
add_executable(trs80_program ${ASM_SOURCES} ${C_SOURCES})

# Custom target for binary generation
add_custom_command(TARGET trs80_program POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:trs80_program> trs80_program.bin
    COMMAND ${CMAKE_OBJDUMP} -D $<TARGET_FILE:trs80_program> > trs80_program.dis
    COMMENT "Generating binary and disassembly")

# Debug information target
add_custom_target(debug_info
    COMMAND python3 ${CMAKE_SOURCE_DIR}/tools/z80_debug_info.py ${CMAKE_SOURCE_DIR}/src/main.asm
    DEPENDS ${ASM_SOURCES}
    COMMENT "Generating debug information")
```

#### TRS-80 Memory Layout
```ld
/* trs80_memory.ld - Linker script for TRS-80 memory layout */

MEMORY {
    ROM    (rx)  : ORIGIN = 0x0000, LENGTH = 12K   /* System ROM */
    RAM    (rwx) : ORIGIN = 0x4000, LENGTH = 16K   /* User RAM */
    VIDEO  (rw)  : ORIGIN = 0x3C00, LENGTH = 1K    /* Video RAM */
    HIGH   (rwx) : ORIGIN = 0x8000, LENGTH = 32K   /* High RAM (wenn vorhanden) */
}

SECTIONS {
    .text : {
        *(.text)
        *(.rodata)
    } > ROM
    
    .data : {
        *(.data)
    } > RAM
    
    .bss : {
        *(.bss)
        *(COMMON)
    } > RAM
    
    .video : {
        *(.video)
    } > VIDEO
}

/* Symbol definitions für Debugger */
__rom_start = 0x0000;
__ram_start = 0x4000;
__video_start = 0x3C00;
__stack_top = 0x7FFF;
```

### ✅ GDB Debug Dongle Checkliste

**Hardware-Implementation:**
- [ ] Hardware-Breakpoints funktional (4 Stück)
- [ ] Memory-Watchpoints implementiert (2 Stück)
- [ ] Z80 Register-Zugriff verfügbar
- [ ] UART-Interface für GDB kommuniziert

**GDB Protocol:**
- [ ] RSP Packet-Parser funktional
- [ ] Memory Read/Write Commands
- [ ] Register Get/Set Commands
- [ ] Breakpoint Insert/Remove
- [ ] Continue/Step Commands

**IDE Integration:**
- [ ] VS Code Debugging funktional
- [ ] CLion Integration getestet
- [ ] Symbol-Informationen korrekt
- [ ] Source-Level Debugging möglich

**Debug Features:**
- [ ] Single-Step Execution
- [ ] Memory Inspector funktional
- [ ] Register View real-time
- [ ] Call Stack Analysis verfügbar

---

**Zeit-Aufwand:** 2-3 Tage | **Schwierigkeit:** ⭐⭐⭐⭐⭐

Das ist die Königsdisziplin - ein vollwertiger Hardware-Debugger für professionelle Z80-Entwicklung auf dem FPGA!