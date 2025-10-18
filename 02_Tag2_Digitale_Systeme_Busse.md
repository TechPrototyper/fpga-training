# Tag 2: Digitale Systeme & Busse
## Flip-Flops, Zähler und Bus-Systeme verstehen

### 🎯 Lernziele
Nach diesem Tag können Sie:
- Flip-Flops und Sequential Logic verstehen
- Zähler und State Machines designen
- Bus-Systeme und deren Protokolle erklären
- TRS-80 Bus-Architektur analysieren

### 📚 Theoretische Grundlagen

#### Sequential Logic - Speicher in digitalen Systemen

**Kombinatorische vs. Sequential Logic**
- **Kombinatorisch:** Ausgang hängt nur von aktuellen Eingängen ab (AND, OR, etc.)
- **Sequential:** Ausgang hängt von Eingängen UND vorherigem Zustand ab (Flip-Flops)

#### Flip-Flops - Die Grundbausteine des Speichers

**SR Flip-Flop (Set-Reset)**
```
   S ───┐
        │ SR-FF ─── Q
   R ───┘        └── Q̄
   
Truth Table:
S | R | Q(n+1) | Aktion
--|---|--------|--------
0 | 0 |  Q(n)  | Hold
0 | 1 |   0    | Reset  
1 | 0 |   1    | Set
1 | 1 |   X    | Forbidden!
```

**D Flip-Flop (Data)**
```
   D ───┐
        │ D-FF ─── Q
  CLK ──┘       └── Q̄
  
- Speichert D-Wert bei CLK-Flanke
- Transparent Latch vs. Edge-triggered
```

**JK Flip-Flop**
```
   J ───┐
        │ JK-FF ─── Q  
   K ───│        └── Q̄
  CLK ──┘

Truth Table:
J | K | Q(n+1) | Aktion
--|---|--------|--------
0 | 0 |  Q(n)  | Hold
0 | 1 |   0    | Reset
1 | 0 |   1    | Set  
1 | 1 | Q̄(n)   | Toggle
```

#### Zähler (Counter)

**Binärer Up-Counter**
```
Verilog Beispiel:
always @(posedge clk) begin
    if (reset)
        count <= 0;
    else
        count <= count + 1;
end
```

**Zählzyklen:**
```
4-Bit Counter: 0000 → 0001 → 0010 → ... → 1111 → 0000
```

#### Bus-Systeme

**Bus-Konzept:**
Ein Bus ist eine Sammlung von Leitungen zur Datenübertragung zwischen Komponenten.

**Bus-Typen:**
- **Address Bus:** Spezifiziert Speicheradresse (A0-A15 für 64kB)
- **Data Bus:** Überträgt Daten (D0-D7 für 8-Bit System)  
- **Control Bus:** Steuersignale (RD̄, WR̄, IORQ̄, MREQ̄)

**TRS-80 Model III Bus-Architektur**
```
Z80 CPU ←→ System Bus ←→ [RAM] [ROM] [I/O] [Video]
             ↑
      Expansion Bus (50-pin)
```

**TRS-80 Expansion Bus Signals:**
| Pin | Signal | Beschreibung |
|-----|--------|--------------|
| 1-8 | D0-D7 | Data Bus |
| 9-24 | A0-A15 | Address Bus |
| 25 | /RD | Read Enable |
| 26 | /WR | Write Enable |
| 27 | /MREQ | Memory Request |
| 28 | /IORQ | I/O Request |
| 29 | CLK | System Clock |
| 30 | /RESET | System Reset |

### 🔧 Praktische Übungen

#### Übung 2.1: SR Flip-Flop in Falstad
**Aufgabe:** Bauen Sie ein SR Flip-Flop mit NAND-Gattern

**Schaltplan:**
```
S ──┐     ┌── Q
    │  ×  │
    └─NOR─┘
      │ ╱│ 
      │╱ │
    ┌─NOR─┘
    │  ×
R ──┘     └── Q̄
```

**Falstad Implementierung:**
1. **2x NOR Gates** platzieren
2. **Cross-couple** die Ausgänge zu den Eingängen
3. **S und R Inputs** hinzufügen (Logic Input)
4. **LEDs** an Q und Q̄
5. **Testen Sie alle Kombinationen** aus der Truth Table

**Beobachtungen:**
- **Bistable:** Zwei stabile Zustände
- **Memory Effect:** Zustand bleibt bei S=R=0 erhalten
- **Race Condition:** bei S=R=1 vermeiden!

#### Übung 2.2: 4-Bit Binary Counter
**Aufgabe:** Erstellen Sie einen 4-Bit Zähler mit T-Flip-Flops

