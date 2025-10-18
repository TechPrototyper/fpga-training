# TRS-80 Model III FPGA Training auf ULX3S (Lattice ECP5)
## Umfassendes Selbstlern-Programm für FPGA-Entwicklung

### Über dieses Training

Dieses umfassende 14-Tage Training führt Sie von den elektronischen Grundlagen bis zur Implementation eines TRS-80 Model III Systems auf dem ULX3S FPGA-Board. Das Training ist modular aufgebaut und ermöglicht sowohl lineares Durcharbeiten als auch gezieltes Vertiefen einzelner Bereiche.

### Zielgruppe
- Einsteiger in die FPGA-Entwicklung
- Elektronik-Enthusiasten mit Grundkenntnissen
- Retro-Computing-Interessierte
- Hobby-Entwickler und Studierende

### Voraussetzungen
- Grundlegendes Verständnis digitaler Logik
- Bereitschaft zu praktischen Experimenten
- ULX3S Board (empfohlen) oder vergleichbares ECP5-Board
- Computer mit Linux/macOS/Windows für Toolchain

### Hardware-Anforderungen
- **ULX3S Board** (Lattice ECP5-85F)
- **Multimeter** für Messungen
- **Breadboard und Jumper-Kabel**
- **LEDs und Widerstände** (220Ω - 1kΩ)
- **Logic Analyzer** (optional, z.B. Saleae Logic oder Bus Pirate)
- **Oscilloscope** (optional, für erweiterte Messungen)

### Software-Anforderungen
- **Yosys** (Synthese)
- **nextpnr** (Place & Route)
- **openFPGALoader** (Programming)
- **GTKWave** (Waveform Viewer)
- **Icarus Verilog** oder **GHDL** (Simulation)
- **Text Editor** (VS Code, Vim, etc.)

## Training-Struktur

### Phase 1: Elektronik- und Hardware-Grundlagen (Tag 1-4)
Fundamentale Kenntnisse in Elektronik, digitaler Logik und FPGA-Grundlagen.

- **[Tag 1](01_Tag1_Elektronik_Logik.md)** - Elektronik & Logik
- **[Tag 2](02_Tag2_Digitale_Systeme_Busse.md)** - Digitale Systeme & Busse  
- **[Tag 3](03_Tag3_FPGAs_im_System.md)** - FPGAs im System
- **[Tag 4](04_Tag4_Messtechnik_FPGA.md)** - Messtechnik für FPGA

### Phase 2: HDL & Toolchain (Tag 5-8)
Einführung in Hardware Description Languages und die Open-Source FPGA-Toolchain.

- **[Tag 5](05_Tag5_VHDL_Verilog_Grundlagen.md)** - VHDL/Verilog Grundlagen
- **[Tag 6](06_Tag6_Simulation.md)** - Simulation und Testbenches
- **[Tag 6b](06b_Tag6_Waveform_Analyse.md)** - Waveform-Analyse mit GTKWave
- **[Tag 7](07_Tag7_ULX3S_Toolchain.md)** - ULX3S Toolchain Setup
- **[Tag 8](08_Tag8_LED_Blinker_Projekt.md)** - Erstes FPGA-Projekt: LED-Blinker

### Phase 3: Board & TRS-80 Bezug (Tag 9-12)
Vertiefung der ULX3S-Hardware und Vorbereitung für TRS-80 Implementation.

- **[Tag 9](09_Tag9_ULX3S_Hardware.md)** - ULX3S Hardware verstehen
- **[Tag 10](10_Tag10_GPIO_Peripherie.md)** - GPIO & Peripherie
- **[Tag 11](11_Tag11_Takt_Zaehler.md)** - Takt-/Zählerarchitektur
- **[Tag 12](12_Tag12_Speicher_FPGA.md)** - Speicher im FPGA

### Phase 4: TRS-80 Computer-System (Tag 13-14)
Die Königsdisziplin: Ein vollständiges TRS-80 Model III System implementieren.

- **[Tag 13-14](13-14_Phase4_TRS80_Computer_System.md)** - Vollständiges TRS-80 System

### Phase 5: Professionelle Erweiterungen (Tag 15+)
Moderne Entwicklungstools und Erweiterungen für den FPGA TRS-80.

- **[Tag 15a](15a_TRS-IO_Integration.md)** - TRS-IO Integration (Netzwerk, FreHD)
- **[Tag 15b](15b_GDB_Debug_Dongle.md)** - GDB Hardware-Debugger
- **[Tag 15c](15c_IDE_Integration.md)** - Moderne IDE Integration

### Zusatzmaterialien
- **[Referenzen und Links](99_Referenzen_Links.md)** - Umfassende Ressourcensammlung
- **[Troubleshooting Guide](98_Troubleshooting.md)** - Häufige Probleme und Lösungen
- **[Community Ressourcen](97_Community_Ressourcen.md)** - Forums, Discord, GitHub

## Lernmethodik

### Tägliche Struktur
Jeder Tag folgt einem bewährten Schema:

1. **Theorie** (30-45 Min): Konzepte und Hintergrundwissen
2. **Praktische Übungen** (60-90 Min): Hands-on Implementation
3. **Vertiefung** (30 Min): Zusätzliche Ressourcen und Experimente
4. **Reflexion** (15 Min): Was gelernt, was unklar geblieben

### Erfolgsmessung
- ✅ **Checklisten** am Ende jedes Kapitels
- 🧪 **Praktische Tests** mit messbaren Ergebnissen  
- 📝 **Mini-Projekte** als Meilensteine
- 🔧 **Troubleshooting-Übungen** für Problemlösungskompetenz

### Flexibilität
Das Training ist so konzipiert, dass Sie:
- **Linear durcharbeiten** können (empfohlen für Einsteiger)
- **Kapitel überspringen** können (bei Vorkenntnissen)
- **Vertiefungen wählen** können (zusätzliche Übungen)
- **Im eigenen Tempo lernen** können

## Erwartete Lernergebnisse

Nach Abschluss des Trainings können Sie:

- ✅ FPGA-Hardware verstehen und messen
- ✅ Verilog/VHDL Code schreiben und simulieren  
- ✅ Die Open-Source FPGA-Toolchain verwenden
- ✅ ULX3S Board programmieren und debuggen
- ✅ Einfache digitale Systeme entwerfen
- ✅ Z80-basierte Retro-Computer verstehen
- ✅ Eigene FPGA-Projekte starten

## Weiterführende Wege

Das Training bereitet Sie vor auf:
- **Komplexere FPGA-Projekte** (CPU-Design, DSP, etc.)
- **Professionelle FPGA-Entwicklung** 
- **Retro-Computing-Projekte** (Andere 8-Bit Computer)
- **Hardware-Software Co-Design**
- **Open-Source FPGA-Community** Beiträge

---

**Viel Erfolg beim Lernen! 🚀**

*Dieses Training ist ein Living Document - Feedback und Verbesserungsvorschläge sind willkommen.*

## Quick Start

Für den schnellen Einstieg:

1. **Hardware besorgen**: ULX3S Board bestellen
2. **Software installieren**: [Tag 7 Toolchain Setup](07_Tag7_ULX3S_Toolchain.md)  
3. **Ersten Test**: [Tag 8 LED-Blinker](08_Tag8_LED_Blinker_Projekt.md)
4. **Bei Problemen**: [Troubleshooting Guide](98_Troubleshooting.md)

---
*Erstellt: September 2025 | Version: 1.0 | Lizenz: Creative Commons CC-BY-SA*