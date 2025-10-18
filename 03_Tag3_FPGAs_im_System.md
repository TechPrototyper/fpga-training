# Tag 3: FPGAs im System
## FPGA-Architektur verstehen und in Systeme einordnen

### 🎯 Lernziele
Nach diesem Tag können Sie:
- FPGA-Architektur und interne Struktur erklären
- Den Unterschied zwischen FPGA, CPU und ASIC verstehen
- ULX3S Board-Layout analysieren und GPIO zuordnen
- Einfache FPGA-System-Blockdiagramme erstellen

### 📚 Theoretische Grundlagen

#### Was ist ein FPGA?

**FPGA = Field Programmable Gate Array**
- **Field Programmable:** Nach der Fertigung konfigurierbar
- **Gate Array:** Array aus konfigurierbaren Logikblöcken
- **Rekonfigurierbar:** Schaltung kann zur Laufzeit geändert werden

#### FPGA vs. andere Technologien

| Eigenschaft | FPGA | CPU | ASIC | Microcontroller |
|-------------|------|-----|------|-----------------|
| **Flexibilität** | Hoch | Mittel | Niedrig | Mittel |
| **Performance** | Hoch | Mittel | Sehr hoch | Niedrig |
| **Entwicklungszeit** | Mittel | Kurz | Lang | Kurz |
| **Kosten (Stückzahl)** | Mittel | Niedrig | Sehr niedrig | Sehr niedrig |
| **Leistungsaufnahme** | Mittel | Niedrig | Sehr niedrig | Sehr niedrig |
| **Parallelisierung** | Maximal | Begrenzt | Maximal | Minimal |

#### FPGA-Architektur Grundlagen

**Hauptkomponenten:**
1. **LUTs (Look-Up Tables):** Kombinatorische Logik
2. **Flip-Flops:** Sequential Logic (Register)
3. **Routing Matrix:** Verbindungen zwischen Blöcken
4. **I/O Blocks:** Interface zur Außenwelt
5. **Block RAM:** Dedizierte Speicherblöcke
6. **DSP Slices:** Multiplier und Akkumulatoren

**Lattice ECP5 Architektur (ULX3S):**
```
┌─────────────────────────────────────┐
│ ECP5-85F FPGA (84k LUTs)           │
├─────────────────────────────────────┤
│ Logic Elements:                     │
│ ├─ 84,330 LUT4s                    │
│ ├─ 84,330 Flip-Flops               │
│ ├─ 156 Block RAMs (1.8 Mbit total) │
│ ├─ 156 DSP18A Slices               │
│ └─ 365 User I/O Pins               │
├─────────────────────────────────────┤
│ Configuration:                      │
│ ├─ SRAM-based (volatile)            │
│ ├─ JTAG Programming                 │
│ └─ SPI Flash for Boot               │
└─────────────────────────────────────┘
```

#### LUT (Look-Up Table) Funktionsweise

**4-Input LUT Beispiel:**
```
Inputs: A, B, C, D (4 Bit)
RAM: 16 Speicherzellen (2^4)
Output: F

Wahrheitstabelle als RAM:
Addr | ABCD | RAM | F
-----|------|-----|---
 0   | 0000 |  0  | 0
 1   | 0001 |  1  | 1  ← programmierbar
 2   | 0010 |  0  | 0
 3   | 0011 |  1  | 1
 ... |  ... | ... | ...
15   | 1111 |  0  | 0
```

**Jede beliebige 4-Input Boolean-Funktion** kann in einer LUT4 implementiert werden!

#### FPGA Design Flow

```
HDL Code (Verilog/VHDL)
         ↓
    Synthesis (Yosys)
    - Logik-Optimierung  
    - Technologie-Mapping
         ↓
Place & Route (nextpnr)
    - LUT/FF Zuordnung
    - Routing zwischen Blöcken
         ↓
    Bitstream (openFPGALoader)
    - Konfigurationsdaten
    - Programming ins FPGA
```

### 🔧 Praktische Übungen

#### Übung 3.1: FPGA-System Blockdiagramm
**Aufgabe:** Erstellen Sie ein Blockdiagramm für ein einfaches FPGA-System

**Tool:** Draw.io, Visio, oder Papier

