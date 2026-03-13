# NRS-2002 判定アプリ

Nutritional Risk Screening 2002 を簡易判定する、依存なしの TypeScript 製 Web アプリです。

## 起動

```bash
npm start
```

開発時の自動再起動:

```bash
npm run dev
```

ブラウザで `http://localhost:3000` を開いてください。

## テスト

```bash
npm test
```

## 実装内容

- 初期スクリーニング 4 項目
- 栄養状態スコア 0-3
- 疾患重症度スコア 0-3
- 70 歳以上の +1 加点
- 合計 3 点以上で「栄養リスクあり」と表示

## 参考

- Kondrup J, Allison SP, Elia M, Vellas B, Plauth M. Clin Nutr. 2003.
- NRS-2002 の公開再掲表を含む文献・資料

医療判断の代替ではないため、実運用前に施設基準や原著で確認してください。
