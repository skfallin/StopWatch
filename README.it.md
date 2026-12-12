<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Collaboratori][contributors-shield]][contributors-url]
[![Fork][forks-shield]][forks-url]
[![Stelle][stars-shield]][stars-url]
[![Segnalazioni][issues-shield]][issues-url]
[![Licenza MIT][license-shield]][license-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/skfallin/StopWatch">
    <img src="ios/StopWatch/Assets.xcassets/AppIcon.appiconset/AppIcon.png" alt="Logo StopWatch" width="80" height="80">
  </a>

  <h3 align="center">StopWatch</h3>

  <p align="center">
    Firmware della community per M5Stack StopWatch C152, con app Companion nativa per iPhone e integrazioni facoltative con Home Assistant e Spotify.
    <br />
    <a href="docs/SETUP.it.md"><strong>Esplora la documentazione &raquo;</strong></a>
    <br />
    <br />
    <a href="https://github.com/skfallin/StopWatch/issues/new?template=bug_report.md">Segnala un bug</a>
    &middot;
    <a href="https://github.com/skfallin/StopWatch/issues/new?labels=enhancement">Proponi una funzione</a>
    <br />
    <br />
    <a href="README.md">Read in English</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Indice</summary>
  <ol>
    <li>
      <a href="#informazioni-sul-progetto">Informazioni sul progetto</a>
      <ul>
        <li><a href="#tecnologie-utilizzate">Tecnologie utilizzate</a></li>
      </ul>
    </li>
    <li>
      <a href="#per-iniziare">Per iniziare</a>
      <ul>
        <li><a href="#prerequisiti">Prerequisiti</a></li>
        <li><a href="#installazione">Installazione</a></li>
      </ul>
    </li>
    <li><a href="#utilizzo">Utilizzo</a></li>
    <li><a href="#piano-di-sviluppo">Piano di sviluppo</a></li>
    <li><a href="#contribuire">Contribuire</a></li>
    <li><a href="#licenza">Licenza</a></li>
    <li><a href="#contatti">Contatti</a></li>
    <li><a href="#riconoscimenti">Riconoscimenti</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## Informazioni sul progetto

StopWatch è un firmware della community per **M5Stack StopWatch C152** (ESP32-S3), affiancato da un'app Companion nativa in SwiftUI per iPhone e da integrazioni facoltative con Home Assistant e Spotify. Questo repository non è un prodotto ufficiale M5Stack.

La candidata beta pubblica attuale corrisponde al firmware `0.18.0-beta.1`, al Companion `0.9.0` (build 22) e al protocollo BLE `1`. La preparazione del codice sorgente non implica che siano già stati pubblicati binari pronti o un'app firmata.

Le funzioni principali lavorano in locale senza account del progetto né servizi cloud condivisi:

* Quadranti orologio, timer, cronometro, sessioni Focus (Pomodoro) e registrazione di note vocali direttamente sul C152.
* Invio di foto e GIF animate al Badge, scaricamento delle note vocali (via HTTPS con pinning del certificato o BLE) e trascrizione in locale con Apple Speech tramite l'app iPhone.
* Telecomando presentazioni USB (Slide) autonomo, insieme al controllo di puntatore mouse e tastiera (Bridge) dall'iPhone associato.
* Interfacce in inglese e italiano per firmware, portale Wi-Fi locale e Companion; i dispositivi nuovi partono in inglese con fuso UTC, mentre le configurazioni già salvate mantengono italiano e `Europe/Rome`.
* Controllo facoltativo di Home Assistant (MQTT e blueprint) e Spotify usando la propria installazione e le proprie credenziali, tramite Wi-Fi diretto a 2,4 GHz oppure attraverso il ponte remoto su iPhone.

L'unico hardware compatibile è **M5Stack StopWatch C152**. Client Android, distribuzione su App Store o TestFlight e aggiornamenti OTA dal Companion non rientrano in questa beta.

<p align="right">(<a href="#readme-top">torna su</a>)</p>

### Tecnologie utilizzate

* [![ESP32][ESP32-badge]][ESP32-url]
* [![C++][Cpp-badge]][Cpp-url]
* [![PlatformIO][PlatformIO-badge]][PlatformIO-url]
* [![Arduino][Arduino-badge]][Arduino-url]
* [![Swift][Swift-badge]][Swift-url]
* [![SwiftUI][SwiftUI-badge]][SwiftUI-url]
* [![Home Assistant][HomeAssistant-badge]][HomeAssistant-url]
* [![Python][Python-badge]][Python-url]

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- GETTING STARTED -->
## Per iniziare

Prima di sostituire il firmware esporta le note vocali e i contenuti personali. Gli aggiornamenti ordinari conservano la tabella delle partizioni (`partitions.csv`), le impostazioni, le note e il Badge. **Non eseguire `erase` né `uploadfs` durante un aggiornamento ordinario.** La prima installazione sopra un firmware con partizioni diverse richiede una valutazione separata e può cancellare i dati presenti.

Il prototipo di chiave di sicurezza USB FIDO2 è disabilitato nella build normale `stopwatch`. L'ambiente `stopwatch-lab` va selezionato in modo esplicito ed è destinato solo ad account di prova, poiché non protegge dalla lettura della flash e non ha subito verifiche di sicurezza indipendenti. Vedi [limiti del prototipo LAB](docs/SECURITY_KEY.it.md).

### Prerequisiti

* Un M5Stack StopWatch C152 con cavo dati USB.
* Per compilare il firmware (macOS, Linux o Windows): Git, Python 3.11 o successivo con `venv` e `pip`, oltre alla connessione Internet per scaricare le dipendenze bloccate di PlatformIO. Font, dati audio e cataloghi di traduzione generati sono già inclusi nel repository.
* Per i test su host: `clang` e `clang++` con C++17; la suite completa (inclusi i controlli sull'archivio audio e i test Swift) richiede macOS.
* Per l'app Companion iPhone: macOS, Xcode, un Apple Team per la firma e un iPhone con **iOS 17 o successivo**.

### Installazione

1. Clona il repository e prepara l'ambiente virtuale Python:
   ```sh
   git clone https://github.com/skfallin/StopWatch.git
   cd StopWatch
   python3 -m venv .venv
   .venv/bin/python -m pip install -r requirements-dev.txt
   ```
   Su Windows sostituisci `.venv/bin/python` con `.venv\Scripts\python.exe`.

2. Compila il firmware normale (ambiente `stopwatch`, con PIOArduino 55.03.37, M5Unified 0.2.27, M5GFX 0.2.34 e ArduinoJson 7.4.2):
   ```sh
   .venv/bin/python -m platformio run -e stopwatch
   ```

3. Collega il C152 via USB, individua la porta seriale e carica il firmware (sostituendo `YOUR_PORT` con la porta rilevata):
   ```sh
   .venv/bin/python -m platformio device list
   .venv/bin/python -m platformio run -e stopwatch --target upload --upload-port YOUR_PORT
   ```
   Se il caricamento non parte, tieni premuto il tasto di accensione/reset per circa due secondi finché compare il LED verde, rilascia e riprova. Alla prima installazione con memoria non inizializzata, completa l'inizializzazione da `Sistema -> Diagnostica -> Archiviazione / RAM` sul dispositivo.

4. (Facoltativo) Installa o aggiorna il pacchetto sonoro Microclick senza cancellare le registrazioni:
   ```sh
   .venv/bin/python tools/build_sound_installer.py /tmp/stopwatch-sound-installer
   ```
   Esegui il comando di caricamento stampato dallo script, attendi `[audio-store] pronto=1 cache=1` e ricarica il firmware normale `stopwatch`.

5. (Facoltativo) Compila e installa il Companion iPhone aprendo `ios/StopWatch.xcodeproj` in Xcode, selezionando il target `StopWatch` e il tuo Apple Team in Signing & Capabilities (scegli un bundle ID personalizzato se `dev.stopwatch.companion` non è disponibile per il tuo team, mantenendolo invariato agli aggiornamenti successivi), quindi avvia su iPhone. Dettagli completi in [ios/README.it.md](ios/README.it.md).

6. (Facoltativo) Configura Home Assistant e Spotify con il tuo broker MQTT e i blueprint presenti in `home_assistant/blueprints/`. Vedi [home_assistant/README.it.md](home_assistant/README.it.md).

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- USAGE EXAMPLES -->
## Utilizzo

### Configurazione iniziale del dispositivo

1. Sul C152 apri `Sistema -> iPhone` e premi **B** per mostrare il codice di abbinamento a sei cifre (valido 90 secondi), poi completa l'associazione dal Companion iPhone.
2. Nel Companion apri `Impostazioni -> Lingua e fuso orario` per scegliere inglese o italiano e uno dei fusi gestiti dal firmware. In alternativa puoi aprire `Sistema -> Wi-Fi browser` sul C152, scansionare il codice QR per collegarti alla rete temporanea e accedere al portale locale con nome utente `stopwatch` e la password casuale mostrata sullo schermo.
3. Imposta la lingua della trascrizione nelle impostazioni del Companion (`en-US`, `en-GB` o `it-IT`). Lingua del dispositivo, lingua dell'app (che segue iOS), lingua di trascrizione e layout della tastiera USB restano scelte indipendenti.

### Comandi sul dispositivo

Le applicazioni sono divise in tre gruppi nella schermata iniziale: **Casa** (Casa, Spotify), **Tasca** (Note, Badge, Orologio, Focus) e **Strumenti** (Sistema, Bridge, Key, Slide).

* Un tocco sullo schermo, oppure i tasti A e B nella schermata iniziale, permette di spostarsi fra i gruppi e aprire l'app selezionata.
* Lo scorrimento orizzontale cambia gruppo; lo scorrimento verticale ruota la selezione delle app.
* Tenere premuto A torna indietro o annulla; tenere premuti A e B insieme riporta alla schermata iniziale.
* Tenere premuto B e rilasciare registra una nota vocale (attendi `REC` prima di parlare) e la salva al rilascio.
* Scorrere verso il basso dal bordo superiore centrale apre le impostazioni rapide (Non disturbare, luminosità e volume interfaccia).
* In modalità USB Slide (anche senza iPhone), A passa alla diapositiva precedente, B alla successiva e il tocco sullo schermo oscura o ripristina lo schermo.
* In modalità USB Bridge (con iPhone abbinato), un dito muove il puntatore, due dita scorrono la pagina, un tocco con uno o due dita fa clic sinistro o destro e la tastiera del Companion digita usando il layout impostato (US/ABC o Italiano PC).

### Verifiche locali e documentazione

Per eseguire la suite di controllo locale senza scrivere sul dispositivo:

```sh
.venv/bin/python tools/verify.py --firmware
```

| Guida | Contenuto |
|---|---|
| [Installazione e aggiornamenti](docs/SETUP.it.md) | Compilazione, flash, pacchetto audio, configurazione e aggiornamenti |
| [Companion iPhone](ios/README.it.md) | Build Xcode, abbinamento, note vocali, Badge e USB Bridge |
| [Home Assistant e Spotify](home_assistant/README.it.md) | Discovery MQTT, blueprint e ponte remoto tramite iPhone |
| [Navigazione](docs/UI_NAVIGATION.it.md) | Comandi touch e tasti fisici |
| [Controllo USB](docs/USB_CONTROL.it.md) | Puntatore, tastiera e telecomando presentazioni |
| [Architettura](docs/ARCHITECTURE.it.md) | Moduli firmware, archiviazione e trasporti |
| [Sviluppo e verifiche](docs/DEVELOPMENT.it.md) | Verifiche ripetibili in locale e in CI |
| [Stato della beta](docs/STATUS.it.md) | Ambito, esito delle verifiche locali e checklist hardware |
| [Chiave FIDO2 (LAB)](docs/SECURITY_KEY.it.md) | Limiti del prototipo `stopwatch-lab` |
| [Sicurezza](SECURITY.it.md) | Gestione credenziali e segnalazione vulnerabilità |
| [Avvisi di terze parti](docs/THIRD_PARTY.it.md) | Licenze di dipendenze e risorse |

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- ROADMAP -->
## Piano di sviluppo

I punti seguenti riflettono la checklist della candidata beta in [docs/STATUS.it.md](docs/STATUS.it.md):

- [x] Firmware autonomo completo (quadranti, timer, cronometro, Focus, note vocali, Badge, USB Slide e Bridge)
- [x] Localizzazione inglese e italiana su firmware, portale Wi-Fi locale e Companion iPhone
- [x] App Companion nativa per iOS 17+ con protocollo BLE 1, scaricamento HTTPS delle note e trascrizione in locale
- [x] Blueprint MQTT facoltativi per Home Assistant, comandi Spotify e ponte remoto HTTPS/WebSocket da iPhone
- [x] Suite di verifiche locali (firmware, installer audio, test C++/Python, 45 test Swift, build simulatore non firmata e controlli di rendering)
- [ ] Validazione fisica su C152 e iPhone per nuove installazioni, aggiornamenti, audio, Badge, Home Assistant/Spotify e layout USB
- [ ] Verifica in GitHub Actions sul commit finale di rilascio e generazione dei pacchetti con checksum
- [ ] Pubblicazione del tag di rilascio e attivazione della segnalazione privata delle vulnerabilità su GitHub

Consulta le [segnalazioni aperte](https://github.com/skfallin/StopWatch/issues) per l'elenco completo delle proposte e dei problemi noti.

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- CONTRIBUTING -->
## Contribuire

I contributi al progetto sono benvenuti. Prima di aprire una pull request leggi [CONTRIBUTING.it.md](CONTRIBUTING.it.md), [docs/SETUP.it.md](docs/SETUP.it.md) e [docs/DEVELOPMENT.it.md](docs/DEVELOPMENT.it.md). Mantieni le modifiche mirate, conserva la compatibilità del protocollo BLE e i file utente; distingui sempre le verifiche software dalle prove su hardware reale.

1. Fai un fork del progetto
2. Crea il tuo branch (`git checkout -b feature/mia-modifica`)
3. Esegui i controlli pertinenti (`tools/verify.py`) e rileggi il diff
4. Registra le modifiche (`git commit -m 'Aggiungi modifica'`)
5. Carica il branch (`git push origin feature/mia-modifica`)
6. Apri una pull request

<p align="right">(<a href="#readme-top">torna su</a>)</p>

### Principali collaboratori

<a href="https://github.com/skfallin/StopWatch/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=skfallin/StopWatch" alt="Collaboratori del repository" />
</a>

<!-- LICENSE -->
## Licenza

Il codice originale del progetto è distribuito con licenza MIT. Consulta [LICENSE](LICENSE) per il testo completo. Dipendenze, risorse e marchi di terze parti conservano le rispettive licenze e condizioni; vedi [docs/THIRD_PARTY.it.md](docs/THIRD_PARTY.it.md).

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- CONTACT -->
## Contatti

* GitHub: [skfallin](https://github.com/skfallin)
* Sito personale: [torinz.it](https://torinz.it)
* Pagina del progetto: [https://github.com/skfallin/StopWatch](https://github.com/skfallin/StopWatch)

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Riconoscimenti

* [M5Unified](https://github.com/m5stack/M5Unified) e [M5GFX](https://github.com/m5stack/M5GFX) per la gestione hardware e grafica del C152
* [PIOArduino / Arduino ESP32](https://github.com/pioarduino/platform-espressif32) per la toolchain della piattaforma ESP32-S3
* [ArduinoJson](https://arduinojson.org/) per la serializzazione JSON sul firmware
* Font [Inter](https://rsms.me/inter/) (SIL OFL) per la tipografia dell'interfaccia
* [Kenney Interface Sounds](https://kenney.nl/assets/interface-sounds) (CC0) per il pacchetto sonoro Microclick
* [CanoKey core](https://github.com/canokeys/canokey-core) (Apache-2.0) per il prototipo FIDO2 `stopwatch-lab`

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/skfallin/StopWatch.svg?style=for-the-badge
[contributors-url]: https://github.com/skfallin/StopWatch/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/skfallin/StopWatch.svg?style=for-the-badge
[forks-url]: https://github.com/skfallin/StopWatch/network/members
[stars-shield]: https://img.shields.io/github/stars/skfallin/StopWatch.svg?style=for-the-badge
[stars-url]: https://github.com/skfallin/StopWatch/stargazers
[issues-shield]: https://img.shields.io/github/issues/skfallin/StopWatch.svg?style=for-the-badge
[issues-url]: https://github.com/skfallin/StopWatch/issues
[license-shield]: https://img.shields.io/github/license/skfallin/StopWatch.svg?style=for-the-badge
[license-url]: https://github.com/skfallin/StopWatch/blob/main/LICENSE
[ESP32-badge]: https://img.shields.io/badge/ESP32--S3-E7352C?style=for-the-badge&logo=espressif&logoColor=white
[ESP32-url]: https://www.espressif.com/
[Cpp-badge]: https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white
[Cpp-url]: https://isocpp.org/
[PlatformIO-badge]: https://img.shields.io/badge/PlatformIO-FF7F00?style=for-the-badge&logo=platformio&logoColor=white
[PlatformIO-url]: https://platformio.org/
[Arduino-badge]: https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white
[Arduino-url]: https://www.arduino.cc/
[Swift-badge]: https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white
[Swift-url]: https://www.swift.org/
[SwiftUI-badge]: https://img.shields.io/badge/SwiftUI-0D96F6?style=for-the-badge&logo=swift&logoColor=white
[SwiftUI-url]: https://developer.apple.com/xcode/swiftui/
[HomeAssistant-badge]: https://img.shields.io/badge/Home%20Assistant-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white
[HomeAssistant-url]: https://www.home-assistant.io/
[Python-badge]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/
