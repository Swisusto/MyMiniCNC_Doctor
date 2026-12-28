# MyMiniCNC Doctor

**Your CNC, under control. | La tua CNC, sotto controllo.**

![Free](https://img.shields.io/badge/Price-100%25%20Free-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Firmware](https://img.shields.io/badge/Firmware-FluidNC-orange)
![Languages](https://img.shields.io/badge/Languages-IT%20%7C%20EN-blue)

[**Download Doctor**](https://github.com/Swisusto/MyMiniCNC_Doctor/releases/latest) · [English website](https://myminicnc.it/doctor-en.php) · [Sito italiano](https://myminicnc.it/doctor.php)

![MyMiniCNC Doctor — real FluidNC configuration diagnostics](screenshots/diagnostics.webp)

*Actual application screenshot from the ESP32-S3 test. | Schermata reale dell'applicazione durante il test ESP32-S3.*

## 🇬🇧 English

MyMiniCNC Doctor is a free Windows application for diagnostics, configuration, calibration and maintenance of CNC machines running FluidNC. It brings the controller information, configuration analysis and technical documentation together in one workspace for hobbyists and machine builders.

### Tested with real hardware

On 28 December 2026, Doctor successfully connected to the MyMiniCNC ESP32-S3 running **FluidNC v4.1.1**. The application read the controller configuration and startup information, analysed the YAML file and created a local backup. The diagnostic report found **0 errors, 0 warnings, 7 suggestions and 2 informational findings** in the tested configuration.

The controller connection is read-only. Doctor does not command machine movements, homing, spindle operation or alarm unlocking, and does not write configuration changes to the controller. The configuration editor works on a copy that can be exported for manual review and installation.

### Main features

| Module | Description |
|---|---|
| Machine dashboard | Centralised machine information and status |
| Connection | Read controller status, identification and configuration |
| Diagnostics | Review YAML configuration findings and suggestions |
| FluidNC Editor | Edit a configuration copy, inspect YAML, compare changes and view GPIO assignments |
| Calibration | Axis measurements and calibration calculations |
| Electronics | Electronic configuration and troubleshooting tools |
| Performance | Review speeds, acceleration and requested step frequencies; prepare test plans |
| G-code Doctor | CNC program analysis with 2D and 3D toolpath previews |
| Benchmark | Machine performance evaluation |
| Maintenance | Preventive maintenance management |
| Backup | Local configuration backup and export |
| PDF Reports | Technical diagnostic documentation |
| Machine Management | Machine information and activity records |
| Demo Mode | Explore the software without connecting a CNC |

**All features are free.** No paid unlocks, licences or subscriptions.

## 🇮🇹 Italiano

MyMiniCNC Doctor è un'applicazione gratuita per Windows dedicata alla diagnostica, alla configurazione, alla calibrazione e alla manutenzione delle CNC con firmware FluidNC. Offre un ambiente tecnico unico per hobbisti, maker e costruttori di macchine CNC.

### Test su hardware reale

Il 28 dicembre 2026 Doctor si è collegato con successo all'ESP32-S3 di MyMiniCNC con **FluidNC v4.1.1**. Ha letto la configurazione e le informazioni di avvio, analizzato il file YAML e creato un backup locale. La configurazione provata ha restituito **0 errori, 0 avvisi, 7 suggerimenti e 2 informazioni**.

La connessione è in sola lettura. Doctor non comanda movimenti, homing, mandrino o sblocco degli allarmi e non scrive modifiche sul controller. L'editor lavora su una copia da esportare e verificare prima di un'eventuale installazione manuale.

### Funzionalità principali

| Modulo | Descrizione |
|---|---|
| Riepilogo | Informazioni e stato della macchina |
| Connessione | Lettura dello stato, identificazione e configurazione del controller |
| Diagnostica | Analisi YAML, segnalazioni e suggerimenti |
| Editor FluidNC | Modifica di una copia, YAML, confronto e mappa GPIO |
| Calibrazione | Misure degli assi e calcoli di calibrazione |
| Elettronica | Strumenti per la configurazione e il controllo dell'elettronica |
| Prestazioni | Velocità, accelerazioni, impulsi richiesti e piani di prova |
| G-code Doctor | Analisi dei programmi CNC con anteprime dei percorsi 2D e 3D |
| Benchmark | Valutazione delle prestazioni macchina |
| Manutenzione | Organizzazione dei controlli preventivi |
| Backup | Copie ed esportazione locale delle configurazioni |
| Report PDF | Documentazione tecnica della diagnostica |
| Gestione macchina | Dati tecnici e storico attività |
| Modalità demo | Esplora il programma senza collegare una CNC |

**Tutte le funzioni sono gratuite.** Nessuna licenza a pagamento o abbonamento.

## Real screenshots | Schermate del test reale

Click an image to open it at full resolution. | Clicca su un'immagine per aprirla a dimensione originale.

### FluidNC configuration editor | Editor configurazione FluidNC

[![FluidNC parameters and visual configuration editor](screenshots/editor.webp)](screenshots/editor.webp)

Prepare configuration changes on a separate copy. | Prepara le modifiche su una copia separata.

### ESP32-S3 GPIO map | Mappa GPIO ESP32-S3

[![ESP32-S3 GPIO assignments](screenshots/gpio.webp)](screenshots/gpio.webp)

Inspect GPIO assignments and warnings in the YAML file. | Consulta le assegnazioni dei pin e le avvertenze del file YAML.

### G-code Doctor · 2D / 3D

[![G-code Doctor 3D toolpath preview during a dry-run program analysis](screenshots/gcode.webp)](screenshots/gcode.webp)

Inspect program geometry, rapid movements, feed rates and estimated minimum duration. | Esamina geometria, movimenti rapidi, avanzamenti e tempo minimo stimato.

### Axis performance | Prestazioni degli assi

[![FluidNC axis speed and acceleration analysis](screenshots/performance.webp)](screenshots/performance.webp)

Review configured speeds, acceleration and step-pulse requirements. | Consulta velocità, accelerazioni e frequenze di impulso richieste.

### Configuration backups | Backup delle configurazioni

[![Local backup of the configuration read from the real controller](screenshots/backup.webp)](screenshots/backup.webp)

Keep a local record of controller configuration copies. | Conserva lo storico locale delle copie di configurazione.

## Download & documentation | Download e documentazione

- **Windows:** [MyMiniCNC Doctor ZIP](https://github.com/Swisusto/MyMiniCNC_Doctor/releases/latest/download/MyMiniCNC.Doctor.zip)
- **English manual:** [Manual-EN.html](https://github.com/Swisusto/MyMiniCNC_Doctor/releases/latest/download/Manual-EN.html)
- **Manuale italiano:** [Manuale-IT.html](https://github.com/Swisusto/MyMiniCNC_Doctor/releases/latest/download/Manuale-IT.html)
- [Releases and version information | Versioni e aggiornamenti](https://github.com/Swisusto/MyMiniCNC_Doctor/releases)

The available release is currently a release candidate (`v1.0.0-rc.1`). | La versione attualmente disponibile è una release candidate (`v1.0.0-rc.1`).

## Safety | Sicurezza

Configuration and G-code analysis are assistance tools, not certification of safe wiring, mechanics or machining. Verify every suggestion and inspect the real machine. G-code analysis does not guarantee that a toolpath is collision-free.

L'analisi della configurazione e del G-code è uno strumento di supporto, non una certificazione di sicurezza del cablaggio, della meccanica o della lavorazione. Verifica ogni suggerimento e controlla la macchina reale. L'analisi del G-code non garantisce l'assenza di collisioni.

## Feedback & community | Community e feedback

Feedback from FluidNC users is welcome! | Sono benvenuti i suggerimenti degli utenti FluidNC!

[MyMiniCNC website](https://myminicnc.it/) · [GitHub Issues](https://github.com/Swisusto/MyMiniCNC_Doctor/issues) · [FluidNC project](https://github.com/bdring/FluidNC)
