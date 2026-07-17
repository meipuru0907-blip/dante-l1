# dante-l1

Dante Certification Level 1 (第3版) の学習アプリ。1ファイル、依存なし。

## これは何か

- 4択 86問（デジタル音声17 / デジタル映像18 / ネットワーク29 / プラットフォーム22）
- 白紙復元 59項目（13セクション）
- 進捗は端末に保存され、閉じても消えない

4分野は本番で独立合格なので、ホームはメーターブリッジで4本並べている。低い1本を潰す。

- **大きい数字** = いま自力で出せていない物。正解すれば即減り、落とせば戻る。毎日動く
- **メーター** = 定着（3回自力で正解）。ゆっくり上がる。横線が合格ライン80%
- **赤いLED** = その分野に今日の再出題がある

セッションは 4択 → 白紙復元（任意・飛ばせる）の順。書けなかった項目は次回の欠けリストに自動で積まれる。

## 公開手順（GitHub Pages）

1. github.com/new → リポジトリ名 `dante-l1` → **Public** → Create
2. `index.html` をアップロード（Add file → Upload files にドラッグ）
3. Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / folder: `/ (root)` → Save
4. 1〜2分待つ → `https://<ユーザー名>.github.io/dante-l1/`
5. スマホの Safari で開く → 共有 → **ホーム画面に追加**

Public リポジトリなので中身は誰でも見られる。学習教材だけなので問題ないが、下の Phase 2 で鍵を入れる場合は次項に注意。

## Phase 2：端末間で進捗を同期する

現状は端末ごとに別々の進捗（localStorage）。共通にするなら `index.html` 冒頭の `CFG` を書き換えるだけ。

```js
const CFG = { backend:'supabase', key:'dante_l1',
              supabaseUrl:'https://xxxx.supabase.co', supabaseAnonKey:'eyJ...' };
```

テーブル側:

```sql
create table study_progress (
  id text primary key,
  data jsonb,
  updated_at timestamptz default now()
);
```

注意：Public リポジトリに anon key を置くと、URL を見つけた人が `study_progress` を読み書きできる。学習進捗なので実害は小さいが、**この鍵を持つプロジェクトに他のテーブルを同居させないこと**。

## 教材を増やすとき

`index.html` 末尾近くの `<script id="corpus">` の JSON に追記する。`heal()` が新項目を自動で初期化するので、既存の進捗は壊れない。

未収録：形式別演習のマッチング問題（元データの右列に欠落があり、答えにあって選択肢に無い項目が出るため）。True/False 10問と複数選択 4問は無傷なので追加可能。
