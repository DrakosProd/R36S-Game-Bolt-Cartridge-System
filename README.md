# R36S - GAME BOLT – Cartridge System

<p align="center">
  🇬🇧 <b>English</b> &nbsp;|&nbsp; 🇮🇹 <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <img src="assets/splash.gif" width="520" alt="GAME BOLT Cartridge System animation">
</p>

<div align="center">
  <video src="https://github.com/user-attachments/assets/06e29b12-c57f-4f8c-ae15-210f3e2ca5ad" width="360" controls>
    Your browser does not support the video tag.
  </video>
</div>

<p align="center">
  <img src="images/boot.gif" height="300" alt="Boot animation: the cartridge is inserted and the GAME BOLT logo appears">
</p>

With this project you can turn your **R36S** console (and its many clones) into a **cartridge system**, with the retro feel loved by collectors and gamers alike.

The end result is a console that **launches the game when you insert the cartridge and closes it when you remove it**.

<p align="center">
  <img src="images/cover.png" height="350" alt="On the left, the R36S console with the GAME BOLT case and the boot screen; on the right, the cartridge inserted in the 3D-printed case">
</p>

## How it works

A **PN532** USB reader connected to the console's OTG port talks to **Zaparoo Core**. Each cartridge contains an **NFC tag**, programmed with the Zaparoo companion app installed on a smartphone.

## Projects this is built on

This project builds on two fantastic projects, which I'd like to thank:

- **dArkOSRE** – the console's operating system: <https://github.com/southoz/dArkOSRE-R36>
- **Zaparoo** – the system that links NFC tags to games: <https://zaparoo.org/> · <https://github.com/ZaparooProject/zaparoo-core>

I chose dArkOSRE because, in my opinion, it is the best Linux distribution for this cheap and wonderful device, and because it natively supports many USB Wi-Fi adapters. A network connection is essential: it lets you download and install Zaparoo Core directly from the console's terminal.

## Important warnings

> [!WARNING]
> There are **many clones** of the R36S on the market (mine, for example, is a clone). For this reason it is essential to **follow the dArkOSRE installation tutorial carefully** on your own device.
>
> It is **mandatory to make a backup, at least of the BOOT partition**, which contains the original `.dtb` files suited to your display.
>
> I accept no responsibility for any damage, bricking or malfunction of the console caused by an incorrect installation of the operating system or by the use of this tutorial.

> [!NOTE]
> This project does not include ROMs, BIOS files or operating system images. Obtain your games in compliance with the copyright laws of your country.

## Table of contents

Click an entry to jump straight to the step you are interested in.

