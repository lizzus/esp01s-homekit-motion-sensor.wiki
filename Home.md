# Installazione con OTA
Scarica [otaboot.bin](https://github.com/HomeACcessoryKid/life-cycle-manager/releases/download/1.0.0/otaboot.bin), [rboot.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/rboot.bin) e [blank_config.bin](https://github.com/SuperHouse/esp-open-rtos/raw/master/bootloader/firmware_prebuilt/blank_config.bin).
Connetti la tua scheda ESP-01S al tua adattatore FTDI in modalità flash. (per mettere la pcb in modalità flash fare ponte tra la GPIO0 e GND).
Usa esptool.py per "flashare" il dispositivo :

## Primo step: fai un "erase":
`esptool.py -p /dev/<your_ESPPort> erase_flash`
* Generalmente la porta ESP è _/dev/tty.SLAB_USBtoUART_ oppure _/dev/tty.USB0000_
* Puoi fare una ricerca tra i vari dispositivi con il comando `ls /dev/tty*` che ti mostrerà tutti i dispositivi connessi
Effettuato l'erase dovreste avere un messaggio come il seguente:
`Chip erase completed successfully in 0.0s`
`Hard resetting via RTS pin...`
La procedura è quindi andata a buon fine e possiamo passare allo step successivo. Scollegate e ricollegate il cavo di alimentazione (vcc) del vostro device per riavviarlo. 

## Secondo step: flash firmware OTA:
`esptool.py -p /dev/<your_ESPPort> --baud 115200 write_flash -fs 1MB -fm dout -ff 40m \`
`0x0 rboot.bin 0x1000 blank_config.bin 0x2000 otaboot.bin`
Nota: se stai usando una vecchia versione di esptool, devi cambiare `-fs 1MB` con `-fs 8m`
Effettuato l'erase dovreste avere un messaggio come il seguente:
`Hash of data verified.`
`Leaving...`
`Hard resetting via RTS pin...`
Effettuato questo scollegate il cavo connesso a VCC. Scollegate quindi il cavo collegato a GPIO0 e ricollegate il cavo connesso a VCC. 

## Terzo step: configurazione OTA:
Ora andremo a configurare la rete wi-fi e la repositery da installare. Il dispositivo, una volta avviato genera una sua rete wifi che inizia con **LCM** ed è seguita dagli ultimi numeri del mac address. Per iniziare la configurazione iniziamo con il collegare un dispositivo iOS a questa rete (sarà sufficiente andare in _Impostazioni_ --> _Wi-Fi_ e cercare tra le varie reti raggiungibili la rete che inizia con _LCM-_ e collegarci). Dopo alcuni secondi si aprirà automaticamente una finestra come quella nell'immmagine qui sotto

![](https://www.twibuk.com/upload/photos/2019/03/9Cs5k9YbGvtueHqBeaDP_08_cc4fa9f55661c0c76ef54e0f6c73c54a_image.jpg)

Procedete con questo ordine, assicuratevi di aver seguito tutti e 5 i punti prima di premere il tasto Join!
1. selezionate la rete wifi a cui volete connettere il dispositivo
2. nel campo _Password_ inserite la password della rete wi-fi selezionata
3. sostituite il testo presente nel campo _OTA repositery_ con **lizzus/esp01s-homekit-motion-sensor**
4. non modificare il testo presente nel campo _OTA Binary File_ e quindi lasciate la voce **main.bin**
5. premete il pulsante **Join**
Una volta cliccato il tasto join il vostro device inizierà a scaricare l'ultima release del firmware direttamente dalla repositery GitHub. Questa procedura impiega circa 5-7 minuti. 
To finish initial setup, click Join button and wait about 7 minutes until process finish (While installation is working, device doesn't show anything, and buttons don't work). After that, LED turns on for a couple of seconds and you will be able to add your accessory to your HomeKit ecosystem using Home App.
Note: If installation fails, you must start all process again from step 2.

OTA Config image

Installation without OTA
Download main.bin from Binary Releases, rboot.bin and blank_config.bin.

Then, continue with point 2 of Installation with OTA replacing otaboot.bin with main.bin, and ignore OTA configuration part.

HomeKit setup
In your iOS device, open Home App and follow normal steps to add a new accessory.

Pairing code:

Pairing code image

021-82-017
Pairing setup takes about 30 seconds. Once pairing has finished right, LED turns on for a few seconds.

Note: If pairing fails, you can unpower your device, repower it, and start HomeKit setup again (Wifi settings keep configured).



All configured settings has been removed and device is restarting. This removes HomeKit and wifi settings, and your device will go to Access Point mode next time in order to reconfigure wifi (Now device is called RavenCore- followed of last MAC address), but NOT remove OTA repo settings.