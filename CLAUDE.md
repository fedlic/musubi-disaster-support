# むすび（saigai-support）

行政・災害ボランティア向けのオープンソース災害支援マッチングシステム。匿名の支援要請、運営者の確認、ボランティアへの割当、対応状況の追跡を一つの地図で扱う。行政の公式サービスではない。

## スタック
Next.js App Router、TypeScript、Supabase（Auth / PostgreSQL / RLS）、Drizzle ORM、MapLibre GL JS、Tailwind CSS、Vercel。

## コマンド
```bash
npm run dev
npm run lint
npm test             # build → レンダリング結果のテスト
npm run test:links   # 外部リンクの確認
npm run db:generate
```

## 完了の条件
- `npm run lint` と `npm test` が通る
- スマホ幅で確認している（モバイルファースト）

## 個人情報の扱い（最優先）
- 公開する位置情報と、正確な位置・連絡先は必ず分けたまま扱う
- 権限はUIだけでなくRLSで守る。RLSを緩める変更はしない
- AIで集めたSNS情報は「未確認」と分かる表示を外さない
- 緊急時は119・110へ誘導する文言を消さない

## 手を止めて確認すること
- DBスキーマ・RLSポリシーの変更、本番への適用
- 本番デプロイ
- 実在の要請・ボランティアデータの変更や削除

## やらないこと
- 個人情報を含むデータをログ・テスト・seedに入れない
