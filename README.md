# Gramadeg Cymraeg

A phone-friendly web app for checking Welsh spelling and grammar with Cysill (Bangor University).

- Paste text and tap **Gwirio** (Check) to use Cysill, Bangor University's free spelling and grammar checker (no key needed). Spelling issues are underlined in red, grammar in blue. Tap a suggestion to accept it.
- **Cysill Ar-lein** copies your text and opens Bangor's online checker. No setup needed.
- **Two-pass check.** Tap **Gwirio**: Cysill runs first (mutations, spelling, agreement). If you've added a free **Gemini** API key in Settings, Gemini then reviews Cysill's flags (agreeing, or explaining false alarms such as dialect words) and catches what rules miss: prepositions, calques from English, register clashes, real words used wrongly (*syn* for *sy'n*), and dialect consistency. You get a corrected version, and every check ends with a translation of the final text into English, Thai, Spanish or Brazilian Portuguese (pick the flag). A **⚡ Fast / 🔍 Thorough** switch trades depth for speed: Fast uses Gemini 3.5 Flash-Lite with minimal thinking; Thorough uses the model chosen in Settings. Choose the dialect (Northern, Southern or either) and register (formal, informal or spoken). The key is stored only on your device and sent only to Google. On Google's free tier, what you send may be used to improve Google's products.
- **Cyfieithu** (Translate) turns English or Thai into Welsh with Gemini, in your chosen dialect and register. Cysill then checks the Welsh, Gemini fixes or justifies each flag, and a separate request translates the result back into the original language (without seeing the original) so you can check the meaning survived. Tap **Gwirio hwn** to send the Welsh to the checker.
- **🔊 Darllen** (Read aloud) uses Bangor University's free Welsh voices (northern female, northern male, southern female; no key needed), choosing the accent from your dialect setting or a voice you pick in Settings. If their service can't be reached it falls back to the phone's own Welsh voice, if it has one.
- **Hanes** (History, 🕘) keeps your last 50 checks on this device: search them, tap one to bring back its text and results, or delete them.
- Installable as an app ("Add to Home Screen"). On Android you can share text into it from other apps.

Host with GitHub Pages (Settings → Pages → deploy from `main`, root folder).
