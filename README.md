# `expo start --go` never finds the development build scheme

Blank SDK 58 app (expo 58.1.1, @expo/cli 58.1.23) with `expo-dev-client` 58.0.22 installed and `"scheme": "myapp"` in app.json.

```sh
npm install
CI=1 npx expo start --go --port 8095
```

In another terminal:

```sh
curl 'http://127.0.0.1:8095/_expo/open?platform=ios&runtime=custom'
# {"scheme":null,"availableRuntimes":["expo","custom"],"runtime":"custom","url":null,"appId":null}

curl -i 'http://127.0.0.1:8095/_expo/link?choice=expo-dev-client&platform=ios'
# HTTP/1.1 404, and Metro logs:
# [redirect middleware]: Unable to determine redirect location for runtime 'custom' and platform 'ios'
```

The same happens in the browser: on the `/_expo/loading` page, the "development build" choice goes to `/_expo/link?choice=expo-dev-client`, which is a 404. Pressing `s` to switch to Expo Go and back behaves the same.

Cause: `canResolveDevClient` in `@expo/cli/src/start/detectDevClient.ts` calls `resolveFrom(projectRoot, 'expo-dev-launcher')`. `expo-dev-launcher` has no `main` or `exports`, so this always throws `MODULE_NOT_FOUND`:

```sh
node -e "const rf=require('resolve-from'); for (const id of ['expo-dev-launcher','expo-dev-launcher/package.json']) { try { console.log(id, '->', rf(process.cwd(), id)) } catch (e) { console.log(id, '->', e.code) } }"
# expo-dev-launcher -> MODULE_NOT_FOUND
# expo-dev-launcher/package.json -> .../node_modules/expo-dev-launcher/package.json
```
