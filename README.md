[![BipoPush: OTA updates for React Native and Expo](https://bipopush.com/readme-banner.png)](https://bipopush.com)

# @bipopush/cli

[![npm version](https://img.shields.io/npm/v/@bipopush/cli.svg?label=npm)](https://www.npmjs.com/package/@bipopush/cli) [![sdk version](https://img.shields.io/npm/v/@bipopush/react-native.svg?label=sdk)](https://www.npmjs.com/package/@bipopush/react-native) [![Docs](https://img.shields.io/badge/docs-bipopush.com-lightgrey.svg)](https://bipopush.com/docs) [![License: BipoPush](https://img.shields.io/badge/license-BipoPush-lightgrey.svg)](LICENSE)

Command line for [BipoPush](https://bipopush.com): over-the-air (OTA) updates for React Native and Expo apps, without waiting for App Store and Google Play approval.

Free up to 1,000 monthly active devices, with no card. 50,000 devices cost $20 a month, about 90% less than EAS Update (public prices, December 2026). [See the plans](https://bipopush.com/#pricing).

```bash
npx @bipopush/cli wizard
```

Run it in your app's folder. It signs you in, registers the app, sets it up and lets you try an update on a simulator. Stop whenever you want: it continues where you left off.

From then on, publish an update whenever your JavaScript changes:

```bash
npx @bipopush/cli release
```

<details>
<summary>Prefer separate commands?</summary>

```bash
npx @bipopush/cli login     # sign in with your browser
npx @bipopush/cli init      # register the app (once per project)
npx @bipopush/cli setup     # install the SDK and the native lines
npx @bipopush/cli release   # publish a JavaScript update
```

Use these in scripts and AI agents too: the wizard needs a person at the terminal.

</details>

Installed as a dev dependency, the binary is `bipopush`. Requires Node 20+.

## Commands

| Command | What it does |
|---|---|
| `wizard` | Step by step: sign in, register the app, set it up, try an update on a simulator and release |
| `login` | Sign in. `logout` and `whoami` also exist |
| `init` | Detect Expo or React Native, create the app, optionally create a signing key, write your keys into the project |
| `setup` | Install [`@bipopush/react-native`](https://github.com/bipopush/react-native), add the native lines and the update hook |
| `release` | Build, sign and publish an update. `-p ios\|android\|all`, `-c <channel>`, `-m <message>`, `--mandatory`, `--rollout <percent>`, `--dry-run` |

Also: `doctor` (checks the setup), `rollout`, `disable` (rollback), `promote`, `apps`, `migrate` (from CodePush, expo-updates or Stallion).

## More

- Docs: https://bipopush.com/docs
- For AI coding agents: https://bipopush.com/llms-full.txt
- Website: https://bipopush.com · contact@bipopush.com

## License

Use with a BipoPush account under the [BipoPush Software License](LICENSE) and the [Terms of Service](https://bipopush.com/terms).
