<p align="center">
  <img src="../.github/assets/cafe.webp" width="100%" alt="ICS2 Multiplayer — Internet Cafe Simulator 2">
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <strong>Deutsch</strong> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (BR)</a> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  Betreibt in <strong>Internet Cafe Simulator 2</strong> zu zweit ein Café mit gemeinsamer Kasse.<br>
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0"><strong>1.0 Public Preview</strong></a> · Windows / Steam · <a href="https://github.com/BepInEx/BepInEx/releases">BepInEx 5</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip"><img width="31%" src="../.github/assets/download-en.svg" alt="Download ICS2_Multiplayer_1.0.zip"></a>
  <a href="#installation-und-start"><img width="31%" src="../.github/assets/play-de.svg" alt="Spielstart"></a>
  <a href="../BOOSTY.md"><img width="31%" src="../.github/assets/boosty.svg" alt="Boosty"></a>
</p>

<p align="center">
  <a href="#funktionen">Funktionen</a> · <a href="#steuerung">Steuerung</a> · <a href="#spielstände">Spielstände</a> · <a href="https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md">Fehler melden</a> · <a href="RELEASE_NOTES.md">1.0-Release-Notizen</a>
</p>

> [!IMPORTANT]
> **1.0.0 · UDP 27880** — Beide Spieler brauchen dieselbe Version. Sichert eure Spielstände und startet in einem leeren Slot. Nach dem Schlafen und erneutem Beitritt kann die Steuerung des Hosts blockieren. Das Mod-Menü ist auf Russisch.

## Installation und Start

[Download · **ICS2_Multiplayer_1.0.zip**](https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip)

1. Beide Spieler benötigen Internet Cafe Simulator 2 für Windows (Steam), BepInEx 5 und denselben Mod-Build. Spiel schließen, Koop-Spielstände sichern und alte DLL aus dem plugins-Ordner entfernen.
2. Den Ordner BepInEx aus dem Mod-Archiv in `windows_content` neben `Internet Cafe Simulator 2.exe` übernehmen. Eine einzelne DLL kommt nach `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`. Nur eine Kopie behalten.
3. **Host:** «Сетевая игра» (Mehrspieler) → «Создать комнату» (Raum erstellen). Spielstand, Charakter, Spitznamen, Port, optional Passwort, PvP und Kollisionen einstellen. «Открыть комнату» (Raum öffnen) wählen und die Welt einrichten.
4. **Gast:** «Сетевая игра» → «Подключиться» (Verbinden). IPv4-Adresse des Hosts, denselben Port und ggf. Passwort eingeben. Charakter wählen und «Войти в кафе хоста» anklicken. Kein eigener Café-Spielstand nötig.
5. Vor dem Beenden Gegenstände ablegen, gemeinsam schlafen und Tageswechsel sowie Speicherung abwarten.

**Netzwerk:** Standardport `27880/UDP`. Im LAN die lokale IPv4 des Hosts nutzen; bei Porthole die IPv4 des Hosts im gemeinsamen virtuellen Netzwerk. `127.0.0.1` gilt nur für zwei Prozesse auf demselben PC. Der Mod richtet Porthole nicht selbst ein und verschlüsselt den Verkehr nicht. Nur in vertrauenswürdigen Netzen spielen; Port nicht öffentlich freigeben.

## Funktionen

Für folgende Mechaniken enthält 1.0 Netzwerklogik. Einzelne Aktionen führt nur der Host aus; nicht alle Szenarien sind vollständig getestet.

### Raum und Spieler
- Direktverbindung, optionales Passwort, Port, Protokollprüfung, Verbindungs-/Ping-/Teilnehmeranzeige, Verbindungsverlustwarnung und ein automatischer Wiederverbindungsversuch.
- Host-Welt mit temporärer Gastkopie im Arbeitsspeicher; Gast kann gehen, Host kann Raum schließen. Gemeinsame Pause durch Host, Gastmenü ohne Weltpause.
- Spitznamen, 12 Charaktere mit 3D-Vorschau, gespeicherte Auswahl, Modellwechsel im Spiel. Blickrichtung, Laufen, Ducken, Schläge, Gesten, gehaltene Gegenstände und Aufzugposition; Name bei verdeckter Sicht unsichtbar.
- Optionale Spielerkollision und PvP, individuelle Gesundheit, Trefferreaktion, K. o., Erholung und NPC-Interaktionen; gemeinsames Schlafen mit Bereitschaft beider Spieler.