**Komponenten in Falstad:**
- **Clock Source** (1Hz für langsame Beobachtung)
- **4x T-Flip-Flops** (oder JK mit J=K=1)
- **4x LEDs** für Bit-Anzeige
- **Reset-Button**

**Verbindungen:**
```
CLK ─── T-FF₀ ─┬─ Q₀ (LED)
              └─ T-FF₁ ─┬─ Q₁ (LED)  
                       └─ T-FF₂ ─┬─ Q₂ (LED)
                                └─ T-FF₃ ─── Q₃ (LED)
```

**Erwartetes Verhalten:**
```
Takt | Q₃ Q₂ Q₁ Q₀ | Dezimal
-----|-------------|--------
  0  |  0  0  0  0 |   0
  1  |  0  0  0  1 |   1
  2  |  0  0  1  0 |   2
  3  |  0  0  1  1 |   3
  4  |  0  1  0  0 |   4
  ... |   ...      |  ...
 15  |  1  1  1  1 |  15
 16  |  0  0  0  0 |   0 (Overflow)
```

#### Übung 2.3: TRS-80 Bus Simulation
**Aufgabe:** Simulieren Sie einen vereinfachten TRS-80 Memory Read Cycle

**Falstad Setup:**
1. **Address Bus:** 8x Logic Input (A0-A7)
2. **Data Bus:** 8x Logic Output mit tri-state
3. **Control Signals:**
   - /MREQ (Memory Request)
   - /RD (Read Enable)  
   - CLK (System Clock)
4. **Simple Memory:** ROM mit 256 Bytes

**Memory Read Timing:**
```
Timing Diagram:
CLK   ┌─┐ ┌─┐ ┌─┐ ┌─┐
      │ │ │ │ │ │ │ │
      └─┘ └─┘ └─┘ └─┘

ADDR  ──X valid addr X──

/MREQ ────┐       ┌─────
          └───────┘

/RD   ────┐   ┌───────── 
          └───┘

DATA  ─────────X valid X─
```

**Schritt-für-Schritt:**
1. **T1:** Address auf Bus ausgeben
2. **T2:** /MREQ aktiv (LOW)
3. **T3:** /RD aktiv (LOW), Memory antwortet
4. **T4:** Daten von Bus lesen, Signale deaktivieren

#### Übung 2.4: State Machine Design
**Aufgabe:** Entwerfen Sie eine einfache Ampel-Steuerung

**Zustände:**
- **S0:** Rot (30 Takte)
- **S1:** Rot+Gelb (5 Takte)  
- **S2:** Grün (25 Takte)
- **S3:** Gelb (5 Takte)

**State Diagram:**
```
     S0 (Rot)
     /30 ticks
        ↓
   S1 (Rot+Gelb)
     /5 ticks  
        ↓
    S2 (Grün)
    /25 ticks
        ↓
    S3 (Gelb)
    /5 ticks
        ↓
      [loop]
```

**Falstad Implementation:**
- **Counter** für Takt-Zählung
- **2-Bit State Register** (4 Zustände)
- **Decoder** für LED-Ausgänge
- **Kombinatorial Logic** für Next State

### 🔬 Vertiefende Experimente

#### Experiment 2.1: Asynchroner vs. Synchroner Counter
**Vergleichen Sie:**

**Asynchroner (Ripple) Counter:**
- Jedes FF triggert das nächste
- Propagation Delay summiert sich
- Einfacher Aufbau, aber langsamer

**Synchroner Counter:**
- Alle FFs werden vom gleichen CLK getriggert
- Parallel Logic für Next State
- Schneller, aber komplexer

**Messaufgabe:**
- Messen Sie Propagation Delay bei 4-Bit Ripple Counter
- Vergleichen Sie mit synchroner Version

#### Experiment 2.2: Bus Arbitration
**Scenario:** Mehrere Master wollen auf Bus zugreifen

**Implementierung:**
1. **3x Bus Master** (simuliert durch Logic Inputs)
2. **Priority Encoder** für Arbitration
3. **Bus Grant Signals**
4. **Shared Address/Data Bus** mit Tri-State

**Protokoll:**
```
Master 1: Bus Request → Wait for Grant → Use Bus → Release
Master 2: Bus Request → Wait (lower priority) → Use Bus → Release
Master 3: Bus Request → Wait (lowest priority) → Use Bus → Release
```

#### Experiment 2.3: Memory Mapped I/O
**TRS-80 I/O-Mapping:**
- **0x3800-0x3BFF:** Video RAM
- **0x3C00-0x3FFF:** Keyboard/Printer
- **0x4000-0x7FFF:** ROM BASIC
- **0x8000-0xFFFF:** User RAM

