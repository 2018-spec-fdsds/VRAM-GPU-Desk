# VRAM GPU Desk 2.0

## Neu in 2.0 — Turbo-Ansicht

Die **Turbo-Ansicht** kombiniert Anzeigen für VRAM-Belegung, GPU-Auslastung und Temperatur mit kleinen Verlaufsdiagrammen. Jeder Lüfter hat ein eigenes Symbol und eine Drehzahlanzeige in U/min.

**Eine oder zwei NVIDIA-Grafikkarten.** Messwerte, Verlauf und Kühlungseinstellungen stehen im selben Fenster. Jede Karte hat eigene Anzeigen und Einstellungen. Die gemeinsamen Werte für RAM, CPU und das optionale Netzteilmonitoring erscheinen nur einmal.

**Stromstärke am Netzteilanschluss.** Bei unterstützten Netzteilen wie dem MSI MPG Ai1300TS zeigt die Ansicht den höchsten Strom eines einzelnen Pins oder, falls diese Daten fehlen, den Gesamtstrom des Anschlusses. Bei **12 A** erscheint eine orangefarbene Flamme. Über **12 A** werden Flamme und Messwert rot. Die Anzeige lässt Hardwaregrenzwerte und Schutzeinstellungen unverändert.

_Die Bildschirmfotos zeigen simulierte Messwerte._

![Eine NVIDIA-Grafikkarte · Graphite](images/turbo-2.0-graphite.png)

[Eine NVIDIA-Grafikkarte · System](images/turbo-2.0-system.png)

![Zwei NVIDIA-Grafikkarten · Graphite](images/turbo-2.0-dual.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-2.0-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-2.0-Installer.zip)

# VRAM GPU Desk 1.29.1

## Neu in 1.29.1 — Laufzeit aus echten Windows-Prozessdaten

**Laufzeitwerte realer Prozesse korrigiert.** Der Parser akzeptiert jetzt das vom Windows-Helfer gelieferte Microsoft/.NET-Datumsformat sowie ISO-Zeitstempel. Zuvor konnte eine gültige Windows-Erstellungszeit in der Laufzeitspalte als **—** erscheinen.

Die Zählregeln bleiben erhalten: bereits beim VRAM-Start laufende Prozesse werden ab diesem Start gezählt, spätere Prozesse ab ihrer Erstellung. Stunden und Minuten, numerische Sortierung und stabile Aktualisierungen bleiben erhalten. Natives Prozessidentitätsformat und Prozessaktionen bleiben bestehen.

Synthetische Demonstration der korrigierten Laufzeitspalte mit aktivierter Netzteilleistung und Anschlussströmen.

**Instanzen derselben Anwendung vergleichen.** Bei Instanzen, die während der aktuellen VRAM-Sitzung gestartet wurden, hilft eine längere Laufzeit, die früher gestartete zu erkennen. Liefen beide bereits vor dem VRAM-Start, sind ihre angezeigten Zeiten gleich und zeigen die tatsächliche Startreihenfolge nicht.

![Graphite — 1.29.1](images/process-runtime-1.29.1-graphite.png)

[System — 1.29.1](images/process-runtime-1.29.1-system.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-1.29.1-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-1.29.1-Installer.zip)

# VRAM GPU Desk 1.29

## Neu in 1.29 — Laufzeit in der GPU-Prozessliste

**Stunden und Minuten je Prozess.** Eine eigene Spalte zeigt die Laufzeit jeder Anwendung bzw. jedes Dienstprozesses während dieser VRAM-Sitzung. Bereits beim VRAM-Start laufende Prozesse werden ab diesem Start gezählt; später gestartete Prozesse ab ihrer eigenen Erstellungszeit.

**Prozessidentität und numerische Sortierung.** Aktualisieren, Filtern und Sortieren setzen den Zähler nicht zurück. Wiederverwendete PIDs werden anhand der Prozessidentität unterschieden; derselbe Prozess auf mehreren GPUs hat dieselbe Laufzeit. Ein VRAM-Neustart beginnt eine neue Zählung. Fehlende oder ungültige Erstellungszeiten erscheinen als **—**.

Bei Diensten gilt die Zeit des zugehörigen Prozesses, nicht ein eigener Timer für einen im gemeinsamen Host neu gestarteten Dienst. Der gemeinsame Controller aus 1.28, die erzwungene Mehrfachfreigabe und konfigurierbare Schnellschaltflächen bleiben erhalten. Erzwungenes Schließen kann ungespeicherte Daten verlieren.

