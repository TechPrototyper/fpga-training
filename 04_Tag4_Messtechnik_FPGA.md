# Tag 4: Messtechnik für FPGA
## Debug und Measurement Tools für FPGA-Entwicklung

### 🎯 Lernziele
Nach diesem Tag können Sie:
- Grundlegende Messgeräte für FPGA-Debug verwenden
- Logic Analyzer und Oszilloskop richtig einsetzen
- JTAG-Interface verstehen und nutzen
- Systematisches Hardware-Debugging durchführen

### 📚 Theoretische Grundlagen

#### Messgeräte-Übersicht für FPGA

| Tool | Zweck | Signalart | Typische Anwendung |
|------|-------|-----------|-------------------|
| **Multimeter** | Spannung, Strom, Widerstand | DC/AC Analog | Power Supply, Continuity |
| **Oszilloskop** | Zeitbereich-Analyse | Analog + Digital | Clock-Signale, Timing |
| **Logic Analyzer** | Multi-Channel Digital | Digital Bus | Bus-Protokolle, State Machines |
| **JTAG Debugger** | FPGA-interner Zugriff | JTAG Serial | Configuration, Debug |
| **Spectrum Analyzer** | Frequenzbereich | RF/EMI | Clock-Qualität, EMV |

#### Multimeter für FPGA-Systeme

**Wichtige Messungen:**
- **Versorgungsspannungen:** 1.1V (Core), 2.5V (I/O), 3.3V (I/O)
- **Stromaufnahme:** Gesamtsystem und per Rail
- **Kontinuität:** Pin-Verbindungen, Lötstellen
- **Logik-Pegel:** HIGH/LOW-Spannungen prüfen

**ULX3S Messpunkte:**
```
Power Rails (Messpunkte auf Board):
- 3.3V: TP1, TP2 (multiple locations)  
- 2.5V: TP3 (near FPGA)
- 1.1V: TP4 (FPGA Core Supply)
- 5V:   USB Connector
- GND:  TP_GND (multiple locations)
```

#### Logic Analyzer Grundlagen

**Was ist ein Logic Analyzer?**
- Digitale Signale auf vielen Kanälen gleichzeitig erfassen
- Triggering auf komplexe Bedingungen
- Protocol Decoding (SPI, I2C, UART, etc.)
- Timing-Analyse zwischen Signalen

**Sampling-Grundlagen:**
```
Nyquist-Theorem: fs ≥ 2 × fmax
Praktisch: fs ≥ 10 × fmax für saubere Darstellung

Beispiel:
25 MHz Clock Signal → mindestens 250 MS/s Sampling
```

**Trigger-Types:**
- **Edge:** Rising/Falling edge auf einem Kanal
- **Pattern:** Spezifische Bit-Kombination  
- **Width:** Puls-Breite Bedingungen
- **Protocol:** High-level Trigger (z.B. UART Start)

#### JTAG (Joint Test Action Group)

**JTAG-Interface Signale:**
- **TCK:** Test Clock (von Programmer)
- **TMS:** Test Mode Select (State Machine Control)
- **TDI:** Test Data In (zum FPGA)
- **TDO:** Test Data Out (vom FPGA)

**JTAG Zugriffsmöglichkeiten:**
1. **Boundary Scan:** I/O-Pins testen
2. **Configuration:** Bitstream laden
3. **Debug:** Interne Signale lesen
4. **In-System Memory:** Block RAM zugreifen

#### Oszilloskop für Digital Signals

**Wichtige Messungen:**
- **Rise/Fall Time:** Flankenqualität
- **Setup/Hold Time:** Timing-Violations
- **Clock Jitter:** Stabilitätsmessung
- **Eye-Diagram:** Signal-Integrität

**Digital vs. Analog Scope:**
- **Analog:** Kontinuierliche Abtastung, gut für Jitter
- **Digital:** High Sample Rate, Math Functions, Protocol Decode

### 🔧 Praktische Übungen

#### Übung 4.1: ULX3S Power Supply Messung
**Aufgabe:** Messen Sie alle relevanten Spannungen am ULX3S Board

**Benötigte Ausrüstung:**
- Multimeter (DC Voltage)
- ULX3S Board (eingeschaltet)
- Probe Tips oder Test Leads

**Messprotokoll:**
```
Messpunkt | Sollwert | Gemessen | Status | Bemerkung
----------|----------|----------|--------|----------
3.3V Rail |   3.3V   |    V    |   ✓/✗  |
2.5V Rail |   2.5V   |    V    |   ✓/✗  |  
1.1V Rail |   1.1V   |    V    |   ✓/✗  | FPGA Core
USB 5V    |   5.0V   |    V    |   ✓/✗  |
GND       |   0.0V   |    V    |   ✓/✗  | Reference
```

