# PresentInk

**Zeig, was du meinst.**

[English](README.md)

Live-Anmerkungen auf dem Bildschirm für macOS, mit einer Begleit-App für das iPad und den Apple Pencil.

Zeichne über eine Präsentation, eine Website oder eine Software-Vorführung, ohne den Inhalt darunter zu verändern. Verwende Tastatur und Trackpad des Mac oder zeichne auf dem iPad, während du dort den gewählten Mac-Bildschirm siehst.

**Version 0.9.2 (Build 18)** verwendet dieselbe Versionsnummer für den Mac, die iPad-Begleit-App und die Kurzbefehle-Erweiterung auf dem Mac. Deutsch und US-Englisch sind enthalten. PresentInk ist weiterhin eine Entwicklungsfassung. Anmerkungen werden beim Beenden der App nicht gespeichert. Wichtige Anmerkungen vor einem Neustart oder vor dem Einspielen einer neuen Fassung abschließen oder festhalten.

Vorhandene Anmerkungen lassen sich ohne eigenes Auswahlwerkzeug direkt ziehen: aus der Mitte verschieben, Endpunkte von Linien anpassen, Rechtecke und Ellipsen an den Ecken des umgebenden Rahmens drehen und an den Kantenmitten in der Größe ändern. Shift auf dem Mac oder der Schalter für Proportionen und Raster auf dem iPad behält das Seitenverhältnis bei. Eingabe mit Finger und Pencil ist möglich; der Pencil hat Vorrang, und ein Filter blendet Berührungen durch den Handballen aus. Die Folienpfeile auf Mac und iPad blättern weiter und löschen die Anmerkungen, wenn die Steuerung von Keynote bzw. PowerPoint geklappt hat; beim ersten Mal fragt macOS nach der Erlaubnis, die jeweilige App zu steuern. Beide Apps müssen gemeinsam aktualisiert werden (Übertragungsprotokoll 9).


Siehe die [Versionshinweise zu 0.9.2](Docs/ReleaseNotes-0.9.2.md) (Englisch), die [Übersicht der Dokumentation](Docs/README.md) und den [Prüfstand](BUILD-STATUS.md).

## Funktionen

- Stift, Textmarker, Linie, Pfeil, Rechteck, Ellipse, Radierer für ganze Striche und Text.
- Beim Zeichnen von Formen auf dem Mac Shift gedrückt halten, um Proportionen oder Winkel festzulegen.
- Eine wiederverwendbare Info-Ansicht mit Platzhalter für die Website, GitHub-Link, Hinweis auf die Software-Leitung, Copyright und dem vollständigen MIT-Lizenztext, auch ohne Internet.
- Schwebende Drawer zum direkten, rückgängig machbaren Löschen und zur schnellen Wahl von Werkzeug, Farbe und Strichstärke. Anmerkungen und Mac-Drawer lassen sich unabhängig voneinander ausblenden.
- Zentrale Zeichen-Einstellungen auf dem Mac: Farbpaletten, Deckkraft, Grenzen der Strichstärke, Schnellwahl-Stärken, Druckempfindlichkeit des Pencil und benannte Profile.
- Wahl des Zielbildschirms. Ändert sich die Bildschirmanordnung von selbst, bleiben Anmerkungen und Rückgängig-Verlauf erhalten; ein bewusst gewählter Bildschirmwechsel fragt nach, bevor vorhandene Anmerkungen gelöscht werden.
- Eigene Aktionen für Apple Kurzbefehle mit wählbaren Ausgabewerten sowie ein AppleScript-Verzeichnis.
- Eine iPad-Begleit-App mit Pencil-Eingabe, gesicherter Verbindung im lokalen Netz und wahlweise einer Vorschau des Mac-Bildschirms.
- Unterstützung für das Präsentationsfenster von Keynote. Bestätigt sind Anmerkungen vom iPad auf den Mac, direktes Zeichnen auf dem Mac, Werkzeugwahl im Drawer und Control–Option–A in Keynote; das ist keine Zusage für alle Kombinationen aus Vollbild und Bildschirmen.

## Bekannte Probleme und offene Punkte

**Das Vollbild von LibreOffice Impress funktioniert in der gemeldeten Präsentationsumgebung mit 0.9.2 (Build 18) nicht.** Der Mac-Drawer und vom iPad gesendete Anmerkungen können über der Bildschirmpräsentation unsichtbar bleiben. Eine Fenstererkennung ist eingebaut, hat den Fehler auf dem Gerät aber nicht behoben; das Vollbild von LibreOffice ist nicht geprüft.

