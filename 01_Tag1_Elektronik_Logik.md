# Tag 1: Elektronik & Logik
## Grundlagen der Elektronik und digitalen Logik

### 🎯 Lernziele
Nach diesem Tag können Sie:
- Grundlegende elektronische Konzepte erklären (Ohm'sches Gesetz, Spannung, Strom)
- Digitale Logikgatter verstehen und anwenden
- Einfache Schaltungen simulieren und analysieren
- Truth Tables erstellen und interpretieren

### 📚 Theoretische Grundlagen

#### Elektronische Grundlagen

**Ohm'sches Gesetz**
Das fundamentale Gesetz der Elektronik beschreibt den Zusammenhang zwischen Spannung (U), Strom (I) und Widerstand (R):

```
U = I × R
I = U / R  
R = U / I
```

**Praktische Anwendung:**
- LED benötigt 20mA bei 2V Forward Voltage
- Versorgung: 5V
- Benötigter Vorwiderstand: R = (5V - 2V) / 0.02A = 150Ω

#### Digitale Logik

**Logische Zustände**
- **HIGH (1)**: typisch 3.3V oder 5V
- **LOW (0)**: typisch 0V (Ground)
- **Undefined**: Zwischenbereiche (vermeiden!)

**Grundlegende Logikgatter**

| Gatter | Symbol | Funktion | Truth Table |
|--------|--------|----------|-------------|
| AND | &amp; | Y = A ∧ B | 00→0, 01→0, 10→0, 11→1 |
| OR | ≥1 | Y = A ∨ B | 00→0, 01→1, 10→1, 11→1 |
| NOT | 1 | Y = ¬A | 0→1, 1→0 |
| NAND | &amp;̃ | Y = ¬(A ∧ B) | 00→1, 01→1, 10→1, 11→0 |
| NOR | ≥1̃ | Y = ¬(A ∨ B) | 00→1, 01→0, 10→0, 11→0 |
| XOR | =1 | Y = A ⊕ B | 00→0, 01→1, 10→1, 11→0 |

### 🔧 Praktische Übungen

#### Übung 1.1: LED-Schaltung berechnen
**Aufgabe:** Berechnen Sie den Vorwiderstand für verschiedene LEDs

**Gegeben:**
- Rote LED: Vf = 2.0V, If = 20mA
- Blaue LED: Vf = 3.2V, If = 20mA  
- Weiße LED: Vf = 3.4V, If = 25mA
- Versorgungsspannung: 5V

**Lösung:**
```
Rote LED:   R = (5V - 2.0V) / 0.02A = 150Ω
Blaue LED:  R = (5V - 3.2V) / 0.02A = 90Ω
Weiße LED:  R = (5V - 3.4V) / 0.025A = 64Ω
```

#### Übung 1.2: Falstad Circuit Simulator
**Tool:** [Falstad Circuit Simulator](https://www.falstad.com/circuit/)

**Schritt-für-Schritt Anleitung:**

1. **Öffnen Sie Falstad im Browser**
2. **Erstellen Sie eine einfache LED-Schaltung:**
   - Voltage Source (DC): 5V
   - Resistor: 220Ω  
   - LED (rot)
   - Ground
3. **Verbinden Sie die Komponenten in Serie**
4. **Starten Sie die Simulation** (Schalter rechts oben)
5. **Messen Sie Spannung und Strom:**
   - Rechtsklick auf LED → "Show Voltage"
   - Rechtsklick auf Widerstand → "Show Current"

**Erwartete Ergebnisse:**
- LED-Spannung: ~2V
- Strom: ~14mA
- Widerstandsspannung: ~3V

#### Übung 1.3: AND-Gatter Simulation
**Aufgabe:** Erstellen Sie ein AND-Gatter mit zwei Schaltern und einer LED

**Falstad-Implementierung:**
1. **Komponenten hinzufügen:**
   - 2x Logic Input (Schalter)
   - 1x AND Gate
   - 1x LED
   - 1x Resistor (220Ω)
   - 1x Ground
   - 1x 5V Supply

2. **Schaltplan erstellen:**
```
Switch A ─┐
          │
          AND ─── R (220Ω) ─── LED ─── GND
          │
Switch B ─┘
```

3. **Truth Table testen:**
   - A=0, B=0 → LED aus
   - A=0, B=1 → LED aus  
   - A=1, B=0 → LED aus
   - A=1, B=1 → LED an

#### Übung 1.4: Oszilloskop-Messung
**Aufgabe:** Nutzen Sie das Scope-Tool in Falstad

1. **Erstellen Sie eine Rechteckschaltung:**
   - Clock Source (1kHz)
   - LED mit Widerstand
2. **Scope hinzufügen:**
   - Rechtsklick auf Draht → "Add Scope"
3. **Beobachten Sie:**
   - Rechtecksignal am Clock
   - LED-Spannung (sollte Rechteck folgen)
   - Verzögerungen und Flanken

### 🔬 Vertiefende Experimente

#### Experiment 1.1: Komplexere Logik
Erstellen Sie eine **2-Bit Adder** Schaltung:

**Komponenten:**
- 4x Logic Input (A1, A0, B1, B0)
- 2x Full Adder (oder mit XOR/AND gates aufbauen)
- 3x LED für Ausgabe (S1, S0, Carry)

**Truth Table (vereinfacht für 1-Bit):**
```
A | B | Cin | Sum | Cout
--|---|-----|-----|-----
0 | 0 |  0  |  0  |  0
0 | 1 |  0  |  1  |  0  
1 | 0 |  0  |  1  |  0
1 | 1 |  0  |  0  |  1
0 | 0 |  1  |  1  |  0
0 | 1 |  1  |  0  |  1
1 | 0 |  1  |  0  |  1
1 | 1 |  1  |  1  |  1
```

#### Experiment 1.2: Timing-Analyse
**Aufgabe:** Messen Sie Gatter-Verzögerungen

1. **Kette von NOT-Gattern erstellen** (5-10 Stück)
2. **Clock-Signal** (10MHz) an den Eingang
3. **Scope an Eingang und Ausgang**
4. **Messen Sie die Gesamtverzögerung**

**Erwartung:** Jedes Gatter hat ~1-10ns Verzögerung

### 📖 Weiterführende Ressourcen

#### Videos (YouTube)
- **"Ohm's Law explained"** - EEVBlog
- **"Digital Logic Gates"** - Khan Academy  
- **"Circuit Analysis with Falstad"** - Ben Eater
- **"Electronics Basics"** - GreatScott!

#### Websites und Tutorials
- **[All About Circuits](https://www.allaboutcircuits.com/textbook/digital/)** - Digitale Logik Lehrbuch
- **[fpga4fun.com](http://fpga4fun.com/Logic.html)** - Logic Gates Tutorial
- **[Electronics Tutorials](https://www.electronics-tutorials.ws/logic/logic_1.html)** - Logic Gates

#### Datenblätter und Standards
- **[Texas Instruments CMOS Logic Guide](https://www.ti.com/lit/sg/scyd013d/scyd013d.pdf)**
- **[74HC Series Logic Gates](https://assets.nexperia.com/documents/data-sheet/74HC_HCT00.pdf)**
- **[LED Forward Voltage Reference](https://www.digikey.com/en/maker/projects/all-about-leds/a7a44d2c9b7e4e999b3ff5f8863d63dd)**

### 🧪 Troubleshooting

#### Häufige Probleme

**Problem:** LED leuchtet nicht
- **Lösung:** Polung prüfen (Anode an +, Kathode an -)
- **Lösung:** Vorwiderstand korrekt berechnet?
- **Lösung:** Versorgungsspannung ausreichend?

**Problem:** Falstad Simulation läuft nicht
- **Lösung:** Browser-Kompatibilität (Chrome/Firefox empfohlen)
- **Lösung:** JavaScript aktiviert?
- **Lösung:** Komponenten korrekt verbunden?

**Problem:** Logikgatter funktioniert nicht wie erwartet
- **Lösung:** Truth Table nochmals prüfen
- **Lösung:** Input-Pegel korrekt (HIGH/LOW)?
- **Lösung:** Ausgangslast zu hoch?

### ✅ Lernkontrolle

Nach Abschluss dieses Tages sollten Sie folgende Fragen beantworten können:

1. **Berechnung:** Eine grüne LED (Vf=2.2V, If=15mA) soll an 3.3V betrieben werden. Welcher Widerstand wird benötigt?

2. **Logik:** Wie lautet die Truth Table für ein NAND-Gatter mit 3 Eingängen?

3. **Schaltung:** Zeichnen Sie eine Schaltung, die nur dann eine LED anschaltet, wenn genau einer von zwei Schaltern betätigt ist (XOR).

4. **Simulation:** Wie würden Sie in Falstad die Verzögerung eines Logikgatters messen?

**Lösungen:**
1. R = (3.3V - 2.2V) / 0.015A = 73Ω (nächster Standardwert: 75Ω)
2. NAND-3: Ausgang ist LOW nur wenn alle 3 Eingänge HIGH sind (111→0, alle anderen→1)
3. XOR-Gatter mit zwei Eingängen, LED am Ausgang
4. Scope an Ein- und Ausgang, Zeitdifferenz zwischen Flanken messen

### 🎯 Nächste Schritte

**Vorbereitung für Tag 2:**
- Installieren Sie [Tinkercad](https://tinkercad.com) (kostenloser Account)
- Lesen Sie über **Flip-Flops** (Wikipedia Artikel)
- Optionally: Bestellen Sie Breadboard und LEDs für physische Experimente

**Mögliche Projekte:**
- Bauen Sie einen **Traffic Light Controller** (3 LEDs, Timer-basiert)
- Erstellen Sie einen **Binary Counter Display** (4 LEDs zeigen 0-15)
- Experimentieren Sie mit **PWM** für LED-Helligkeit

---
**Zeit-Aufwand:** 3-4 Stunden | **Schwierigkeit:** ⭐⭐☆☆☆ | **Praktisch:** 70%

*💡 Tipp: Machen Sie Screenshots Ihrer Falstad-Schaltungen für spätere Referenz!*