**Toleranzen prüfen:**
- 3.3V: ±5% → 3.135V - 3.465V
- 2.5V: ±5% → 2.375V - 2.625V  
- 1.1V: ±5% → 1.045V - 1.155V

**Stromaufnahme messen:**
1. **Multimeter in Serie** mit USB-Kabel schalten
2. **Idle Current:** Board ohne Aktivität
3. **Active Current:** Mit blinkender LED
4. **Peak Current:** Während FPGA-Konfiguration

#### Übung 4.2: Logic Analyzer Setup
**Software:** PulseView (Open Source, kostenfrei)

**Installation:**
```bash
# Ubuntu/Debian
sudo apt install pulseview sigrok-cli

# macOS  
brew install libsigrok
brew install --cask pulseview

# Windows
# Download von sigrok.org
```

**Konfiguration:**
1. **Hardware Connection:**
   - CH0 → ULX3S LED0 (Pin B2)
   - CH1 → ULX3S BTN1 (Pin R1)
   - CH2 → ULX3S CLK (25MHz, falls zugänglich)
   - GND → ULX3S GND

2. **PulseView Settings:**
   - Sample Rate: 1 MS/s (für LEDs ausreichend)
   - Sample Count: 1M samples
   - Trigger: CH1 Rising Edge (Button press)

#### Übung 4.3: Button-Debouncing analysieren
**Aufgabe:** Untersuchen Sie mechanisches Button-Prellen

**FPGA-Code (Verilog):**
```verilog
module button_analyzer(
    input clk,              // 25 MHz
    input btn_raw,          // Raw button input
    output led_raw,         // Direct button connection
    output led_debounced    // Debounced output
);

// Direct connection (shows bouncing)
assign led_raw = btn_raw;

// Simple debouncer
reg [19:0] counter;
reg btn_sync, btn_debounced;

always @(posedge clk) begin
    btn_sync <= btn_raw;
    
    if (btn_sync == btn_debounced) begin
        counter <= 0;
    end else begin
        counter <= counter + 1;
        if (counter[19]) begin  // ~20ms delay
            btn_debounced <= btn_sync;
            counter <= 0;
        end
    end
end

assign led_debounced = btn_debounced;
endmodule
```

**Logic Analyzer Messung:**
1. **CH0:** btn_raw
2. **CH1:** led_raw  
3. **CH2:** led_debounced
4. **Trigger:** CH0 Rising Edge

**Erwartetes Ergebnis:**
- btn_raw zeigt mehrere Flanken (Bouncing)
- led_debounced zeigt saubere einmalige Flanke

#### Übung 4.4: Clock-Qualität messen
**Aufgabe:** Analysieren Sie den 25MHz System-Clock

**Methode 1: Logic Analyzer**
```
Messaufbau:
- CH0 → 25MHz Clock Output
- Sample Rate: 100 MS/s (minimum)
- Trigger: CH0 Rising Edge
- Measure: Period, Frequency, Duty Cycle
```

**Methode 2: Frequency Counter (Multimeter)**
```
- Moderne Multimeter haben Frequency-Funktion  
- Direkter Anschluss an Clock-Pin
- Ablesen: sollte ~25.000 MHz zeigen
```

**FPGA Clock Divider für Messung:**
```verilog
// Clock-Teiler für sichtbare Frequenz
reg [23:0] clk_div;
always @(posedge clk_25mhz) begin
    clk_div <= clk_div + 1;
end

assign led0 = clk_div[23];  // ~1.5 Hz blink
assign test_clk_1mhz = clk_div[4];  // 1.56 MHz für LA
```

#### Übung 4.5: JTAG Chain Discovery
**Aufgabe:** Identifizieren Sie JTAG-Devices auf ULX3S

**Tool:** openFPGALoader
```bash
# JTAG Chain scannen
openFPGALoader --detect

# Erwartete Ausgabe:
# index 0: idcode 0x01111043 manuf 0x021 part 0x1111 ver 0x0
# index 1: idcode 0x43001093 manuf 0x049 part 0x3001 ver 0x4
```

**IDCODE Dekodierung:**
```
ECP5-85F IDCODE: 0x41113043
├─ Manufacturer: 0x021 (Lattice)  
├─ Part Number: 0x1111 (ECP5-85F)
└─ Version: 0x4

ESP32 IDCODE: 0x43001093 (falls vorhanden)
├─ Manufacturer: 0x049 (Espressif)
├─ Part Number: 0x3001
└─ Version: 0x4
```

**Boundary Scan Test:**
```bash
# Boundary scan über JTAG
# (Spezifische Tools abhängig von JTAG-Adapter)
openocd -f interface/ftdi/ft232h.cfg -f board/lattice_ulx3s.cfg
```

### 🔬 Vertiefende Experimente