Synthetische Demonstration: Laufzeitspalte und aktivierte Netzteilkarte mit Leistung und Strömen beider Anschlüsse.

![Graphite — 1.29](images/process-runtime-1.29-graphite.png)

[System — 1.29](images/process-runtime-1.29-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Installer.zip)

# VRAM GPU Desk 1.28

## Neu in 1.28 — ein gemeinsamer Controller, keine doppelten Helfer

**Ein Controller für die Steuermodule.** `VRAM-Desk-Control.exe` übernimmt Temperaturregelung, Lüfter, Netzteilsensoren und den lokalen Lizenzstatus. Vier separate Client-EXE entfallen; ihre unabhängigen Kommunikationskanäle liegen im vorhandenen Probe. Die Java-Oberfläche startet ohne zusätzlichen Verpackungsprozess (`win.norestart=true`).

**Auf dem installierten System von 15 auf 4 Prozesse reduziert.** Mit einer NVIDIA-GPU und allen Modulen wurden Oberfläche, Probe, ControlTask und Control bestätigt. Ein gemeinsamer Controller bedeutet nicht, dass die gesamte Anwendung nur einen Windows-Prozess verwendet. Vier alte Windows-Aufgaben werden geprüft auf eine Control-Aufgabe migriert.

Pfad-, Hash-, Prozessidentitäts- und ACL-Prüfungen sowie die Wiederherstellung bleiben erhalten. Zwei GPU-Sitzungen und Verbindungsfehler wurden mit isolierten Pipes und Modellen geprüft; die Steuerung der zweiten GPU bleibt experimentell. Die Mehrfachauswahl und Schnellaktionen aus 1.27 bleiben verfügbar.

Die folgenden Bilder zeigen die aktuelle Oberfläche mit synthetischen Werten. Die tatsächliche Prozesszahl wurde separat auf dem installierten System geprüft.

![Graphite — 1.28](images/control-processes-1.28-graphite.png)

[System — 1.28](images/control-processes-1.28-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Installer.zip)

# VRAM GPU Desk 1.27

## Neu in 1.27 — mehrere Prozesse über das Kontextmenü freigeben

**Mehrere Zeilen, eine Aktion.** Wählen Sie eine oder mehrere Zeilen mit Ctrl/Shift aus und wählen Sie per Rechtsklick „Zwangsweise aus dem Speicher entfernen“. Die Aktion beginnt sofort, ohne Bestätigung. Dabei kann nicht gespeicherte Arbeit verloren gehen.

**Exakte Prozessinstanzen und unterstützte Dienste.** Die ausgewählten Prozessinstanzen werden beendet. Unterstützte Dienste mit eigenem Prozess werden über die Windows-Dienstverwaltung gestoppt; der Erfolg wird erst nach dem Ende der ursprünglichen Prozessinstanz bestätigt. Geschützte Systemprozesse und gemeinsam genutzte Diensthosts bleiben geschützt. Windows und der Treiber können den VRAM erst danach freigeben; die Speicheranzeige muss daher nicht sofort sinken.

**Kompaktere Tabelle mit Ergebnisanzeige.** Die vier bisherigen Aktionsschaltflächen unter der Tabelle wurden entfernt; die konfigurierbaren Schnellschaltflächen bleiben erhalten. Die Auswahl bleibt bei einer Aktualisierung erhalten, soweit dieselben Prozessinstanzen noch vorhanden sind. Ein Ergebniszähler und Details je Zeile zeigen, welche Aktionen erfolgreich waren.

Synthetische Demonstration der Oberfläche; keine echten Prozesse wurden für diese Bilder beendet.

![Graphite: Kontextmenü](images/process-release-1.27-graphite.png)

[System: Kontextmenü](images/process-release-1.27-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Installer.zip)

# VRAM GPU Desk 1.26

## Neu in 1.26 — Leistungsobergrenze und stabilere Temperaturregelung

**Leistungsobergrenze unabhängig vom Temperaturziel.** Vor der nächsten Verbindung zur GPU-Steuerung lässt sich ein Wattlimit festlegen. **0 = Auto** wählt 80 % des bei der Verbindung erfassten aktuellen Leistungslimits, berücksichtigt den von der GPU gemeldeten Hardwarebereich und erhält ein bereits niedrigeres Limit. Auto basiert auf dem erfassten aktuellen Limit, nicht auf einem fest codierten RTX-5090-Profil.

