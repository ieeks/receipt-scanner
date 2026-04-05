# PROJECT.md — AI Receipt Scanner

## Überblick

Single-file HTML-App (`index.html`) ohne Build-Step, ohne Dependencies, ohne Backend.
Der Browser sendet Belegfotos direkt an die Anthropic- oder OpenAI-API und rendert das strukturierte Ergebnis.

---

## Architektur

```
Browser
  │
  ├── FileReader API        → Bild → Base64
  ├── localStorage          → API Keys + Kategorien persistent speichern
  │
  ├── fetch() → Anthropic API  (api.anthropic.com/v1/messages)
  │               Modell:  claude-haiku-4-5-20251001
  │               Input:   image (base64) + dynamischer Text-Prompt
  │               Output:  JSON mit 8 Feldern
  │
  ├── fetch() → OpenAI API  (api.openai.com/v1/chat/completions)
  │               Modell:  gpt-4o-mini
  │               Input:   image_url (base64 data URI) + dynamischer Text-Prompt
  │               Output:  JSON mit 8 Feldern
  │
  └── jsPDF (lazy loaded)   → PDF-Generierung im Browser
```

---

## Dateistruktur

```
receipt-scanner/
├── index.html      # Komplette App — HTML + CSS + JS in einer Datei
├── README.md
└── PROJECT.md
```

---

## Extrahierte Felder

| Feld | Beschreibung |
|---|---|
| `vendor` | Name des Verkäufers |
| `amount` | Gesamtbetrag mit Währungssymbol |
| `category` | Eine der konfigurierten Kategorien |
| `date` | Datum als `DD. MMM YYYY` |
| `tax_rate` | Steuersatz (z.B. `10%`), bei mehreren Sätzen der dominante |
| `tax_net` | Nettobetrag mit Währungssymbol |
| `tax_amount` | Steuerbetrag mit Währungssymbol |
| `tax_gross` | Bruttobetrag mit Währungssymbol |

Steuerfelder werden nur angezeigt wenn mindestens eines erkannt wurde.

---

## Dynamischer Prompt

Der Prompt wird zur Laufzeit aus den konfigurierten Kategorien gebaut:

```javascript
function getPrompt() {
  const cats = loadCategories().join('/');
  return `Analysiere diesen Beleg. Antworte NUR mit einem JSON-Objekt, ohne Backticks:
{"vendor":"...","amount":"...","category":"Eine dieser Kategorien: ${cats}",
 "date":"DD. MMM YYYY","tax_rate":"...","tax_net":"...","tax_amount":"...","tax_gross":"..."}
Nicht erkennbare Felder: null.`;
}
```

Dadurch wählt die KI immer aus den aktuell definierten Kategorien — keine Halluzination fremder Kategorien.

---

## Kategorie-Management

```javascript
const DEFAULT_CATEGORIES = ['Lebensmittel', 'Restaurantbesuch', 'Elektronik', ...];
const CAT_STORAGE_KEY = 'receipt_categories';

loadCategories()    // aus localStorage, Fallback auf Defaults
saveCategories()    // in localStorage schreiben
renderCatTags()     // UI neu aufbauen
addCategory()       // neue Kategorie hinzufügen
removeCategory(idx) // Kategorie per Index entfernen
resetCategories()   // localStorage-Key löschen → Defaults
```

---

## API-Integration

### Anthropic

```javascript
fetch('https://api.anthropic.com/v1/messages', {
  headers: {
    'x-api-key': apiKey,
    'anthropic-version': '2023-06-01',
    'anthropic-dangerous-direct-browser-access': 'true'  // Pflicht für Browser-Requests
  },
  body: JSON.stringify({
    model: 'claude-haiku-4-5-20251001',
    max_tokens: 300,
    messages: [{ role: 'user', content: [
      { type: 'image', source: { type: 'base64', media_type: currentMime, data: currentBase64 } },
      { type: 'text', text: getPrompt() }
    ]}]
  })
})
```

**Wichtig:** `anthropic-dangerous-direct-browser-access: true` ist zwingend — ohne diesen Header blockiert Anthropic Browser-Requests per CORS.

### OpenAI

```javascript
fetch('https://api.openai.com/v1/chat/completions', {
  headers: { 'Authorization': 'Bearer ' + apiKey },
  body: JSON.stringify({
    model: 'gpt-4o-mini',
    max_tokens: 300,
    messages: [{ role: 'user', content: [
      { type: 'image_url', image_url: { url: `data:${currentMime};base64,${currentBase64}` } },
      { type: 'text', text: getPrompt() }
    ]}]
  })
})
```

OpenAI akzeptiert Browser-Requests ohne zusätzliche Header.

---

## Key-Management

| Aspekt | Implementierung |
|---|---|
| Speicherort | `localStorage` (pro Origin, kein Ablaufdatum) |
| Scope | Getrennt pro Provider: `receipt_key_anthropic`, `receipt_key_openai` |
| Validierung | Präfix-Check (`sk-ant-` / `sk-`) vor dem Speichern |
| Sicherheit | Key verlässt den Browser nur in Richtung der jeweiligen API |

---

## PDF-Export

`jsPDF` wird **lazy** beim ersten PDF-Klick nachgeladen (~300 KB, danach gecacht):

```javascript
if (!window.jspdf) {
  await new Promise((res, rej) => {
    const s = document.createElement('script');
    s.src = 'https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js';
    s.onload = res; s.onerror = rej;
    document.head.appendChild(s);
  });
}
```

PDF-Inhalt: Dunkler Header mit Datum, Belegfoto (skaliert auf max. 120mm), Trennlinie, 4 Hauptfelder, Footer. Dateiname automatisch aus Vendor: `beleg_stroeck_gastronomiebetr_gmbh.pdf`.

---

## CSV-Export

UTF-8 mit BOM (`\uFEFF`) für Excel-Kompatibilität. Enthält alle 8 Felder:

```
Vendor,Betrag,Kategorie,Datum,Netto,MwSt,Steuersatz,Brutto
```

---

## localStorage-Schlüssel

| Key | Inhalt |
|---|---|
| `receipt_key_anthropic` | Anthropic API Key |
| `receipt_key_openai` | OpenAI API Key |
| `receipt_categories` | JSON-Array der Kategorien |

---

## Bekannte Limitierungen

- **Kein Batch-Upload** — ein Beleg pro Scan
- **Keine lokale Historie** — Ergebnisse werden nicht gespeichert
- **Mehrere Steuersätze** — bei gemischten Sätzen (z.B. 10% + 20%) wird nur der dominante ausgegeben
- **HEIC auf Desktop** — manche Browser können HEIC nicht als `<img>` rendern (iOS funktioniert)

---

## Mögliche Erweiterungen

- [ ] Batch-Upload: mehrere Belege in einer Session
- [ ] IndexedDB-Historie mit Summen pro Kategorie und Monat
- [ ] Vollständige Aufschlüsselung bei mehreren Steuersätzen (Array statt single value)
- [ ] Clientseitiges Bild-Resize vor dem API-Call (für große Fotos)
- [ ] JSON-Export zusätzlich zu CSV

---

## Lokale Entwicklung

Kein Build-Step nötig:

```bash
python -m http.server 8080
# → http://localhost:8080
```

## Deployment

```bash
git add index.html README.md PROJECT.md
git commit -m "✨ feat: configurable categories + tax breakdown + PDF export"
git push origin main
# Settings → Pages → main / root
```
