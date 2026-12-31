### teemoon: private AI chat, your key

teemoon is a chat app for iPhone and Android. your phone talks straight to the model you pick: on the phone, on a computer you own, or in a cloud with your own key. no account, no teemoon server. your chat history stays on your phone.

- 📱 [App Store](https://apps.apple.com/app/id6762371161), iPhone
- 🤖 [Google Play](https://play.google.com/store/apps/details?id=ai.teemoon) or [the APK](https://github.com/teemoonai/teemoon-android/releases/latest), Android
- needs iOS 26 or Android 14. older phones stay on 1.2.1.

**what it works with**

- 🔏 near.ai's secure enclaves, end-to-end encrypted: [architecture](https://teemoon.ai/architecture). your phone checks the Intel or AMD hardware first. [what that proves, and what it doesn't](https://github.com/teemoonai/teemoon-ios/blob/main/ATTESTATION.md)
- ☁️ OpenAI-compatible providers and Anthropic's Messages API, with your own key. these use ordinary TLS, so the provider can read your messages.
- 🏠 ollama, LM Studio or llama.cpp on a computer you own
- 📴 Gemma 4 on the phone, offline

**the code**

- 🔍 [teemoon-ios](https://github.com/teemoonai/teemoon-ios) and [teemoon-android](https://github.com/teemoonai/teemoon-android), AGPL-3.0
- 🧾 [audits](https://github.com/teemoonai/audits) of each app release and of near.ai's models. they're teemoon's own, not an outside firm's. the newest are made with Claude Fable 5.2, an AI model by Anthropic.
- 🔑 the APK and the Google Play version share one signing certificate. check it before you install: `8A:20:9E:D1:B6:94:AA:B9:B4:8E:1F:C2:10:C0:79:FB:12:44:C1:63:D5:8D:BB:9C:50:58:A8:E0:64:B7:4C:A8`

🌐 [teemoon.ai](https://teemoon.ai) · [@garryj](https://x.com/garryj)
