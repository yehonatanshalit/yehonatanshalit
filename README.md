<h1 align="center">Hi, I'm Yehonatan 👋</h1>

<p align="center">
  <b>I find and fix the bugs that only happen on Windows.</b><br>
  Node.js tools that work on a Mac often fail on Windows without an error. I track them down, send the fix, and build tools so they stop happening.
</p>

<p align="center">
  <a href="https://github.com/yehonatanshalit/winproof"><img alt="winproof on npm" src="https://img.shields.io/npm/v/winproof?label=winproof&color=f97316"></a>
  <img alt="Fixes merged" src="https://img.shields.io/badge/fixes%20merged-7-2ea44f">
  <img alt="Based in Israel" src="https://img.shields.io/badge/based%20in-Israel-0038b8">
</p>

---

## 🛠️ winproof

**[winproof](https://github.com/yehonatanshalit/winproof)** finds Node.js code that silently breaks on Windows, security holes included, while you work on a Mac or Linux.

![winproof finds a CLAUDE.md that is a symlink, which Claude reads as an empty file on Windows](https://raw.githubusercontent.com/yehonatanshalit/winproof/main/docs/media/demo.gif)

```sh
npx winproof          # scan the current folder, nothing to configure
npx winproof run npm test   # watch what your tests do that would fail on Windows
```

CLI · ESLint and oxlint plugin · Claude Code plugin · GitHub Action · MIT

## ✅ Merged fixes

| Project | What I fixed |
| --- | --- |
| [claude-mem](https://github.com/thedotmack/claude-mem) ⭐ 123k | iMessage setup could not finish on Windows ([#7488](https://github.com/thedotmack/claude-mem/pull/7488)) |
| [HyperFrames](https://github.com/heygen-com/hyperframes) ⭐ 110k | `hyperframes beats` missed music in a folder named `preview` ([#10134](https://github.com/heygen-com/hyperframes/pull/10134)) |
| [Mastra](https://github.com/mastra-ai/mastra) ⭐ 30k | Reported that `mastra build` and `mastra dev` failed with an absolute `--dir` on Windows ([#33965](https://github.com/mastra-ai/mastra/issues/33965)), fixed in [#34031](https://github.com/mastra-ai/mastra/pull/34031) |
| [TikTok-Live-Connector](https://github.com/zerodytrash/TikTok-Live-Connector) ⭐ 2.4k | Cookies no longer sent over plain http first, timeouts respected, gift list cached ([#343](https://github.com/zerodytrash/TikTok-Live-Connector/pull/343), [#344](https://github.com/zerodytrash/TikTok-Live-Connector/pull/344), [#345](https://github.com/zerodytrash/TikTok-Live-Connector/pull/345)), released in v2.6.0 |
| [alpaca-py](https://github.com/alpacahq/alpaca-py) ⭐ 1.6k | Documentation on repeated news callbacks ([#952](https://github.com/alpacahq/alpaca-py/pull/952)) |
| [AWS Device Farm action](https://github.com/aws-actions/aws-devicefarm-mobile-device-testing) | On Windows runners it did nothing and still reported success ([#89](https://github.com/aws-actions/aws-devicefarm-mobile-device-testing/pull/89)), released in v3.4 |
| [TikTok Effect House plugin](https://github.com/tiktok/effect-house-agent-plugins) | Reported four issues, fixed in [v1.1.0](https://github.com/tiktok/effect-house-agent-plugins/releases/tag/v1.1.0) |

## 🔍 In review

Windows bugs found with winproof:

- **[AWS Device Farm browser testing action](https://github.com/aws-actions/aws-devicefarm-browser-testing)**: on Windows runners it did nothing and still reported success, the same bug I fixed in the mobile action ([#63](https://github.com/aws-actions/aws-devicefarm-browser-testing/pull/63))
- **[Paperclip](https://github.com/paperclipai/paperclip)** ⭐ 123k: adapters and plugins could not be installed ([#26870](https://github.com/paperclipai/paperclip/pull/26870))
- **[Serverless Framework](https://github.com/serverless/serverless)** ⭐ 47k: the cache of Python requirements was never cleaned ([#14280](https://github.com/serverless/serverless/pull/14280))
- **[Payload](https://github.com/payloadcms/payload)** ⭐ 46k: `payload info` showed npm, pnpm and yarn as N/A ([#20650](https://github.com/payloadcms/payload/pull/20650))
- **[Backstage](https://github.com/backstage/backstage)** ⭐ 35k: `eslint --fix` crashed ([#37783](https://github.com/backstage/backstage/pull/37783))
- **[OpenCLI](https://github.com/jackwener/OpenCLI)** ⭐ 33k: half of the install script never ran ([#3079](https://github.com/jackwener/OpenCLI/pull/3079))
- **[Qwen Code](https://github.com/QwenLM/qwen-code)** ⭐ 31k: the WeChat channel could not send images ([#21481](https://github.com/QwenLM/qwen-code/pull/21481))
- **[Nx](https://github.com/nrwl/nx)** ⭐ 29k: today's date was used instead of the workspace's creation date ([#38418](https://github.com/nrwl/nx/pull/38418))
- **[Parse Server](https://github.com/parse-community/parse-server)** ⭐ 21k: Cloud Code in an ES module project could not load at all ([#11014](https://github.com/parse-community/parse-server/pull/11014))
- **[React Email](https://github.com/resend/react-email)** ⭐ 20k: `email start` crashed ([#4037](https://github.com/resend/react-email/pull/4037))
- **[Zigbee2MQTT](https://github.com/Koenkk/zigbee2mqtt)** ⭐ 15k: the npm command stopped right away in PowerShell and cmd ([#34096](https://github.com/Koenkk/zigbee2mqtt/pull/34096))
- **[TanStack Router](https://github.com/TanStack/router)** ⭐ 15k: some examples could not be installed or started ([#9300](https://github.com/TanStack/router/pull/9300))
- **[Firebase CLI](https://github.com/firebase/firebase-tools)** ⭐ 4.5k: Next.js image optimization was not detected when deploying from Windows ([#11838](https://github.com/firebase/firebase-tools/pull/11838))
- **[React Native CLI](https://github.com/react-native-community/cli)** ⭐ 3k: the Android device list crashed ([#2915](https://github.com/react-native-community/cli/pull/2915))
- **[jsii](https://github.com/aws/jsii)** ⭐ 2.9k, the engine behind AWS CDK in Python, Java and .NET: every bin script of a Python package failed to start, `projen` from PyPI included ([#5385](https://github.com/aws/jsii/pull/5385))
- **[Ruflo](https://github.com/ruvnet/ruflo)**: worktree commands always failed ([#5447](https://github.com/ruvnet/ruflo/pull/5447)), and updates could not install ([#5448](https://github.com/ruvnet/ruflo/pull/5448))

Also open: [HyperFrames #10136](https://github.com/heygen-com/hyperframes/pull/10136), [critical #639](https://github.com/addyosmani/critical/pull/639), [nodei.co #84](https://github.com/rvagg/nodei.co/pull/84), [alpaca-py #953](https://github.com/alpacahq/alpaca-py/pull/953) and [#954](https://github.com/alpacahq/alpaca-py/pull/954), and [six fixes to TikTokLive](https://github.com/isaackogan/TikTokLive/pulls?q=author%3Ayehonatanshalit).

## 🎮 Other things I build

- **[WANTED LIVE](https://github.com/yehonatanshalit/wanted-live)**: a TikTok LIVE overlay where a printing press makes a WANTED poster for every viewer, and the bounty grows live with likes and gifts. [Try the demo](https://yehonatanshalit.github.io/wanted-live/)
- **[tiktok-live-gift-streaks](https://github.com/yehonatanshalit/tiktok-live-gift-streaks)**: counts TikTok LIVE gift streaks in real time, with no double counting. On [npm](https://www.npmjs.com/package/tiktok-live-gift-streaks), and for Python on [PyPI](https://pypi.org/project/tiktoklive-gift-streaks/)
- **[rl-regression](https://github.com/yehonatanshalit/rl-regression)**: paired regression checks for simulation policies, so a policy that learns one skill does not silently lose another
- TikTok Effect House effects ([@yehonatan_shalit](https://www.tiktok.com/@yehonatan_shalit))

---

<p align="center"><sub>I use AI coding assistants, mainly Claude Code, and say so in my pull requests. 🇮🇱 English / עברית</sub></p>