**Schnellere native Temperaturrückkopplung.** Der Regler prüft die Temperatur alle **500 ms**, reduziert die Leistung schneller und begrenzt unterstützte Taktraten früher; die anschließende Wiederanhebung erfolgt langsamer. Ein veralteter UI-Messwert allein erstellt den Regler nicht mehr neu. RPC-Wartezeiten sind auf 3 Sekunden begrenzt, der UI-Heartbeat läuft alle 4 Sekunden und der native Heartbeat endet nach 20 Sekunden; danach bleiben die bestehenden Begrenzungen erhalten. Dies garantiert weder unbegrenzte Steuerung noch die Wiederherstellung eines hängenden Treibers oder Schutz vor Netzteiltransienten. Die Steuerung der zweiten GPU bleibt experimentell.

**Den aktuellen MSI-MPG-Ai1300TS-Alarm einmal stummschalten.** Ein ausdrücklich zu aktivierendes Kontrollkästchen sendet über die vorhandene MSI-Funktion **MSIPSU MUTE** einen Einmalbefehl und setzt sich anschließend zurück. Erforderlich ist die installierte MSI-Center-DLL, deren Hashprüfung die Anwendung akzeptiert. Dies ist keine dauerhafte Stummschaltung; das erneute Einschalten des Tons ist nicht verifiziert, und bei unklarem Ergebnis wird nicht automatisch wiederholt. Die Geräteschutzfunktionen bleiben unverändert. Das tatsächliche Verstummen des Summers wurde nicht physisch geprüft.

**Grenzen der Prüfung.** In einer simulierten Sprungantwort erreichte das Modell ein Minimum von 400 W nach 10 statt 40 Sekunden; dies ist ein Modellbeispiel, keine Messung an einer GPU unter Last. Bei der installierten Version 1.26 bestätigte das Auslesen im Leerlauf eine Obergrenze von 460 W aus einem erfassten Limit von 575 W bei unverändertem gespeichertem Ziel von 73 °C. Dies bestätigt Einstellung und Rücklesen, nicht die Kühlwirkung unter Hardwarelast. Die folgenden Oberflächenbilder verwenden synthetische Demonstrationswerte.

Windows-x64-EXE (`VRAM-GPU-Desk-1.26-Setup-x64.exe`) · Installations-ZIP (`VRAM-GPU-Desk-1.26-Installer.zip`)

![Graphite-Bedienelemente](images/control-1.26-graphite.png)

[System-Bedienelemente](images/control-1.26-system.png)

# VRAM GPU Desk 1.25

## Neu in 1.25 — CPU und RAM im transparenten Overlay

**Fünf Anzeigen in einem kompakten Overlay.** Nach den drei GPU-Anzeigen folgen mit kleinem Abstand CPU-Auslastung und Nutzung des physischen System-RAM in Prozent. **COMP** steht mittig über CPU und RAM. Die CPU-Füllung ist türkis, die RAM-Füllung limettengrün. Größe und Schriften der bisherigen GPU-Anzeigen bleiben erhalten.

**Dieselben validierten Messwerte wie im Dashboard.** Die zusätzlichen Anzeigen nutzen die vorhandene CPU/RAM-Telemetrie; es gibt keinen zusätzlichen Prozess zur Hardwareabfrage. Fehlende, ungültige oder veraltete Messwerte erscheinen als **—** statt als falsche Null.

**Eine gemeinsame Computergruppe bei zwei GPUs.** Bei zwei NVIDIA-Karten erscheint COMP einmal neben dem Overlay der ersten GPU. Die zweite Karte behält ihr eigenes Overlay mit drei Anzeigen und unabhängig gespeicherter Position. Die Steuerung der zweiten GPU bleibt experimentell.

Transparenter Hintergrund, automatischer Hell-/Dunkel-Textkontrast, Skalierung nach Bildschirmhöhe, gespeicherte Positionen, Verschieben und Doppelklick zum Öffnen der Anwendung bleiben erhalten. Die folgenden Beispiele verwenden synthetische Demonstrationswerte.


| Overlay auf dunklem Hintergrund | Overlay auf hellem Hintergrund |
| --- | --- |
| ![Overlay auf dunklem Hintergrund](images/overlay-cpu-ram-dark.png) | ![Overlay auf hellem Hintergrund](images/overlay-cpu-ram-light.png) |

