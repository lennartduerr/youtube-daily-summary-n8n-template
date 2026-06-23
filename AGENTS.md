# AGENTS.md — Setup-Anleitung für Coding-Agenten

Dieses Dokument ist für einen KI-/Coding-Agenten (Claude Code, Cursor, n8n-MCP, …)
gedacht, der einen Nutzer durch die Einrichtung dieses n8n-Workflows führt oder das
Setup teilautomatisiert. Es ist bewusst präzise und schrittweise.

## Ziel

Den Workflow [`workflow/daily-youtube-summary.json`](workflow/daily-youtube-summary.json)
in einer n8n-Instanz lauffähig machen: importieren, drei Credentials anlegen,
Platzhalter ersetzen, testen, aktivieren.

## Automatisierung via n8n-MCP (bevorzugt, falls verfügbar)

Wenn der **n8n-MCP-Server** (https://github.com/czlonkowski/n8n-mcp) verbunden ist,
kannst du das Setup weitgehend selbst ausführen, statt den Nutzer nur anzuleiten:

- Workflow anlegen mit `n8n_create_workflow` (Inhalt aus der JSON-Datei).
- Verbindungen nach jeder Änderung mit `n8n_get_workflow` prüfen, mit
  `validate_workflow` validieren, erst dann aktivieren.
- Das **n8n-Skills-Pack** (https://github.com/czlonkowski/n8n-skills) liefert die
  Best Practices für Node-Konfiguration, Expressions und Validierung – vor n8n-Aktionen
  konsultieren.
- Secrets (API-Keys) niemals selbst erfinden: aktiv beim Nutzer erfragen und in den
  n8n-Credential-Store schreiben, nicht in Node-Parameter.

## Was der Workflow tut (Kurzfassung)

Schedule (täglich 08:00 Europe/Berlin) → Kanalliste (Code) → Apify YouTube-Scraper
(HTTP) → Transkript-Cleanup + 24h-Filter (Code) → IF (neues Video?) →
Basic LLM Chain + OpenRouter Chat Model → Telegram. Bei keinem neuen Video: separate
Telegram-„Nichts Neues“-Nachricht.

## Benötigte Accounts / Secrets (vom Nutzer einzuholen)

| Secret | Quelle | Format |
|--------|--------|--------|
| Apify API Token | console.apify.com → Settings → API & Integrations | `apify_api_...` |
| OpenRouter API Key | openrouter.ai/keys | `sk-or-v1-...` |
| Telegram Bot Token | @BotFather → `/newbot` | `123456789:ABC...` |
| Telegram Chat-ID | @userinfobot **oder** `getUpdates` | numerisch, z. B. `123456789` |

**Wichtig:** Secrets gehören ausschließlich in den n8n-Credential-Store, niemals in
Node-Parameter oder ins Workflow-JSON.

## Platzhalter im JSON (müssen ersetzt/verbunden werden)

| Platzhalter | Ort | Aktion |
|-------------|-----|--------|
| `REPLACE_WITH_YOUR_APIFY_QUERY_AUTH_CREDENTIAL` | Node *Apify – Kanäle scrapen*, `credentials.httpQueryAuth.id` | Mit angelegtem Query-Auth-Credential verbinden |
| `REPLACE_WITH_YOUR_OPENROUTER_CREDENTIAL` | Node *OpenRouter – Summary*, `credentials.openRouterApi.id` | Mit OpenRouter-Credential verbinden |
| `REPLACE_WITH_YOUR_TELEGRAM_CREDENTIAL` | Beide Telegram-Nodes, `credentials.telegramApi.id` | Mit Telegram-Credential verbinden |
| `YOUR_TELEGRAM_CHAT_ID` | Beide Telegram-Nodes, Parameter `chatId` | Durch echte Chat-ID ersetzen |

## Credential-Typen (n8n)

1. **Query Auth** (`httpQueryAuth`) für Apify:
   - `name` = `token`
   - `value` = Apify API Token
   - → wird als `?token=...` an die Apify-API gehängt.
2. **OpenRouter** (`openRouterApi`):
   - `apiKey` = OpenRouter Key.
3. **Telegram API** (`telegramApi`):
   - `accessToken` = Bot-Token von BotFather.

## Schrittreihenfolge

1. Workflow-JSON importieren (n8n UI: Import from File, oder via API/MCP
   `n8n_create_workflow`).
2. Die drei Credentials anlegen (UI oder API). Werte vom Nutzer erfragen.
3. Credentials den jeweiligen Nodes zuweisen (siehe Platzhalter-Tabelle).
4. In beiden Telegram-Nodes `chatId` setzen.
5. Optional: Kanalliste in Node *Kanäle definieren* an die Wünsche des Nutzers anpassen.
   Felder pro Kanal: `author` (Anzeigename), `handle` (ohne `@`), `url`
   (`https://www.youtube.com/@handle`).
6. Den Nutzer daran erinnern, seinem Telegram-Bot **zuerst selbst eine Nachricht zu
   schreiben** (sonst darf der Bot ihm nicht antworten).
7. Testlauf (manuelle Ausführung). Erfolg = Summary **oder** „Nichts Neues“ erscheint.
8. Workflow aktivieren.

## Anpassbare Parameter

- Cron: Node *⏰ Täglich 8 Uhr*, `rule.interval[0].expression` (Standard `0 8 * * *`).
- Videos pro Kanal: Node *Apify – Kanäle scrapen*, `maxResults` im `jsonBody`.
- Zeitfenster: Node *Aufbereiten & 24h-Check*, Konstante `WINDOW_MS`.
- Untertitel-Sprache: Node *Apify – Kanäle scrapen*, `subtitlesLanguage`.
- LLM-Modell: Node *OpenRouter – Summary*, `model`. Günstige Anbieter: Gemini Flash, DeepSeek, Qwen. Aktuelle Modell-ID von https://openrouter.ai/models übernehmen (IDs veralten).
- Summary-Stil/Sprache: Node *LLM – Summary erstellen*, Prompt-Text.

## Validierung / Fallstricke

- Die `ai_languageModel`-Verbindung läuft von *OpenRouter – Summary* zu
  *LLM – Summary erstellen* — beim Editieren nicht trennen.
- Telegram nutzt `parse_mode: Markdown`; der Prompt hält den Fließtext
  sonderzeichenarm. Bei „Bad Request: can't parse entities“ den Prompt-Regelteil prüfen.
- Apify-Token-Fehler (401/403) → Query-Param-Name muss `token` sein.
- Nach Änderungen die `connections` prüfen (z. B. via `n8n_get_workflow`), bevor aktiviert wird.