- [ ] **Offen: Anmerkungen über dem Vollbild von LibreOffice Impress reparieren.** Die Reihenfolge von Fenstern und Spaces auf den echten Präsentationsbildschirmen nachstellen, Mac-Drawer und Anmerkungen vom iPad wiederherstellen und Eingabe mit Maus und Trackpad prüfen, bevor das als unterstützt gilt.

## Voraussetzungen

- Ein Mac mit **macOS 27 oder neuer**.
- **Xcode 27.2** mit den SDKs für macOS und iPadOS 27, wie in der geprüften Bauumgebung.
- Für die Begleit-App: ein iPad mit **iPadOS 27 oder neuer**; ein Apple Pencil wird empfohlen.
- Eine Apple ID in Xcode, um die Mac-App, ihre Kurzbefehle-Erweiterung und die iPad-App zu signieren. **Mit einer kostenlosen Apple ID (Personal Team) starten Mac- und iPad-App nach 7 Tagen nicht mehr** und müssen über Xcode neu installiert werden. Mit dem kostenpflichtigen Apple Developer Program hält eine Installation ein Jahr.
- Python 3, um die Hilfe für den Offline-Gebrauch und das Quellcode-ZIP zu erzeugen. Zum Ausführen der Apps wird Python nicht gebraucht.

Die beiden Swift-Pakete liegen im Projekt bei. Zum Bauen sind weder ein OpenAI-API-Schlüssel noch ein Cloud-Dienst noch das Herunterladen fremder Pakete nötig.

## In Xcode bauen und starten

1. Den Quellcode herunterladen oder klonen und **`PresentInk.xcodeproj`** öffnen.
2. `Config/Signing.local.xcconfig` anlegen (wird von Git ignoriert), mit deiner Team-Kennung: `DEVELOPMENT_TEAM = DEINETEAMID`. Alle Ziele lesen sie von dort, so nutzen **PresentInkMac** und **PresentInkShortcuts** dasselbe Team, wie es ihre gemeinsame Schlüsselbund-Gruppe verlangt. Unter **Signing & Capabilities** das Team leer lassen und die automatische Signierung eingeschaltet lassen. Der iPad-Simulator baut auch ohne diese Datei.
3. Schema und Ziel passend wählen:

| App | Schema | Ziel |
| --- | --- | --- |
| Mac | `PresentInkMac` | **My Mac** |
| iPad, echtes Gerät | `PresentInkCompanion` | Dein angeschlossenes iPad |
| iPad-Simulator | `PresentInkCompanion` | Ein installierter iPad-Simulator |

4. **Command–R** drücken.

`PresentInk` gibt es als älteren Zweitnamen für das Mac-Schema. **Für das Mac-Schema kein iPad als Ziel wählen.** „Mismatched platform“ heißt, dass Schema und Gerät nicht zusammenpassen; das Base SDK des Mac-Ziels zu ändern löst das nicht.

Ein echtes iPad in Xcode koppeln und ihm vertrauen, auf Nachfrage den Entwicklermodus einschalten und, falls sie fehlt, die iPadOS-Plattform in Xcode installieren. Die Begleit-App ist eine eigene App und nicht in die Mac-App eingebettet.

### Signierung und eigene App-Kennung

Die Team-Kennung steht nie im Repository und nicht in weitergegebenen Quellcode-ZIPs. Dein eigenes Team gehört wie oben beschrieben in `Config/Signing.local.xcconfig`. Wer für einen eigenständigen Ableger eine neue Bundle-Kennung verwendet, passt die Kennungen der Mac-App und der Erweiterung, die Schlüsselbund-Gruppen, die Entitlements und die Suche nach der Mac-Bundle-Kennung in `Apps/macOS/ShortcutAutomation.swift` einheitlich an. Vor dem Umbenennen nach `de.presentink` suchen.

**Beim Installieren in den Programme-Ordner das ganze, richtig signierte Paket `PresentInk.app` kopieren.** Ein unsigniertes oder nur ad hoc signiertes Programm ohne die nötigen Entitlements kommt nicht an die gemeinsame Schlüsselbund-Gruppe der Kurzbefehle und meldet unter Umständen **−34018**. Signierung oder Schlüsselbund-Schutz nicht entfernen, um das zu umgehen.

Eine Entwicklungsfassung ist keine notarisierte, öffentliche Ausgabe. Signierung für die Weitergabe, Notarisierung und Einreichung im App Store sind eigene Schritte.

