# よっきゅ〜ずかん

20種類の欲求をキャラクターとして表現したオリジナルの自己理解・娯楽向け診断サイト。

## GitHub Pages で公開
1. ZIPを解凍します。
2. GitHubリポジトリに、このZIP内のファイルをすべてアップロードします（index.html がリポジトリのルートにある状態）。
3. リポジトリの Settings → Pages → Build and deployment で Deploy from a branch を選び、main / (root) を指定して保存します。
4. Pagesに表示される公開URLを開きます。

HTML、CSS、JavaScriptのみ。ビルド、APIキー、外部API、DB、認証は不要です。通常の静的ホスティングにも対応します。

## 構成
- index.html: ページの土台
- style.css: レスポンシブUI
- data.js: 20種類の欲求、キャラ、解説、各3問の設問
- art.js: 画像読み込み・未読み込み時の代替SVG
- app.js: 診断、結果、図鑑、記録、シェア、PNG画像生成
- favicon.svg: アイコン

## 採点
40問版は各欲求2問、60問版は各欲求3問。5段階の回答を0〜4点とし、欲求ごとに平均を100点満点に換算・四捨五入します。全種類は独立して集計します。同点は同順位、代表表示は図鑑順です。途中回答と最大30件の結果はlocalStorageに保存します（同じブラウザ・同じURLでのみ参照可能）。

独自分類のため、科学的妥当性・信頼性が確認された心理検査ではありません。医療・採用・適性判定などに利用しないでください。診断結果を外部サーバーへ送信する処理はありません。シェアは利用者自身の操作で実行されます。

## キャラクター画像の差し替え
`images/` 内の対応する PNG を同じファイル名で上書きしてください。HTML・JavaScriptの編集は不要です。ホーム、図鑑、詳細、診断結果、記録、保存用結果画像で共通のファイルを使用します。
推奨：背景透過PNG、縦長3:4（768×1024程度）、全身が収まる構図。別サイズでも縦横比を保って表示します。全20人のアニメ立ち絵を収録済みです。元画像の白背景または透過背景を維持しています。
GitHubにアップロード後、古い画像が出る場合は再読み込みしてください。結果画像保存を含む動作確認は、GitHub PagesまたはローカルHTTPサーバーで行ってください。

| キャラクター | 欲求 | 画像ファイル | 状態 |
|---|---|---|---|
| ビリリ | 刺激欲求 | `images/stimulation.png` | 立ち絵 |
| ナゾル | 探究欲求 | `images/curiosity.png` | 立ち絵 |
| ツクルン | 創造欲求 | `images/creation.png` | 立ち絵 |
| モフル | 快楽欲求 | `images/pleasure.png` | 立ち絵 |
| ノビィ | 自律欲求 | `images/autonomy.png` | 立ち絵 |
| ユニカ | 独自性欲求 | `images/uniqueness.png` | 立ち絵 |
| イロハ | 自己表現欲求 | `images/expression.png` | 立ち絵 |
| メブキ | 成長欲求 | `images/growth.png` | 立ち絵 |
| ホメル | 承認欲求 | `images/recognition.png` | 立ち絵 |
| キラリ | 注目欲求 | `images/attention.png` | 立ち絵 |
| ゴールン | 達成欲求 | `images/achievement.png` | 立ち絵 |
| バトル | 競争欲求 | `images/competition.png` | 立ち絵 |
| オウガ | 影響・主導欲求 | `images/influence.png` | 立ち絵 |
| ワッカ | 所属欲求 | `images/belonging.png` | 立ち絵 |
| ココロン | 親密欲求 | `images/intimacy.png` | 立ち絵 |
| マモリ | 貢献・保護欲求 | `images/contribution.png` | 立ち絵 |
| ワカル | 理解・共有欲求 | `images/understanding.png` | 立ち絵 |
| ガード | 安全・防衛欲求 | `images/safety.png` | 立ち絵 |
| トトノ | 安定・秩序欲求 | `images/stability.png` | 立ち絵 |
| ネムル | 休息・生理欲求 | `images/rest.png` | 立ち絵 |
