[![BipoPush: OTA updates for React Native and Expo](https://bipopush.com/readme-banner.png)](https://bipopush.com)

# @bipopush/cli

[![npm version](https://img.shields.io/npm/v/@bipopush/cli.svg?label=npm)](https://www.npmjs.com/package/@bipopush/cli) [![sdk version](https://img.shields.io/npm/v/@bipopush/react-native.svg?label=sdk)](https://www.npmjs.com/package/@bipopush/react-native) [![Docs](https://img.shields.io/badge/docs-app.bipopush.com-lightgrey.svg)](https://app.bipopush.com/docs) [![License: BipoPush](https://img.shields.io/badge/license-BipoPush-lightgrey.svg)](LICENSE)

Command line for [BipoPush](https://bipopush.com): over-the-air (OTA) updates for React Native and Expo apps, without waiting for App Store and Google Play approval.

Free up to 1,000 monthly active devices, with no card. 50,000 devices cost $20 a month, about 90% less than EAS Update (public prices, December 2026). [See the plans](https://bipopush.com/#pricing).

```bash
npx @bipopush/cli login     # sign in with your browser
npx @bipopush/cli init      # register the app (once per project)
npx @bipopush/cli setup     # install the SDK and the native lines
npx @bipopush/cli release   # publish a JavaScript update
```

Installed as a dev dependency, the binary is `bipopush`. Requires Node 20+.

## Commands

| Command | What it does |
|---|---|
| `login` | Sign in. `logout` and `whoami` also exist |
| `init` | Detect Expo or React Native, create the app, optionally create a signing key, write your keys into the project |
| `setup` | Install [`@bipopush/react-native`](https://github.com/bipopush/react-native), add the native lines and the update hook |
| `release` | Build, sign and publish an update. `-p ios\|android\|all`, `-c <channel>`, `-m <message>`, `--mandatory`, `--rollout <percent>`, `--dry-run` |

Also: `doctor` (checks the setup), `rollout`, `disable` (rollback), `promote`, `apps`, `migrate` (from CodePush, expo-updates or Stallion).

## More

- Docs: https://app.bipopush.com/docs
- For AI coding agents: https://bipopush.com/llms-full.txt
- Website: https://bipopush.com · contact@bipopush.com

## License

Use with a BipoPush account under the [BipoPush Software License](LICENSE) and the [Terms of Service](https://bipopush.com/terms).
