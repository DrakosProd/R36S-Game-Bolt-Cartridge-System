# R36S - GAME BOLT – Cartridge System

<p align="center">
  <a href="README.md">🇬🇧 English</a> &nbsp;|&nbsp; 🇮🇹 <b>Italiano</b>
</p>

<p align="center">
  <img src="assets/splash.gif" width="520" alt="Animazione GAME BOLT Cartridge System">
</p>

<div align="center">
  <video src="https://github.com/user-attachments/assets/06e29b12-c57f-4f8c-ae15-210f3e2ca5ad" width="360" controls>
    Il tuo browser non supporta il tag video.
  </video>
</div>

<p align="center">
  <img src="images/boot.gif" height="300" alt="Animazione di avvio: la cartuccia viene inserita e compare il logo GAME BOLT">
</p>

Con questo progetto potrai convertire la tua console **R36S** (e cloni vari) in un **sistema a cartuccia**, dando quel feeling retrò tanto amato dai collezionisti e dai videogiocatori.

Il risultato finale è una console che **lancia il gioco quando inserisci la cartuccia e lo chiude quando la rimuovi**.

<p align="center">
  <img src="images/cover.png" height="350" alt="A sinistra la console R36S con il case GAME BOLT e la schermata di avvio, a destra la cartuccia inserita nel case stampato in 3D">
</p>

## Come funziona

Un lettore USB **PN532** collegato alla porta OTG della console comunica con **Zaparoo Core**. Ogni cartuccia contiene un **tag NFC**, programmato con la companion app di Zaparoo installata su uno smartphone.

## Progetti su cui si basa

Questo progetto si appoggia a due progetti fantastici, che ringrazio:

- **dArkOSRE** – il sistema operativo della console: <https://github.com/southoz/dArkOSRE-R36>
- **Zaparoo** – il sistema che lega i tag NFC ai giochi: <https://zaparoo.org/> · <https://github.com/ZaparooProject/zaparoo-core>

Ho scelto dArkOSRE perché secondo me è la migliore versione di Linux per questo economico e stupendo dispositivo, e perché supporta nativamente molti adattatori Wi-Fi USB. La connessione alla rete è un passaggio indispensabile: permette di scaricare e installare Zaparoo Core direttamente dal terminale della console.

## Avvertenze importanti

> [!WARNING]
> In commercio esistono **numerosi cloni** della R36S (la mia, per esempio, è un clone). Per questo è fondamentale **seguire scrupolosamente il tutorial di installazione di dArkOSRE** sul proprio dispositivo.
>
> È **tassativo fare un backup, almeno della partizione BOOT**, che contiene i file `.dtb` originali adatti al tuo display.
>
> Non mi assumo alcuna responsabilità per eventuali danni, blocchi (brick) o malfunzionamenti della console dovuti a un'errata installazione del sistema operativo o all'uso di questo tutorial.

> [!NOTE]
> Questo progetto non include ROM, BIOS né immagini del sistema operativo. Procurati i giochi nel rispetto delle leggi sul diritto d'autore del tuo Paese.

## Indice del tutorial

Clicca su una voce per saltare direttamente al passo che ti interessa.

