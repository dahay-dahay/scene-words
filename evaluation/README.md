# Scene Words 教材品質評価 v1.0

目的：現実の場面から自然な英語表現を想起できる教材を作る。固定テストは生成プロンプトへの単語別ルールではない。

## 評価規約
0=不成立、1=重大な不足、2=要改善、3=良好、4=十分。未確認はnull。重大な意味誤りは点数にかかわらず不合格。未確認は合格保留。絵がない場合、正確性は原則未確認、有用性は0（今回の利用者の採点は原記録を維持）。単語単独では比較品質を適用外とする。
重みは順に3,2,2,2,2,3,2,2,2。適用項目の重み付き得点 / (4×適用項目の重み合計) ×100。未確認を除いた点数は暫定値と明示する。
評価項目：core, typicality, diversity, english, translation, consistency, comparison, visualAccuracy, visualUtility。
各項目の観点：本質と付随特徴の区別／自然で典型的な文脈／主体・対象・目的・文脈の広がり／英文の文法と自然さ／和訳の過不足／意味モデル・例文・解説の整合／共通点と相違点／描画と場面の整合／直感的な学習支援。
同一場面の対比例は補助のみ。自然な各語固有の場面を優先。多義語を無理に単一の核へ集約しない。

## 固定テストセット（開発用）
| ID | A | B | 観点 |
|---|---|---|---|
| D01 | require | request | 必要性と依頼、丁寧さを必須条件にしない |
| D02 | look | see | 意図的な視線と知覚 |
| D03 | see | watch | 知覚と観察 |
| D04 | keep | hold | 維持と保持 |
| D05 | bring | take | 移動と視点 |
| D06 | borrow | lend | 貸借の方向 |
| D07 | wear | put on | 状態と変化 |
| D08 | hope | expect | 願望と予測 |
| D09 | remember | remind | 記憶と想起の誘発 |
| D10 | know | understand | 知識と理解 |
| D11 | allow | prevent | 許可と阻止 |
| D12 | get | | 多義性 |
| D13 | affect | effect | 品詞と意味、例外用法 |

保留セットは別途作成し、プロンプト調整に使わない。現時点の観点は評価仮説であり、辞書監修済み正解データではない。

## 実行手順
1. 同じモデル・入力・設定で各ケースを新規生成し、教材JSONとログを保存（APIキーは保存しない）。
2. 開発用の少数ケースを先に実施し、主要変更前後は各ケース3回を目安に独立生成。無料枠に合わせて分割する。
3. 同一評価基準で採点し、根拠と重大誤りを記録。辞書・用例との照合は参照URLも保存する。
4. 比較時はモデル、アプリ版、プロンプト版、サンプル数、未確認項目、生成失敗率、描画率、応答時間を明示する。単一例の点数で全体の改善を断定しない。
5. 英文・和訳の劣化や重大な意味誤りを優先して確認する。学習効果は別途、未学習場面の想起テストで測る。

## 初期ベースライン（利用者評価、2026-12-11）
```json
{
  "caseId": "D01",
  "appVersion": "3.4",
  "model": "gemini-3.5-flash-lite",
  "date": "2026-12-11",
  "scores": {
    "core": 2,
    "typicality": 3,
    "diversity": 3,
    "english": 4,
    "translation": 4,
    "consistency": 2,
    "comparison": 2,
    "visualAccuracy": 1,
    "visualUtility": 1
  },
  "reportedScore": 60,
  "weightedScore": 58.75,
  "latencyMs": 3558,
  "illustrations": {
    "drawn": 0,
    "total": 6
  },
  "responseChars": 3822,
  "httpStatus": 200,
  "finish": "STOP",
  "reviewer": "user",
  "semanticReview": "unverified",
  "criticalError": null
}
```
利用者の報告値と再計算値を区別する。元の教材JSONは未取得。スクリーンショットと診断ログに基づく初期値。
