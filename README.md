<p align="center">
  🇩🇪 Deutsch · <a href="README.en.md">🇬🇧 English</a> · <a href="README.fr.md">🇫🇷 Français</a> · <a href="README.es.md">🇪🇸 Español</a>
</p>

<p align="center">
  <img src="screenshots/hero.png" alt="IMG Performer" width="100%">
</p>

<h1 align="center">IMG Performer</h1>

<p align="center">
  <strong>WebP/AVIF-Konvertierung und KI-Bildkennzeichnung nach EU AI Act für WordPress – direkt auf Ihrem eigenen Server.</strong><br>
  Keine Cloud, kein Konto, kein Monatskontingent.
</p>

<p align="center">
  <a href="https://wordpress.org/plugins/enfants-img-performer/"><img src="https://img.shields.io/wordpress/plugin/v/enfants-img-performer?label=WordPress.org&color=2271b1" alt="WordPress.org-Version"></a>
  <a href="https://wordpress.org/plugins/enfants-img-performer/"><img src="https://img.shields.io/wordpress/plugin/installs/enfants-img-performer?label=aktive%20Installationen&color=2271b1" alt="Aktive Installationen"></a>
  <a href="https://wordpress.org/plugins/enfants-img-performer/"><img src="https://img.shields.io/wordpress/plugin/tested/enfants-img-performer?label=getestet%20bis&color=2271b1" alt="Getestet bis"></a>
  <img src="https://img.shields.io/badge/PHP-7.4%2B-777bb4" alt="PHP 7.4+">
  <img src="https://img.shields.io/badge/Kostenlos-WebP%20%2B%20KI--Kennzeichnung-brightgreen" alt="Kostenlose Version">
  <img src="https://img.shields.io/badge/DSGVO-lokale%20Verarbeitung-blue" alt="DSGVO">
</p>

<p align="center">
  <a href="https://wordpress.org/plugins/enfants-img-performer/"><strong>Download</strong></a> ·
  <a href="https://img-performer.enfants.de/">Website</a> ·
  <a href="https://img-performer.enfants.de/features">Funktionen</a> ·
  <a href="https://img-performer.enfants.de/compliance">Compliance</a> ·
  <a href="https://img-performer.enfants.de/#pricing">Preise</a> ·
  <a href="https://img-performer.enfants.de/entwickler#release-historie">Changelog</a> ·
  <a href="https://wordpress.org/support/plugin/enfants-img-performer/">Support</a>
</p>

---

## Warum noch ein Bild-Plugin?

Viele Bildoptimierer laden Ihre Dateien zu einem Drittanbieter hoch und begrenzen Sie pro Monat. **IMG Performer konvertiert lokal** mit der PHP-Bibliothek GD. Für die Konvertierung und die Kennzeichnung KI-generierter Bilder verlassen Ihre Bilder Ihren Server nicht – das ist für Websites in Deutschland, Österreich und der Schweiz ein klarer Vorteil bei der DSGVO.

Seit dem **2. August 2026** gilt Artikel 50 der EU-KI-Verordnung (EU AI Act); die Übergangsfrist für ältere Systeme ist am 2. Dezember 2026 abgelaufen. Wen welche Pflicht trifft (Anbieter oder Betreiber), regelt der Artikel unterschiedlich – das ist keine Rechtsberatung. WordPress entfernt beim Erzeugen der Vorschaubilder eingebettete Herkunftsangaben. Für die Kennzeichnung KI-generierter Bilder braucht es deshalb eine eigene Lösung. Das Plugin übernimmt das direkt beim Upload.

## Funktionen

### Konvertierung

- Wandelt JPEG- und PNG-Uploads automatisch in **WebP** um – unbegrenzt und kostenlos
- Konvertiert alle registrierten Bildgrößen (Thumbnail, Medium, Large, eigene Größen)
- Schreibt `src`, `srcset`, `href` (Lightbox) und Lazy-Load-Attribute im Frontend um
- Löscht die WebP-Dateien, wenn das Original gelöscht wird
- Qualität einstellbar von 1 bis 100, Aktivitätsprotokoll für jede Konvertierung
- Optionaler CO₂-Spar-Zähler (anonyme Statistik nur per Opt-in)

### KI-Bildkennzeichnung nach EU AI Act (Art. 50)

- Erkennt KI-Herkunft in neuen Uploads (eingebettete Metadaten wie C2PA-Manifeste, sofern vorhanden)
- Schreibt eine eigene, hosting-unabhängige Kennzeichnung in das Original und jede erzeugte Bildgröße – ohne Imagick
- Zeigt im Frontend ein sichtbares **Badge „KI-generiert"** an, abschaltbar
- Automatische Einstufung in der Mediathek mit einem Klick korrigieren
- Statusspalten für KI-Kennzeichnung und Alt-Text sowie ein Filter für noch ungeprüfte Bilder
- Erkennt Adobe Content Credentials (Verweis auf das Cloud-Manifest in der Datei) und stuft solche Bilder als „KI-bearbeitet“ ein
- **Dekorative Bilder:** Checkbox „Dekorativ“ im Mediathek-Dialog (Ausgabe mit leerem `alt=""`), Alt-Text-Filter „Fehlt · Vorhanden · Dekorativ“ und Mehrfachaktionen in der Mediathek
- Erzeugt für KI-gekennzeichnete Beitragsbilder ein `og:image` (1200×630) mit Kennzeichnung

### PRO