#### Experiment 4.1: EMI-Messung
**Aufgabe:** Untersuchen Sie elektromagnetische Abstrahlung

**Setup:**
1. **AM-Radio** als primitiver Spectrum Analyzer
2. **ULX3S mit verschiedenen Clock-Frequenzen**
3. **Systematische Frequenz-Suche**

**Verilog für verschiedene Clocks:**
```verilog
module emi_test(
    input clk_25mhz,
    input [3:0] switches,
    output reg clock_out
);

reg [25:0] divider;
always @(posedge clk_25mhz) begin
    divider <= divider + 1;
end

// Verschiedene Ausgabe-Frequenzen je nach Switch
always @(*) begin
    case (switches)
        4'h0: clock_out = divider[10];  // ~24 kHz
        4'h1: clock_out = divider[8];   // ~97 kHz  
        4'h2: clock_out = divider[6];   // ~390 kHz
        4'h3: clock_out = divider[4];   // ~1.56 MHz
        default: clock_out = 1'b0;
    endcase
end
endmodule
```

**AM-Radio Sweep:**
- Verschiedene Switch-Stellungen testen
- Radio-Frequenzen durchsuchen
- Harmonics und Grundfrequenz finden

#### Experiment 4.2: Signal Integrity Analysis
**Aufgabe:** Analysieren Sie Signal-Qualität bei hohen Frequenzen

**Test-Setup:**
1. **Long Wire** (30cm) als "schlechte" Übertragungsleitung
2. **Short Wire** (5cm) als Referenz
3. **Square Wave** verschiedener Frequenzen

**Messung mit Oszilloskop:**
- **Rise Time:** Flankenanstiegszeit
- **Overshoot/Undershoot:** Über-/Unterschwinger
- **Ringing:** Nachschwingungen

**FPGA Test-Pattern Generator:**
```verilog
module signal_integrity_test(
    input clk,
    input [2:0] freq_sel,
    output reg test_signal
);

reg [25:0] counter;
reg [3:0] pattern_gen;

always @(posedge clk) begin
    counter <= counter + 1;
    
    case (freq_sel)
        3'd0: pattern_gen <= counter[20:17];  // ~380 Hz
        3'd1: pattern_gen <= counter[16:13];  // ~6 kHz
        3'd2: pattern_gen <= counter[12:9];   // ~95 kHz  
        3'd3: pattern_gen <= counter[8:5];    // ~1.5 MHz
        default: pattern_gen <= 4'h0;
    endcase
end

// Square wave generation
always @(posedge clk) begin
    test_signal <= pattern_gen[3];
end
endmodule
```

#### Experiment 4.3: Advanced Logic Analysis
**Aufgabe:** Implementieren Sie ein SPI-Interface und analysieren Sie das Protokoll

**SPI Master (FPGA):**
```verilog
module spi_master(
    input clk,
    input start,
    input [7:0] data_out,
    output reg sclk,
    output reg mosi,
    output reg cs_n,
    output reg [7:0] data_in,
    output reg done
);

reg [3:0] bit_count;
reg [7:0] shift_reg;
reg active;

always @(posedge clk) begin
    if (start && !active) begin
        active <= 1;
        cs_n <= 0;
        bit_count <= 0;
        shift_reg <= data_out;
        done <= 0;
    end else if (active) begin
        sclk <= ~sclk;
        if (sclk) begin  // Rising edge
            mosi <= shift_reg[7];
            shift_reg <= {shift_reg[6:0], 1'b0};
        end else begin   // Falling edge  
            bit_count <= bit_count + 1;
            if (bit_count == 7) begin
                active <= 0;
                cs_n <= 1;
                done <= 1;
            end
        end
    end
end
endmodule
```

**Logic Analyzer Protocol Decode:**
1. **Konfiguration in PulseView:**
   - CH0: SCLK
   - CH1: MOSI
   - CH2: CS_N
2. **Protocol Decoder hinzufügen:** SPI
3. **Parameter:** CPOL=0, CPHA=0, MSB first
4. **Dekodierte Daten** in separater Spur anzeigen

### 📖 Weiterführende Ressourcen

