# Gramadeg Cymraeg

A phone-friendly web app for checking Welsh spelling and grammar with Cysill (Bangor University).

- Paste text and tap **Gwirio** (Check) to use Cysill, Bangor University's free spelling and grammar checker (no key needed). Spelling issues are underlined in red, grammar in blue. Tap a suggestion to accept it.
- **Cysill Ar-lein** copies your text and opens Bangor's online checker. No setup needed.
- In-app checking needs a free Cysill API key from Bangor's Language Technologies Unit (api.techiaith.org). Add it under Settings (⚙︎); it is stored only on your device.
- **Gwiriad AI** (AI check) asks Claude for a deeper check of grammar, mutations, sentence structure and register, with short explanations and a corrected version. It needs an Anthropic API key from console.anthropic.com (pay as you go, separate from any Claude Pro subscription). The key is stored only on your device and sent only to api.anthropic.com. Each check shows its estimated cost. Choose the **dialect** (Northern, Southern or either) and **register** (formal, informal or spoken) to check against; each suggestion and the corrected text come with an English translation.
- **Cyfieithu** (Translate) turns English or Thai into Welsh in your chosen dialect and register, then a separate request translates the Welsh back into the original language (without seeing the original) so you can check the meaning survived. Tap **Gwirio hwn** to send the Welsh to the checker.
- **🔊 Darllen** (Read aloud) uses Bangor University's free Welsh voices (northern female, northern male, southern female; no key needed), choosing the accent from your dialect setting or a voice you pick in Settings. If their service can't be reached it falls back to the phone's own Welsh voice, if it has one.
- **Hanes** (History, 🕘) keeps your last 50 checks on this device: search them, tap one to bring back its text and results, or delete them.
- Installable as an app ("Add to Home Screen"). On Android you can share text into it from other apps.

`vendor/` contains a browser build of the official Anthropic TypeScript SDK (MIT licence).

Host with GitHub Pages (Settings → Pages → deploy from `main`, root folder).
