# openHiveBedwars – TODO

Diese Checkliste gilt für alle Entwicklungsbranches. Grundlage ist die statische Analyse von `team_golem` (1229bab), einschließlich der Änderungen aus `gui` und `scoreboard` (917edc1). Auf älteren Branches fehlen einzelne der genannten Dateien und Funktionen. Die Zeilennummern beziehen sich auf diesen Ausgangsstand.

Die 150 TODO-Kommentare verteilen sich auf 37 Java-Stellen, 99 Enchanter-Preise und 14 Stellen in den Shop-Konfigurationen. Verwandte Aufgaben sind zusammengefasst. Die Liste enthält außerdem Befunde aus dem Code und Empfehlungen. Offene Originalwerte anhand von Aufnahmen, Screenshots oder anderer Dokumentation prüfen. Ein Ingame-Test steht noch aus.

| Priorität | Bedeutung |
| --- | --- |
| 🔴 P0 | Schwerwiegende Fehler und grundlegender Spielablauf |
| 🟠 P1 | Fehlende oder unvollständige Gameplay-Funktionen |
| 🟡 P2 | Benutzererfahrung und Originaltreue |
| 🔵 P3 | Technische Verbesserungen und Bereinigung |
| ⚪ Optional | Offene Designentscheidungen und Empfehlungen |

Die fünf Meilensteine geben die empfohlene Reihenfolge vor. Einen Meilenstein abhaken, sobald alle zugehörigen Pflichtaufgaben erledigt sind.

