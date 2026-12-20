# AI Lead Outreach & Follow-Up Automation (n8n + Gemini)

[![Watch the demo](demo-thumbnail.png)](https://www.loom.com/share/4ccc930d04a940539ad2502f9ef3d39f)

▶️ **[Watch the walkthrough video on Loom](https://www.loom.com/share/4ccc930d04a940539ad2502f9ef3d39f)**

An n8n workflow that cleans leads from Google Sheets, writes personalised
emails with Gemini, follows up in the same Gmail thread, classifies replies,
and notifies me on Telegram. Built with human review in mind: every email
can be saved as a draft first.

## How it works
1. **New leads:** validation and quarantine, then an AI-written email (send or draft)
2. **Sent tracking:** syncs sent Gmail messages back to the sheet
3. **Follow-ups:** replies inside the original thread, with daily limits
4. **Replies:** matched to leads, classified by intent and sentiment, with a Telegram alert

## Challenges I solved
- **Messy Lead Data:** a bad new lead is quarantined with a written reason, so it's never emailed
- **Keeping the AI honest:** approved facts only, and prompt-injection text is quarantined before it reaches the model
- **30 emails in, 1 processed:** found a misplaced Execute Once setting by checking item counts between nodes

## Files
| File | What it is |
|---|---|
| `prompt.md` | The Gemini system prompt |
| `sample_leads.csv` | Demo leads, including rows built to fail validation |
| `demo-thumbnail.png` | Workflow snapshort |
