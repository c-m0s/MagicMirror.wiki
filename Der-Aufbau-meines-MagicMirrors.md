MagicMirror

# Die Idee, im Original
Der Ur-MagicMirror von michaelteeuw in seinem Blog: [Magic Mirror](http://michaelteeuw.nl/post/80391333672/magic-mirror-part-i-the-idea-the-mirror)
# Der Aufbau meines Magic Displays
bei mir läuft die Software schon eine Weile und daher auf einem 
*  Raspberry Pi 2 Model B (läuft natürlich auch auf RaspPi 3) [Raspberry Pi](https://github.com/MichMich/MagicMirror#raspberry-pi)
*  mit 8GB SD-Karte (microSD)

und hängt im Wlan, durch einen
*  Edimax EW-7811UN Wireless USB Adapter, 150 Mbit/s, IEEE802.11b.

Der Pi benötigt eine Stromversorgung - 5V, min. 2A (für stabilen Pi-Betrieb) auf MicroUSB.

Ich bekomme diese aus dem Monitor, denn ich habe mir einen Monitor ausgesucht, der über ein USB-Hub verfügt, das genug Power hat (ein alter Dell 19 Zoll, den ich vertikal nutze). 

*  [Dell UltraSharp 1907FP](https://www.ebay.de/sch/i.html?_from=R40&_trksid=m570.l1313&_nkw=Dell+UltraSharp+1907FP&_sacat=0)

Somit kann ich Monitor und Pi über den Monitor-Powerknopf ein- und ausschalten, da dieser auch das USB-Hub ein- und ausschaltet und dadurch den RPi. Das kann man natürlich auch anders machen. [Z.B. hier.](http://michaelteeuw.nl/post/82565319113/magic-mirror-part-iv-install-the-hardware)

Dann braucht es noch eine Videosignal-Verbindung von Pi zum Monitor, Pi-Ausgang ist HDMI und mit Adapter oder speziellen Kabel geht man auf den Monitor, bei mir DVI.

*  HDMI-Kabel [z.B. deleyCON 0,5m HDMI Kabel   SLIM   High Speed mit Ethernet (Neuster Standard)   3D   4K](https://www.amazon.de/dp/B0098HD6SY/ref=cm_sw_em_r_mt_dp_U_bXkfCb9QGX8R4)
*  HDMI-auf-DVI-Adapter [z.B. Rankie DVI auf HDMI Adapter, Vergoldet 1080P HDTV Konverter, 2 Stück, Schwarz von Rankie-Direct UK](https://www.amazon.de/dp/B00ZMVGTA2/ref=cm_sw_em_r_mt_dp_U_eXkfCbB1V1W4N)

An die Wand gebracht habe ich das Display hiermit:
*  Monitorhalterung [z.B. RICOO Monitorhalterung Monitor Wandhalterung Starr F0311 Universal LCD TV TFT Flach Wand Halterung](https://www.amazon.de/dp/B00PC7G28K/ref=cm_sw_em_r_mt_dp_U_2zkfCb4DYMNBW)

Dazu habe ich den Pi in ein gedrucktes Gehäuse gesteckt und einfach hinter das Display geklemmt: 
*  Gehäuse für den Pi.
Z.B. diese hier: [Raspberry Pi (Model B) case with 75mm VESA mount](https://www.thingiverse.com/make:436599) auf Thingivers, zum selbstausdrucken.
![Foto des Gehäuses auf Thingivers.](https://cdn.thingiverse.com/renders/16/2d/f8/1a/88/5d6d8cf8748def4ec1ea9aec8b9bf272_preview_featured.JPG)

## Die MagicMirror-Software
Die Software für den RPi wurde von [michaelteeuw](http://michaelteeuw.nl) als open source veröffentlicht und zur Smart Mirror Platform ausgebaut: [MagicMirror²](https://github.com/MichMich/MagicMirror). Dem kann man einfach folgen. Es gibt hier auch eine große Zahl von [Third-Party-Modulen](https://github.com/MichMich/MagicMirror/wiki/3rd-party-modules), die sich einfach integrieren lassen.

![](https://live.staticflickr.com/65535/48338118702_9a25af4e7c_z.jpg)

## Aus dem Display wird ein Spiegel
Lange hatte ich den Monitor ohne Verkleidung im Badezimmer hängen, da ich online keine Möglichkeit gefunden habe einen halbdurchlässigen Spiegel zu bestellen. Ein lokaler Glaserladen in meiner Nähe hat leider am Telefon immer auf Email verwiesen und  dann auf Emails nicht reagiert.
Lange dachte ich der Monitor wäre auch ohne Cover wäre "gut-genug" (meine Frau hat ihn so akzeptiert). 
Nun habe ich das Projekt aber wieder begonnen und Zeit gefunden mal einen anderen lokalen Glaser zu suchen und anzusteuern (Baumarkt konnte auch nicht helfen).

Seit kurzem habe ich nun endlich einen “Spionagespiegel” vom Glaser in der Stadt, um den Monitor zu verkleiden. Bisher habe ich den Spiegel nur diavorgehalten, und das das sieht supergut aus, muss ich sagen. Sehr edel und es versteckt/kaschiert diese Technik tatsächlich sehr gut. 
Sehr nun muss ich das ganze nur noch vor den Monitor montieren. Kleben alleine vertraue ich nicht, weil der Spiegel ziemlich schwer ist.
Das ist das nächste ToDo.

* [x] Spiegel vor dem Display befestigen.

Der Spiegel wurde vom Glaser ist auf die Außenmaße des Monitors zugeschnitten. Mit transparentem Silikon aus dem Baumarkt habe ich den Spiegel von vorne auf den dünnen Kunststoffrahmen des Monitors geklebt. 

Da hierdurch die Bedienelemente des Monitors unzugänglicheren, habe ich mit ein 
*  [Kaltgerätekabel mit Schalter](https://www.google.de/aclk?sa=l&ai=DChcSEwjm8by_oMbjAhXN5ZoKHWmqB2AYABAbGgJsbQ&sig=AOD64_0VLAdNTuRjuokNoCXbTrCBNAMrnw&ctype=5&q=&ved=0ahUKEwjd0rm_oMbjAhUHWZoKHS0eDQ0QpysIMA&adurl=) ergänzt, um eine einfache Möglichkeit zu haben das Display ein- und auszuschalten.

## Das Ergebnis:

![Mein Ergebnis: Magically.](https://live.staticflickr.com/65535/48338118787_201f800b0b_z.jpg)