1. [Materials needed](#1-materials-needed)
   - [Console](#console)
   - [NFC reader](#nfc-reader)
   - [USB Wi-Fi adapter](#usb-wi-fi-adapter)
   - [USB-C flat cable](#usb-c-flat-cable)
   - [Cutting pliers](#cutting-pliers)
   - [3D prints](#3d-prints)
   - [Adhesive NFC tags](#adhesive-nfc-tags)
2. [Installing dArkOSRE and connecting to Wi-Fi](#2-installing-darkosre-and-connecting-to-wi-fi)
3. [Installing Zaparoo Core](#3-installing-zaparoo-core)
4. [3D printing and assembly](#4-3d-printing-and-assembly)
5. [NFC tags and cartridges](#5-nfc-tags-and-cartridges)
6. [Customization](#6-customization)

---

## 1. Materials needed

<p align="center">
  <img src="images/0.jpg" width="520" alt="All the materials for the project: console, NFC reader, flat cable, adapters, NFC tags and 3D-printed parts">
</p>

### List

- **R36S console or clone** (with dArkOSRE installed)
- **PN532 USB reader**
- Compatible **USB Wi-Fi adapter**
- **USB-C OTG adapter**
- **Flat cable**, USB-C male – USB-C male
- **3D prints**
- **Adhesive NFC tags**
- **Double-sided tape**
- **Cutting pliers**
- **Smartphone**, Android or iOS (for the Zaparoo companion app)
- **Computer** to connect to the console via SSH

---
### Console

There are many clones of the R36S console on the market. This isn't a big problem, as long as you make a backup before installing dArkOSRE and carefully follow the original project's tutorial, linked in the next section.

<p align="center">
  <img src="images/12.png" width="560" alt="R36S console or a clone supported by dArkOSRE">
</p>

### NFC reader

I used this PN532 USB reader because it **doesn't need a USB-to-serial converter** and it is natively supported by the dArkOSRE operating system that we are going to install.

<p align="center">
  <img src="images/2.jpg" width="560" alt="PN532 NFC reader with USB-C connector mounted in the 3D-printed case">
</p>

- [Amazon](https://www.amazon.it/dp/B0FKH38Z6H)
- [AliExpress](https://www.aliexpress.com/item/1005009620997397.html)

---

### USB Wi-Fi adapter

I used a **TP-Link T3U**, connected to the console through a **USB-C → USB OTG** adapter.

<p align="center">
  <img src="images/3.jpg" width="480" alt="USB Wi-Fi adapter connected to the console through an OTG adapter">
</p>

- [Amazon](https://www.amazon.it/dp/B09SGJRKBW)

> [!TIP]
> If you want to use an **adapter different from mine**, do some research before buying it to check that it is compatible with the R36S and dArkOSRE. For example, search for the model name together with "R36S" or "ArkOS", and check the adapter's **chipset**: compatibility depends mostly on that.

---

### USB-C flat cable

Ultra flat USB-C male–male cable with 90° connectors. Any USB-C male–male cable will do, but for the cleanest possible result I found this cable to be the **best compromise**. Mine is **20 cm** long, but 15 cm could work as well.

> [!IMPORTANT]
> The cable must carry **data as well**, not just charge. With a "charge-only" cable the reader powers on but is not detected by the console.

<p align="center">
  <img src="images/4.jpg" width="480" alt="Ultra flat USB-C cable with 90-degree connectors">
</p>

- [Amazon](https://www.amazon.it/dp/B0H11F9812)

---

### Cutting pliers

You need them to **cut the original battery compartment cover**, so the USB cable can pass through.

<p align="center">
  <img src="images/5.jpg" width="520" alt="Battery compartment cover with the notch cut to let the cable through">
</p>

---

### 3D prints

<p align="center">
  <img src="images/13.jpg" width="560" alt="The 3D-printed parts of the GAME BOLT case">
</p>

MakerWorld link to the 3D project: - [MAKERWORLD](https://makerworld.com/it/models/3869721-game-bolt-nfc-cartridge-system-for-r36s)

---

### Adhesive NFC tags

You need adhesive **NTAG213** tags, **25 mm** in size, which are stuck onto the cartridges (you can stick the custom game label on top to hide them).

<p align="center">
  <img src="images/6.jpg" width="400" alt="Roll of adhesive NFC tags">
</p>

- [Amazon](https://www.amazon.it/dp/B0GRGSL7BG)

---

[↑ Back to the table of contents](#table-of-contents)

## 2. Installing dArkOSRE and connecting to Wi-Fi

### Installing dArkOSRE

1. Download the latest dArkOSRE release: <https://github.com/southoz/dArkOSRE-R36/releases>
2. Install it by following the official guide **carefully**: <https://github.com/southoz/dArkOSRE-R36/wiki/Firmware-Installation>

> [!NOTE]
> You may need to open the console to identify the model of the clone you own.

### Wi-Fi connection

Once the new operating system is installed, we can set up Wi-Fi.

1. **With the console turned off**, plug the USB Wi-Fi adapter into the console's OTG port through the USB-C adapter.

<p align="center">
  <img src="images/3.jpg" width="480" alt="USB Wi-Fi adapter connected to the console's OTG port">
</p>

2. Turn the console on.
3. Press **START → OPTIONS → WIFI → CONNECT TO NEW WIFI NETWORK**. If the detected networks appear, the adapter is supported by the operating system.
4. Select your network and enter the password.
5. Once connected, go back and select **Your Network Info** to see the IP address assigned to the console.

Now that the console is connected, we can access it via SSH to install Zaparoo Core.

[↑ Back to the table of contents](#table-of-contents)

---

## 3. Installing Zaparoo Core

### Enabling remote services

To access the console via SSH, we need to enable remote services in dArkOSRE:

**START → OPTIONS → Enable Remote Services**

A screen will confirm that the services are enabled and show the console's IP address.

### Connecting via SSH

- **Windows:** you can use PuTTY ([download here](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)), entering the console's IP address, with user `ark` and password `ark`.
- **Linux:** connect from a terminal with the following command, replacing `CONSOLE-IP` with the address shown on the console.

```bash
ssh ark@CONSOLE-IP
```

The default password is `ark`.

### Installing Zaparoo Core

Once connected to the console, type this command:

```bash
curl -fsSL https://zaparoo.org/install.sh | bash
```

If everything works, a message will confirm that the installation is complete. If in doubt, you can consult the Zaparoo project's [official Linux guide](https://zaparoo.org/docs/platforms/linux/).

### Pairing with your smartphone

Now we need to pair the console with the Zaparoo app installed on your smartphone.

#### On the console (SSH shell)

Start the Zaparoo interface:

```bash
cd .config/zaparoo
./zaparoo
```

**1.** Go to **Settings**.

<p align="center">
  <img src="images/9.png" width="640" alt="Zaparoo main menu in the terminal with Settings selected">
</p>

**2.** Choose **Clients**.

<p align="center">
  <img src="images/10.png" width="360" alt="Settings menu with Clients selected">
</p>

**3.** Select **Pair**, then **Admin**.

<p align="center">
  <img src="images/11.png" width="640" alt="Pair button used to pair a new client">
</p>

**4.** The PIN to enter in the smartphone app will appear. The PIN expires after a few minutes.

<p align="center">
  <img src="images/13.png" width="480" alt="Pair Client window showing the pairing PIN">
</p>

#### On the smartphone

With your smartphone connected to the **same network as the console**, open the Zaparoo app.

**5.** Tap **Connect**.

<p align="center">
  <img src="images/14.jpg" width="360" alt="Zaparoo app not connected, with the Connect button">
</p>

**6.** Select your console, which should be detected automatically.

<p align="center">
  <img src="images/15.jpg" width="360" alt="List of new devices showing the darkosre-r36 console">
</p>

**7.** Tap the **key icon** and enter the PIN shown on the console.

<p align="center">
  <img src="images/16.jpg" width="360" alt="Key icon next to the console, marked with a red arrow">
</p>

If everything goes well, the two devices will be connected. Next time the app will connect automatically, without repeating the procedure.

<p align="center">
  <img src="images/17.jpg" width="360" alt="Zaparoo app connected to the darkosre-r36 console">
</p>

### Scanning your games

If you have already copied some games into their folders, you can scan right away with the app. Otherwise, turn off the console, copy the ROMs and then run the scan:

**SETTINGS → UPDATE MEDIA DATABASE**

Now we are ready to program the NFC tags (see [NFC tags and cartridges](#5-nfc-tags-and-cartridges)).

> [!IMPORTANT]
> Every time you add games or want to program a new tag, you will need to unplug the NFC reader, reconnect the console to the network with the Wi-Fi adapter and run a new scan with the Zaparoo app.

### Automatically closing the game

Before disconnecting, let's edit the Zaparoo configuration so that the game closes automatically when the cartridge is removed (by default it doesn't).

```bash
sudo nano /home/ark/.config/zaparoo/config.toml
```

Replace `mode = 'tap'` with:

```toml
mode = 'hold'
```

Press **CTRL + X** to exit, then **Y** and **ENTER** to save.

Now we can turn off the console and move on to the next step: mounting the USB NFC reader in the 3D-printed case.

[↑ Back to the table of contents](#table-of-contents)

---

## 4. 3D printing and assembly

### Printing the parts

You can download the 3D printing project from the following link: [MAKERWORLD](https://makerworld.com/it/models/3869721-game-bolt-nfc-cartridge-system-for-r36s)

The project includes 3 parts:

- **Cartridge slot**, where the PN532 reader is placed
- **Cover**
- **Cartridge**

### Fixing the slot

Place a piece of **strong double-sided tape** on the back of the console, as in the photo, and stick the cartridge slot on.

<p align="center">
  <img src="images/18.jpg" width="520" alt="Double-sided tape applied over the label on the back of the console">
</p>

### Mounting the PN532 reader

Place another piece of tape where you will fix the reader (for this step I used a thinner one).

<p align="center">
  <img src="images/19.jpg" width="520" alt="Double-sided tape applied inside the slot, in the reader's seat">
</p>

Fix the PN532 reader in place.

<p align="center">
  <img src="images/20.jpg" width="520" alt="PN532 reader fixed inside the slot">
</p>

### Routing the USB cable

> [!IMPORTANT]
> Carry out these steps **with the console turned off** and take care not to puncture, bend or crush the battery.

Connect the USB cable to the reader and close the slot with its cover.

<p align="center">
  <img src="images/21.jpg" height="450" alt="Flat cable connected to the PN532 reader">
</p>

<p align="center">
  <img src="images/22.jpg" width="520" alt="Slot closed with the cover bearing the GAME BOLT logo">
</p>

Route the cable **under the battery**, inside the battery compartment, as shown in the photos.

<p align="center">
  <img src="images/23.jpg" width="520" alt="Flat cable connected to the console's port, with the battery compartment open">
</p>

<p align="center">
  <img src="images/24.jpg" width="520" alt="Flat cable laid in the battery compartment, under the battery seat">
</p>

<p align="center">
  <img src="images/25.jpg" width="520" alt="Battery put back in the compartment over the flat cable">
</p>

### Closing the battery compartment

With the pliers I cut **2 notches** in the battery compartment cover to let the cable through.

<p align="center">
  <img src="images/26.jpg" width="520" alt="Battery compartment cover closed, with the cable passing through the two notches">
</p>

> [!NOTE]
> In the future I will try to design an alternative 3D-printable cover to replace the original one.

### Final result

<p align="center">
  <img src="images/27.jpg" height="450" alt="Front of the finished console showing the GAME BOLT boot screen">
  <img src="images/28.jpg" height="450" alt="Back of the finished console with the reader lit up">
</p>

[↑ Back to the table of contents](#table-of-contents)

---

## 5. NFC tags and cartridges

An **adhesive NFC tag** goes on each cartridge, and can then be covered with the label showing the game's cover art.

Tags are programmed **one at a time** with the Zaparoo app on your smartphone, after updating the games library as described earlier.

> [!TIP]
> You can also write specific commands to a tag: for that, see the [Zaparoo app guide](https://zaparoo.org/docs/app/).

### Preparation

1. Unplug the NFC reader from the OTG port and plug in the USB Wi-Fi adapter.
2. Make sure the console and the smartphone are connected to the **same network**.
3. Turn on **NFC** on your smartphone.

### Programming the tag

1. Open the Zaparoo app and, if needed, update the library: **SETTINGS → UPDATE MEDIA DATABASE**.
2. Go to **CREATE → SEARCH FOR MEDIA** and choose the game to write to the tag.
3. Tap **WRITE TO TAG** and hold your smartphone close to the tag.
4. When you get the confirmation that the tag was written, stick it onto the cartridge.

### Test

Unplug the Wi-Fi adapter, plug the NFC reader back in and insert the cartridge: the game should start, and close when you remove it.

### Final result

<p align="center">
  <img src="images/32.jpg" width="800" alt="GAME BOLT cartridges: the NFC tag applied, the side with the logo and the cartridges with the game labels">
</p>

[↑ Back to the table of contents](#table-of-contents)

---

## 6. Customization

Optional: replace the default dArkOSRE boot image with the GAME BOLT logo and add an animation shown while a game is loading. Both files are in the [`assets`](assets) folder of this project.

### Custom boot logo

This is the image shown when the console is turned on.

1. Turn off the console and put the SD card into your computer.
2. Replace the `logo.bmp` file on the SD card with the [`logo.bmp`](assets/logo.bmp) file from the `assets` folder of this project.

> [!TIP]
> Before replacing it, make a copy of the original `logo.bmp`, so you can restore it if you want to.

<p align="center">
  <img src="images/33.jpg" width="480" alt="GAME BOLT boot logo">
</p>

### Custom game loading animation

This animation is shown while a game is starting.

1. Copy the [`loading.gif`](assets/loading.gif) file from the `assets` folder of this project into the `launchimages` folder of the ROMS partition.
2. Put the SD card back into the console and turn it on.
3. Press **START → UI SETTINGS**.
4. Set **GAME LOADING IMAGE MODE** to **GIF**.
5. Set **GAME LOADING IMAGE DELAY (SECS)** to **5** seconds.
6. Exit and save.

<p align="center">
  <img src="assets/loading.gif" width="300" alt="GAME BOLT game loading animation">
</p>

[↑ Back to the table of contents](#table-of-contents)

---

## License

This project is released under the [MIT License](LICENSE).

Game names, logos and cover art shown in the photos belong to their respective owners and are not included in this project.