## Im Terminal bauen

Diese Befehle im Ordner ausführen, in dem `PresentInk.xcodeproj` liegt:

```sh
./Tools/build.sh mac
./Tools/build.sh ipad
./Tools/build.sh simulator
```

Optionale Abweichungen:

```sh
DEVELOPMENT_TEAM=DEINE_TEAM_ID ./Tools/build.sh mac
CONFIGURATION=Release ./Tools/build.sh mac
```

Ohne `Config/Signing.local.xcconfig` (oder `DEVELOPMENT_TEAM=…`) brechen die Bauten für Mac und iPad mit „requires a development team“ ab. Fehlen Provisioning-Profile, einmal aus Xcode bauen, damit die automatische Signierung sie anlegt. Der Simulator-Bau schaltet die Signierung ab, die Bauten für Mac und echtes Gerät nicht. Das Skript baut nur: Es installiert, startet oder ersetzt keine laufenden Apps.

| Bau | Ergebnis (Debug) |
| --- | --- |
| Mac | `build/mac/Build/Products/Debug/PresentInk.app` |
| iPad | `build/ipad/Build/Products/Debug-iphoneos/PresentInk Companion.app` |
| Simulator | `build/simulator/Build/Products/Debug-iphonesimulator/PresentInk Companion.app` |

## Ein iPad verbinden

1. Mac und iPad mit demselben lokalen Netz verbinden.
2. Auf dem Mac im Verbindungsmenü bzw. -fenster die Verbindung für die Begleit-App starten.
3. Die Begleit-App öffnen und **Mac verbinden** wählen. Den Zugriff auf das lokale Netz erlauben, wenn danach gefragt wird.
4. Einmal den 32-stelligen Kopplungsschlüssel des Mac eingeben und den gefundenen Mac wählen. Eine erfolgreiche Kopplung wird im Schlüsselbund beider Geräte gespeichert.
5. Mit dem Pencil zeichnen. Das Zeichnen mit der Maus auf dem Mac kann ausgeschaltet bleiben, solange das iPad die Eingabe liefert.
6. Auf dem iPad die Vorschau des Mac-Bildschirms anfordern und auf dem Mac bestätigen. Für die Vorschaubilder braucht macOS die Erlaubnis zur Bildschirmaufnahme; sie ist unabhängig von der Kopplung.

Ein neu eingegebener Schlüssel ersetzt nach dem Zurücksetzen der Kopplung einen gespeicherten Schlüssel. Gefunden werden die Geräte über Bonjour; die Verbindung ist mit TLS-PSK gesichert. Gast-WLAN oder abgeschottete Geräte im WLAN können die Verbindung verhindern. Es gibt keine Eingabe einer IP-Adresse, keine Kopplung per QR-Code und keine Weiterleitung über das Internet.

**Sidecar und die Begleit-App schließen sich gegenseitig aus.** Für die Begleit-App das iPad als normales iPad mit laufender App verwenden, nicht als Sidecar-Bildschirm.

## Wichtige Bedienelemente

| Tastenkürzel | Wirkung |
| --- | --- |
| **Control–Option–A** | Zeichnen auf dem Mac bzw. Steuerung der Präsentation umschalten |
| **Control–Option–W** | Mac-Drawer zeigen oder verkleinern, auch einen ganz ausgeblendeten wieder öffnen |
| **Control–Option–Escape** | Notausstieg: Eingabe freigeben und Anmerkungen ausblenden |
| **P / H / L / A / R / O / E / T** | Stift / Textmarker / Linie / Pfeil / Rechteck / Ellipse / Radierer / Text |
| **V / Escape** | Zeichenmodus verlassen |
| **Shift beim Ziehen** | Form festlegen |

Die Werkzeugtasten mit einem Buchstaben wirken nur, wenn die Zeichenfläche aktiv ist; sonst gehen die Tasten an die Präsentations-App. Die Augen-Taste des Drawers blendet Anmerkungen ein und aus; die X-Taste blendet den Mac-Drawer ganz aus. Der Schalter „Mac-Drawer“ auf dem iPad zeigt ihn wieder.

## AppleScript und Kurzbefehle

In Apple Kurzbefehle nach **PresentInk** suchen. Die Mac-App muss bereits laufen; die Aktionen starten sie nicht von selbst. Ausgabevariablen liefern einzelne Werte zu Status, Bildschirm und Einstellungen, ohne dass du JSON selbst auswerten musst.

