# 📄 AI Receipt Scanner

Ein minimalistischer, serverloser Belegscanner im Browser — powered by **Claude (Anthropic)** oder **GPT-4o mini (OpenAI)**.

Foto hochladen → KI extrahiert Felder → bearbeiten → CSV oder PDF exportieren.

---

## Features

- **Zwei KI-Provider** — Anthropic Claude Haiku 4.5 oder OpenAI GPT-4o mini, per Toggle wählbar
- **Drag & Drop** oder Datei-Auswahl; auf Mobile direkt per Kamera fotografieren
- **Extrahierte Felder:** Vendor, Betrag, Kategorie, Datum
- **MwSt-Aufschlüsselung** — Netto, Steuer, Steuersatz und Brutto (wenn auf Beleg vorhanden)
- **Editierbare Felder** — KI-Ergebnis direkt im Browser korrigierbar
- **Eigene Kategorien** — konfigurierbar, persistent in localStorage gespeichert
- **CSV-Export** (UTF-8 BOM, inkl. Steuerfelder) und **PDF-Download** mit Belegfoto
- **Kamera-Button** für Mobile — direkt fotografieren ohne Galerie
- **Kein Server** — läuft komplett im Browser, kein Backend nötig
- **API Keys** werden im `localStorage` gespeichert (bleiben nach Tab-Schließen erhalten)

---

## Live Demo

👉 [ieeks.github.io/receipt-scanner](https://ieeks.github.io/receipt-scanner)

---

## Setup

### 1. Repo klonen / forken

```bash
git clone https://github.com/ieeks/receipt-scanner.git
cd receipt-scanner
```

### 2. Auf GitHub Pages deployen

1. Repository auf GitHub pushen
2. **Settings → Pages → Branch:** `main` / Root
3. Nach ~1 Minute erreichbar unter `https://ieeks.github.io/receipt-scanner`

Fertig — kein Build-Schritt, keine Dependencies, keine `node_modules`.

### 3. API Key besorgen

**Anthropic:**
- [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)
- Beginnt mit `sk-ant-api03-…`
- Kosten: ~$0.001 pro Scan (Claude Haiku 4.5)

**OpenAI:**
- [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
- Beginnt mit `sk-proj-…`
- Kosten: ~$0.002 pro Scan (GPT-4o mini)

---

## Kosten

| Provider | Modell | Input | Output | ~Preis/Scan |
|---|---|---|---|---|
| Anthropic | claude-haiku-4-5-20251001 | $1 / 1M Tokens | $5 / 1M Tokens | ~$0.001 |
| OpenAI | gpt-4o-mini | $0.15 / 1M Tokens | $0.60 / 1M Tokens | ~$0.002 |

Bei 100 Scans/Monat: unter $0.20.

---

## Kategorien anpassen

Über den aufklappbaren **Kategorien**-Bereich lassen sich eigene Kategorien hinzufügen und entfernen. Die Konfiguration wird in `localStorage` gespeichert und direkt in den KI-Prompt eingebaut — die KI wählt also nur aus den definierten Kategorien.

Standard-Kategorien: `Lebensmittel`, `Restaurantbesuch`, `Elektronik`, `Büromaterial`, `Materialien`, `Dienstleistung`, `Sonstiges`

---

## Export-Formate

**CSV** — alle Felder inkl. Steueraufschlüsselung, UTF-8 mit BOM (Excel-kompatibel):
```
Vendor,Betrag,Kategorie,Datum,Netto,MwSt,Steuersatz,Brutto
"Ströck Gastronomiebetr. GmbH","€28,00","Restaurantbesuch","18. Mär. 2026","€25,45","€2,55","10%","€28,00"
```

**PDF** — A4, enthält Belegfoto + alle extrahierten Felder, Dateiname automatisch aus Vendor generiert.

---

## Datenschutz

- Der API Key verlässt das Gerät **nicht** in Richtung eines eigenen Servers
- Bilder werden direkt vom Browser an die jeweilige API gesendet
- `localStorage` wird nur lokal im Browser gespeichert

---

## Lizenz

MIT
