## Hi, I'm yehonatanshalit 👋

I build interactive things for live streams and tools around the games I play.

### Projects

- **[WANTED LIVE](https://github.com/yehonatanshalit/wanted-live)**: an interactive TikTok LIVE overlay. A printing press makes a WANTED poster for every viewer, and the bounty grows live with likes, follows and gifts. [Try the demo](https://yehonatanshalit.github.io/wanted-live/). Node.js + Vite, MIT.
- **[winproof](https://github.com/yehonatanshalit/winproof)**: finds and fixes Node.js code that silently breaks on Windows (file:// main-module guards, `URL.pathname` as a path, spawning npm without a shell, `/dev/null`, `HOME`). ESLint plugin, oxlint plugin and a zero-config CLI. On [npm](https://www.npmjs.com/package/winproof), MIT.
- **[tiktok-live-gift-streaks](https://github.com/yehonatanshalit/tiktok-live-gift-streaks)**: counts TikTok LIVE gift streaks in real time, reporting what each gift event adds with no double counting and no waiting for the streak to end. Zero dependencies, MIT. On [npm](https://www.npmjs.com/package/tiktok-live-gift-streaks); Python version: [tiktoklive-gift-streaks](https://github.com/yehonatanshalit/tiktoklive-gift-streaks), on [PyPI](https://pypi.org/project/tiktoklive-gift-streaks/).
- **[rl-regression](https://github.com/yehonatanshalit/rl-regression)**: paired regression checks for simulation policies, so a policy that learns one skill does not silently lose another. Python, MIT.

### Open-source contributions

**Merged**

- **[TikTok-Live-Connector](https://github.com/zerodytrash/TikTok-Live-Connector)** (Node.js library for TikTok LIVE), released in v2.6.0:
  - Requests to TikTok start over https again, so cookies are no longer sent in plain text first ([#345](https://github.com/zerodytrash/TikTok-Live-Connector/pull/345)).
  - `webClientOptions.timeout` is no longer ignored ([#344](https://github.com/zerodytrash/TikTok-Live-Connector/pull/344)), and `fetchAvailableGifts()` caches its results and resolves the room ID ([#343](https://github.com/zerodytrash/TikTok-Live-Connector/pull/343)).
  - My unsigned-first gift list request ([#342](https://github.com/zerodytrash/TikTok-Live-Connector/pull/342)) was adopted by a maintainer in [#346](https://github.com/zerodytrash/TikTok-Live-Connector/pull/346).
- **[AWS Device Farm action](https://github.com/aws-actions/aws-devicefarm-mobile-device-testing)**: on Windows runners it did nothing and still reported success ([#89](https://github.com/aws-actions/aws-devicefarm-mobile-device-testing/pull/89)). Released in [v3.4](https://github.com/aws-actions/aws-devicefarm-mobile-device-testing/releases/tag/v3.4).
- **[alpaca-py](https://github.com/alpacahq/alpaca-py)** (Alpaca's Python SDK): documentation on repeated news callbacks ([#952](https://github.com/alpacahq/alpaca-py/pull/952)).
- **[HyperFrames](https://github.com/heygen-com/hyperframes)** (HeyGen's open-source video framework): `hyperframes beats` now finds the music track when it sits in a folder named `preview` ([#10134](https://github.com/heygen-com/hyperframes/pull/10134)).
- **[claude-mem](https://github.com/thedotmack/claude-mem)** (persistent memory for AI coding agents): iMessage setup could not finish on Windows ([#7488](https://github.com/thedotmack/claude-mem/pull/7488)).

**Reported and fixed**

- **[TikTok's Effect House plugin](https://github.com/tiktok/effect-house-agent-plugins)**: four issues ([#8](https://github.com/tiktok/effect-house-agent-plugins/issues/8), [#9](https://github.com/tiktok/effect-house-agent-plugins/issues/9), [#10](https://github.com/tiktok/effect-house-agent-plugins/issues/10), [#11](https://github.com/tiktok/effect-house-agent-plugins/issues/11)), addressed in [v1.1.0](https://github.com/tiktok/effect-house-agent-plugins/releases/tag/v1.1.0).

**In review**

- **[TikTokLive](https://github.com/isaackogan/TikTokLive)** (Python): session ID and TLS handling with sign servers ([#391](https://github.com/isaackogan/TikTokLive/pull/391), [#392](https://github.com/isaackogan/TikTokLive/pull/392)), and [four more fixes](https://github.com/isaackogan/TikTokLive/pulls?q=author%3Ayehonatanshalit).
- **alpaca-py**: websocket batch and timezone fixes ([#954](https://github.com/alpacahq/alpaca-py/pull/954), [#953](https://github.com/alpacahq/alpaca-py/pull/953)).
- Windows bugs found with winproof:
  - **[Ruflo](https://github.com/ruvnet/ruflo)**: worktree commands always failed ([#5447](https://github.com/ruvnet/ruflo/pull/5447)), and updates could not install ([#5448](https://github.com/ruvnet/ruflo/pull/5448)).
  - **[Payload](https://github.com/payloadcms/payload)**: `payload info` showed npm, pnpm and yarn as N/A ([#20650](https://github.com/payloadcms/payload/pull/20650)).
  - **[Nx](https://github.com/nrwl/nx)**: today's date was used instead of the workspace's creation date ([#38418](https://github.com/nrwl/nx/pull/38418)).
  - **[Qwen Code](https://github.com/QwenLM/qwen-code)**: the WeChat channel could not send images ([#21481](https://github.com/QwenLM/qwen-code/pull/21481)).
  - **[Backstage](https://github.com/backstage/backstage)**: `eslint --fix` crashed ([#37783](https://github.com/backstage/backstage/pull/37783)).
  - **[TanStack Router](https://github.com/TanStack/router)**: some examples could not be installed or started ([#9300](https://github.com/TanStack/router/pull/9300)).
  - **[React Native CLI](https://github.com/react-native-community/cli)**: the Android device list crashed ([#2915](https://github.com/react-native-community/cli/pull/2915)).
  - **[Firebase CLI](https://github.com/firebase/firebase-tools)**: Next.js image optimization was not detected when deploying from Windows ([#11838](https://github.com/firebase/firebase-tools/pull/11838)).
- **HyperFrames** ([#10136](https://github.com/heygen-com/hyperframes/pull/10136)), **critical** ([#639](https://github.com/addyosmani/critical/pull/639)) and **nodei.co** ([#84](https://github.com/rvagg/nodei.co/pull/84)): mostly Windows fixes of the kind winproof catches.

I use AI coding assistants, mainly Claude Code, and say so in my pull requests.

### Interests

- TikTok LIVE overlays and games
- GTA V modding (Hebrew subtitles on GTA V Enhanced)
- Tools built with AI coding assistants
- Reinforcement learning and simulation
- TikTok Effect House effects ([@yehonatan_shalit](https://www.tiktok.com/@yehonatan_shalit))

🇮🇱 Israel · English / עברית