### Café, Kasse und Kunden
- Gemeinsames Guthaben, Käufe und Einnahmen, Host-Bestätigung und IDs für unterstützte Anfragen zur Vermeidung doppelter Ausführung.
- Café öffnen/schließen, Schild, Garagentor, Licht, Sicherungskasten.
- PC-Anfragen, Sitzungsdauer, Verlängerung, Annahme/Ablehnung, Arbeitsplatzzuweisung und Belegung.
- Zahlung, Benachrichtigung, Trinkgeld, Status/Timer bei unbezahltem Verlassen; Kundenrezensionen und Bewertungen.
- Spielebestellungen, Annahme/Storno, Wartezeit, richtige Disc und Bezahlung; Essensbestellungen, Fertigstellung, Servieren und Bezahlung.

### Möbel, Technik und Einkauf
- Gegenstände aufheben, tragen, werfen und platzieren; Position, Drehung, gehaltene Gegenstände, Wiederherstellung beim Betreten.
- Tische, Stühle, Monitore, PCs, Tastaturen, Mäuse, Fernseher, Konsolen und Controller; Zuordnung zum Tisch.
- Catch-Up-Automaten: Identifikation einzelner Exemplare, Fixierung nach Aufstellen, Abgleich beim Gast und Unterbrechung bei Stromausfall.
- Läden, Gebrauchtwaren, gemeinsamer Bestand und Sortiment; Zamazor-Warenkorb, Bestellung, Lieferwarteschlange, Kartons und Auspacken.
- Getränke-/Snackautomaten, abhängig von Spielfreischaltungen Mining-Hardware; Café- und Gegenstandskennungen.

### Management, Fortschritt und Personal
- Verwaltungs-PC, Fensterzustände, Apps, Spielekäufe, Tarife; Virenscanner, Reinigung, Premium und Kauf automatischer Annahme von Anfragen.
- Zwei Fortschrittssysteme: in der getesteten Spielversion 28 Talentbaum-Knoten und 5 verbesserbare Fähigkeiten. Punkte, Freischaltungen, Stufen; Host prüft Verfügbarkeit und Stufe.
- Upgrades, Dekor/Oberflächen, LED-Farbe; Mitarbeiter einstellen/entlassen, Arbeitszustand/-tage; zweites Café, zusätzliche Kabinen, Beleuchtung, Manager.
- Ingame-Mining, Miner/Farmen, Grafikkarten und Strom; Musikplayer mit ausgewähltem Titel, Wiederholung und Zufallswiedergabe.

### Stadt und Alltag
- Host-gesteuerte NPC-Mengen: Auftauchen, Bewegung, Drehung, Animation, Gesundheit und Handlungen. Bewegungsglättung, Ersatzkoordinaten bei Verzögerung und Wiederherstellung von Wegen.
- Katzen, Hunde, Kamel; Räuber, Diebstahl, Bombenleger/Explosionen, Feuer und Löschen.
- Tageszeit, Tageswechsel, Wetter und Temperatur; Regenanzeige berücksichtigt Schutz unter einem Dach.
- Türen, Haustür nach K. o., Aufzug, Stockwerke und Türen; ausgewählte entfernungsabhängige Geräusche von Türen, PCs, Ventilatoren, Klimaanlagen, Tieren und NPCs.
- Schmutz, Reinigen, Geruch und Spray, Klimaanlage (manuell/automatisch), Ventilator und Raumtemperatur.
- Küchenschränke, Ofen/Pizza, Brot/Toaster, Kaffeemaschine, Kanne und Tassen.
- Hausausbau, Kühlschrankvorrat, ausgewählte Familienzustände (Arbeit, Geld und Stimmung der Ehefrau); Tutorial, Stadtquests, Phasen und Markierungen.

