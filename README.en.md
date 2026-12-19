# Narrador LMU

🇧🇷 [Português](README.md) · 🇬🇧 **English**

Live two-voice race commentary for **Le Mans Ultimate (LMU)**: a **narrator** who describes the
action and a **commentator** who analyses the race. Built for streams and recordings: the audio
comes out on a separate channel, and you pick it up in OBS with VB-Cable.

This is where you download the app and find the steps to activate your subscription and set up
the AI and Fish Audio keys.

- Download the latest version from **[Releases](https://github.com/FelipeSSantos1/LMUNarrador/releases/latest)**.
- Subscription (monthly or yearly): **[buy a license](https://buy.polar.sh/polar_cl_RPAfyXGy7klokABlwqVbPehzj3otf9ttPTyvW3wxNZr)**.

> **Before you buy: on top of the subscription, the app needs two API keys of your own.**
> You create each one on the service's website, and usage is billed **to your account**,
> separately from the subscription:
>
> 1. **An AI (LLM) key**, which writes the lines: **Gemini**, from Google, which has a **free**
>    tier (section 4), **or DeepSeek**, paid with prepaid credit (section 5).
> 2. **A Fish Audio key**, the app's voice. It is **paid**: about **US$ 1.21 per hour** of
>    racing with the defaults, less if you only narrate some events (section 6).
>
> Without the Fish key the app is **silent**. Without the AI key the lines are not written by
> the AI: only ready-made, repetitive lines are left.

---

## Contents

- [See it in action](#see-it-in-action)
- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Subscription](#subscription)
- [Interface glossary](#interface-glossary)
- [1. Installation](#1-installation)
- [2. Activate your subscription](#2-activate-your-subscription)
- [3. API keys: what they are and where to paste them](#3-api-keys-what-they-are-and-where-to-paste-them)
- [4. Create a Gemini key](#4-create-a-gemini-key)
- [5. Create a DeepSeek key](#5-create-a-deepseek-key)
- [6. The voice: Fish Audio](#6-the-voice-fish-audio)
- [7. Updating the app](#7-updating-the-app)
- [8. Troubleshooting](#8-troubleshooting)
- [9. Privacy](#9-privacy)

---

## See it in action

- Channel with many videos of the app at work: **https://www.youtube.com/@LMUinVR**
- Example video: [watch on YouTube](https://youtube.com/shorts/gEExHJTlZ5o)

| | |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/38d7f3b1-ac04-443a-9c38-07fa38eb75cf" width="420" alt="Dashboard tab"><br>**Dashboard** (*Painel*) | <img src="https://github.com/user-attachments/assets/ec4c0146-9482-446a-9247-10a6c6178bcf" width="420" alt="Voices tab"><br>**Voices** (*Vozes*) |
| <img src="https://github.com/user-attachments/assets/cbdc1126-75b7-4c91-b159-9669ce7f2e64" width="420" alt="Personality tab"><br>**Personality** (*Personalidade*) | <img src="https://github.com/user-attachments/assets/fdf4aead-653d-4a9f-8bbc-6fd11a14773e" width="420" alt="Keys tab"><br>**Keys** (*Chaves*) |
| <img src="https://github.com/user-attachments/assets/1eee11cf-0d56-4d88-8cf9-bd65e72a2259" width="420" alt="LLM tab"><br>**LLM** | |

---

## What it does

- **Reads the game directly.** Uses LMU's shared-memory telemetry. No plugin to install: just
  switch on *Enable Plugins* in the game settings.
- **Two voices that talk to each other.** The narrator describes the action; the commentator
  analyses the race. Each event produces 1 to 3 short lines.
- **Knows what matters.** Focuses on your car's class (for example GT3). Warns you when
  faster-class cars approach from behind, and also calls out serious events of any class:
  crashes, a leader spinning, full-course yellow (FCY) and rain.
- **Never slows the game.** Telemetry runs on its own threads and never waits for the
  narration or the audio.
- **Stream-ready.** Sends the narration to a separate audio device (for example VB-Cable),
  which shows up as its own source in OBS. It can also play through your speakers.
- **Portable.** One folder, no installer, and nothing written outside it. To uninstall, delete
  the folder.
- **Natural voices, with emotion.** The voices come from **Fish Audio**, over the internet: no
  speech synthesis weighing on your processor. In the big moments (crash, overtake, finish) the
  line comes out with emotion.
- **The AI never stalls the narration.** If the AI service is slow or fails, the app falls back
  to ready-made lines (templates).

---

## Requirements

- Windows 11 (64-bit)
- Le Mans Ultimate with *Settings → Gameplay → Enable Plugins → ON* (fully close and reopen
  the game after turning it on)
- Internet during the race (the voice comes from Fish Audio)
- An AI (LLM) API key, to write the lines: **Gemini** (has a free tier, section 4) **or
  DeepSeek** (section 5)
- A **Fish Audio** account with credit and an API key: it is the app's voice (section 6)
- Optional: [VB-Cable](https://vb-audio.com/Cable/) to send the narration to OBS as a separate
  source

---

## Subscription

Sales are handled by [Polar](https://polar.sh/), which takes care of payment and taxes. After
you buy, the license key arrives by email and is also in **My purchases** (*Minhas compras*),
Polar's customer portal (<https://polar.sh/lmu-narrador/portal>), where you sign in with the email you bought with.

| Plan | Price | Includes |
|-------|-------|--------|
| Monthly | CA$ 29.90 / month | Full app: AI-written lines and the Fish Audio voice (you use your own AI and Fish keys) |
| Yearly | CA$ 299.00 / year | Same as monthly, with 2 months free |

**[Buy a license](https://buy.polar.sh/polar_cl_RPAfyXGy7klokABlwqVbPehzj3otf9ttPTyvW3wxNZr)** (you choose the monthly or yearly plan at checkout).

**Without a license** the app opens but **stays silent**: the Fish Audio voice and AI-written
lines require an active subscription.

- **One active computer per key.** To use another PC, open the app on the first one, go to the
  **License** tab (*Licença*) and click **Deactivate this computer** (*Desativar este
  computador*); then activate the key on the other one. If the first PC no longer exists,
  free the slot in **My purchases** (*Minhas compras*).
- The license is checked online every 6 hours and stays valid for up to 7 days without internet.
- If the subscription ends, the app goes silent. Renew to get the voice and AI-written lines
  back.

---

## Interface glossary

The app is in Portuguese. Here is what you will see:

| In the app | Meaning |
|---|---|
| **Painel** | Dashboard |
| **Geral** | General |
| **Vozes** | Voices |
| **LLM** | LLM (the AI that writes the lines) |
| **Eventos** | Events |
| **Personalidade** | Personality |
| **Chaves** | Keys |
| **Licença** | License |
| **Avançado** | Advanced |
| **Ativar** | Activate |
| **Desativar este computador** | Deactivate this computer |
| **Renovar/Assinar** | Renew / Subscribe |
| **Minhas compras** | My purchases |
| **Salvar chaves** | Save keys |
| **Buscar** | Search (voices) |
| **▶ Amostra** | ▶ Sample (free preview of a voice) |
| **Ouvir** | Listen (test the voice) |
| **Salvar** | Save |
| **Editar eventos…** | Edit events… (what is spoken) |
| "Sem voz: ..." | "No voice: ..." (the app is silent; the line says what is missing) |
| "LMU: aguardando o jogo" | "LMU: waiting for the game" |
| "Licença ativa neste computador" | "License active on this computer" |
| "vencida" | "expired" |
| "Licença não confirmada" | "License not confirmed" |
| "Licença necessária" | "License required" |
| "Esta licença já está ativa em outro computador" | "This license is already active on another computer" |

---

## 1. Installation

The app is **portable**: one folder, no installer. To uninstall, delete the folder.

1. On [Releases](https://github.com/FelipeSSantos1/LMUNarrador/releases/latest), download the file `NarradorLMU-<version>-win64.zip`.
2. **Extract** the `.zip` to a folder of your choice, for example `D:\Apps\NarradorLMU`. Always use the same folder: your keys, license and settings live inside it.
3. **Enable the plugin in LMU:** *Settings → Gameplay → Enable Plugins → ON*. Then **fully close and reopen the game**. Without this, the app stays on "LMU: aguardando o jogo" (waiting for the game).
4. Run LMU and `NarradorLMU.exe` with the **same permission level**: both normal (recommended) or both as administrator. Mixing them makes telemetry reading fail with no error message.
5. Double-click `NarradorLMU.exe`.

**Windows warning:** the `.exe` does not have a company code-signing certificate. Windows Defender or SmartScreen may show a warning the first time ("Windows protected your PC"). If you downloaded it from the official link above, click **More info → Run anyway**.

**Audio:** the voice comes from Fish Audio, over the internet (section 6); the folder neither ships nor downloads voices. To send the narration to OBS as a separate source, install [VB-Cable](https://vb-audio.com/Cable/) and pick the output device in the **General** tab (*Geral*).

---

## 2. Activate your subscription

**Without a license the app opens but stays silent.** It does not use the AI (Gemini or DeepSeek) or the Fish Audio voice, and the main window shows "Sem voz: ative a licença na aba Licença." (No voice: activate the license in the License tab). With an active license, the AI and the voice are unlocked.

### Step by step

1. **Buy the subscription** here: **[buy a license](https://buy.polar.sh/polar_cl_RPAfyXGy7klokABlwqVbPehzj3otf9ttPTyvW3wxNZr)**. Choose the monthly or the yearly plan. Billing is handled by Polar.
2. **Find the license key in the email** you used for the purchase. It is also in **My purchases** (<https://polar.sh/lmu-narrador/portal>): sign in with the same email and Polar sends you a code.
3. In the app, open the **License** tab (*Licença*).
4. **Paste the key** into the field (it is masked) and click **Activate** (*Ativar*).
5. The tab now shows **"License active on this computer"** (*Licença ativa neste computador*). The AI and the voice you configured start working again from the next line, with no restart.

> For the app to speak you still need your Fish Audio key and a chosen voice (section 6). For the AI to write the lines, your own Gemini or DeepSeek key (sections 3 to 5).

### License rules

- **One active computer per key.** To use another PC, open the app on the first one and click **Deactivate this computer** (needs internet). Then activate the same key on the other PC. If the first PC no longer exists (reformatted, broken), free the slot yourself in **My purchases** (*Minhas compras*) and activate the key on the new PC.
- **Pasting the already-active key again** only tells you it is already active on this computer. Pasting a **different** key replaces the license, and the previous one is deactivated on this computer.
- **When the subscription ends** (cancelled or expired), the tab shows **"vencida"** (expired) and the app goes silent from the next line. A warning line also appears in the main window. To come back, renew in **My purchases** (*Minhas compras*) or subscribe again with the **Renew/Subscribe** button (*Renovar/Assinar*) on the tab. The key from a new purchase arrives by email and is also in **My purchases**: activate it on the tab.
- **Offline:** the app checks the license every 6 hours and **tolerates up to 7 days** without being able to check. After that it shows "Licença não confirmada" (License not confirmed) until the internet is back, and then recovers on its own within a few minutes.
- **Windows clock:** setting the computer clock back invalidates the license until the next online check. Keep automatic time on.
- The `licenca.dat` file, in the app folder, stores the license state. It is tied to your computer. **Do not edit it, copy it to another PC or share it**: it contains your key.

---

## 3. API keys: what they are and where to paste them

The app uses third-party services for the voice (Fish Audio) and to write the lines with AI. Each service requires a **personal API key**: a password that identifies your account, **created by you**. Usage is billed (or uses the free quota) **on your account**, not mine.

| What for | Service | Required? |
|---|---|---|
| The app's voice | **Fish Audio** | **Yes**: without it the app is silent |
| Writing the lines (the "AI") | **Gemini** (Google) **or** DeepSeek | **Yes**: without it the lines are not written by the AI (only ready-made lines are left) |

**Where to paste:** the **Keys** tab (*Chaves*) in the app. There is one block per service: paste the key into the field and click **Save keys** (*Salvar chaves*). After saving, the app only shows the last 4 characters. Keys are stored **only on your computer**, in the `chaves.toml` file inside the app folder.

Security rules:

- **Never share** an API key or the `chaves.toml` file. Whoever has the key spends your account.
- If a key leaks, **delete it on the service's website** and create another.
- Set a **spending limit** on the service account if it offers one.

Prices and free quotas change often: always check each service's website.

---

## 4. Create a Gemini key

Gemini is Google's AI service. The key is generated in **Google AI Studio**.

**It has a free tier.** The model the app uses (Gemini Flash-Lite) costs nothing on the free
tier, which has per-minute and per-day usage limits. On the free tier, Google may use what is
sent (the text of the race events) to improve its products. On the paid tier, usage is billed to
your Google account.

1. Go to **<https://aistudio.google.com/apikey>** and sign in with your Google account.
2. Click **Create API key**. If asked, pick or create a project.
3. **Copy** the key (it starts with `AIza…`).
4. In the app, **Keys** tab (*Chaves*), **Gemini** block: paste it and click **Save keys** (*Salvar chaves*).
5. In the **LLM** tab, choose **Gemini**.

Google's documentation on the key: <https://ai.google.dev/gemini-api/docs/api-key>.
Pricing and limits: <https://ai.google.dev/gemini-api/docs/pricing>.


---

## 5. Create a DeepSeek key

DeepSeek is an alternative to Gemini for writing the lines.

1. Create an account at **<https://platform.deepseek.com>** and sign in.
2. Open the keys page: **<https://platform.deepseek.com/api_keys>**.
3. Click **Create new API key**, give it a name (for example "Narrador LMU") and **copy the key right away**: once created it is **not shown again**.
4. DeepSeek usually requires a **balance on the account** (prepaid top-up) for the key to work. If the app says the key was rejected or there is no balance, check your account's billing page.
5. In the app, **Keys** tab (*Chaves*), **DeepSeek** block: paste it and click **Save keys** (*Salvar chaves*).
6. In the **LLM** tab, choose **DeepSeek**.

Documentation: <https://api-docs.deepseek.com/>.

If the app says "Licença necessária" (License required) when you pick Gemini or DeepSeek, your license is not active yet (section 2).

---

## 6. The voice: Fish Audio

The app's voice is **Fish Audio**, an online voice service. The narrator and the co-commentator
speak through Fish, each with their own voice, and the strongest moments of the race (crash,
leader spinning, overtake, finish) come out with emotion. Since the audio is generated on Fish's
servers, none of it weighs on your processor.

**It is required.** Without an active license, the Fish key or a chosen voice, the app stays
silent, and the main window shows a "Sem voz: ..." (No voice) line saying what is missing. The
line goes away on its own once you fix it.

**The cost:** each line spends credits from **your** Fish Audio account, billed by the size of
the text (US$ 15 per million bytes on the default model, `s2.1-pro`). With everything on, an
hour of racing costs about **US$ 1.21** (the app's own estimate, on the **Voices** tab
(*Vozes*)).

### How to set up Fish Audio

1. Create an account at **<https://fish.audio>** and add API credit.
2. Once signed in, open **<https://fish.audio/app/developers/get-started/>** and click **Get your API key**. **Copy the key right away**: it is only shown once.
3. In the app, **Keys** tab (*Chaves*), **Fish Audio** block: paste it and click **Save keys** (*Salvar chaves*).
4. **Voices** tab (*Vozes*): under **Narrador** (narrator), click **Search** (*Buscar*) (empty field, or type a term), listen to the options with **▶ Sample** (*▶ Amostra*, free) and pick a voice. For the co-commentator to sound different, pick **another voice** under **Comentarista** (empty = the narrator's voice).
5. Click **Save** (*Salvar*). Use **Listen** (*Ouvir*) to test it (it spends a little credit). If it fails, it shows why (for example "chave recusada", key rejected, or "voz não encontrada", voice not found).

Fish Audio documentation:

- How to get the API key: <https://docs.fish.audio/developer-guide/getting-started/api-key>
- Pricing and limits: <https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits>

> **About the voices:** Fish's public catalog may include imitations of real people made by third parties. By default the app only shows voices licensed by Fish, but choosing a voice and using it is the responsibility of whoever uses the app.

### How much to spend

On the **Voices** tab (*Vozes*), the **Edit events…** button (*Editar eventos…*) opens the table that decides **what is spoken**, by event type and role. Presets at the top:

| Preset | What is spoken | Approximate cost |
|---|---|---|
| **Tudo** (Everything, default) | Narrator and co-commentator, the whole broadcast | ≈ US$ 1.21 per hour |
| **Narrador** (Narrator) | Every narrator line; the co-commentator only on critical events | ≈ US$ 0.92 per hour |
| **Críticos** (Critical) | Only the narrator, on critical events; the co-commentator stays quiet | ≈ US$ 0.26 per hour |

An unchecked event is not spoken. To spend less, uncheck frequent events (for example Bandeira, flags) or cap the **lines per minute**: `rpm` under `[vozes.emocao]` (**Advanced** tab, *Avançado*; default 20, `0` = no limit). There is no daily limit. A line Fish does not deliver in time (network, limit) is skipped and the narration goes on.

## 7. Updating the app

When it starts, the app checks whether a new version exists and shows a link in the main window ("Versão X disponível — baixar", meaning "Version X available — download"). Updating is **manual**:

1. Download the new `.zip` from [Releases](https://github.com/FelipeSSantos1/LMUNarrador/releases/latest).
2. Close the app.
3. Extract the new version into a **new folder** (not over the old one: the `.zip` ships a default `config.toml` that would erase your settings). Then **copy** your `chaves.toml`, `config.toml` and `licenca.dat` files from the old folder to the new one.
4. Open the app. If the license is not recognized, activate the key again in the **License** tab (*Licença*).
5. When everything works, delete the old folder.

Read the notes for each version on [Releases](https://github.com/FelipeSSantos1/LMUNarrador/releases): when a version changes some `config.toml` value that you need to adjust, it is mentioned there.

---

## 8. Troubleshooting

- **"LMU: aguardando o jogo" (waiting for the game).** Check *Enable Plugins* in the game (section 1), fully close and reopen LMU, and use the same permission level for both.
- **The License tab says "Licença não confirmada" (not confirmed).** No internet for more than 7 days, or the Windows clock is wrong. Connect and check that automatic time is on. The app retries on its own.
- **"Esta licença já está ativa em outro computador" (already active on another computer).** Use **Deactivate this computer** on the other PC, or, if it no longer exists, free the slot in **My purchases** (*Minhas compras*).
- **"Licença necessária" (License required).** The subscription is not active. Activate the key (section 2) or renew.
- **The AI does not speak, only ready-made lines.** The Gemini/DeepSeek key is missing, was rejected, or the account has no balance/quota. Check the **Keys** tab (*Chaves*) and the LLM indicator in the main window.
- **The app does not speak and the window shows "Sem voz: ..." (No voice).** The license, the Fish Audio key or the voice is missing: the line says which (sections 2 and 6).
- **Some lines are missing.** Fish key rejected, voice not found, credits running low, unstable internet or a low `rpm`. Test with **Listen** (*Ouvir*) on the **Voices** tab (*Vozes*).
- **No sound in OBS.** Choose the VB-Cable device in the **General** tab (*Geral*) and restart the app.

For other problems, open an *issue* in this repository or message me on Discord: **https://discord.gg/M57WADguZ**. If you can, attach the file from the `logs\` folder (it does not contain your keys).

---

## 9. Privacy

- Your API keys stay **only on your computer**, in `chaves.toml`. The app does not send them to me or write them to logs.
- To validate the license, the app contacts **Polar** (`api.polar.sh`) and sends the **license key** and your **computer name**. Nothing else is sent for validation, and the app does not store your purchase details.
- To write the lines, the app sends the **text of the race events** (positions, times, incidents) to the AI service you chose, using **your** key and subject to its terms.
- For the voice, the app sends the **text of each line** to **Fish Audio** (`api.fish.audio`), using **your** key and subject to its terms.
- The app does not send your game telemetry anywhere else.

---

*Narrador LMU is an independent fan project and is not affiliated with or endorsed by Studio 397, Motorsport Games or the FIA WEC.*
