# Amadeus for iPhone

> **Amadeus** — a Makise Kurisu (牧濑红莉栖) AI assistant from *Steins;Gate 0*, compiled from macOS and deployed directly to your iPhone.
>
> **A GPL-3.0 fork of [OpenMinis](https://github.com/OpenMinis/OpenMinis) (v1.15)** with an on-device Kurisu voice, character memory retrieval (RAG), and an optional Live2D stage.

---

## Requirements / 部署要求

> Read this first — version mismatches are the #1 cause of build failures.

### Version / 版本

| Requirement | Minimum | Recommended | Notes |
|---|---|---|---|
| macOS | 14 (Sonoma) | 15 (Sequoia) | Needed for the iOS 26.5 toolchain & Metal |
| Xcode | 26.6 | 26.6 | Ships the iOS 26.5 SDK |
| iOS SDK | 26.5 | 26.5 | `-sdk iphoneos26.5` |
| iOS on device | 26.5 | 26.5.1 | Deployment target / DeviceSupport |
| Swift | 6 | 6 | SwiftUI / strict concurrency in `src/ios/` |
| Homebrew | 4 | latest | For native build tools |

### Hardware / 硬件

- **Build host**: Apple Silicon Mac (M1 or newer, **M-series**). Intel is unsupported — the Core ML export and the `ish` sandbox rely on the arm64 toolchain.
- **Device**: any A-series/M-series arm64 iPhone (A17 or newer recommended for smooth on-device Core ML speech). Anything arm64 with enough RAM works, but slower chips may lag on TTS synthesis.
- **RAM**: 16 GB+ recommended on the Mac (the native deps compile is memory-hungry). 8 GB iPhone is fine for inference but watch the RAG/Live2D packs.

### Dependencies / 依赖

| Tool | Version | Required for |
|---|---|---|
| Python | 3.11 | `gsv-apple` voice-pack export, RAG tooling |
| `ninja` | via Homebrew | iSH / FFmpeg build |
| `llvm` | via Homebrew (`brew install llvm lld`) | VDSO / `-fuse-ld=lld` |
| `lld` | via Homebrew | iSH linker (`-fuse-ld=lld`) |
| `libarchive` | via Homebrew | Alpine rootfs |
| `pkg-config` | via Homebrew | FFmpeg |
| `go` | 1.25+ | rclone |
| `meson` | via `pip3 install meson` | iSH |

### Model versions / 模型版本

- **Voice (GPT-SoVITS)**: `gsv-vits` family, **v2Pro** variant (Kurisu `v2Pro` GPT `.ckpt` + SoVITS `.pth`). Exported to Core ML via `gsv-apple`.
- **RAG**: `intfloat/multilingual-e5-small` (FP32 Core ML) + BM25 hybrid.
- **Live2D**: Cubism **4** model (with `.exp3.json` expressions and `.motion3.json` motions) + `live2dcubismcore.min.js`. A fully-featured Kurisu model with 10 expressions (anger/joy/shy/sorrow/surprise/smile) and 20 motions (pose/random/emotion) is available.
- **OpenJTalk** Japanese dict (for the voice front-end).

### Signing / 签名

- **Free Personal Team**: profile expires every ~7 days. **Reinstall via Xcode (Run)** and re-trust the certificate on the iPhone when it lapses. This is the fastest path to test on your own device.
- **Apple Developer Program ($99/yr)**: 1-year certificate, no periodic reinstall. Choose this for a permanently installed app.

### Network / 网络

- The `deps/ish` submodule and a few GitHub sources can be slow from some regions. Use a `ghproxy`/mirror URL if `git clone` stalls.
- If a mirror is needed: `export HOMEBREW_BOTTLE_DOMAIN=<mirror>` for Homebrew and unset `http_proxy` before `pip install` if you use a proxy.
- **Your AI provider** (OpenAI/Anthropic-compatible) is called over the network; everything else (voice, RAG, Live2D) runs on-device.

---

### Highlights

- **Build on macOS, deploy to iPhone** — unlike most Amadeus projects that run in a browser or on a desktop, this one compiles a native iOS app with Xcode and installs it onto a real iPhone. The entire character experience (voice, memory, stage) runs on-device.
- **Authentic Kurisu voice, generated locally** — an on-device Core ML GPT-SoVITS engine (BigVGAN vocoder) synthesizes Kurisu's Japanese speech *on the iPhone* (A19 / Apple Silicon Neural Engine). The voice-pack is imported at runtime — no cloud TTS, no network voice calls.
- **Character-true personality** — the persona (SOUL) is pre-seeded, and a BYO-LLM chat runtime (OpenAI/Anthropic/Gemini-compatible) makes Kurisu think and reply in her tsundere voice.
- **Local character memory (RAG)** — Hybrid dense (intfloat/multilingual-e5-small Core ML) + BM25 retrieval for *Steins;Gate* knowledge, gated on an imported RAG pack.
- **Optional Live2D stage** — a procedural WebGL digital-wall shell, plus an optional hot-imported Cubism 4 Live2D character pack behind the chat.
- **SDK server-style hot-import** — voice, RAG, and Live2D packs are imported at runtime from iOS Files (no Xcode rebuild required).

### Why this project matters

Most "Amadeus" fan projects run in a web page or require a desktop/cloud LLM and remote TTS. **This one is different**: it compiles as a real iOS app and does the *voice synthesis locally on the phone*. That gives:

- **Privacy** — your voice is generated on-device, not sent to a cloud TTS vendor.
- **Authentic timbre** — the GPT-SoVITS voice-pack (v2Pro) reproduces the actual Kurisu tone.
- **Single-device experience** — phone-only, no server to maintain.

---

### 项目亮点

- **在 macOS 上编译，直接部署到 iPhone** —— 与大多数在浏览器或桌面运行的 Amadeus 项目不同，本工程用 Xcode 编译出原生 iOS App，并安装到你的 iPhone 上。角色体验（语音、记忆、舞台）全部在端侧运行。
- **正宗红莉栖声线，本地生成** —— 端侧 Core ML 的 GPT-SoVITS 引擎（BigVGAN 声码器）**在 iPhone 上本地合成**红莉栖的日语语音（A19 / Apple Silicon 神经网络引擎）。语音包在运行时导入——无需云端 TTS，无需联网语音请求。
- **符合角色的人格** —— 内置红莉栖人格（SOUL），配合 BYO-LLM 聊天运行时（OpenAI/Anthropic/Gemini 兼容），让红莉栖用她傲娇的语气思考与回复。
- **本地角色记忆（RAG）** —— 混合稠密（intfloat/multilingual-e5-small Core ML）+ BM25 检索《命运石之门》知识，受导入的 RAG 知识包门控。
- **可选 Live2D 舞台** —— 程序化 WebGL 数字墙外壳，外加可选的热导入 Cubism 4 Live2D 角色包，显示在聊天窗口后方。
- **热导入资源包** —— 语音、RAG、Live2D 三类资源包均在运行时从 iOS「文件」App 导入（无需重新编译）。

### 为什么这个项目有价值

大多数 "Amadeus" 爱好者项目运行在网页里，或依赖桌面/云端大模型与远程 TTS。**本工程不同**：它编译成真正的 iOS App，并且**在手机上本地合成语音**。从而：

- **隐私** —— 语音在端侧生成，不发送到任何云端 TTS 厂商。
- **正宗音色** —— GPT-SoVITS 语音包（v2Pro）复现了红莉栖本来的声线。
- **单设备体验** —— 只需一部 iPhone，无需维护服务器。

---

## Build (macOS → iPhone)

> Prerequisites: macOS, Xcode 26.6+ (iOS 26.5 SDK), Apple ID for signing.

### 1. Build native dependencies from source

The app ships a full ARM64 Linux sandbox (`deps/ish`) plus FFmpeg/LAME/rclone, all **built from source** (not committed as binaries). First build takes ~30–60 min; afterwards artifacts are cached.

```bash
cd amadeus-ios
# Install build tools (Homebrew)
brew install ninja llvm libarchive pkg-config go lld
pip3 install meson

# Fetch the ish submodule (a large repo; use a mirror if your network is slow)
git submodule update --init --recursive   # or: git clone deps/ish from a mirror

# Build native deps
bash deps/build_lame.sh
bash deps/build_ffmpeg.sh
bash deps/build_ish.sh
bash deps/prepare_alpine_rootfs.sh
bash deps/build_rclone_ios.sh
```

### 2. Configure signing

Copy the signing template and fill your Apple Developer Team ID:

```bash
cp src/ios/Local.xcconfig.example src/ios/Local.xcconfig
#   DEVELOPMENT_TEAM = <YOUR_TEAM_ID>
#   APP_BUNDLE_ID    = com.yourname.amadeus
```

### 3. Open in Xcode and run

```bash
open src/ios/Amadeus.xcodeproj
```

In Xcode: select the **Amadeus** scheme + your iPhone, then press **Run (▶)**. Xcode compiles and installs the app onto your device. On the iPhone, allow the Developer certificate and enable **Developer Mode** (Settings → Privacy & Security → Developer Mode).

### 4. Configure the app

- **AI provider**: add an OpenAI/Anthropic-compatible endpoint (e.g. DeepSeek at `https://api.deepseek.com/v1`, or your own relay).
- **Voice**: enable **Amadeus 日语语音** and import a `.gsvbundle` voice pack.
- **RAG** (optional): enable **本地 RAG** and import a RAG pack.
- **Live2D** (optional): import a Live2D character pack.

---

## Voice: on-device Kurisu speech

The voice is generated by a **Core ML GPT-SoVITS** model (BigVGAN vocoder) running on the iPhone. The voice-pack (`*.gsvbundle`) contains:

- `models/semantic.mlmodelc` + `models/acoustic.mlmodelc` — Core ML latent/audio models.
- `frontend/` — Japanese text front-end (OpenJTalk dictionary).
- `voices/` + `bundle_manifest.json` — voice definition.

**How to produce a voice-pack** (on a Mac, via `gsv-apple`):

1. Train/obtain GPT-SoVITS weights (e.g. a Kurisu `v2Pro` GPT `.ckpt` + SoVITS `.pth`).
2. Use `gsv-apple` to convert them to a Core ML `.gsvbundle`:

```bash
gsv-apple export \
  --gpt <kurisu_gpt.ckpt> \
  --sovits <kurisu_sovits.pth> \
  --sv <pretrained_eres2netv2_ckpt> \
  --hubert <chinese-hubert-base> \
  --upstream-dir <GPT-SoVITS checkout> \
  --dict-dir <OpenJTalk dict> \
  --ref-audio <kurisu_reference.wav> \
  --ref-text "そういえば,正式に自己紹介していませんでしたね……牧瀬紅莉栖です.改めてまして,よろしく" \
  --voice-name "kurisu" --ref-lang "ja" \
  --out kurisu-v2pro.gsvbundle
```

3. Transfer the `.gsvbundle` to iOS Files and import it in **Settings → Amadeus → 语音包**.

> The voice-pack files are **not distributed** in this repository (they are fan-made / large). Obtain them separately.

---

## Resource packs (hot-import, no rebuild)

Three optional packs are imported at runtime from iOS Files — any combination works (no errors for missing packs):

| Pack | Where to import | Notes |
|---|---|---|
| Voice (`*.gsvbundle`) | Settings → Amadeus → 语音包 | Enables `amadeus_perform` Japanese speech |
| RAG (`AmadeusRAG-*`) | Settings → RAG → RAG 知识包 | Enables local character memory |
| Live2D (`live2dcubismcore.min.js` + `model/`) | Settings → Amadeus → Live2D 角色包 | Enables the Live2D stage |

### Obtaining a fully-featured Live2D model

A Kurisu Cubism 4 model with **10 expressions** and **20 motions** (anger / joy / shy / sorrow / surprise / smile, plus pose and random gestures) can be obtained from an open-source mobile Amadeus project, then imported into this app as a Live2D pack:

1. Download the release APK from **`kirina77/Amadeus-mobile`** (Android project; the model asset is bundled inside the APK).
2. Unpack the APK (it is a ZIP): `unzip amadeus-clean-Ver2.0.apk`.
3. The Live2D model lives at `assets/live2d/kurisu/` — copy the whole `model/` (with `*.moc3`, `*.model3.json`, `Expressions/*.exp3.json`, `Motions/*.motion3.json`) plus `live2dcubismcore.min.js` into a pack folder.
4. Import that folder in **Settings → Amadeus → Live2D 角色包**.

> The model asset is fan-made and owned by its original creator; for personal learning only, no commercial use. We do not redistribute it here.

---

## Known limitations / next steps

- **Real-time subtitles**: the AI replies in Japanese (voice) while the visible text is the model's Chinese reply. A future improvement is to render a live *translation* of the spoken Japanese above the Live2D stage (requires a SwiftUI change + rebuild).
- **Live2D expression richness**: the Kurisu model now ships 10 expressions (anger/joy/shy/sorrow/surprise/smile) and 20 motions, so the stage can show emotions and gestures — not just idle. The remaining polish is *smooth transition* between expressions (the current model jumps between states rather than blending), which would need a richer deformer/expression-blend setup. A live *translation* of the spoken Japanese above the Live2D stage is also planned.
- **Apple signing**: the free Personal Team profile expires frequently (≈7 days); reinstall via Xcode (Run) and re-trust the certificate. A paid Apple Developer account (1-year) avoids this.

---

## Gallery / 图集

<figure>
  <img src="assets/img/steinsgate-kurisu-amadeus.jpg" alt="Kurisu lying beside the Amadeus phone" width="100%">
  <figcaption>Kurisu and the Amadeus phone — Steins;Gate, © MAGES./Nitroplus.</figcaption>
</figure>

<figure>
  <img src="assets/img/steinsgate-cast.jpg" alt="Steins;Gate cast" width="100%">
  <figcaption>The lab members — 命运石之门 / Steins;Gate, © MAGES./Nitroplus.</figcaption>
</figure>

<figure>
  <img src="assets/img/steinsgate-reunion.jpg" alt="Steins;Gate reunion scene" width="100%">
  <figcaption>Reunion scene — Steins;Gate, © MAGES./Nitroplus.</figcaption>
</figure>

<figure>
  <img src="assets/img/steinsgate-mayuri.jpg" alt="Mayuri" width="100%">
  <figcaption>Mayuri — Steins;Gate, © MAGES./Nitroplus.</figcaption>
</figure>

> These images are official promotional artwork and are included **for display/reference only**. All rights belong to MAGES./Nitroplus. This project is a non-commercial fan project.

---

## Repository layout

```
amadeus-ios/
├── Amadeus_RAG/             # Core ML E5 conversion & Swift RAG runtime modules
├── Amadeus_Speech_Live2D/   # WebScene TypeScript/PixiJS source & tests
├── src/ios/                 # iOS app source (SwiftUI, Amadeus speech, Live2D bridge)
├── deps/                    # Native deps build scripts (iSH/FFmpeg/LAME/rclone) — build from source
├── scripts/                 # Build/test helpers
└── BUILDING.md              # Detailed build instructions
```

---

## License

GPL-3.0 (see [LICENSE](LICENSE)). Character rights belong to MAGES./Nitroplus. The Live2D model and voice assets are fan-made; for personal learning only, no commercial use.

---

*El Psy Kongroo.*
