# Samuel Sluiter

Software developer from Germany (`@samuelsluiter-cyber`) · Portfolio: **[samuelsluiter-cyber.github.io](https://samuelsluiter-cyber.github.io/)**

Building native macOS apps (Swift/SwiftUI), web tools, and open-source C++23 / SKSE compatibility patches for **Skyrim SE/AE 1.7.104** (cross-compiled from Apple Silicon via `clang-cl` + `xwin`).

---

### Featured Projects

- **[`skyrim-1.7-ports`](https://github.com/samuelsluiter-cyber/skyrim-1.7-ports)** — Live-verified Skyrim SE/AE 1.7.104 (SKSE 2.3.x) rebuilds & runtime fixes for popular open-source SKSE plugins:
  - **[ENB Helper SE](https://github.com/samuelsluiter-cyber/ENBHelperSE)** *(CommonLibSSE-NG 13.1 rebuild for 1.7.104)*
  - **[Payload Interpreter](https://github.com/samuelsluiter-cyber/PayloadInterpreter)** *(CommonLibSSE-NG 13.1 rebuild for 1.7.104)*
  - **[TK Dodge RE](https://github.com/samuelsluiter-cyber/TK_Dodge_RE)** *(CommonLibSSE-NG 13.1 + 1.7.99+ `SprintHandler::ProcessButton` vtable shift fix)*
  - **[Quest Journal Overhaul](https://github.com/samuelsluiter-cyber/skyrim-questjournal)** *(CommonLibSSE-NG 13.1 + SKSE 2.3.x `$KEYS` translation loader)*
  - **[Skyrim Character Sheet](https://github.com/mlthelama/SkyrimCharacterSheet/pull/46)** *(PR #46 merged upstream — `RE::MenuEventHandlerEx` 1.7.99+ fix, live in official v1.1.5.1)*
  - **[Dual Wield Parrying SKSE](https://github.com/samuelsluiter-cyber/DualWieldParryingSKSE)** *(v1.7.0 rebuild for 1.7.104)*
  - **[Glow Be Gone SKSE Updated](https://github.com/gottyduke/GlowBeGoneSSE/pull/1)** *(PR #1 merged upstream — CommonLibSSE-NG 13.1 rebuild for 1.7.104)*
  - **[Sure of Stealing Expanded](https://github.com/samuelsluiter-cyber/SureOfStealing)** *(v2.0.0 rebuild for 1.7.104)*
  - **[Take a Peek (`keyholepeekmenu`)](https://github.com/samuelsluiter-cyber/jayserpa-take-a-peek-imenu-ng)** *(v1.4.0 rebuild for 1.7.104)*
  - **[A Closer Look NG](https://github.com/samuelsluiter-cyber/ACloserLook-NG)** *(v1.0.0 rebuild for 1.7.104)*
  - **[Dialogue More NPC Info](https://github.com/mlthelama/DialogueMoreNPCInfo/pull/16)** *(PR #16 merged upstream — `RE::VTABLE_DialogueMenu` fix, live in official v1.0.9.2)*
- **[`DualSenseMac`](https://github.com/samuelsluiter-cyber/DualSenseMac)** *(Swift 6, EN / DE / FR, featured in [`awesome-mac`](https://github.com/jaywcjlove/awesome-mac/pull/5948), [`open-source-mac-os-apps`](https://github.com/serhii-londar/open-source-mac-os-apps/pull/2912) & [`awesome-swift-macos-apps`](https://github.com/jaywcjlove/awesome-swift-macos-apps/pull/368))* — Native macOS app for PS5 DualSense & DualShock 4: full Mac control, 9 Adaptive Trigger modes, live Audio-to-Haptics (no BlackHole), local Whisper voice & Wine/CrossOver UDP bridge (`brew install --cask samuelsluiter-cyber/tap/dualsensemac`).
- **[`PianoFlow`](https://github.com/samuelsluiter-cyber/PianoFlow)** *(SwiftUI, EN / DE, featured in [`awesome-swift-macos-apps`](https://github.com/jaywcjlove/awesome-swift-macos-apps/pull/369))* — Zero-dependency piano learning app for macOS with vector sheet music, waterfall view, international & German note naming, MIDI & mic pitch detection (`brew install --cask samuelsluiter-cyber/tap/pianoflow`).
- **[`bwl-lab`](https://github.com/samuelsluiter-cyber/bwl-lab)** *(Zero-dependency ES Modules + SVG, EN / DE)* — Interactive Business Administration (BWL), Corporate Finance, Double-Entry T-Accounts & Balance Sheet, Break-Even/FIFO/LIFO, Lorenz/Gini & EOQ workbench ([Live Demo](https://samuelsluiter-cyber.github.io/bwl-lab/)).
- **[`Steuertools`](https://github.com/samuelsluiter-cyber/Steuertools)** — German tax calculator comparing GmbH vs. Einzelunternehmen ([Live Demo](https://samuelsluiter-cyber.github.io/Steuertools/)).

### Technical Writing
- [Live PS5 DualSense Audio-to-Haptics on macOS Without BlackHole (Swift 6 + CoreAudio Process Tap)](https://samuelsluiter-cyber.github.io/posts/dualsense-mac-coreaudio-haptics.html)
- [Cross-Compiling 11 Skyrim SE/AE 1.7.104 SKSE Plugins on Apple Silicon (`clang-cl`, `xwin` & 1.7.99+ VTable Shifts)](https://samuelsluiter-cyber.github.io/posts/skyrim-1-7-104-skse-cross-compile-apple-silicon.html)
- [Zero-Dependency Vector Sheet Music Engraving & YIN Pitch Detection in Pure SwiftUI (`PianoFlow`)](https://samuelsluiter-cyber.github.io/posts/pianoflow-swiftui-vector-sheet-music-yin-pitch.html)
- [Building BWL Lab: A Zero-Dependency Accounting, Corporate Finance & Statistics Engine in Vanilla JS](https://samuelsluiter-cyber.github.io/posts/bwl-lab-zero-dependency-accounting-finance-engine.html)

---

### Tech & Tooling
`Swift` · `SwiftUI` · `C++23` · `CMake` · `clang-cl / lld / xwin` · `TypeScript` · `Python` · `macOS / Apple Silicon`