- **AVIF-Konvertierung**, meist kleiner als WebP
- **Bulk-Konvertierung** der gesamten Mediathek
- **KI-Alt-Text-Generator** (WCAG 2.1 AA) mit Ihrem eigenen API-Schlüssel: Mistral, Claude, OpenAI, jeder OpenAI-kompatible Endpunkt (auch selbst gehostet) oder der WordPress-KI-Connector ab WordPress 7.0
- **Regelprüfung** für erzeugte Alt-Texte (zehn Regeln, z. B. Floskeln, Dateinamen, zu lang oder zu kurz): auffällige Texte werden markiert und lassen sich filtern
- Automatische Erkennung dekorativer Bilder bei neuen Uploads
- Optionaler Hinweis im Alt-Text von Bildern, die als KI-generiert eingestuft sind
- **Eigenes Label:** ein eigenes Bild als KI-Badge hochladen, auch im `og:image`
- **Label-Export:** Bild mit eingebrannter KI-Kennzeichnung für die Nutzung außerhalb von WordPress, einzeln oder als ZIP
- **Social Publisher:** Mit installiertem und lizenziertem [Social Publisher](https://wordpress.org/plugins/social-publisher/) ab 1.12.0 geht ein KI-gekennzeichnetes Bild mit eingebranntem Label zu LinkedIn, weil Plattformen Metadaten beim Upload entfernen
- **WP-CLI** für Konvertierung, Alt-Texte und Label-Scan

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="screenshots/screenshot-2.png" alt="Einstellungen"><br><sub>Einstellungen und CO₂-Zähler</sub></td>
    <td width="50%"><img src="screenshots/screenshot-4.png" alt="Einstellungen KI-Kennzeichnung"><br><sub>Einstellungen zur KI-Kennzeichnung</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/screenshot-6.png" alt="Mediathek"><br><sub>Mediathek mit Statusspalten und Filter für ungeprüfte Bilder</sub></td>
    <td width="50%"><img src="screenshots/screenshot-8.png" alt="Badge im Frontend"><br><sub>Sichtbares Badge im Frontend</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/screenshot-9.png" alt="Größenvergleich"><br><sub>Original-PNG 2,1 MB → WebP 87 KB → AVIF 110 KB (PRO)</sub></td>
    <td width="50%"><img src="screenshots/screenshot-10.png" alt="Größenvergleich"><br><sub>JPEG 329 KB → WebP 119 KB → AVIF 142 KB (PRO)</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/screenshot-13.png" alt="PRO-Funktionen"><br><sub>PRO: AVIF, Bulk und KI-Alt-Texte</sub></td>
    <td width="50%"><img src="screenshots/screenshot-17.png" alt="KI-Alt-Text"><br><sub>PRO: erzeugter Alt-Text, Bildunterschrift und Beschreibung</sub></td>
  </tr>
</table>

## Installation

1. Im WordPress-Backend unter **Plugins → Neu hinzufügen** nach **IMG Performer** suchen, oder [auf WordPress.org herunterladen](https://de.wordpress.org/plugins/enfants-img-performer/).
2. Plugin aktivieren.
3. Unter **Einstellungen → IMG Performer** die Qualität festlegen.

**Voraussetzungen:** WordPress 6.0+, PHP 7.4+, GD mit WebP-Unterstützung (`imagewebp`). AVIF (PRO) braucht PHP 8.1+ mit AVIF-Unterstützung in GD oder Imagick mit AVIF. Ohne diese Unterstützung wird WebP ausgeliefert.

## Kostenlos oder PRO

| | Kostenlos | PRO |
|---|:---:|:---:|
| WebP-Konvertierung, unbegrenzt | ✅ | ✅ |
| KI-Kennzeichnung nach EU AI Act und Badge | ✅ | ✅ |
| `og:image` mit KI-Kennzeichnung | ✅ | ✅ |
| AVIF-Konvertierung | | ✅ |
| Bulk-Konvertierung | | ✅ |
| KI-Alt-Text-Generator (eigener API-Schlüssel) | | ✅ |

## Datenschutz (DSGVO)

Konvertierung und Kennzeichnung KI-generierter Bilder laufen vollständig auf Ihrem Server. Die kostenlose Version braucht keinen API-Schlüssel und sendet weder Bilddaten noch personenbezogene Daten an externe Dienste. Die einzige optionale externe Verbindung ist die CO₂-Statistik per Opt-in. Sie übermittelt nur die insgesamt gesparten Bytes und eine zufällige, anonyme Site-ID – keine Domain, keine IP-Adresse.

Der KI-Alt-Text in PRO funktioniert anders: Das Bild geht an den KI-Anbieter, dessen API-Schlüssel Sie eintragen. Dafür brauchen Sie einen Auftragsverarbeitungsvertrag (AVV) mit diesem Anbieter. Mistral ist ein Anbieter mit Sitz in Frankreich; Serverstandort und AVV bitte im Trust-Center des Anbieters prüfen.

## Quellcode und Lizenz

Das kostenlose Plugin ist Open Source unter **GPL-2.0 oder neuer** und wird über [WordPress.org](https://de.wordpress.org/plugins/enfants-img-performer/) verteilt. Der Quellcode liegt nicht in diesem Repository. Es enthält nur README, Screenshots und Links. PRO ist ein eigenes, kommerzielles Plugin.

## Links und Support

- Website: [img-performer.enfants.de](https://img-performer.enfants.de/)
- Support-Forum: [wordpress.org/support/plugin/enfants-img-performer](https://wordpress.org/support/plugin/enfants-img-performer/)
- Entwickelt von [enfants terribles](https://enfants.de), Hamburg
