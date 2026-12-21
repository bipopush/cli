# @bipopush/cli

Command line for [BipoPush](https://bipopush.com): over-the-air updates for React Native and Expo apps.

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

Also: `doctor` (checks the setup), `rollout`, `disable` (rollback), `promote`, `apps`, `migrate` (from CodePush or expo-updates).

## CI

Set `BIPOPUSH_TOKEN` (a CLI token) and `BIPOPUSH_SIGNING_KEY` (your private key, PEM or base64), then run `npx @bipopush/cli release`.

## More

- Docs: https://app.bipopush.com/docs
- For AI coding agents: https://bipopush.com/llms-full.txt
- Website: https://bipopush.com · contact@bipopush.com

## License

Use with a BipoPush account under the [BipoPush Software License](LICENSE) and the [Terms of Service](https://bipopush.com/terms).
