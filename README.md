# USB Camera · Android 10

[Download the signed APK](https://github.com/krixoko/usb-camera-android10/releases/latest/download/USB-Camera-Android-10.apk) · [SHA-256](https://github.com/krixoko/usb-camera-android10/releases/latest/download/SHA256SUMS.txt) · [Privacy / Datenschutz](PRIVACY.md)

## English

**New in 1.0.3** – If Android initially reports a USB device without interfaces, the app checks again three times. If Android gives no permission response for 30 seconds, the app verifies access and offers a retry if needed. If Android blocks installation, leave Play Protect enabled and contact support.

Use this compatibility edition **only on Android 10** if [USB Video Camera](https://play.google.com/store/apps/details?id=com.usbvideocamera) cannot obtain permission for a USB camera. First check for system updates. A phone with USB host support, a compatible camera and an OTG adapter are required. This edition uses an older Android compatibility target (API 27). Some Android 10 firmware rejects USB video permission requests from newer apps. The workaround cannot guarantee a picture.

1. Download the APK from this repository's Releases page. Check its SHA-256 against the checksum file. This is a separate app, so keep your original installation.
2. Open the APK. If you trust the source, allow this install from your browser or file manager. Turn that permission off again afterwards. Leave Play Protect enabled.
3. Open **USB Camera · Android 10**. Connect the camera, choose this app when prompted and grant camera and USB access. You can try the demo first.
4. If the camera still fails, open **More options → Check connection**. Review the report before sharing it with support. Do not post personal data or recordings in public.

Package `com.alexoko.usbcameraandroid10`. Version 1.0.3 includes a labeled AliExpress affiliate banner. We may earn a commission on purchases. There are no in-app purchases. Firebase Analytics and Crashlytics stay off until you agree. To change your choice, open **More options → Usage statistics and crash reports**. This APK receives no automatic Play updates. For updates use the same release page. To switch back, disconnect the camera and remove this compatibility edition or clear its USB defaults. Back up important recordings first.

## Deutsch

**Neu in 1.0.3** – Wenn Android für ein USB-Gerät zunächst keine Schnittstellen meldet, prüft die App dreimal nach. Bleibt die Freigabeantwort 30 Sekunden lang aus, prüft sie den tatsächlichen Zugriff und bietet bei Bedarf einen neuen Versuch an. Falls Android die Installation blockiert, lass Play Protect eingeschaltet und kontaktiere den Support.

Diese Ausgabe ist **nur für Android 10** gedacht, wenn [USB Video Camera](https://play.google.com/store/apps/details?id=com.usbvideocamera) keine USB-Freigabe erhält. Prüfe zuerst, ob ein Systemupdate verfügbar ist. Du brauchst ein Handy mit USB-Host, eine kompatible Kamera und einen passenden OTG-Adapter. Die App verwendet eine ältere Ziel-API (27), weil manche Android-10-Geräte USB-Videoanfragen neuerer Apps ablehnen. Ob die Kamera ein Bild liefert, hängt auch von Gerät und Firmware ab.

1. Lade die APK über den Link oben herunter. Vergleiche die SHA-256-Prüfsumme. Die reguläre App kann installiert bleiben.
2. Öffne die Datei. Erlaube die Installation aus dem Browser oder Dateimanager nur, wenn du der Quelle vertraust. Entziehe diese Erlaubnis danach wieder. Lass Play Protect eingeschaltet.
3. Öffne **USB Camera · Android 10**, schließe die Kamera an und wähle diese App im USB-Dialog. Erlaube den Kamera- und USB-Zugriff. Zum Ausprobieren gibt es ein Demobild.
4. Bei Problemen öffne **Mehr Optionen → Verbindung prüfen**. Prüfe den Diagnosebericht vor dem Versand an den Support. Bitte veröffentliche keine persönlichen Angaben oder Aufnahmen.

Version 1.0.3 zeigt ein gekennzeichnetes AliExpress-Partnerbanner. Bei Käufen erhalten wir ggf. eine Provision. Es gibt keine In-App-Käufe. Firebase Analytics und Crashlytics starten erst nach deiner Zustimmung. Ändere deine Wahl unter **Mehr Optionen → Nutzungsstatistik und Absturzberichte**. Updates erhältst du manuell über diese Seite. Für die Rückkehr zur regulären App trenne die Kamera und deinstalliere die Kompatibilitätsausgabe oder lösche deren USB-Standardzuordnung. Sichere wichtige Aufnahmen vorher.

## Release 1.0.3 (4)

- APK size: 12,015,752 bytes
- Signing certificate SHA-256: `42f14151d937529a4484ec5bf30a62d2c7ca7a92581978b08cecccb197040e29`
- APK SHA-256: `1160b94d55ba93cf021ba397c39ed0e4bbed9eb83dab296ac6672750a078082c`
- Version 1.0.3 was installed over 1.0.2 on a OnePlus Nord running Android 10. The live USB feed was verified with 1.0.2 on that phone. Camera streaming was not retested with 1.0.3.
- Das Update von 1.0.2 auf 1.0.3 wurde auf einem OnePlus Nord mit Android 10 geprüft. Das USB-Livebild wurde dort mit 1.0.2 bestätigt. Mit 1.0.3 wurde es noch nicht erneut getestet.

## Distribution

The app is distributed as a signed binary. Third-party notices are included in the APK. The release includes the source and build instructions for the replaceable libusb libraries. The application source is private.