1. [Materiale necessario](#1-materiale-necessario)
   - [Console](#console)
   - [Lettore NFC](#lettore-nfc)
   - [Adattatore Wi-Fi USB](#adattatore-wi-fi-usb)
   - [Cavo flat USB-C](#cavo-flat-usb-c)
   - [Tronchesi](#tronchesi)
   - [Stampe 3D](#stampe-3d)
   - [Tag NFC adesivi](#tag-nfc-adesivi)
2. [Installazione di dArkOSRE e connessione Wi-Fi](#2-installazione-di-darkosre-e-connessione-wi-fi)
3. [Installazione di Zaparoo Core](#3-installazione-di-zaparoo-core)
4. [Stampa 3D e assemblaggio](#4-stampa-3d-e-assemblaggio)
5. [Tag NFC e cartucce](#5-tag-nfc-e-cartucce)
6. [Personalizzazione](#6-personalizzazione)

---

## 1. Materiale necessario

<p align="center">
  <img src="images/0.jpg" width="520" alt="Tutto il materiale del progetto: console, lettore NFC, cavo flat, adattatori, tag NFC e parti stampate in 3D">
</p>

### Elenco

- Console **R36S o clone** (con dArkOSRE installato)
- **Lettore USB PN532**
- **Adattatore Wi-Fi USB** compatibile
- **Adattatore OTG USB-C**
- **Cavo flat** USB-C maschio – USB-C maschio
- **Stampe 3D**
- **Tag NFC adesivi**
- **Nastro biadesivo**
- **Tronchesi**
- **Smartphone** Android o iOS (per la companion app di Zaparoo)
- **Computer** per collegarsi via SSH alla console

---
### Console

Esistono in commercio numerosi cloni della console R36s, non è un grosso problema a patto che si esegua un backup prima di procedere con l'installazione di dArkOSRE e che si segua scrupolosamente il tutorial del progetto originale linkato nella sezione seguente.

<p align="center">
  <img src="images/12.png" width="560" alt="Console R36s o eventuale clone supportato da dArkOSRE">
</p>

### Lettore NFC

Ho utilizzato questo lettore USB PN532 perché **non necessita di un convertitore USB-seriale** ed è supportato nativamente dal sistema operativo dArkOSRE che andremo a installare.

<p align="center">
  <img src="images/2.jpg" width="560" alt="Lettore NFC PN532 con connettore USB-C montato nel case stampato in 3D">
</p>

- [Amazon](https://www.amazon.it/dp/B0FKH38Z6H)
- [AliExpress](https://it.aliexpress.com/item/1005009620997397.html)

---

### Adattatore Wi-Fi USB

Io ho usato un **TP-Link T3U**, collegato alla console tramite un adattatore **USB-C → USB OTG**.

<p align="center">
  <img src="images/3.jpg" width="480" alt="Adattatore Wi-Fi USB collegato alla console tramite adattatore OTG">
</p>

- [Amazon](https://www.amazon.it/dp/B09SGJRKBW)

> [!TIP]
> Se vuoi usare un **adattatore diverso dal mio**, prima di acquistarlo fai una ricerca per verificare che sia compatibile con la R36S e con dArkOSRE. Ad esempio cerca il nome del modello insieme a "R36S" o "ArkOS", e controlla il **chipset** dell'adattatore: la compatibilità dipende soprattutto da quello.

---

### Cavo flat USB-C

Cavo ultra flat USB-C maschio–maschio con connettori a 90°. Si può usare un qualsiasi cavo USB-C maschio–maschio, ma per una soluzione più pulita possibile ho trovato che questo cavo sia il **miglior compromesso**. Il mio è da **20 cm**, ma potrebbe andare bene anche da 15 cm.

> [!IMPORTANT]
> Il cavo deve trasportare **anche i dati**, non solo la ricarica. Con un cavo "solo ricarica" il lettore si accende ma non viene rilevato dalla console.

<p align="center">
  <img src="images/4.jpg" width="480" alt="Cavo ultra flat USB-C con connettori a 90 gradi">
</p>

- [Amazon](https://www.amazon.it/dp/B0H11F9812)

---

### Tronchesi

Servono per **tagliare il coperchio originale del vano batteria**, in modo da far passare il cavo USB.

<p align="center">
  <img src="images/5.jpg" width="520" alt="Coperchio del vano batteria con la tacca tagliata per far passare il cavo">
</p>

---

### Stampe 3D

<p align="center">
  <img src="images/13.jpg" width="560" alt="Le parti del case GAME BOLT stampate in 3D">
</p>

Link MakerWorld al progetto 3D: [MAKERWORLD](https://makerworld.com/it/models/3869721-game-bolt-nfc-cartridge-system-for-r36s)

---

### Tag NFC adesivi

Servono tag **NTAG213** adesivi da **25 mm**, che andranno incollati sulle cartucce (potrai incollare sopra l'etichetta personalizzata del gioco per nasconderlo).

<p align="center">
  <img src="images/6.jpg" width="400" alt="Rotolo di tag NFC adesivi">
</p>

- [Amazon](https://www.amazon.it/dp/B0GRGSL7BG)

---

[↑ Torna all'indice](#indice-del-tutorial)

## 2. Installazione di dArkOSRE e connessione Wi-Fi

### Installazione di dArkOSRE

1. Scarica l'ultima release di dArkOSRE: <https://github.com/southoz/dArkOSRE-R36/releases>
2. Installala seguendo **scrupolosamente** la guida ufficiale: <https://github.com/southoz/dArkOSRE-R36/wiki/Firmware-Installation>

> [!NOTE]
> Potrebbe essere necessario aprire la console per identificare il modello del clone che possiedi.

### Connessione Wi-Fi

Una volta installato il nuovo sistema operativo, possiamo configurare il Wi-Fi.

1. **A console spenta**, collega l'adattatore Wi-Fi USB alla porta OTG della console tramite l'adattatore USB-C.

<p align="center">
  <img src="images/3.jpg" width="480" alt="Adattatore Wi-Fi USB collegato alla porta OTG della console">
</p>

2. Accendi la console.
3. Premi **START → OPTIONS → WIFI → CONNECT TO NEW WIFI NETWORK**. Se compaiono le reti rilevate, l'adattatore è supportato dal sistema operativo.
4. Seleziona la tua rete e inserisci la password.
5. Una volta connesso, torna indietro e premi su **Your Network Info** per conoscere l'indirizzo IP assegnato alla console.

Ora che la console è connessa, possiamo accedervi via SSH per installare Zaparoo Core.

[↑ Torna all'indice](#indice-del-tutorial)

---

## 3. Installazione di Zaparoo Core

### Abilitare i servizi remoti

Per poter accedere alla console via SSH, in dArkOSRE dobbiamo abilitare i servizi remoti:

**START → OPTIONS → Enable Remote Services**

Comparirà una schermata che conferma l'attivazione dei servizi e mostra l'indirizzo IP della console.

### Connessione via SSH

- **Windows:** possiamo usare PuTTY [DOWNLOAD QUI](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html), inserendo l'indirizzo IP della console, con utente `ark` e password `ark`.
- **Linux:** colleghiamoci da terminale con il comando seguente, sostituendo `IP-DELLA-CONSOLE` con l'indirizzo mostrato sulla console.

```bash
ssh ark@IP-DELLA-CONSOLE
```

La password predefinita è `ark`.

### Installazione di Zaparoo Core

Una volta connessi alla console, digitiamo questo comando:

```bash
curl -fsSL https://zaparoo.org/install.sh | bash
```

Se tutto funziona, comparirà un messaggio di conferma dell'avvenuta installazione. Per qualsiasi dubbio puoi consultare la [guida ufficiale per Linux](https://zaparoo.org/docs/platforms/linux/) del progetto Zaparoo.

### Associazione con lo smartphone

Ora dobbiamo associare la console all'app Zaparoo installata sullo smartphone.

#### Sulla console (shell SSH)

Avvia l'interfaccia di Zaparoo:

```bash
cd .config/zaparoo
./zaparoo
```

**1.** Vai su **Settings**.

<p align="center">
  <img src="images/9.png" width="640" alt="Menu principale di Zaparoo nel terminale con la voce Settings selezionata">
</p>

**2.** Scegli **Clients**.

<p align="center">
  <img src="images/10.png" width="360" alt="Menu delle impostazioni con la voce Clients selezionata">
</p>

**3.** Seleziona **Pair**, poi **Admin**.

<p align="center">
  <img src="images/11.png" width="640" alt="Pulsante Pair per associare un nuovo client">
</p>

**4.** Comparirà il PIN da inserire nell'app sullo smartphone. Il PIN scade dopo pochi minuti.

<p align="center">
  <img src="images/13.png" width="480" alt="Finestra Pair Client con il PIN di associazione">
</p>

#### Sullo smartphone

Con lo smartphone collegato **alla stessa rete della console**, apri l'app Zaparoo.

**5.** Tocca **Connect**.

<p align="center">
  <img src="images/14.jpg" width="360" alt="App Zaparoo non connessa, con il pulsante Connect">
</p>

**6.** Seleziona la tua console, che dovrebbe essere rilevata automaticamente.

<p align="center">
  <img src="images/15.jpg" width="360" alt="Elenco dei nuovi dispositivi con la console darkosre-r36">
</p>

**7.** Tocca il **simbolo della chiave** e inserisci il PIN mostrato sulla console.

<p align="center">
  <img src="images/16.jpg" width="360" alt="Simbolo della chiave accanto alla console, indicato da una freccia rossa">
</p>

Se tutto va a buon fine, i due dispositivi saranno connessi. Nelle volte successive l'app si collegherà automaticamente, senza dover ripetere la procedura.

<p align="center">
  <img src="images/17.jpg" width="360" alt="App Zaparoo connessa alla console darkosre-r36">
</p>

### Scansione dei giochi

Se hai già copiato alcuni giochi nelle rispettive cartelle, puoi fare subito una scansione con l'app. Altrimenti spegni la console, copia le ROM e poi esegui la scansione:

**SETTINGS → UPDATE MEDIA DATABASE**

Ora siamo pronti a programmare i tag NFC (vedi [Tag NFC e cartucce](#5-tag-nfc-e-cartucce)).

> [!IMPORTANT]
> Ogni volta che aggiungi giochi o vuoi programmare un nuovo tag, dovrai scollegare il lettore NFC, ricollegare la console alla rete tramite l'adattatore Wi-Fi ed eseguire una nuova scansione con l'app Zaparoo.

### Chiusura automatica del gioco

Prima di scollegarci, modifichiamo la configurazione di Zaparoo in modo che il gioco si chiuda automaticamente quando la cartuccia viene rimossa (per impostazione predefinita non succede).

```bash
sudo nano /home/ark/.config/zaparoo/config.toml
```

Sostituisci `mode = 'tap'` con:

```toml
mode = 'hold'
```

Premi **CTRL + X** per uscire, poi **Y** e **INVIO** per salvare.

Ora possiamo spegnere la console e procedere con il passo successivo: montare il lettore NFC USB nel case stampato in 3D.

[↑ Torna all'indice](#indice-del-tutorial)

---

## 4. Stampa 3D e assemblaggio

### Stampa delle parti

Puoi scaricare il progetto per la stampa 3D dal seguente link: [MAKERWORLD](https://makerworld.com/it/models/3869721-game-bolt-nfc-cartridge-system-for-r36s)
Il progetto comprende 3 parti:

- **Slot cartuccia**, in cui inserire il lettore PN532
- **Coperchio**
- **Cartuccia**

### Fissaggio dello slot

Posiziona un pezzo di **biadesivo potente** sul retro della console, come in foto, e incolla lo slot per le cartucce.

<p align="center">
  <img src="images/18.jpg" width="520" alt="Biadesivo applicato sull'etichetta sul retro della console">
</p>

### Montaggio del lettore PN532

Posiziona un altro pezzo di biadesivo nel punto in cui andrai a fissare il lettore (per questo passaggio ne ho usato uno più sottile).

<p align="center">
  <img src="images/19.jpg" width="520" alt="Biadesivo applicato all'interno dello slot, nella sede del lettore">
</p>

Fissa il lettore PN532.

<p align="center">
  <img src="images/20.jpg" width="520" alt="Lettore PN532 fissato all'interno dello slot">
</p>

### Passaggio del cavo USB

> [!IMPORTANT]
> Esegui questi passaggi **a console spenta** e fai attenzione a non forare, piegare o schiacciare la batteria.

Collega il cavo USB al lettore e chiudi lo slot con il suo coperchio.

<p align="center">
  <img src="images/21.jpg" height="450" alt="Cavo flat collegato al lettore PN532">
</p>

<p align="center">
  <img src="images/22.jpg" width="520" alt="Slot chiuso con il coperchio con il logo GAME BOLT">
</p>

Fai passare il cavo **sotto la batteria**, nel vano batteria, come nelle foto.

<p align="center">
  <img src="images/23.jpg" width="520" alt="Cavo flat collegato alla porta della console, con il vano batteria aperto">
</p>

<p align="center">
  <img src="images/24.jpg" width="520" alt="Cavo flat sistemato nel vano batteria, sotto la sede della batteria">
</p>

<p align="center">
  <img src="images/25.jpg" width="520" alt="Batteria rimessa nel vano sopra il cavo flat">
</p>

### Chiusura del vano batteria

Con le tronchesi ho realizzato **2 intagli** nel coperchio del vano batteria per far passare il cavo.

<p align="center">
  <img src="images/26.jpg" width="520" alt="Coperchio del vano batteria chiuso, con il cavo che passa nei due intagli">
</p>

> [!NOTE]
> In futuro proverò a realizzare un coperchio alternativo da stampare in 3D, per sostituire quello originale.

### Risultato finale

<p align="center">
  <img src="images/27.jpg" height="450" alt="Fronte della console completata con la schermata di avvio GAME BOLT">
  <img src="images/28.jpg" height="450" alt="Retro della console completata con il lettore acceso">
</p>

[↑ Torna all'indice](#indice-del-tutorial)

---

## 5. Tag NFC e cartucce

Su ogni cartuccia va applicato un **tag NFC adesivo**, che può poi essere coperto dall'etichetta con la cover del gioco.

I tag si programmano **uno alla volta** con l'app Zaparoo sullo smartphone, dopo aver aggiornato la libreria dei giochi come descritto in precedenza.

> [!TIP]
> Su un tag si possono scrivere anche comandi specifici: per questo rimando alla [guida dell'app Zaparoo](https://zaparoo.org/docs/app/).

### Preparazione

1. Scollega il lettore NFC dalla porta OTG e collega l'adattatore Wi-Fi USB.
2. Verifica che la console e lo smartphone siano collegati **alla stessa rete**.
3. Attiva l'**NFC** sullo smartphone.

### Programmazione del tag

1. Apri l'app Zaparoo e, se necessario, aggiorna la libreria: **SETTINGS → UPDATE MEDIA DATABASE**.
2. Vai su **CREATE → SEARCH FOR MEDIA** e scegli il gioco da scrivere sul tag.
3. Premi **WRITE TO TAG** e avvicina lo smartphone al tag.
4. Quando ricevi la conferma di avvenuta scrittura, attacca il tag alla cartuccia.

### Prova

Scollega l'adattatore Wi-Fi, ricollega il lettore NFC e inserisci la cartuccia: il gioco deve avviarsi, e chiudersi quando la rimuovi.

### Risultato finale

<p align="center">
  <img src="images/32.jpg" width="800" alt="Cartucce GAME BOLT: il tag NFC applicato, il lato con il logo e le cartucce con le etichette dei giochi">
</p>

[↑ Torna all'indice](#indice-del-tutorial)

---

## 6. Personalizzazione

Passaggio facoltativo: sostituisci l'immagine di avvio predefinita di dArkOSRE con il logo GAME BOLT e aggiungi un'animazione che compare durante il caricamento del gioco. Entrambi i file si trovano nella cartella [`assets`](assets) di questo progetto.

### Logo di avvio personalizzato

È l'immagine che compare quando si accende la console.

1. Spegni la console e inserisci la scheda SD nel computer.
2. Sostituisci il file `logo.bmp` presente sulla scheda SD con il file [`logo.bmp`](assets/logo.bmp) contenuto nella cartella `assets` di questo progetto.

> [!TIP]
> Prima di sostituirlo, fai una copia del `logo.bmp` originale, così potrai ripristinarlo quando vuoi.

<p align="center">
  <img src="images/33.jpg" width="480" alt="Logo di avvio GAME BOLT">
</p>

### Animazione di caricamento del gioco

È l'animazione che compare durante l'avvio del gioco.

1. Copia il file [`loading.gif`](assets/loading.gif), contenuto nella cartella `assets` di questo progetto, nella cartella `launchimages` della partizione ROMS.
2. Reinserisci la scheda SD nella console e accendila.
3. Premi **START → UI SETTINGS**.
4. Imposta **GAME LOADING IMAGE MODE** su **GIF**.
5. Imposta **GAME LOADING IMAGE DELAY (SECS)** su **5** secondi.
6. Esci e salva.

<p align="center">
  <img src="assets/loading.gif" width="300" alt="Animazione di caricamento del gioco GAME BOLT">
</p>

[↑ Torna all'indice](#indice-del-tutorial)

---

## Licenza

Questo progetto è rilasciato con [licenza MIT](LICENSE).

I nomi dei giochi, i loghi e le copertine che compaiono nelle foto appartengono ai rispettivi proprietari e non sono inclusi nel progetto.