#### Messgeräte und Tools
- **[Saleae Logic Analyzers](https://www.saleae.com/)** - Professional Logic Analysis
- **[PulseView/Sigrok](https://sigrok.org/)** - Open Source Logic Analysis
- **[OpenOCD](http://openocd.org/)** - Open On-Chip Debugger
- **[Bus Pirate](http://dangerousprototypes.com/docs/Bus_Pirate)** - Universal Bus Interface

#### Oscilloscope Resources
- **"Oscilloscope Basics"** - Tektronix Tutorial Series
- **"Digital vs. Analog Scopes"** - EEVBlog
- **"Probing Techniques"** - Keysight Application Notes

#### JTAG und Debugging
- **[JTAG Explained](https://www.fpga4fun.com/JTAG.html)** - FPGA4Fun Tutorial
- **[Boundary Scan Tutorial](https://www.asset-intertech.com/support/boundary-scan-tutorial)** - ASSET Intertech
- **[OpenOCD User Guide](http://openocd.org/doc/html/index.html)**

#### Signal Integrity
- **"High-Speed Digital Design"** - Howard Johnson
- **[Altium Signal Integrity](https://www.altium.com/documentation/altium-designer/signal-integrity-analysis)** - Design Guidelines
- **"SI-PI-EMI Design"** - Eric Bogatin

### 🧪 Troubleshooting

#### Messgeräte-Probleme

**Problem:** Logic Analyzer zeigt keine Signale
- **Check:** Ground-Verbindung zwischen LA und Target
- **Check:** Voltage Level (3.3V vs. 5V Logic)
- **Check:** Sample Rate vs. Signal Frequency
- **Check:** Probe-Kapazität (high-frequency signals)

**Problem:** Oszilloskop zeigt verrauschte Signale
- **Solution:** Bessere Probes verwenden (10:1 statt 1:1)
- **Solution:** Kürzere Ground-Leads
- **Solution:** Bandwidth Limiting aktivieren
- **Solution:** Averaging/Filtering

**Problem:** Multimeter zeigt falsche Werte
- **Check:** Kalibrierung (CAL-Funktion)
- **Check:** Richtiger Messbereich gewählt
- **Check:** Probe-Kontakt (Oxidation, Cold Solder)
- **Check:** AC/DC Setting

#### FPGA-spezifische Debug-Probleme

**Problem:** JTAG erkennt FPGA nicht
- **Power:** Alle Supply Rails korrekt?
- **Clock:** Clock-Signal am FPGA vorhanden?
- **Reset:** Reset-Pin nicht dauerhaft aktiv?
- **Connection:** JTAG-Kabel richtig verbunden?

**Problem:** Design funktioniert in Simulation, aber nicht auf Hardware
- **Clock Domain:** Multiple Clocks richtig synchronisiert?
- **Reset:** Asynchroner Reset korrekt implementiert?
- **I/O Standards:** Pin-Voltage-Levels richtig?
- **Timing:** Setup/Hold Violations im Timing Report?

### ✅ Lernkontrolle

**Messtechnik-Grundlagen:**

1. **Multimeter:** Wie messen Sie den Stromverbrauch eines FPGA-Boards?

2. **Logic Analyzer:** Welche minimale Sample-Rate benötigen Sie für ein 10 MHz Signal?

3. **JTAG:** Welche 4 Signale gehören zum Standard-JTAG-Interface?

**Praktische Anwendung:**

4. **Debugging:** Ein Button funktioniert nicht - welche Messungen führen Sie durch?

5. **Signal Quality:** Wie würden Sie Clock-Jitter messen?

6. **Protocol Analysis:** Wie dekodieren Sie SPI-Kommunikation mit einem Logic Analyzer?

**Lösungen:**
1. Multimeter in Serie mit Power Supply schalten (Amperemeter-Funktion)
2. Minimum 20 MS/s (Nyquist), besser 100 MS/s für saubere Darstellung
3. TCK, TMS, TDI, TDO (+ optional TRST)
4. 1) Spannung am Button-Pin messen, 2) Kontinuität prüfen, 3) Pull-up vorhanden?
5. Oszilloskop mit Jitter-Messfunktion oder Zeit-Statistik über viele Zyklen
6. CH0=SCLK, CH1=MOSI, CH2=CS, SPI-Protokoll-Decoder in PulseView aktivieren

### 🎯 Nächste Schritte

**Vorbereitung für Tag 5:**
- Installieren Sie **EDA Playground** Account (kostenlos)
- Lesen Sie über **Verilog vs. VHDL** (Wikipedia)
- **Optional:** Installieren Sie **Icarus Verilog** lokal

**Hardware-Setup verbessern:**
- Logic Analyzer mit ULX3S permanent verdrahten
- Test-Points für häufige Messungen markieren
- Breadboard für experimentelle Schaltungen aufbauen

**Vertiefung:**
- Experimentieren Sie mit verschiedenen **Trigger-Bedingungen**
- Messen Sie **Power-Consumption** bei verschiedenen FPGA-Aktivitäten
- Testen Sie **EMI-Emission** bei verschiedenen Clock-Frequenzen

---
**Zeit-Aufwand:** 4-5 Stunden | **Schwierigkeit:** ⭐⭐⭐⭐☆ | **Hardware:** 80%

*💡 Tipp: Gute Messtechnik ist essentiell für FPGA-Debugging - investieren Sie Zeit in das Verstehen Ihrer Tools!*