**Simulation:**
1. **Address Decoder** für verschiedene Bereiche
2. **Chip Select Logic** (/CS für ROM, RAM, I/O)
3. **Test verschiedene Adressen** und beobachten Sie Aktivierung

### 📖 Weiterführende Ressourcen

#### Videos und Tutorials
- **"Flip-Flops and Sequential Circuits"** - Khan Academy
- **"How do CPUs Read Machine Code?"** - Ben Eater  
- **"Bus Systems in Computer Architecture"** - Computerphile
- **"TRS-80 Architecture Overview"** - Adrian's Digital Basement

#### Websites
- **[fpga4fun.com - Counters](http://fpga4fun.com/Counters.html)**
- **[All About Circuits - Sequential Logic](https://www.allaboutcircuits.com/textbook/digital/chpt-10/introduction-to-sequential-circuits/)**
- **[TRS-80 Technical Reference](http://www.trs-80.org/model-iii-technical/)**

#### Dokumentation
- **[Z80 CPU User Manual](http://www.zilog.com/docs/z80/um0080.pdf)**
- **[TRS-80 Model III Service Manual](http://www.classiccmp.org/dunfield/trs80/m3svc.pdf)**
- **[Bus Interface Standards](https://en.wikipedia.org/wiki/Bus_(computing))**

#### Open Source Projekte
- **[Big-80 TRS-80 Replica](https://github.com/toptensoftware/big80)**
- **[TRS-IO Interface](https://github.com/apuder/TRS-IO)**
- **[Z80 SoftCore](https://opencores.org/projects/t80)**

### 🧪 Troubleshooting

#### State Machine Probleme
**Problem:** State Machine "hängt" in einem Zustand
- **Debug:** Überprüfen Sie Next State Logic
- **Debug:** Clock-Signal korrekt?
- **Solution:** Reset-State definieren

**Problem:** Counter zählt nicht korrekt
- **Check:** Clock-Flanke (positive/negative edge)
- **Check:** Enable/Reset Signale
- **Solution:** Synchroner vs. asynchroner Reset

#### Bus-Timing Probleme
**Problem:** Daten kommen nicht zur richtigen Zeit an
- **Solution:** Setup/Hold Times prüfen
- **Solution:** Propagation Delays berechnen
- **Tool:** Timing-Diagramm zeichnen

**Problem:** Bus Contention (mehrere Treiber aktiv)
- **Critical:** Tri-State Logic korrekt implementiert
- **Solution:** Bus Arbitration Protocol einhalten
- **Debug:** Oszilloskop/Logic Analyzer verwenden

### ✅ Lernkontrolle

**Verständnisfragen:**

1. **Flip-Flops:** Was ist der Unterschied zwischen einem Latch und einem Flip-Flop?

2. **Counter:** Warum ist ein synchroner Counter in der Regel schneller als ein asynchroner?

3. **Bus Systems:** Erklären Sie den Unterschied zwischen Memory-Mapped I/O und Port-Mapped I/O.

4. **Timing:** Was passiert, wenn Setup Time bei einem D-Flip-Flop verletzt wird?

**Praktische Aufgaben:**

5. **Design:** Entwerfen Sie einen 3-Bit Johnson Counter (Ringzähler).

6. **Analysis:** Analysieren Sie das Timing-Diagramm eines TRS-80 Memory Write Cycles.

**Lösungen:**
1. Latch ist transparent (bei Control=1), FF ist edge-triggered
2. Synchron: alle FFs parallel getriggert, Asynchron: Delay akkumuliert sich
3. Memory-mapped: I/O über normale Memory-Adressen, Port-mapped: separate I/O-Adressraum
4. Metastability - unvorhersagbarer Ausgangszustand
5. 3-Bit Johnson: 000→001→011→111→110→100→000
6. T1: Addr valid, T2: /MREQ low, T3: Data valid + /WR low, T4: Signale deaktivieren

### 🎯 Nächste Schritte

**Vorbereitung für Tag 3:**
- Lesen Sie über **FPGA-Architekturen** (LUTs, Flip-Flops, Routing)
- Schauen Sie sich **ULX3S Board Layout** an
- Installieren Sie **Draw.io** für Blockdiagramme

**Mini-Projekt:**
Entwerfen Sie einen **Digital Clock** mit:
- Sekunden/Minuten/Stunden Counter
- 7-Segment Display Decoder
- Alarm-Funktion (Comparator)

---
**Zeit-Aufwand:** 4-5 Stunden | **Schwierigkeit:** ⭐⭐⭐☆☆ | **Praktisch:** 60%

*💡 Tipp: Sequential Logic ist die Basis für alle komplexeren digitalen Systeme - nehmen Sie sich Zeit für das Verständnis!*