# WiFi Sentinel

**WiFi Sentinel** è un sistema di sicurezza IoT, in esecuzione su un dispositivo a cui gli utenti possono accedere, basato su microservizi Docker, progettato per rilevare attacchi **Evil Twin** sulle reti WiFi in tempo reale.

## Autori
* **Membri:** Carotenuto Giusy, D'Urso Nicola, Maraglino Marco, Putignano Michele

---

## Prerequisiti Hardware e Software
**IMPORTANTE:** Il sistema è progettato per funzionare in ambiente **Linux**.

### Sistema Operativo
* **Consigliato:** Linux nativo (Ubuntu, Debian, Kali), ma è possibile utilizzare una Macchina Virtuale con Linux guest.

### Requisiti di Rete (Monitor Mode)
Il modulo di monitoraggio necessita di una scheda di rete capace di supportare la **Monitor Mode**.
-   **Su Linux Nativo:** È sufficiente la scheda di rete wireless integrata (se supporta monitor mode).
-   **Su Macchina Virtuale:** È **obbligatorio** utilizzare un'antenna WiFi USB esterna collegata alla VM. Le schede integrate del PC host non vengono viste come interfacce WiFi dalla VM (ma come Ethernet), quindi non possono effettuare scansioni delle reti WiFi circostanti.

### Software
* Docker Desktop o Docker Engine
* Docker Compose

---

## Architettura
Il sistema è composto da 5 microservizi containerizzati:
1.  **Sentinel-Monitor:** Modulo dedicato allo sniffing di rete, configurato per catturare i pacchetti di annuncio tramite le librerie tcpdump e scapy.
2.  **Sentinel-Core:** Il cervello del sistema. Analizza i dati via MQTT, applica le strategie di sicurezza e gestisce le notifiche.
3.  **Sentinel-Web:** Dashboard di gestione (Flask) per visualizzare allarmi, gestire la Whitelist e gli utenti.
4.  **Sentinel-DB:** Database PostgreSQL per la persistenza dei dati.
5.  **MQTT Broker:** Canale di comunicazione asincrono tra Monitor e Core.

---

## Installazione e Avvio

### Metodo 1: Avvio dall'archivio ZIP
L'archivio consegnato contiene i file del progetto. I segreti (token Telegram, password del database, chiave Flask) non sono inclusi: vanno inseriti in un file `.env` locale, mai committato.

1.  Estrarre l'archivio `WiFi-Sentinel.zip`.
2.  Entrare nella cartella del codice sorgente.
3.  Creare il file `.env` dal modello e compilarlo con i propri valori:
    ```bash
    cp .env.example .env
    ```
4.  Avviare il sistema:
    ```bash
    docker compose up --build
    ```

### Metodo 2: Avvio da GitHub
Clonando la repository pubblica mancherà il file `.env` con i segreti, da creare dal modello `.env.example`.

1.  Clonare la repository:
    ```bash
    git clone https://github.com/nicola-durso/wifi-sentinel.git
    cd wifi-sentinel
    ```

2.  Creare il file `.env` dal modello e compilarlo con i propri valori:
    ```bash
    cp .env.example .env
    ```

3.  Avviare il sistema:
    ```bash
    docker compose up --build
    ```

---

## Accesso al Sistema
Una volta avviati i container, la Dashboard Web è accessibile via browser.

* **URL:** `http://localhost:5000`, oppure l'indirizzo IP della macchina virtuale

*(Nota: al primo avvio, l'utente amministratore viene creato solo se `ADMIN_PASSWORD` è impostata nel file `.env` (utente `ADMIN_USERNAME`, di default `admin`). Non esistono credenziali di default.)*

---

## Integrazione Telegram
Il sistema utilizza un **Bot Telegram** per le notifiche in tempo reale.
1.  Accedere alla Dashboard come utente loggato.
2.  Cliccare sul pulsante **"Collega Telegram"** nella barra di navigazione.
3.  Si aprirà Telegram: cliccare su **Avvia** per completare il collegamento.

**Bot ufficiale per i test:** `@Sentinel_sapd_bot`
*Per testare la ricezione notifiche, inserire nel file `.env` locale il token del proprio bot Telegram (creato con BotFather) e il proprio `TELEGRAM_CHAT_ID`. Il token non va mai committato nella repository.*

---

## Funzionamento della Detection
Il sistema implementa una verifica basata su **Whitelist BSSID**.
1.  L'admin aggiunge le reti "sicure" alla Whitelist tramite la Dashboard (o con il pulsante rapido `➕`).
2.  Se Sentinel rileva un SSID noto (presente in Whitelist) ma trasmesso da un indirizzo MAC (BSSID) sconosciuto, scatta l'allarme.
3.  Viene generato un evento **EVIL_TWIN** sulla dashboard e inviata una notifica Telegram immediata.