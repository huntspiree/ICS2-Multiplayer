<p align="center">
  <img src="../.github/assets/cafe.webp" width="100%" alt="ICS2 Multiplayer — Internet Cafe Simulator 2">
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <strong>Deutsch</strong> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (BR)</a> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <strong>Internet Cafe Simulator 2</strong> · Bis zu 4 Spieler · Eine gemeinsame Kasse<br>
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.3.4"><strong>1.3.4 Preview</strong></a> · Windows x64 / Steam · <a href="https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6">BepInEx 5</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.3.4/ICS2_Multiplayer_1.3.4.zip"><img width="31%" src="../.github/assets/download-en.svg" alt="Download ICS2_Multiplayer_1.3.4.zip"></a>
  <a href="#installation-und-start"><img width="31%" src="../.github/assets/play-de.svg" alt="Spielstart"></a>
  <a href="../BOOSTY.md"><img width="31%" src="../.github/assets/boosty.svg" alt="Boosty"></a>
</p>

<p align="center">
  <a href="#funktionen">Funktionen</a> · <a href="#steuerung">Steuerung</a> · <a href="#spielstände">Spielstände</a> · <a href="https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md">Fehler melden</a> · <a href="RELEASE_1.3.4.md">1.3.4-Release-Notizen</a>
</p>

> [!IMPORTANT]
> Vor dem Update Spielstände sichern und einen leeren Koop-Slot verwenden.

Kostenloses, inoffizielles Community-Projekt für bis zu vier Spieler. Alle benötigen eine eigene Steam-Lizenz für Internet Cafe Simulator 2, Steam im Onlinemodus und dieselbe Version **1.3.4.0**. Die Menüs sind auf Russisch.

### 1.3.4 · Public Preview

Spielt mit bis zu drei Freunden. Baut Grafikkarten ein, schürft gemeinsam BTC und tauscht zum Kurs des Hosts. Licht, erledigte Aufgaben und Büroausbauten werden wiederhergestellt. Der Host prüft den Verkauf von Geräten aus der Hand.

## Installation und Start

1. Auf allen PCs das Spiel über Steam starten und schließen. [BepInEx 5.4.23.6 für Windows x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) in `windows_content` neben die EXE entpacken. Bis zum Menü starten und das Spiel schließen.
2. Alte Plugin-Kopien aus dem Pluginverzeichnis verschieben. Den Ordner `BepInEx` aus dem Mod-ZIP mit dem Spielordner zusammenführen. Nur eine Datei `BepInEx/plugins/ICS2Coop/ICS2Coop.dll` behalten.
3. **Сетевая игра → Steam** wählen. Der Host wählt **Создать комнату**, einen freien Slot und ein Passwort. **Друзья** ist die Voreinstellung für Steam-Freunde. Mit **Открыть комнату** starten und über **Esc → Сетевая игра → Копировать код комнаты** den Code kopieren. Code und Passwort privat mitteilen.
4. Der Gast wählt **Подключиться**, gibt Code und Passwort ein und klickt auf **Войти в кафе хоста**. Für eine öffentliche Lobby wählt der Host vorher **Публичная** und einen Namen ohne Passwort. Der Gast öffnet **Список комнат Steam → Обновить**, gibt das Passwort ein und wählt **Войти**.
5. Alternativ wählen alle manuell UDP / Porthole im selben vertrauenswürdigen Netz. IPv4 des Hosts und UDP-Port 27880 verwenden. UDP ist unverschlüsselt. F8 öffnet das Netzwerkmenü auch im Spiel.

## Funktionen

Für folgende Mechaniken enthält 1.3.4 Netzwerklogik. Einzelne Aktionen führt nur der Host aus; nicht alle Szenarien sind vollständig getestet.

### Raum und Spieler
- **UDP** · Direktverbindung, optionales Passwort, Port, Protokollprüfung, Verbindungs-/Ping-/Teilnehmeranzeige, Verbindungsverlustwarnung und ein automatischer Wiederverbindungsversuch.
- Host-Welt mit temporärer Gastkopie im Arbeitsspeicher; Gast kann gehen, Host kann Raum schließen. Gemeinsame Pause durch Host, Gastmenü ohne Weltpause.
- Spitznamen, Charaktere mit 3D-Vorschau, gespeicherte Auswahl, Modellwechsel im Spiel. Blickrichtung, Laufen, Ducken, Schläge, Gesten, gehaltene Gegenstände und Aufzugposition; Name bei verdeckter Sicht unsichtbar.
- Optionale Spielerkollision und PvP, individuelle Gesundheit, Trefferreaktion, K. o., Erholung und NPC-Interaktionen; gemeinsames Schlafen mit Bereitschaft aller Spieler.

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

`coop-1.save` bis `coop-3.save`; beim Öffnen eines belegten Slots wird `.save.bak` aktualisiert. Löschen vor Raumstart behält `.deleted-….bak`. Zur Wiederherstellung Spiel schließen, aktuelle Datei verschieben und Sicherung als `coop-N.save` kopieren. Niemals `save-data.save` damit überschreiben. Beim Rollback alle DLLs und ggf. Host-Sicherung zurücksetzen.

## Teststand und Grenzen

Ein Steam-Test mit vier PCs steht noch aus. Verkäufe aus dem Rucksack sind von der neuen Prüfung ausgenommen. Der Spielstand bleibt beim Host. Ein Hostwechsel ist nicht möglich.

## Entwickler

[@huntspiree](https://github.com/huntspiree) · [@furikDev](https://github.com/furikDev) · [Boosty](../BOOSTY.md)

[v1.3.4](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.3.4) · [v1.2](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.2) · [v1.1](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.1) · [v1.0](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0)