Im Skripteditor das Verzeichnis der installierten App öffnen und **PresentInk Suite → application** wählen. `set` und `get` sind Befehle der Sprache AppleScript, keine eigenen Einträge im Verzeichnis der App.

```applescript
tell application "PresentInk"
    set current tool to "pen"
    set ink color to "red"
    set stroke width to 4
    set annotations visible to true
    set drawing enabled to true
    get stroke width
end tell
```

Lesbare und schreibbare Eigenschaften: `drawing enabled`, `annotations visible`, `drawer state`, `current tool`, `ink color`, `stroke width`, `display index`, `connection enabled` und `preview enabled`. `status` und `available displays` sind nur lesbare JSON-Texte. Die meisten ausdrücklichen Befehle geben weiterhin den vollständigen Status als JSON zurück. Einzelne Zuweisungen von Eigenschaften werden nicht als Einheit ausgeführt.

Kennungen für die Automatisierung und Schlüssel im Übertragungsformat bleiben englisch und in allen Sprachen der Oberfläche gleich. Für Werkzeuge und Farben werden deutsche und englische Werte angenommen.

## Datenschutz und Berechtigungen

ScreenCaptureKit nimmt den gewählten Bildschirm nur für eine ausdrücklich eingeschaltete Vorschau auf. Die Vorschaubilder gehen an das gekoppelte iPad; die App speichert sie nicht auf der Festplatte. Die Fenster von PresentInk (Anmerkungsebene und Drawer) sind von der Aufnahme ausgenommen, damit Anmerkungen nicht doppelt erscheinen; freigegebene Hilfe- und Einstellungsfenster können mit aufgenommen werden. Kopplung und die lokale Brücke zu den Kurzbefehlen verwenden getrennte Schlüsselbund-Einträge. Ein Cloud-Konto oder ein Analysedienst wird nicht gebraucht.

Die Berechtigungen für Bildschirmaufnahme, lokales Netz und AppleScript-Steuerung verwaltet das Betriebssystem. Die App kann diese Abfragen nicht umgehen. Die Bildschirmvorschau endet, wenn die Sitzung pausiert; wie die Verbindung danach wieder aufgebaut wird und wann genau das System fragt, kann sich unterscheiden.

## Sprachen

Dieselbe App unterstützt **Deutsch und US-Englisch**. Die Oberfläche folgt der Spracheinstellung des Systems für die einzelne App; zum Testen von Englisch im Xcode-Schema unter **Run → Options → App Language** Englisch wählen. Nach einem Sprachwechsel neu starten, nachdem du Anmerkungen abgeschlossen oder festgehalten hast. Eine eigene US-Bundle-Kennung oder eine eigene Kopplung ist nicht nötig.

AppKit-Beschriftungen, SwiftUI-Ansichten, gemeinsame Zeichen- und Fehlermeldungen, Texte zu Berechtigungen, Beschriftungen der App Intents und die Offline-Hilfe sind übersetzt. Fehlermeldungen des Systems erscheinen in der Sprache des Systems. Gespeicherte Profilnamen und eigener Text bleiben erhalten, auch vorhandene deutsche Namen voreingestellter Profile. AppleScript-Kennungen und Protokollwerte werden nicht übersetzt.

Die deutschen und englischen `.strings`-Dateien liegen in `Packages/PresentInkCore/Sources/PresentInkCore/Resources`. Die Oberfläche verwendet zur Laufzeit `inkLocalized`; App Intents behalten feste Schlüssel für die Übersetzung durch das System und das Auslesen der Metadaten. Die Sätze für App Shortcuts stehen in `SharedUI/AppShortcuts.xcstrings`. Die englische Hilfe ist `Docs/UserGuide.md`, die deutsche `Docs/Anleitung.md`. Beide HTML-Anleitungen erzeugt `python3 Tools/render_help.py` neu.

## Tests und Dokumentation

```sh
swift test --package-path Packages/PresentInkCore
swift test --package-path Packages/PresentInkLink
python3 Tools/render_help.py
```

Nach Änderungen an der erzeugten Hilfe die Mac-App neu bauen. Der letzte Testlauf bestand **57 Core-Tests und 23 Link-Tests**. Umfang und noch ausstehende Prüfungen auf echter Hardware stehen im [Prüfstand](BUILD-STATUS.md) und in den [Korrekturen aus dem Review](Docs/Review-Fixes.md). Ältere Einträge in diesen Dokumenten sind nur noch Geschichte.

