# ZMK Studio (JIS 表示版)

公式 ZMK Studio（https://github.com/zmkfirmware/zmk-studio）を、日本語配列（JIS）の PC での
実際の入力に合わせた表示にした自分用ビルド。キーボードのファームは読み替えなし（そのまま）を前提にする。

- ベース: zmkfirmware/zmk-studio `1bb6bb84a370c8917d8e4db15207087b26b3a844`（v0.3.1）
- 変更: `jis.patch`
  - `src/jis.ts`（新規）: HID キー → JIS 表記の表
  - 配置図のラベル: JIS で入力される文字を表示。L/R Shift 付きの割り当ては Shift 時の文字を表示
  - キー選択の一覧: JIS の文字（Shift 時の文字）を先頭に表示し、元の名前を薄く併記。記号でも絞り込み可能
  - タイトルに "(JIS)" を付与
  - `src/key-labels.ts`・`src/keyboard/KeyCapLabel.tsx`（新規、2026-12-27）: 配置図のキーを日本語表示に。
    マウスは「左クリック」など、長押しキーは軽く押したときのキー＋「長押L5」、▽ は下のレイヤーと同じ
  - 動作・選択肢の欄を日本語名＋[元の名前] に。長押し系は「長押し」「軽く押す」で区別。未選択なら「選んでください」
  - 不具合修正（公式にもある）: Bluetooth の「接続先を選ぶ」（番号 1 以上）から「登録を消す」などに変えても反映されなかった
- ライセンス: Apache-2.0（`LICENSE`、公式のまま）

## ビルド手順

```sh
git clone https://github.com/zmkfirmware/zmk-studio && cd zmk-studio
git checkout 1bb6bb84a370c8917d8e4db15207087b26b3a844
git apply ../jis.patch
npm ci
mkdir -p src/data && echo '{"tag_name":"v0.3.1","assets":[]}' > src/data/release-data.json
npx tsc && npx vite build --base=/zmk-studio-jis/
# dist/ の中身を 7c4kvjzdp.github.io の zmk-studio-jis/ に置く（source/ は残す）
```
