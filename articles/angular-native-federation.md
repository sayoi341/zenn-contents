---
title: "Angular で Native Federation をやってみた"
emoji: "🧩"
type: "tech"
topics: ["angular", "nativefederation", "microfrontend"]
published: false
---

Angular のアプリを分けて作って、ひとつの画面に組み込めるか試してみました。題材は Flights と Hotels。`shell` がナビゲーションを持ち、`/flights` では `mfe1`、`/hotels` では `mfe2` のコンポーネントを読み込みます。

サンプルコードは [nf-tutorial](https://github.com/sayoi341/nf-tutorial) にあります。

## まずは手元で開く

リポジトリのルートで実行します。

```bash
pnpm install --frozen-lockfile
pnpm start
```

`http://localhost:4200/flights` を開き、ナビゲーションの **Hotels** を押すと `/hotels` に切り替わります。Shell は `4200`、Flights は `4201`、Hotels は `4202` で動きます。

## Shell が別アプリのコンポーネントを読み込むまで

まず、Flights 側の `federation.config.mjs` で、Shell から使ってほしいコンポーネントを `./Component` という名前で公開します。

```js
exposes: {
  './Component': './projects/mfe1/src/app/app.ts',
},
```

Shell 側の `federation.manifest.json` には、remote の名前とエントリーの URL を書きます。

```json
{
  "mfe1": "http://localhost:4201/remoteEntry.json",
  "mfe2": "http://localhost:4202/remoteEntry.json"
}
```

Shell は起動時に `initFederation` でこのマニフェストを読み込みます。`/flights` に移動すると、Angular Router の `loadComponent` が `mfe1` の `./Component` を読み込み、そのモジュールが export する `App` を表示します。

```ts
{
  path: 'flights',
  loadComponent: () => loadRemoteModule('mfe1', './Component').then((m) => m.App),
},
```

## カウンターも共有してみた

Shell と各 remote に **Shared count** を置きました。`/flights` で **Increment from Flights** を押すと、Shell 側の数字も増えます。そのまま `/hotels` に移動すると、Hotels 側にも増えた数字が表示されます。

カウントを持つ `SharedService` は pnpm のワークスペースパッケージです。Native Federation でこのパッケージをシングルトンとして共有し、Angular の `providedIn: 'root'` で Shell のルートインジェクターから同じサービスインスタンスを使います。`http://localhost:4201/` を直接開くと Flights が単独で起動するので、そちらのカウンターは別になります。

remote を読み込むだけでも面白かったけど、別ポートで動いている Flights のボタンで Shell の数字まで増えると、ひとつの Angular アプリに組み込まれている感じがつかみやすかったです。