**Komponenten:**
- **FPGA Core** (Mitte)
- **Clock Input** (Crystal/PLL)
- **Reset Button**
- **LEDs** (Status/Debug)
- **Switches/Buttons** (User Input)
- **UART** (Communication)
- **Memory** (RAM/ROM)
- **Power Supply** (3.3V/1.2V)

**Beispiel-Blockdiagramm:**
```
┌─────────────┐    ┌─────────────────┐    ┌─────────┐
│   25MHz     │───▶│                 │◄──▶│ 8x LEDs │
│  Crystal    │    │                 │    └─────────┘
└─────────────┘    │                 │    ┌─────────┐
                   │   ECP5 FPGA     │◄──▶│ 8x BTN  │
┌─────────────┐    │                 │    └─────────┘
│ Reset BTN   │───▶│                 │    ┌─────────┐
└─────────────┘    │                 │◄──▶│  UART   │
                   │                 │    │ (USB)   │
┌─────────────┐    │                 │    └─────────┘
│   32MB      │◄──▶│                 │    ┌─────────┐
│   SDRAM     │    │                 │◄──▶│  SPI    │
└─────────────┘    └─────────────────┘    │ Flash   │
                                          └─────────┘
```

#### Übung 3.2: ULX3S Board Analyse
**Aufgabe:** Analysieren Sie das ULX3S Board Layout

