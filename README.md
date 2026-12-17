# bobo-online-board-game

PeerJS（WebRTC）による P2P 通信で遊ぶ、1対1のオンラインカードゲーム「21」（仮称）。
URLを相手に送るだけで対戦できます。

## ゲームルール概要

- 山札は **1〜11 の数字カードが1枚ずつ（計11枚）**。手札の合計を **21に近づける** ゲーム
- ラウンド開始時に各プレイヤーへ表向き1枚＋裏向き1枚を配る（裏向きは自分だけ値が見える）
- 交互に「引く／パス／SPカード使用」を行い、合計8アクション（各4回）でラウンド終了
- 21を超えるとバースト。両者バーストなら超過が小さい方が勝ち
- 敗者は `ラウンド数 + 相手フィールドSPのベットアップ − 自分のシールド` のダメージを受ける
- ライフは各5。0になると敗北
- SPカードは全部で14種類（開始時2枚、ラウンド毎に1枚補充）

## 技術スタック

- Vue 3 + Vite / Pinia / vue-router / SCSS
- PeerJS（P2Pデータ通信）
- Node.js `^22.18.0 || >=24.12.0`

## セットアップ

```bash
# Docker
docker compose up -d
docker compose exec app npm install
docker compose exec app npm run dev

# or ローカル
cd app
npm install
npm run dev        # http://localhost:8003
```

| コマンド | 内容 |
|---|---|
| `npm run dev` | 開発サーバー起動（port 8003） |
| `npm run build` | 本番ビルド |
| `npm run format` | oxfmt でフォーマット |

## ディレクトリ構成

```
app/
  index.html
  server/turn.js            # Cloudflare TURN 用Viteプラグイン
  api/turn-ice-servers.js
  src/
    App.vue                 # 画面一式（接続〜対戦）
    game/Game.js            # ゲームロジック
    game/SpecialCards.js    # SPカード定義・効果解決
    lib/TelecomClient.js    # PeerJSラッパー
    components/PlayingCard.vue
    stores/                 # Pinia stores
```

## Credits

- Illustrations: （ここに絵を描いてくれた人の名前を記載）