[Zwei GPU-Overlays mit einer gemeinsamen COMP-Gruppe](images/overlay-two-gpus-1.25.png)

# VRAM GPU Desk 1.24

## Neu in 1.24 — Start der GPU-Steuerung

Ein Fehler bei geschützten Datenpfaden und Berechtigungen wurde behoben, der den Start der nativen GPU-Steuerung über die Windows-Aufgabenplanung mit minimaler Umgebung verhindern konnte. Eigentümer-, Zugriffs- und Wiederherstellungsprüfungen bleiben aktiv.


# VRAM GPU Desk 1.23

## Neu in 1.23 — kompakte Zahlenfelder und einheitlicher Designkontrast

**Sieben Zahlenfelder mit horizontalen −/+-Tasten.** Temperaturziel, Überhitzungswarnschwelle, Leerlauf-Kühlziel, Mindestlüfterprozent, GPU-Lastschwelle für den Notfall, Aktualisierungsintervall und Overlay-Skalierung verwenden kompakte Felder mit integrierten Einheiten und einem schmalen Farbakzent. Tastatureingabe und dynamische Modellgrenzen einschließlich gemeldeter Hardwaregrenzen bleiben erhalten.

**Passende Eingaben in beiden Designs.** Sprach-, Design- und GPU-Auswahl, Suchfeld und Schnellaktionseditor folgen demselben Akzentstil. System verwendet weiße Eingabeflächen mit dunkler Schrift, Graphite dunkle Eingabeflächen mit heller Schrift. Fokus, Auswahl, deaktivierte Zustände und aufklappende Listen folgen dem aktiven Design.

**Höhere eingestellte Grenzen hervorheben.** Das sanfte Temperaturziel erscheint bei **mehr als 80 °C, also ab 81 °C**, in roter Schrift; die Überhitzungswarnschwelle **ab 86 °C**. Die Farbe kennzeichnet den **eingestellten Grenzwert**, nicht die aktuelle GPU-Temperatur oder einen laufenden Temperaturalarm. Regelalgorithmen, Standardwerte von 78/85 °C für Ziel/Warnung und gespeicherte Einstellungen bleiben unverändert. Fortlaufende Wiederherstellung, Anwendungsprotokoll und die Anzeigen für maximalen Kontaktstrom bzw. Anschlussgesamtstrom aus 1.22 bleiben erhalten.

[System — helle Felder](images/temperature-fields-light.png) · [Graphite — dunkle Felder](images/temperature-fields-dark.png)

Windows x64 EXE — `VRAM-GPU-Desk-1.23-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.23-Installer.zip`

# VRAM GPU Desk 1.22

## Neu in 1.22 — dauerhafte Wiederherstellung, Anwendungsprotokoll und eindeutige Netzteilströme

**Fortlaufende Wiederherstellung.** Solange die erzwungene Wiederherstellung aktiviert ist, werden geprüfte Versuche ohne Begrenzung ihrer Anzahl fortgesetzt: nach 5, 10, 30 und danach alle 60 Sekunden. Die zuletzt gewählte EIN/AUS-Einstellung bleibt beim Stoppen und Neustarten des Controllers erhalten. Die nichtmodale Verlustwarnung schließt automatisch erst, wenn frische Telemetrie die Wiederherstellung bestätigt. Prüfungen zu Eigentümerschaft, abgeschlossenem Abbau und Hardwaregrenzen bleiben bestehen; dies gewährt keine exklusive Kontrolle gegenüber MSI Afterburner oder anderen Reglern.

**Anwendungsprotokoll.** Eine eigene Schaltfläche öffnet das Protokoll für Steuerungsverlust, Wiederherstellung und Wiederholungsversuche je GPU sowie Anfangszustände und Änderungen aller steuerungsbezogenen Kontrollkästchen. Jeder Eintrag enthält UTC und Ortszeit. Die Temperaturaufzeichnung beginnt bei **78 °C**, erfasst weitere Änderungen in ganzen Grad und die Rückkehr unter 78 °C. Das Fenster zeigt bis zu 500 Ereignisse der aktuellen Sitzung. UTF-8-Dateien bleiben lokal unter `%LOCALAPPDATA%/VRAMDeskJava/logs/application.log`; Rotation bei 2 MiB mit fünf Archiven.

