<div align="center">

# VisionTracker

**Dein Begleiter für League of Legends und Valorant**

Champion- und Agentenauswahl, Live-Infos im Spiel und eine ehrliche Analyse nach jedem Match – alles in einer kleinen App, die im Hintergrund läuft.

[![Download](https://img.shields.io/github/v/release/Seelxchs/VisionTracker?label=Download&style=for-the-badge&color=2ea043)](https://github.com/Seelxchs/VisionTracker/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows)
![Vanguard-sicher](https://img.shields.io/badge/Vanguard-sicher-blue?style=for-the-badge)

**[⬇️ Neueste Version herunterladen](https://github.com/Seelxchs/VisionTracker/releases/latest)**

</div>

---

## Inhalt
- [League of Legends](#-league-of-legends)
- [Valorant](#-valorant)
- [Fair Play & Sicherheit](#-fair-play--sicherheit)
- [Installation](#-installation)
- [Häufige Fragen](#-häufige-fragen)

---

## 🟡 League of Legends

### Startseite
Rang, letzte Spiele und Form auf einen Blick. Von hier aus geht es zur Championauswahl, zum Live-Coach und zur Analyse.

![League Startseite](docs/screenshots/league-home.png)

### Championauswahl
- **Ban-Vorschläge**: Konter für deinen Champion und aktuell starke Picks
- **Runen, Beschwörerzauber und Item-Sets** mit einem Klick in den Client übernehmen – auf Wunsch automatisch
- **Spieler-Tags** für Mit- und Gegenspieler: One-Trick, Siegesserie, neu auf dem Champion, Off-Role und mehr
- **Timer** synchron zum League-Client

![Championauswahl](docs/screenshots/league-champselect.png)

### Live-Coach im Spiel
- **CS- und Gold-Verlauf live**: du gegen den Sollwert für deine Rolle und gegen deinen Lane-Gegner
- **Ingame-Fenster** mit Start-Items, nächstem Kern-Item, Anti-Heilung- und Ward-Hinweisen
- **Objective-Timer** für Drachen, Leerenlarven, Herold, Baron und Inhibitoren
- **ARAM & ARAM: Mayhem** mit eigenen Builds und Augment-Bewertungen

![Live-Coach](docs/screenshots/league-live.png)

### Analyse nach dem Spiel
- **Gesamtnote von S bis D** mit Stärken und Schwächen
- Vergleich mit **Richtwerten für Rolle und Rang**: CS, Gold, Schaden, Sicht, Kill-Beteiligung
- Schaden, Sicht, Objectives, Items und Runen im Detail
- Konkrete **Tipps** fürs nächste Spiel – auch für ältere Spiele

![Analyse nach dem Spiel](docs/screenshots/league-postgame.png)

---

## 🔴 Valorant

### Übersicht
Rang, Form und deine wichtigsten Werte: K/D, Headshot-Quote, ACS, ADR und KAST.

![Valorant Übersicht](docs/screenshots/valorant-overview.png)

### Matches
Alle letzten Matches mit Map, Agent, Ergebnis und Leistung.

![Valorant Matches](docs/screenshots/valorant-matches.png)

### Match im Detail
Jedes Match aufgeschlüsselt: Übersicht, Runden, Teams und Duelle – inklusive MVP, First Kills, Clutches und Wirtschaft.

![Valorant Match](docs/screenshots/valorant-match.png)

![Valorant Teams](docs/screenshots/valorant-teams.png)

### Agenten
Deine Statistiken pro Agent: Spiele, Siegquote, K/D und mehr.

![Valorant Agenten](docs/screenshots/valorant-agents.png)

### Shop
Dein täglicher Shop auf einen Blick, ohne erst ins Spiel zu müssen.

![Valorant Shop](docs/screenshots/valorant-shop.png)

### Außerdem
- **Live-Tracker** in Agentenauswahl und Match: Ränge, Party-Erkennung und Smurf-Hinweis (nur in Gewertet)
- **Spielersuche** nach Riot-ID, Freunden und Mitspielern
- **Aim-Trainer** zum Aufwärmen

---

## ✅ Fair Play & Sicherheit

VisionTracker nutzt **nur die offiziellen Schnittstellen von Riot** (League-Client, Live-Client-Daten und Valorant-Client).

- ❌ kein Eingriff ins Spiel
- ❌ kein Auslesen des Arbeitsspeichers
- ❌ keine Eingaben ins Spiel

Damit ist VisionTracker **Vanguard-sicher**. Die lokale Schnittstelle der App ist mit einem Sitzungsschlüssel geschützt, gespeicherte Anmeldedaten sind mit Windows-Verschlüsselung (DPAPI) gesichert.

---

## 📦 Installation

1. **[VisionTracker-Setup.exe](https://github.com/Seelxchs/VisionTracker/releases/latest)** herunterladen
2. Setup starten – VisionTracker läuft danach im Tray (unten rechts neben der Uhr)
3. **`Alt + X`** öffnet den Tracker, auch im Spiel

Updates kommen automatisch: Rechtsklick aufs Tray-Symbol → **„Update installieren“**.

**Voraussetzungen:** Windows 10 oder 11. WebView2 ist bei Windows 11 schon dabei.

---

## ❓ Häufige Fragen

<details>
<summary><b>Windows warnt beim Download / „Der Computer wurde durch Windows geschützt“</b></summary>

VisionTracker ist neu und noch nicht signiert, deshalb kennt Windows SmartScreen die Datei noch nicht. Klicke auf **„Weitere Informationen“ → „Trotzdem ausführen“**. Die Warnung verschwindet, je mehr Leute die App nutzen.
</details>

<details>
<summary><b>Kann ich dafür gebannt werden?</b></summary>

VisionTracker nutzt nur Schnittstellen, die Riot selbst für Apps bereitstellt. Es greift nicht ins Spiel ein und liest keinen Speicher aus.
</details>

<details>
<summary><b>Wie öffne ich den Tracker im Spiel?</b></summary>

Mit **`Alt + X`**. In Valorant am besten im Modus „Vollbild (Fenster)“ spielen, damit das Fenster über dem Spiel erscheinen kann.
</details>

<details>
<summary><b>Ich habe einen Fehler gefunden</b></summary>

In der App unter **Support → Bug melden**, oder hier ein [Issue erstellen](https://github.com/Seelxchs/VisionTracker/issues).
</details>

---

<sub>VisionTracker isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.</sub>
