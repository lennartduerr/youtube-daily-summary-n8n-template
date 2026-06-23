# 📺 Daily YouTube Summary Agent (n8n)

> Ein n8n-Workflow, der jeden Morgen deine Lieblings-YouTube-Kanäle prüft, neue Videos
> **der letzten 24 Stunden** automatisch transkribiert, mit einem LLM zusammenfasst und dir die Summary als
> **Telegram-Nachricht** schickt. Kein Video mehr selbst schauen müssen – die Essenz
> landet jeden Tag um 8 Uhr in deinem Chat.

<p align="center">
  <img alt="n8n" src="https://img.shields.io/badge/built%20with-n8n-EA4B71">
  <img alt="Apify" src="https://img.shields.io/badge/scraping-Apify-00B04F">
  <img alt="OpenRouter" src="https://img.shields.io/badge/LLM-OpenRouter-7C3AED">
  <img alt="Telegram" src="https://img.shields.io/badge/delivery-Telegram-26A5E4">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green">
</p>

> 🤖 **Kein Bock zu klicken?** Gib dieses Repo an **Claude** (mit dem
> [n8n-MCP-Server](https://github.com/czlonkowski/n8n-mcp)) und lass den Workflow direkt
> in deine n8n-Instanz importieren und einrichten. → [Für Coding-Agenten](#-für-coding-agenten)

---

## Inhalt

- [Was macht der Workflow?](#-was-macht-der-workflow)
- [So sieht das Ergebnis aus](#-so-sieht-das-ergebnis-aus)
- [Architektur](#-architektur)
- [Welche YouTube-Kanäle sind abgedeckt?](#-welche-youtube-kanäle-sind-abgedeckt)
- [Voraussetzungen](#-voraussetzungen)
- [Setup – Schritt für Schritt](#-setup--schritt-für-schritt)
  - [1. Workflow in n8n importieren](#1-workflow-in-n8n-importieren)
  - [2. Apify-Account & Credential (YouTube-Scraping)](#2-apify-account--credential-youtube-scraping)
  - [3. OpenRouter-Account & Credential (LLM)](#3-openrouter-account--credential-llm)
  - [4. Telegram-Bot, Chat-ID & Credential](#4-telegram-bot-chat-id--credential)
  - [5. Deine Kanäle eintragen](#5-deine-kanäle-eintragen)
  - [6. Testlauf](#6-testlauf)
  - [7. Aktivieren](#7-aktivieren)
- [Anpassen & Tunen](#-anpassen--tunen)
- [Was kostet das?](#-was-kostet-das)
- [Troubleshooting](#-troubleshooting)
- [Für Coding-Agenten](#-für-coding-agenten)
- [Lizenz](#-lizenz)

---

## 🎯 Was macht der Workflow?

Jeden Morgen um **8:00 Uhr** (Europe/Berlin) läuft der Workflow automatisch und macht Folgendes:

1. **Kanäle abfragen** – Für jeden hinterlegten YouTube-Kanal werden die neuesten Videos geholt.
2. **Transkribieren** – Über [Apify](https://apify.com) werden die Videos inklusive
   **englischer Untertitel/Transkripte** gescraped (kein YouTube-API-Key nötig).
3. **24h-Filter** – Es werden nur Videos behalten, die in den **letzten 24 Stunden**
   erschienen sind. Gibt es keine, bekommst du eine kurze „Heute nichts Neues“-Nachricht.
4. **Zusammenfassen** – Ein LLM (per OpenRouter) erstellt eine kompakte deutsche Summary
   mit fester Struktur: *Worum geht es? · Key Takeaways · Handlungsempfehlungen*.
5. **Zustellen** – Die Summary kommt als formatierte **Telegram-Nachricht** in deinen Chat.

Du wachst auf, öffnest Telegram – und weißt in 2 Minuten, was die KI-Welt über Nacht
diskutiert hat.

---

## 💬 So sieht das Ergebnis aus

<p align="center">
  <img alt="Beispiel-Output in Telegram" src="assets/telegram-example.png" width="420">
</p>

Eine typische Telegram-Nachricht pro neuem Video:

```
📌 You Can't Run AI Agents Without This
👤 Nate B Jones

🎯 Worum geht es?
Das Video entmystifiziert den Begriff „Agent": Entscheidend ist nicht das Tool,
sondern ob ein KI-System eigenständig wiederkehrende Arbeit mit Kontext, Tools und
Folgen übernimmt. Sobald KI relevante Arbeit erledigt, braucht sie einen klaren Owner.

💡 Key Takeaways
• Ein einfacher Chat ist Assistenz – ein System mit Dateien, Tools und wiederkehrenden
  Aufgaben ist „agentisch" genug, um aktiv gemanagt zu werden.
• Das zentrale Risiko ist nicht „böse KI", sondern unowned work: plausible, aber
  falsche Outputs aus veralteten Quellen.
• Vier Prinzipien: Job, Diet (Datenquellen), Boundaries (Rechte), Review Loop.

🔧 Handlungsempfehlungen
• Für jeden produktiven Agenten eine Owner Card anlegen.
• Agenten nur für klar definierte Jobs einsetzen.
• Festen Verbesserungszyklus etablieren: ausführen, prüfen, Quellen anpassen, erneut.

🔗 https://www.youtube.com/watch?v=...
```

---

## 🏗 Architektur

<p align="center">
  <img alt="Der Workflow in n8n" src="assets/workflow-overview.png">
</p>

> ℹ️ Der Screenshot zeigt die Original-Instanz mit einer *Azure OpenAI*-Node. Die hier
> veröffentlichte Vorlage nutzt stattdessen die **OpenRouter Chat Model**-Node (eine
> Node getauscht) – einfacher einzurichten und ohne Azure-Konto nutzbar.

```mermaid
flowchart TD
    A["⏰ Schedule Trigger<br/>täglich 8:00"] --> B["Kanäle definieren<br/>(Code)"]
    B --> C["Apify – Kanäle scrapen<br/>(HTTP Request)"]
    C --> D["Aufbereiten & 24h-Check<br/>(Code)"]
    D --> E{"Neues Video?"}
    E -->|"ja – neues Video"| F["LLM – Summary erstellen<br/>(Basic LLM Chain)"]
    E -->|"nein"| G["Telegram – Nichts Neues"]
    F --> H["Telegram – Summary senden"]
    M["OpenRouter Chat Model"] -.->|ai_languageModel| F
```

| Node | Typ | Aufgabe |
|------|-----|---------|
| ⏰ Täglich 8 Uhr | Schedule Trigger | Startet den Workflow per Cron `0 8 * * *` |
| Kanäle definieren | Code | Liste der zu prüfenden Kanäle (Name, Handle, URL) |
| Apify – Kanäle scrapen | HTTP Request | Ruft den Apify-Actor `streamers/youtube-scraper` auf, holt die letzten 3 Videos + Untertitel |
| Aufbereiten & 24h-Check | Code | Bereinigt Transkripte, ordnet Autoren zu, filtert auf 24h |
| Neues Video? | IF | Verzweigt: neues Video → Summary, sonst → „Nichts Neues“ |
| LLM – Summary erstellen | Basic LLM Chain | Erstellt die strukturierte deutsche Zusammenfassung |
| OpenRouter – Summary | OpenRouter Chat Model | Das Sprachmodell hinter der Chain |
| Telegram – Summary senden | Telegram | Sendet die Summary in deinen Chat |
| Telegram – Nichts Neues | Telegram | Sendet die „Heute nichts Neues“-Notiz |

---

## 📋 Welche YouTube-Kanäle sind abgedeckt?

Die Vorlage prüft standardmäßig diese **4 KI-/Tech-Kanäle**:

| Kanal | Handle | Worum geht's |
|-------|--------|--------------|
| [Nate B Jones](https://www.youtube.com/@NateBJones) | `NateBJones` | KI-Strategie, Produkt & Praxis im Arbeitsalltag |
| [Matthew Berman](https://www.youtube.com/@matthew_berman) | `matthew_berman` | KI-News, Modell-Releases, Tool-Demos |
| [Everlast AI](https://www.youtube.com/@everlastai) | `everlastai` | KI-Automatisierung & Workflows |
| [Nate Herk](https://www.youtube.com/@nateherk) | `nateherk` | n8n & KI-Automatisierung in der Praxis |

> 💡 Die Kanäle sind **frei austauschbar** – siehe [Schritt 5](#5-deine-kanäle-eintragen).
> Es funktioniert mit jedem öffentlichen YouTube-Kanal.

---

## ✅ Voraussetzungen

Du brauchst (alle haben kostenlose Einstiegs-Tarife):

| Dienst | Wofür | Kosten |
|--------|-------|--------|
| **n8n** | Die Automatisierungs-Plattform (Cloud oder self-hosted) | Free / ab ~20 €/Mon. Cloud |
| **Apify** | YouTube-Scraping inkl. Transkripte | Free-Tier mit monatlichem Guthaben |
| **OpenRouter** | Zugang zum LLM für die Summary | Pay-as-you-go, Cent-Beträge pro Tag |
| **Telegram** | Zustellung der Nachrichten | Kostenlos |

Außerdem: 15–20 Minuten Zeit. ☕

---

## 🚀 Setup – Schritt für Schritt

### 1. Workflow in n8n importieren

1. Lade die Datei [`workflow/daily-youtube-summary.json`](workflow/daily-youtube-summary.json)
   herunter (oder kopiere ihren Inhalt).
2. In n8n: oben rechts **⋮ → Import from File** (bzw. **Import from URL**) und die JSON wählen.
3. Der Workflow erscheint mit allen 9 Nodes. Drei Nodes zeigen jetzt einen
   **„Credential not set“**-Hinweis (Apify, OpenRouter, Telegram) – die richten wir
   in den nächsten Schritten ein.

### 2. Apify-Account & Credential (YouTube-Scraping)

Apify übernimmt das Scraping der Videos und Untertitel – du brauchst dafür **keinen
Google-/YouTube-API-Key**.

1. Account erstellen auf **https://console.apify.com/sign-up** (Free-Tier reicht zum Start).
2. API-Token holen: **Settings → API & Integrations → Personal API tokens**.
   Token kopieren (beginnt mit `apify_api_...`).
3. Der Workflow nutzt den Actor [`streamers/youtube-scraper`](https://apify.com/streamers/youtube-scraper).
   Du musst ihn **nicht** vorab „starten“ – der HTTP-Call triggert ihn direkt.
4. In n8n das Credential anlegen:
   - Öffne die Node **„Apify – Kanäle scrapen“**.
   - Bei **Credential for Query Auth** → **Create New Credential**.
   - **Name** (des Query-Parameters): `token`
   - **Value**: dein Apify-API-Token (`apify_api_...`)
   - Speichern. Das Token wird damit als `?token=...` an die Apify-API gehängt –
     sicher im n8n-Credential-Store, **nicht** im Workflow-JSON.

> ℹ️ Die Node ruft `…/acts/streamers~youtube-scraper/run-sync-get-dataset-items` auf und
> übergibt im Body `maxResults: 3`, `downloadSubtitles: true`, `subtitlesLanguage: 'en'`.

### 3. OpenRouter-Account & Credential (LLM)

[OpenRouter](https://openrouter.ai) gibt dir mit **einem** API-Key Zugriff auf viele
Modelle (OpenAI, Anthropic, Google, Meta …) – ideal, um günstig zu starten und das
Modell jederzeit zu wechseln.

1. Account erstellen auf **https://openrouter.ai**.
2. Guthaben aufladen (kleiner Betrag reicht – siehe [Kosten](#-was-kostet-das)).
3. API-Key erzeugen: **https://openrouter.ai/keys → Create Key**. Key kopieren
   (`sk-or-v1-...`).
4. In n8n das Credential anlegen:
   - Öffne die Node **„OpenRouter – Summary“**.
   - Bei **Credential** → **Create New Credential** (Typ: *OpenRouter*).
   - **API Key**: dein `sk-or-v1-...` Key. Speichern.
5. Das Modell steht in der Node auf `google/gemini-2.0-flash-001` – sehr günstig und gut
   im Deutschen. Du kannst dort jedes [OpenRouter-Modell](https://openrouter.ai/models)
   eintragen, z. B. `deepseek/deepseek-chat` oder `qwen/qwen-2.5-72b-instruct` (extrem
   günstig) oder `anthropic/claude-3.5-sonnet` (teurer, sehr stark). Prüfe die genaue,
   aktuelle Modell-ID auf der [Models-Seite](https://openrouter.ai/models).

### 4. Telegram-Bot, Chat-ID & Credential

Du brauchst einen eigenen Telegram-Bot, der dir die Nachrichten schickt.

**a) Bot erstellen**
1. In Telegram **[@BotFather](https://t.me/BotFather)** öffnen → `/newbot`.
2. Namen + Username vergeben. BotFather gibt dir einen **Bot-Token**
   (`123456789:ABC-DEF...`). Kopieren.

**b) Deine Chat-ID herausfinden**
1. Schreibe deinem neuen Bot in Telegram irgendeine Nachricht (z. B. „hi“) –
   das ist wichtig, sonst darf der Bot dir nicht schreiben.
2. Schreibe zusätzlich **[@userinfobot](https://t.me/userinfobot)** an – er nennt dir
   deine numerische **Chat-ID** (z. B. `123456789`).
   *(Alternativ: `https://api.telegram.org/bot<DEIN_TOKEN>/getUpdates` im Browser öffnen
   und die `chat.id` ablesen.)*

**c) Credential in n8n**
1. Öffne **„Telegram – Summary senden“** → **Credential → Create New** (Typ: *Telegram API*).
2. **Access Token**: dein BotFather-Token. Speichern.
3. Das gleiche Credential auch in **„Telegram – Nichts Neues“** auswählen.

**d) Chat-ID eintragen**
In **beiden** Telegram-Nodes das Feld **Chat ID** von `YOUR_TELEGRAM_CHAT_ID` auf deine
echte Chat-ID ändern.

### 5. Deine Kanäle eintragen

Öffne die Node **„Kanäle definieren“**. Dort liegt eine kleine Liste im Code:

```js
return [
  { json: { author: 'Nate B Jones',  handle: 'NateBJones',     url: 'https://www.youtube.com/@NateBJones' } },
  { json: { author: 'Matthew Berman', handle: 'matthew_berman', url: 'https://www.youtube.com/@matthew_berman' } },
  // ... beliebig erweitern oder ersetzen
];
```

Pro Kanal:
- **`author`** – sauberer Anzeigename (taucht in der Summary auf).
- **`handle`** – der `@handle` ohne `@` (dient dem korrekten Zuordnen des Apify-Ergebnisses).
- **`url`** – die Kanal-URL, die Apify scrapt (`https://www.youtube.com/@handle`).

> 💡 Mehr Kanäle = mehr Apify-Credits + mehr LLM-Tokens pro Tag. Fang mit 3–5 an.

### 6. Testlauf

1. Klicke im Workflow auf **„Execute Workflow“** (oder **Test workflow**).
2. Erwartung: Erscheint heute ein Video aus den letzten 24h, bekommst du eine
   Summary in Telegram – sonst die „Heute nichts Neues“-Notiz. **Beides bedeutet:
   es funktioniert.** ✅
3. Prüfe bei Fehlern die jeweilige Node-Ausgabe (rotes Dreieck) und das
   [Troubleshooting](#-troubleshooting).

### 7. Aktivieren

Oben rechts den Schalter auf **Active** stellen. Ab jetzt läuft der Workflow
automatisch jeden Tag um 8:00 Uhr.

---

## 🔧 Anpassen & Tunen

| Was | Wo | Wie |
|-----|----|----|
| **Uhrzeit / Frequenz** | Node *⏰ Täglich 8 Uhr* | Cron `0 8 * * *` ändern (z. B. `0 7,18 * * *` für 7 & 18 Uhr) |
| **Zeitzone** | Workflow-Settings | Standard `Europe/Berlin` |
| **Kanäle** | Node *Kanäle definieren* | Liste editieren (siehe Schritt 5) |
| **Anzahl Videos pro Kanal** | Node *Apify – Kanäle scrapen* | `maxResults` im JSON-Body |
| **Zeitfenster** | Node *Aufbereiten & 24h-Check* | `WINDOW_MS` (Standard 24h) |
| **Untertitel-Sprache** | Node *Apify – Kanäle scrapen* | `subtitlesLanguage: 'en'` |
| **LLM-Modell** | Node *OpenRouter – Summary* | `model` ändern (z. B. `deepseek/deepseek-chat`, `google/gemini-2.0-flash-001`) |
| **Stil/Sprache der Summary** | Node *LLM – Summary erstellen* | Prompt-Text anpassen (aktuell deutsche Ausgabe) |

---

## 💰 Was kostet das?

Grobe Hausnummer bei ~4 Kanälen, 1× täglich:

- **Apify**: YouTube-Scraping verbraucht pro Lauf wenige Credits; der Free-Tier reicht
  für den Start meist aus.
- **OpenRouter**: Mit einem günstigen Modell ist die Summary praktisch geschenkt. Nimm
  z. B. **`google/gemini-2.0-flash-001`** (Gemini Flash), **`deepseek/deepseek-chat`**
  (DeepSeek) oder **`qwen/qwen-2.5-72b-instruct`** (Qwen) – das sind **Bruchteile eines
  Cents pro Zusammenfassung**, auch bei langen Transkripten. Teure Flaggschiff-Modelle
  (GPT-4o, Claude Sonnet) brauchst du dafür nicht.
- **Telegram / n8n (self-hosted)**: kostenlos.

> Realistisch mit einem günstigen Modell: **wenige Cent pro Tag** – oft sogar darunter.
> Behalte dein Apify- und OpenRouter-Guthaben trotzdem im Blick.

---

## 🛠 Troubleshooting

| Symptom | Ursache / Lösung |
|---------|------------------|
| **Keine Telegram-Nachricht** | Hast du deinem Bot zuerst selbst geschrieben? Chat-ID korrekt? Bot-Token gültig? |
| **`Forbidden: bot was blocked`** | Du hast den Bot blockiert oder ihm nie geschrieben – Chat öffnen und Nachricht senden. |
| **Apify-Fehler 401/403** | API-Token falsch oder Query-Param heißt nicht `token`. |
| **Apify liefert leere Untertitel** | Manche Videos haben keine (englischen) Untertitel → werden übersprungen. Ggf. `subtitlesLanguage` anpassen. |
| **„Heute nichts Neues“, obwohl es ein Video gibt** | Das Video ist älter als 24h oder hat kein Transkript. `WINDOW_MS` prüfen. |
| **Markdown sieht kaputt aus** | Telegram nutzt `parse_mode: Markdown`. Der Prompt hält den Text bewusst sonderzeichenarm; bei Problemen Prompt-Regeln einhalten. |
| **OpenRouter 402 / insufficient credits** | Guthaben aufladen. |

---

## 🤖 Für Coding-Agenten

Du willst das Setup nicht selbst durchklicken? Dann gib dieses Repo einfach an einen
Coding-Agenten wie **Claude** (Claude Code, Cursor, …) weiter – er kann dich nicht nur
durch die Schritte führen, sondern den Workflow mit dem **n8n-MCP-Server sogar direkt in
deine n8n-Instanz importieren und konfigurieren**.

### Variante A: Vollautomatisch via n8n-MCP (empfohlen)

Mit dem Community-**n8n-MCP-Server** bekommt der Agent direkten Zugriff auf deine
n8n-Instanz (Workflow anlegen, Nodes konfigurieren, validieren, aktivieren). In
Kombination mit dem **n8n-Skills-Pack** kennt der Agent zusätzlich alle Best Practices,
um Nodes korrekt zu verdrahten und typische Fehler zu vermeiden.

- 🔌 **n8n-MCP-Server:** https://github.com/czlonkowski/n8n-mcp
- 📚 **n8n-Skills (Best-Practice-Pack):** https://github.com/czlonkowski/n8n-skills

**So gehst du vor:**

1. Installiere den n8n-MCP-Server nach dessen README und verbinde ihn mit deiner
   n8n-Instanz (n8n-API-URL + API-Key). Optional das n8n-Skills-Pack einrichten.
2. Gib deinem Agenten dieses Repo und einen Prompt wie:

   > *„Hier ist ein n8n-Workflow-Template (`workflow/daily-youtube-summary.json`) plus
   > eine Setup-Anleitung (`AGENTS.md`). Importiere den Workflow über den n8n-MCP-Server
   > in meine Instanz, lege die nötigen Credentials an (Apify, OpenRouter, Telegram),
   > ersetze die Platzhalter, frag mich nach den API-Keys und führe mich durch den Rest.“*

3. Der Agent liest [`AGENTS.md`](AGENTS.md), erstellt den Workflow (z. B. via
   `n8n_create_workflow`), fragt dich nach den Secrets, verdrahtet die Credentials,
   validiert die Verbindungen und aktiviert den Workflow.

### Variante B: Geführtes Setup ohne MCP

Auch ohne MCP-Zugang kann ein Agent dich durch das manuelle Setup führen – die dafür
nötige, maschinenlesbare Anleitung liegt bei:

➡️ **[`AGENTS.md`](AGENTS.md)** – beschreibt den Workflow, alle Platzhalter, die
benötigten Credentials und die Reihenfolge der Schritte.

---

## 📄 Lizenz

[MIT](LICENSE) – frei nutzbar, anpassbar und teilbar. Über einen Stern ⭐ freue ich mich.