**Maximaler Kontaktstrom oder Anschlussgesamtstrom.** Für jeden von bis zu zwei physischen GPU-Stromanschlüssen am Netzteil zeigt die Karte den höchsten verfügbaren Einzelkontaktstrom, sobald mindestens ein Wert bekannt ist, auch bei unvollständigen Kontaktdaten. Fehlen Einzelwerte, erscheint stattdessen der gemessene Gesamtstrom des Anschlusses. Die Beschriftungen unterscheiden ausdrücklich **Maximum** und **Gesamtstrom**. Unbekannte Sensoren bleiben —; eine gemessene Null bleibt Null. Tooltips behalten Einzelkontakte und den Gesamtstrom, soweit verfügbar. Ein Schienenstrom wird nicht als Anschlussmessung ausgegeben.

**Aktualisierung einer alten Installation 1.9.** Eine alte Kopie unter LocalAppData kann weiterlaufen, obwohl 1.22 korrekt in Program Files installiert ist; dadurch erscheint die alte Oberfläche ohne neuere Einstellungen. Beenden Sie die alte Kopie vor der Installation über ihr Tray-Menü. Verwenden Sie danach die aktuelle Startmenü-Verknüpfung und prüfen Sie **v1.22**. Verweist eine Verknüpfung noch auf den alten Ordner, öffnen Sie die installierte Kopie in Program Files und korrigieren Sie die Verknüpfung. Ein altes laufendes Fenster bedeutet nicht, dass neue Einstellungen entfernt wurden.

Windows x64 EXE — `VRAM-GPU-Desk-1.22-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.22-Installer.zip`

# VRAM GPU Desk 1.21

## Neu in 1.21 — optionale Netzteilüberwachung und automatischer Overlay-Kontrast

**Optionales Layout.** Ist die Netzteilüberwachung AUS oder wird kein kompatibles Netzteil erkannt, bleibt die Netzteilkarte ausgeblendet; die anderen Karten nutzen die verfügbare Breite ohne leeren Platzhalter. Nach Erkennung eines Netzteils bleibt dessen Karte bei vorübergehend fehlenden Messwerten mit Strichen sichtbar.

**Kompakteres Dashboard.** Die Karte „Zeit mit VRAM > 50 %“ wurde aus den Ansichten für eine und zwei GPUs entfernt. Die 30-Tage-Anwendungsrangliste und gespeicherte Historie bleiben erhalten.

**Die Netzteilüberwachung ist standardmäßig AUS.** Ein separates Kontrollkästchen ergänzt eine Netzteilkarte mit verfügbarer Ausgangsleistung und den Strömen von bis zu zwei tatsächlichen GPU-Stromanschlüssen. Fehlende oder veraltete Werte erscheinen als —; Schienenströme gelten nicht als einzelne Anschlussströme. Das separate geschützte Lesemodul wird bei der einmaligen UAC-Einrichtung installiert und übernimmt keine GPU-Steuerung.

**Die Kompatibilität hängt vom Modell ab.** Das reine Auslesen wurde mit MSI MPG Ai1300TS geprüft. Ai1600TS ist anhand des Protokolls qualifiziert. Ausgewählte Corsair HXi/RMi, Thermaltake DPS G/iRGB PLUS und zusätzlich NZXT E bestanden synthetische Protokollprüfungen; Hardwareprüfungen stehen aus. Corsair liefert gemessene Ausgangsleistung, Thermaltakes Summe aus Schienenwerten ist ausdrücklich berechnet; NZXT liefert Schienendaten ohne erfundene Gesamtleistung. be quiet! Dark Power Pro 14 IO wurde untersucht; für Seasonic OptiGuard und ASUS ist kein Leser qualifiziert. Keine pauschale Unterstützung aller sechs Marken. Siehe [Netzteilkompatibilität](docs/psu-compatibility.md).

**Automatischer Overlay-Textkontrast ist standardmäßig EIN.** Der Text passt sich dem Hintergrund an; zum manuellen Wählen heller/dunkler Schrift die Option deaktivieren. Transparenz, kompakte Anzeigen, zwei getrennte NVIDIA-Overlays, Doppelklick zum Hauptfenster, Positionen und Temperaturfarben/Töne bleiben erhalten.

Die Graphit-Abbildungen verwenden synthetische Demonstrationswerte, einschließlich Netzteildaten. GPU-Einstellungen, Prozessaktionen, Notfallmodi und gespeicherte Entscheidungen bleiben erhalten.

Windows x64 EXE — `VRAM-GPU-Desk-1.21-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.21-Installer.zip`
