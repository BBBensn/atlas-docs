
## 1. Grundidee

Der Obsidian-Workflow dient als zentrale Wissensbasis für alle Projekte unter dem Dach von **Atlas**. Ziel ist es, Planung, Konzepte, technische Dokumentation und fortlaufende Gedanken in einem selbstkontrollierten, erweiterbaren System zu vereinen.  
Obsidian wird zum **Master-Archiv**, Notion bleibt optional als Web-Frontend für unterwegs.

---

## 2. Architektur des Workflows

### Lokale Nutzung (Hauptsystem)

**Geräte:** PC, MacBook, Surface  
**Software:** Obsidian lokal installiert

**Zweck:**

- Master-Vault für alle Atlas-relevanten Inhalte
    
- Dokumentation, Notizen, Systemdiagramme, Ideenarchive
    
- Nutzung von Plugins für Struktur, Visualisierung und Quervernetzung
    

**Empfohlene Plugins:**

- **Dataview** – dynamische Listen und Filter (z. B. alle Docker-Projekte)
    
- **Canvas** – visuelle Karten (z. B. Atlas-Struktur oder Abhängigkeiten)
    
- **Excalidraw** – Diagramme, Systemskizzen
    
- **Templater** – Vorlagen für neue Einträge
    
- **Folder Notes** – Ordner als Inhaltsseiten
    
- **Periodic Notes** – Logbuch oder Fortschrittsjournal
    

---

### Arbeit unterwegs (Cloud/Browser)

**Tool:** Notion (später SilverBullet)

**Zweck:**

- Browserbasierte Textarbeit, Brainstorming, spontane Dokumentation
    
- Struktur analog zum Obsidian-Vault (gleiche Hierarchie)
    

**Workflow:**

1. In Notion Inhalte erstellen oder ergänzen.
    
2. Regelmäßig **Export als Markdown & Media**.
    
3. Import in den lokalen Obsidian-Vault (z. B. `/Atlas_Imports/YYYY_MM_DD`).
    
4. Inhalte in bestehende Notizen integrieren.
    

---

## 3. Vault-Struktur

```text
Atlas/
├── 00_META/
│   ├── _README.md
│   ├── Ideen_Logbuch.md
│   └── Hardwareliste.md
│
├── NAS/
│   └── TrueNAS.md
│
├── Homeserver/
│   ├── Docker/
│   │   ├── AFSS.md
│   │   ├── BotHandler.md
│   │   │   ├── AFSS_Bot.md
│   │   │   ├── Schuldenbot.md
│   │   │   └── Kalenderbot.md
│   └── VirtualMachine/
│       └── StreamRecorder.md
│
└── _Assets/
    ├── Images/
    └── Diagrams/
```

**Prinzip:**

- Klare Ordnerhierarchie analog zur Systemstruktur von Atlas.
    
- Querverweise via `[[Dateiname]]` verbinden Themen logisch (z. B. `[[AFSS Bot]]` ↔ `[[AFSS]]`).
    
- Backlinks und Graph-Ansicht visualisieren Beziehungen zwischen Modulen.
    

---

## 4. Zukunft: Self-Hosting und Browserzugriff

### Zielbild

- **Obsidian lokal:** Hauptarbeitsumgebung auf privaten Geräten.
    
- **SilverBullet (self-hosted):** Browser-Frontend auf dem Homeserver, greift auf denselben Vault zu.
    
- **Cloudflare Tunnel:** Zugriff ohne VPN über gesicherte Domain (z. B. `https://atlas.bensn.at`).
    
- **Sync (optional):** Git, Syncthing oder Nextcloud für automatisierte Spiegelung zwischen Geräten.
    

> Weiterführend: [[Atlas – Server & Cloudflare Setup]]

---

## 5. Rollenverteilung der Tools

|Tool|Rolle|Status|
|---|---|---|
|**Obsidian**|Master-Vault, Vernetzung, Langzeitarchiv|Aktiv|
|**Notion**|Web-Arbeitsumgebung, schneller Zugriff|Übergangslösung|
|**SilverBullet**|Browserbasiertes Obsidian-Frontend (self-hosted)|Geplant|
|**Git / Syncthing**|Versionierung & Synchronisierung|Geplant|

---

## 6. Organisatorischer Workflow (mit ChatGPT)

**Phasen:**

1. **Ideenphase:** Chatgespräch zu neuen Konzepten, Struktur oder Architektur.
    
2. **Verdichtung:** Erkenntnisse in diesem Canvas gesammelt.
    
3. **Export:** Fertige Markdown-Version für Import in Obsidian.
    
4. **Iteration:** Anpassung bei neuen Entscheidungen.
    

**Regel:** Ein Canvas pro Themenkomplex (z. B. _Obsidian Workflow_, _Server Setup_, _AFSS Systemlogik_).  
So bleibt jedes Wissensmodul übersichtlich und versionssicher.

---

## 7. Aktueller Status

- Struktur & Tools festgelegt
    
- Nächster Schritt: Einrichtung von Obsidian-Vault auf Hauptgeräten
    
- Danach: Planung Self-Hosting & Cloudflare Tunnel Setup