- [Übersicht der Dokumentation](Docs/README.md)
- [Deutsche Anleitung](Docs/Anleitung.md)
- [AppleScript und Kurzbefehle, Nachschlagewerk](Docs/Automation.md)
- [Englische Anleitung](Docs/UserGuide.md)
- [Anleitung zu den Werkzeugen](Tools/README.md) (Englisch)
- [Abnahmeliste für die Hardware](Docs/Acceptance.md)
- [Frühere deutsche Projektübersicht](Docs/Archive/ProjectOverview.de.md)

## Aufbau des Projekts

```text
Apps/macOS/          Anmerkungsebene, Drawer, Menüs, Aufnahme und Automatisierung auf dem Mac
Apps/iPadOS/         Pencil-Begleit-App und Verbindungsoberfläche
Apps/Shortcuts/      Eingebettete AppIntents-Erweiterung
Packages/PresentInkCore/  Zeichenmodell, Geometrie, Einstellungen, Prüfungen
Packages/PresentInkLink/  TLS-Gegenstellen, Nachrichten, Kopplung, Weitergabe der Vorschau
SharedUI/            Gemeinsame Darstellung der Anmerkungen
Docs/                Anleitungen und technische Dokumentation
Tools/               Skripte zum Bauen, für die Hilfe und für das Quellcode-Archiv
```

## Ändern und Quellcode weitergeben

Oberfläche im passenden Ordner unter `Apps` ändern, gemeinsame Zeichenlogik in `PresentInkCore` und das Verbindungsverhalten in `PresentInkLink`. Änderungen am Protokoll verlangen abgestimmte Aktualisierungen von Mac und iPad. Feste Profilnamen und Kennungen für die Automatisierung getrennt von übersetzten Beschriftungen halten. Erzeugte Bauergebnisse nie von Hand bearbeiten.

Ein Quellcode-Archiv zum Weitergeben erstellen:

```sh
python3 Tools/archive.py
# oder ein Ziel außerhalb des Projekts wählen:
python3 Tools/archive.py --output /tmp/PresentInk-source.zip
```

Das ZIP landet standardmäßig neben dem Projekt. Bauergebnisse, persönliche Xcode-Daten, Provisioning-Profile und Zertifikate bleiben draußen, und die Team-Kennung wird aus dem archivierten Projekt entfernt, ohne dein lokales Projekt zu ändern. `SharedUI` ist enthalten, und direkt eingebundene Xcode-Dateien werden geprüft. Neue Quelltexte und Dateien vor dem Weitergeben selbst auf Geheimnisse prüfen; das Archiv-Skript ist kein vollständiger Geheimnis-Scanner. Eine weitergegebene Fassung testest du, indem du ihr ZIP in einen leeren Ordner entpackst und dort beide Schemata baust.

## Ohne Gewähr, ohne Support

Dies ist ein privates Hobbyprojekt, entstanden in meiner Freizeit. Es wird so bereitgestellt, wie es ist, ohne Gewähr und ohne Support: Ich sage weder Fehlerfreiheit noch Weiterentwicklung zu, und auch keine Antworten auf Fehlermeldungen oder Fragen. Die Nutzung erfolgt auf eigene Gefahr; sichere vorher deine Daten.

## Lizenz und Entwicklung mit KI-Unterstützung

Dieses Projekt steht unter der **MIT-Lizenz**, siehe [LICENSE](LICENSE). Du darfst das betroffene Material nutzen, ändern und weitergeben, auch gewerblich, solange Lizenz- und Copyright-Hinweis erhalten bleiben.

PresentInk wurde mit KI-Unterstützung entwickelt. Die MIT-Lizenz verlangt nicht, dass Code ausschließlich von Menschen geschrieben ist; sie erteilt Rechte, soweit die Beteiligten sie innehaben. Sie begründet keinen Urheberrechtsschutz für erzeugtes Material und überträgt keine Rechte an Inhalten Dritter. Für Apple-SDKs, Marken und fremde Inhalte auf Bildschirmfotos gelten deren jeweilige Bedingungen. Wer beiträgt, sollte erzeugten Code prüfen und Hinweise Dritter erhalten.

Zur Lizenz: [MIT bei der OSI](https://opensource.org/license/mit) und [OpenAI-Nutzungsbedingungen für Europa, Eigentum an Inhalten](https://openai.com/policies/eu-terms-of-use/). Die App selbst enthält keine OpenAI-Anbindung und braucht keinen API-Schlüssel.

Maßgeblich ist der englische Lizenztext in [LICENSE](LICENSE); diese Übersetzung dient nur dem Verständnis.