### Minispiele
- Blackjack: gemeinsamer Dealer, getrennte Hände/Entscheidungen, gemeinsame Kasse, Abrechnung durch Host.
- Pferderennen: gemeinsames Rennen und Sieger; $100 Spielgeld pro Klick, gemeinsames Limit $1.000 pro Pferd, Auszahlung durch Host.
- Spielautomaten im Club: Walzen und Belegung; nicht alle Auszahlungsszenarien bestätigt. Alle Beträge sind ausschließlich Spielgeld.

## Steuerung

**E** – kontextabhängige Interaktion; **Esc** – Standardmenü (Host kann gemeinsam pausieren); **F8** – Koop-Panel mit Rolle, Verbindung, Ping, Guthaben, NPCs, Aufzug, Bestellungen und Möbelbewegungen. Auch PC-Anfragen beantworten, Charakter/Modell wechseln, Diagnosebericht speichern oder Raum verlassen.

## Spielstände

Drei separate Koop-Slots beim Host; neue Welt, bestehende Welt oder eine getrennte Kopie des Einzelspielerfortschritts. Zum ersten Test einen leeren Slot verwenden.

```text
%USERPROFILE%\AppData\LocalLow\Cheesecake Dev\Internet Cafe Simulator 2\ICS2Multiplayer\
```

`coop-1.save` bis `coop-3.save`; beim Öffnen eines belegten Slots wird `.save.bak` aktualisiert. Löschen vor Raumstart behält `.deleted-….bak`. Zur Wiederherstellung Spiel schließen, aktuelle Datei verschieben und Sicherung als `coop-N.save` kopieren. Niemals `save-data.save` damit überschreiben. Beim Rollback beide DLLs und ggf. Host-Sicherung zurücksetzen.

## Teststand und Grenzen

Projektaufzeichnungen zu zwei lokalen Spielprozessen: letzter Maus-Kauf gleichzeitig → ein Gegenstand und $152 Abbuchung; vier gleiche Catch Up nach erneutem Eintritt an gleichen Orten; Stromausfall unterbrach Sitzungen; nach Schlaf/Neustart stimmten Tag, Geld und 35 Gegenstände überein; später 37 Gegenstände, $14.736 und 125 Warenpositionen; nach 19 Sekunden simuliertem Verbindungsverlust automatische Rückkehr; bei erzwungenem Rennende einmalige Auszahlung; beim Schließen freie Maus im Hauptmenü. Kaufprüfung mit E-Eingabe, sonst überwiegend Testcode.

Noch in Prüfung: lange Porthole-Sitzungen, Lag, Verbindungsabbruch beim Tragen, entfernte NPCs/Tiere, manuelles Auspacken identischer Automaten, natürliches Rennende, Haustür nach K. o., Animation und Audio. Zusammenhang beobachteter Unity-Licht-/Objektfehler mit dem Mod ungeklärt. Keine Steam-Spielersuche, Vier-Spieler-Räume oder Konkurrenzmodus.

## Hilfe und Fehler

Bei fehlendem Menü BepInEx/DLL-Pfad prüfen; bei Verbindungsfehlern gleiche Version, IPv4, Port, Passwort und gemeinsames Netz prüfen. In [Issues](https://github.com/huntspiree/ICS2-Multiplayer/issues/new/choose) Version, Rollen, Netzwerk, Spieltag, Schritte, erwartetes/tatsächliches Ergebnis beider Spieler melden. Vor Neustart beide `BepInEx/LogOutput.log` und F8-Bericht `BepInEx/ICS2Coop_RuntimeDump.txt` sichern. Private Daten, Adressen und Passwörter entfernen.

Inoffizieller, KI-unterstützt entwickelter (Vibe Coding) Community-Mod. Das Basisspiel ist erforderlich; keine Spieldateien enthalten.

## Entwickler

[@huntspiree](https://github.com/huntspiree) · [@furikDev](https://github.com/furikDev) · [Boosty](../BOOSTY.md)