- [ ] [1 – Stabiler Spielablauf](#m1)
- [ ] [2 – Bestehende Features fertigstellen](#m2)
- [ ] [3 – Fehlende Gameplay-Features](#m3)
- [ ] [4 – Originaltreue](#m4)
- [ ] [5 – Release-Vorbereitung](#m5)

<a id="m1"></a>
## 1 – Stabiler Spielablauf

### 🔴 P0 · Punkte für die Bettzerstörung

`StatsManagerBase.java:40–62` schreibt erst den berechneten Wert gut und vergibt über `awardPoints` weitere 80 Punkte. Die Nachricht zeigt nur 80 Punkte an.

| Modus | Berechnet | Gutgeschrieben | Berechnet ab 15 min | Gutgeschrieben ab 15 min |
| --- | ---: | ---: | ---: | ---: |
| Solo und Duos | 65 | 145 | 130 | 210 |
| Teams | 80 | 160 | 160 | 240 |

- [ ] Punkte pro Teammitglied genau einmal vergeben.
- [ ] Nachricht und tatsächliche Gutschrift auf denselben Wert abstimmen.
- [ ] Verdopplung vor und ab Sekunde 900 für alle Modi testen.

### 🔴 P0 · Spielende und Rundenwechsel

In `TeamHandler.java` führt der Sieg zu `Game.concluded()`. In `Game.java:119–137` sind Siegeranzeige und Truhen-Reset vorhanden. Für `Game.results()` und `SummonerManager.disableAllSummoners()` fehlt ein erkennbarer Aufruf.

- [ ] Bei Spielende alle Summoner deaktivieren und überflüssige Instanzen entfernen.
- [ ] Übergang von `CONCLUDED` zu `RESULTS` auslösen.
- [ ] Alle anwesenden Spieler in die Ergebnisphase versetzen.
- [ ] Ergebnisphase mit Server-Shutdown oder neuer Runde abschließen.
- [ ] Bei einer Folgerunde prüfen, dass keine alten Summoner weiterlaufen.

### 🔴 P0 · Lobby und Spielstart

`LobbyTimer.java:15–39` enthält vorläufige Werte. Die Sollwerte stammen aus den Kommentaren.

- [ ] Countdown-Startwert von 11 auf 61 setzen.
- [ ] Mindestspielerzahl von 1 auf 12 setzen.
- [ ] Countdown beim Zurücksetzen ebenfalls auf 61 setzen.
- [ ] ⚪ Optional einen konfigurierbaren Entwicklungsmodus für kurze Testläufe einführen.

### 🔴 P0 · Spielwelten

- [ ] Kopierfehler der Lobby abfangen und verständlich protokollieren (`Game.java:154`).
- [ ] Kopierfehler der Arena abfangen und einen Start mit unvollständiger Welt verhindern (`Game.java:168`).
- [ ] Die ungenutzte Methode `WorldCopy.deleteAFileStructure()` implementieren oder entfernen. Sie wirft eine `NotImplementedException` (`WorldCopy.java:66`).
- [ ] Prüfen, dass temporäre Spielwelten nach Rundenende zuverlässig aufgeräumt werden.

### 🟠 P1 · Feuer löschen

Der registrierte Listener ist in `EvtFireExtinguish.java:13` als funktionslos markiert.

- [ ] Spielerinteraktion zum Löschen von Feuer zuverlässig erkennen.
- [ ] Löschen außerhalb von Warmup und laufendem Spiel verhindern.
- [ ] Verhalten in Lobby, Warmup, Spiel und Ergebnisphase testen.

<a id="m2"></a>
## 2 – Bestehende Features fertigstellen

### 🔴 P0 · Team Golem

Commit `3c9f21a` meldet einen offenbar gespawnten, unsichtbaren Golem. Relevante Dateien sind `TeamGolem.java`, `EntityTypes.java`, `PathfinderTeamGolemAttack.java` und `EvtTeamGolem.java`.

- [ ] Unsichtbarkeit reproduzieren und Ursache beheben.
- [ ] Registrierung der eigenen Entity sowie Spawn und Synchronisation mit den Clients prüfen.
- [ ] Prüfen, dass der Golem Gegner erkennt und das eigene Team verschont.
- [ ] Zielauswahl bei Zuschauern und Spielern während des Respawns testen.

### 🟠 P1 · Tablist und Scoreboards

Teamfarben, Header und Footer existieren bereits. Commit `0eb64e5` nennt die fehlende Sortierung. Siehe `Team.java`, `EvtCustomTabLayout.java` und `ScoreboardManager.java:43`.

- [ ] Scoreboard-Teams einrichten und Tablist nach Teamzugehörigkeit sortieren.
- [ ] Sortierung bei Teamwechseln aktualisieren und Position der Zuschauer festlegen.
- [ ] Originales Layout für die Ergebnisphase ermitteln.
- [ ] Eigenes Ergebnis-Scoreboard mit Ergebnisdaten und Statistiken implementieren.
- [ ] In `RESULTS` das Ergebnis-Scoreboard anstelle des Lobby-Scoreboards aktivieren.

### 🟠 P1 · Spectator Compass

Siehe `SpectatorCompassInventoryGUI.java:28`, `EvtSpectatorCompass.java:45–52` und `Game.java:312–329`.

- [ ] Kompassmenü an die aktuelle GUI-Architektur anpassen.
- [ ] Auskommentierte Vor- und Zurücknavigation wieder anbinden.
- [ ] Zeilen- und Slotberechnung mit sieben nutzbaren Plätzen pro Zeile und 28 Spielern pro Seite prüfen.
- [ ] Auskommentierten Testcode aus dem Listener entfernen.
- [ ] Vorhandenen Aufruf von `SpectatorCompass.removeAllFromInventory()` beim Wiedereinstieg testen und bei Erfolg den veralteten TODO-Kommentar entfernen.
- [ ] ⚪ Entscheiden, ob nur lebende Spieler erscheinen sollen.
- [ ] ⚪ Sortierung nach Team oder Spielerstatus festlegen.
- [ ] ⚪ Kompass während des Respawn-Countdowns abwägen. Bei Freigabe Statusprüfungen anpassen und unfaire Teleportationen verhindern.

### 🟠 P1 · Summoner und Punkte

Für die beiden Methoden in `StatsManagerBase.java:66–71` fehlen erkennbare Aufrufe.

- [ ] `unlockGenerator()` beim erfolgreichen Freischalten anbinden.
- [ ] `upgradeGenerator()` beim erfolgreichen Upgrade anbinden.
- [ ] Jeweils fünf Punkte als vorgesehenen Wert verifizieren und Mehrfachbuchungen ausschließen.

### ⚪ Optional · Persistente Statistiken

- [ ] Entscheiden, ob Statistiken über die Sitzung hinaus erhalten bleiben sollen. Aktuell speichert `SessionStatsManager` im Arbeitsspeicher.
- [ ] Bei Bedarf über `StatsManager` dauerhafte Speicherung und spielübergreifende Abfragen ergänzen.

<a id="m3"></a>
## 3 – Fehlende Gameplay-Features

Die genannten Shop-Dateien liegen unter `src/main/resources/sample_inventories/`.

### 🟠 P1 · Fallen

Das Menü in `npc-items-traps.yml` hat keine Einträge.

- [ ] Originaltitel und Rahmenfarbe ermitteln.
- [ ] Verfügbare Fallen, Preise und Währungen bestimmen.
- [ ] Menüeinträge konfigurieren.
- [ ] Kauf, Auslösung und Effekte der einzelnen Fallen implementieren.

### 🟠 P1 · Team-Upgrades

Das Menü in `npc-upgrades-team.yml` ist erreichbar, aber leer.

- [ ] Rahmenfarbe, verfügbare Upgrades, Stufen und Preise ermitteln.
- [ ] Menüeinträge konfigurieren.
- [ ] Effekte für alle Teammitglieder implementieren.
- [ ] Effekte nach dem Respawn erneut anwenden und testen.

### 🟠 P1 · Unbekannte Upgrade-Kategorie

Slot 24 in `npc-upgrades-root.yml:32` zeigt Redstone mit dem Namen `???` und verweist zurück auf das Hauptmenü.

- [ ] Ursprüngliche Kategorie anhand externer Belege identifizieren.
- [ ] Titel und Beschreibung ermitteln.
- [ ] Zielmenü implementieren und verlinken.
- [ ] Zugehörige Spielfunktionen umsetzen.

### 🟠 P1 · Favoriten

Siehe `InventoryGUIConfig.java:249,284,314`, `PurchasableItem.java:60` und `PurchasableCustomHead.java:71`.

- [ ] Spielerspezifische Speicherung der Favoriten festlegen.
- [ ] Reguläre Items als Favoriten markieren und wieder entfernen können.
- [ ] Dieselben Aktionen für Custom Heads ermöglichen.
- [ ] Favoritenstatus beim Aufbau der GUI berücksichtigen.
- [ ] Favoritenansicht implementieren.

### 🟠 P1 · Kaufbarer Kompass

- [ ] Verhalten des Shop-Items `Compass (WIP)` klären und implementieren. In `npc-items-weapons.yml:114–119` steht ein vorläufiger Eintrag. Eine eigene Tracking-Logik ist nicht erkennbar.

<a id="m4"></a>
## 4 – Originaltreue

### 🟡 P2 · Enchanter

In `src/main/resources/config.yml:151–961` sind 99 Kostenangaben mit TODO markiert. Je Kategorie die Originalpreise ermitteln und eintragen.

- [ ] Schere (1) und Bogen (3)
- [ ] Äxte (5), Spitzhacken (5) und Schaufeln (5)
- [ ] Helme (20)
- [ ] Brustplatten (20)
- [ ] Hosen (20)
- [ ] Schuhe (20)
- [ ] Balancing der Verzauberungen nach der Anpassung prüfen.

### 🟡 P2 · Shop-Preise und Namen

Siehe `npc-items-blocks.yml:44,61` und `npc-items-weapons.yml:23–128`.

- [ ] Preis und Name von End Stone Blocks klären.
- [ ] Exakten Namen von Obsidian prüfen.
- [ ] Preis der Stone Pickaxe prüfen.
- [ ] Preise von Stone Shovel, Iron Shovel und Diamond Shovel prüfen.
- [ ] Preis und finalen Namen des kaufbaren Kompasses festlegen.
- [ ] Preis der Schere prüfen.

### 🟡 P2 · Spezialitems und Inventare

- [ ] Bei einem zweiten Personal Doggo eine Fehlermeldung ausgeben (`EvtPersonalDog.java:66`).
- [ ] Originalmeldung für einen bereits vorhandenen Protector ermitteln (`EvtTeamGolem.java:70`).
- [ ] ⚪ Individuelle Interaktionsmeldungen für Hund, Poison Cure und Golem erwägen (`EvtPersonalDog.java:133`, `EvtPoisonCure.java:95`, `EvtTeamGolem.java:144`).
- [ ] Originalnamen und Lore des Spectator Compass übernehmen (`SpectatorCompass.java:22–23`).
- [ ] Lore der Teleport-Buttons ergänzen (`PlayerTeleportButton.java:27`).
- [ ] Originaltitel der Team Chest einsetzen (`TeamChestManager.java:25`).

### 🟡 P2 · Bridge Builder

- [ ] Partikel beim Platzieren und Zerstören ergänzen (`BridgeBuilder.java:82,141`).
- [ ] ⚪ Passende Sounds für beide Aktionen ergänzen.
- [ ] Entwicklertexte bei erfolgreichem Abschluss, Entity-Kollision und Blockade durch einen Block vor öffentlichen Tests ersetzen (`BridgeBuilder.java:89,100,103`).

### 🟡 P2 · Summoner und Punktewerte

- [ ] Partikeleffekt beim Erzeugen von Ressourcen ergänzen (`ItemSummon.java:74`).
- [ ] Originalbezeichnung der Team-Summoner und Erfolgsmeldung für Upgrades prüfen (`SummonerUpgrade.java:46,63`).
- [ ] Final Kill mit derzeit 10 Punkten verifizieren (`StatsManagerBase.java:33`).
- [ ] Bettzerstörung in Solo mit derzeit 65 Punkten prüfen und mit Duos abgleichen (`StatsManagerBase.java:46`).

<a id="m5"></a>
## 5 – Release-Vorbereitung

### 🔵 P3 · Commands und Hilfsmethoden

- [ ] Tab-Vervollständigung für `CommandBase` und `AdvancedCommandExecutor` implementieren und bestehende Befehle anbinden (`TabCompletedCommandExecutor.java:8`).
- [ ] In `EvtPlayerDamage.java:16` direkt Spielerobjekte übergeben und wiederholte Typumwandlungen reduzieren.
- [ ] `Title.clear(Player)` implementieren. Die derzeit ungenutzte Methode wirft eine `NotImplementedException` (`Title.java:49`).

### 🔵 P3 · Testcode und Bereinigung

- [ ] `TestGUI`, beide `SubCommandTest`-Klassen und `SubCommandNik` auf Release-Tauglichkeit prüfen.
- [ ] Testwerte im LobbyTimer und Testcode im Spectator Compass abschließend prüfen.
- [ ] Erledigte TODO-Kommentare und veraltete Platzhalter entfernen.

### 🔵 P3 · Empfohlene Tests

Im untersuchten Stand fehlt ein `src/test`-Verzeichnis. Folgende Tests sind Empfehlungen aus der Analyse.

- [ ] Punkteberechnung und Teamzuordnung automatisiert testen.
- [ ] Spielstatusübergänge automatisiert testen.
- [ ] Shop-Käufe, Währungsabzug und Konfigurationsvalidierung abdecken.
- [ ] Summoner-Upgrades und Bridge-Builder-Kollisionen testen.
- [ ] Vollständige Multiplayer-Runden inklusive Ergebnisphase und Rundenwechsel durchführen.