**Ressourcen:**
- [ULX3S Schematic](https://github.com/emard/ulx3s/blob/master/doc/schematic_v308.pdf)
- [ULX3S Pinout](https://ulx3s.github.io/pinout.html)

**Analyseaufgaben:**

1. **Power Supply Analyse:**
   - Wie wird das Board mit Strom versorgt? (USB, Batterie, extern)
   - Welche Spannungen werden erzeugt? (3.3V, 2.5V, 1.1V)
   - Wo sind die Messpunkte für Versorgungsspannungen?

2. **Clock System:**
   - Primary Clock Source: 25 MHz Crystal
   - Clock Distribution zu FPGA
   - PLL-Möglichkeiten für Clock Generation

3. **GPIO Mapping:**
   ```
   ULX3S GPIO Zuordnung:
   
   LEDs (8x):
   - LED0: B2 (FPGA Pin)
   - LED1: C2
   - LED2: C1  
   - LED3: D2
   - LED4: D1
   - LED5: E2
   - LED6: E1
   - LED7: H3
   
   Buttons (7x):
   - BTN0: D6 (Pwr)
   - BTN1: R1 (Fire1)
   - BTN2: T1 (Fire2)  
   - BTN3: R18 (Up)
   - BTN4: V1 (Down)
   - BTN5: U1 (Left)
   - BTN6: H16 (Right)
   
   DIP Switches (4x):
   - SW0: H2
   - SW1: K3
   - SW2: G3
   - SW3: F2
   ```

#### Übung 3.3: Ressourcen-Schätzung
**Aufgabe:** Schätzen Sie FPGA-Ressourcen für verschiedene Designs

**Design Beispiele:**

1. **8-Bit Counter:**
   - LUTs: ~8 (eine pro Bit für Incrementer)
   - Flip-Flops: 8 (State Register)
   - Routing: minimal

2. **UART (9600 Baud):**
   - LUTs: ~50-100 (State Machine, Baud Generator)
   - Flip-Flops: ~20-30
   - Block RAM: 0

3. **Simple CPU (8-Bit):**
   - LUTs: ~500-1000 (ALU, Control Logic)
   - Flip-Flops: ~100-200 (Registers, PC)
   - Block RAM: 1-2 (Instruction/Data Memory)

**ECP5-85F Kapazität:**
- 84,330 LUTs → Counter nutzt 0.01%, CPU nutzt ~1%
- 84,330 FFs → Ausreichend für alle Beispiele
- 156 Block RAMs → Reichlich für kleine Systeme

#### Übung 3.4: System-Integration Pseudocode
**Aufgabe:** Schreiben Sie Pseudocode für ein einfaches FPGA-System

**Spezifikation:**
- 8x LEDs zeigen aktuellen Counter-Wert
- Button incrementiert Counter
- Reset-Button setzt Counter auf 0
- UART gibt Counter-Wert als ASCII aus

**Pseudocode:**
```pseudocode
module simple_system(
    input clk,           // 25 MHz
    input reset_btn,     // Active low
    input inc_btn,       // Increment button
    output [7:0] leds,   // Status LEDs
    output uart_tx       // UART output
);

// Internal signals
reg [7:0] counter;
reg [1:0] btn_sync;
wire btn_pressed;

// Button debouncing
always @(posedge clk) begin
    btn_sync <= {btn_sync[0], inc_btn};
end
assign btn_pressed = btn_sync[0] & ~btn_sync[1]; // Rising edge

// Counter logic  
always @(posedge clk) begin
    if (~reset_btn)
        counter <= 0;
    else if (btn_pressed)
        counter <= counter + 1;
end

// LED output
assign leds = counter;

// UART transmission (simplified)
uart_transmitter uart_inst(
    .clk(clk),
    .data(counter + 8'h30), // Convert to ASCII ('0' + counter)
    .send(btn_pressed),
    .tx(uart_tx)
);

endmodule
```

### 🔬 Vertiefende Experimente

#### Experiment 3.1: LUT-Funktionalität demonstrieren
**Aufgabe:** Implementieren Sie verschiedene Logikfunktionen in einer 4-LUT

**Funktionen zum Testen:**
1. **2-Input AND:** f(A,B,C,D) = A·B (C,D don't care)
2. **3-Input OR:** f(A,B,C,D) = A+B+C (D don't care)  
3. **4-Input XOR:** f(A,B,C,D) = A⊕B⊕C⊕D
4. **Custom Function:** f(A,B,C,D) = (A·B) + (C·D)

**Verilog LUT Instantiation (ECP5):**
```verilog
LUT4 #(.INIT(16'h8000)) lut_and (
    .A(a), .B(b), .C(c), .D(d),
    .Z(out)
);
// INIT = Truth table als 16-Bit Vektor
// Bit 0 = f(0,0,0,0), Bit 1 = f(1,0,0,0), etc.
```

#### Experiment 3.2: Resource Utilization Monitoring
**Aufgabe:** Verfolgen Sie Ressourcenverbrauch bei wachsender Design-Komplexität

**Design-Stufen:**
1. **Baseline:** Nur LEDs an Switches
2. **+Counter:** 8-Bit Counter mit Button
3. **+Debouncer:** Button-Entprellung  
4. **+UART:** Serial Output
5. **+Memory:** RAM für Counter-History

**Nach jeder Stufe:**
- Syntheseresultate analysieren
- LUT/FF-Verbrauch dokumentieren
- Timing-Report prüfen

#### Experiment 3.3: Clock Domain Analysis
**Aufgabe:** Verstehen Sie Multiple Clock Domains

**Multi-Clock System:**
```verilog
module multi_clock_system(
    input clk_25mhz,     // Main system clock
    input clk_100mhz,    // High-speed clock
    output [7:0] leds
);

// Clock Domain 1: 25 MHz
reg [7:0] slow_counter;
always @(posedge clk_25mhz) begin
    slow_counter <= slow_counter + 1;
end

// Clock Domain 2: 100 MHz  
reg [7:0] fast_counter;
always @(posedge clk_100mhz) begin
    fast_counter <= fast_counter + 1;
end

// Clock Domain Crossing (CDC)
reg [7:0] fast_counter_sync;
always @(posedge clk_25mhz) begin
    fast_counter_sync <= fast_counter; // Potential metastability!
end

assign leds = slow_counter ^ fast_counter_sync;
endmodule
```

**Problem:** Metastability bei CDC
**Lösung:** Synchronizer mit 2+ Flip-Flops

### 📖 Weiterführende Ressourcen

#### Videos und Dokumentationen
- **"What is an FPGA?"** - EEVBlog (#635)
- **"FPGA vs CPU vs GPU vs ASIC"** - ExplainingComputers
- **"Inside an FPGA"** - Ben Eater
- **"Lattice ECP5 Overview"** - Lattice Semiconductor

#### FPGA-Architektur Ressourcen
- **[Lattice ECP5 Family Data Sheet](https://www.latticesemi.com/view_document?document_id=50461)**
- **[ULX3S Hardware Manual](https://github.com/emard/ulx3s/blob/master/doc/MANUAL.md)**
- **[fpga4fun.com - FPGA Architecture](http://fpga4fun.com/FPGAarchitecture.html)**

#### Design Tools und Simulatoren
- **[Digital Circuit Designer](https://www.digitalcircuitdesign.com/)** - Online FPGA Simulator
- **[Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution)** - Circuit Simulator
- **[Icestudio](https://icestudio.io/)** - Visual FPGA Designer

#### Open Source FPGA Projekte
- **[OpenCores](https://opencores.org/)** - Open Source IP Cores
- **[SERV](https://github.com/olofk/serv)** - Bit-serial RISC-V Core
- **[PicoRV32](https://github.com/YosysHQ/picorv32)** - Small RISC-V Implementation

### 🧪 Troubleshooting

#### Design-Phase Probleme

**Problem:** Design passt nicht ins FPGA (Resource Overflow)
- **Solution:** Design vereinfachen oder partitionieren
- **Tool:** Resource Utilization Report analysieren
- **Prevention:** Frühe Ressourcenschätzung

**Problem:** Timing Violations (Setup/Hold Time)
- **Debug:** Timing Report analysieren (critical path)
- **Solution:** Clock-Frequenz reduzieren oder Pipeline einfügen
- **Advanced:** Placement Constraints verwenden

**Problem:** Unerwartetes Verhalten nach Synthese
- **Debug:** RTL vs. Gate-Level Simulation vergleichen
- **Common:** Inferred Latches (unvollständige if/case)
- **Solution:** Explicit Default-Assignments

#### Hardware-Debug

**Problem:** FPGA reagiert nicht nach Programming
- **Check:** Power Supply (1.1V, 2.5V, 3.3V)
- **Check:** Clock-Signal am FPGA
- **Check:** Reset-Logik (active high/low)

**Problem:** I/O funktioniert nicht
- **Verify:** Pin-Assignments in Constraints File
- **Check:** I/O-Standard (LVCMOS33, LVDS, etc.)
- **Tool:** Multimeter für Signal-Level

### ✅ Lernkontrolle

**Architektur-Fragen:**

1. **LUTs:** Wie viele verschiedene 3-Input Boolean-Funktionen kann eine 4-LUT implementieren?

2. **Ressourcen:** Ein Design verwendet 1000 LUTs und 500 FFs. Welchen Prozentsatz des ECP5-85F nutzt es?

3. **Clock:** Warum sind Multiple Clock Domains problematisch?

**System-Design:**

4. **Blockdiagramm:** Zeichnen Sie ein System mit FPGA, externem RAM und UART-Interface.

5. **Pin-Zuordnung:** Ordnen Sie 8 LEDs den korrekten ULX3S FPGA-Pins zu.

**Lösungen:**
1. 2^8 = 256 verschiedene Funktionen (für jeden Input-Kombination 0 oder 1)
2. LUTs: 1000/84330 = 1.2%, FFs: 500/84330 = 0.6% 
3. Clock Domain Crossing kann Metastability verursachen
4. [Blockdiagramm mit Bus-Connections zwischen Komponenten]
5. LED0:B2, LED1:C2, LED2:C1, LED3:D2, LED4:D1, LED5:E2, LED6:E1, LED7:H3

### 🎯 Nächste Schritte

**Vorbereitung für Tag 4:**
- Besorgen Sie ein **Multimeter** für Messungen
- Installieren Sie **PulseView** (Sigrok) für Logic Analysis
- Lesen Sie über **JTAG-Protokoll** Grundlagen

**Optional - Hardware bestellen:**
- **ULX3S Board** (falls noch nicht vorhanden)
- **Logic Analyzer** (Saleae Clone, ~$20)
- **Breadboard Kit** mit LEDs und Widerständen

**Mini-Projekt Idee:**
Entwerfen Sie ein **"Knight Rider"** LED-Lauflicht:
- 8 LEDs laufen hin und her
- Variable Geschwindigkeit über DIP-Switches
- Pause-Funktion über Button

---
**Zeit-Aufwand:** 3-4 Stunden | **Schwierigkeit:** ⭐⭐⭐☆☆ | **Theorie:** 60%

*💡 Tipp: FPGA-Architektur zu verstehen ist essentiell für effiziente Designs - die Zeit lohnt sich!*