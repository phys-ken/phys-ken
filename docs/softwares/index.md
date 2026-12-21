# 採点・校務ソフト

採点や授業準備など、教員の作業を減らすために作ったソフトウェアです。

!!! warning "利用上の注意"
    すべて趣味で作成したソフトウェアです。ミスがないよう注意していますが、**自己責任**でご利用ください。

## 採点

### 採点侍（SaitenSamurai）
**普通紙マークシート採点 ＆ 記述式採点を、これ1本で。**

[公式サイト](https://phys-ken.github.io/SaitenSamurai/){ .md-button .md-button--primary }
[最新版をダウンロード](https://github.com/phys-ken/SaitenSamurai/releases/latest){ .md-button }
[GitHubリポジトリ](https://github.com/phys-ken/SaitenSamurai){ .md-button }

- **機能**: 普通紙マークシートの読み取りと、記述式答案の設問ごとの採点
- **対応OS**: Windows
- **経緯**: 「採点斬り2021」の後継ソフトです。○×△を付ける機能（旧「マルバツ」拡張）も内蔵しています

### テスト分析 前処理ツール
**採点データを、テスト理論の分析ソフトで読める形に変換**

[前処理ツールを使う](https://phys-ken.github.io/ItemAnalysisPreprocessingSystemOnWeb/){ .md-button .md-button--primary }
[1次元性・局所独立の確認（webR）](https://phys-ken.github.io/ItemAnalysisPreprocessingSystemOnWeb/webrfortest/index.html){ .md-button }
[GitHubリポジトリ](https://github.com/phys-ken/ItemAnalysisPreprocessingSystemOnWeb){ .md-button }

- **機能**: デジタル採点システム「百問繚乱」の設問データを、古典テスト理論・項目反応理論（Exametrika）・潜在ランク理論の分析用 Excel に変換
- **発展**: IRT の前提となる1次元性・局所独立性を確認するページ付き
- **特徴**: ブラウザだけで動作し、Excel ファイルは外部へ送信されません

## 設問作成

### 波の重ね合わせ 設問作成ソフト
**物理教員向けの波形設問（PDF/DOCX/ZIP）自動生成ツール**

[ブラウザで今すぐ使う](https://phys-ken.github.io/nami_gousei_software/){ .md-button .md-button--primary }
[GitHubリポジトリ](https://github.com/phys-ken/nami_gousei_software){ .md-button }

- **機能**: グリッドをクリック・ドラッグして波形を手描きし、問題・解答・解説をワンクリックで出力
- **設問タイプ**: y-xグラフ・数値解答・y-tグラフ・合成波・反射波など7種類
- **出力形式**: 問題PDF・解答PDF・DOCX（Word編集可）・ZIP一括（PDF＋DOCX＋全画像）
- **特徴**: インストール不要・ブラウザだけで動作、白黒印刷用スタイル対応
- **技術**: Vanilla JavaScript、REST API（Node.js）でAIエージェント連携も可能

| 設問タイプ | 内容 |
|------|------|
| Type 1 | 指定時刻の y-x グラフ |
| Type 3 | 指定地点の y-t グラフ（選択肢対応） |
| Type 4 | 重ね合わせ波・指定時刻（選択肢対応） |
| Type 6 | 反射波・指定時刻（選択肢対応） |

### 運動グラフ 設問作成ソフト
**x-t / v-t / a-t グラフの設問を自動生成**

[ブラウザで今すぐ使う](https://phys-ken.github.io/undou_graph_app/){ .md-button .md-button--primary }
[GitHubリポジトリ](https://github.com/phys-ken/undou_graph_app){ .md-button }

- **対象**: 物理基礎（等速直線運動・等加速度直線運動）
- **機能**: v-t（または x-t）グラフを手描きすると、対応する他のグラフを自動生成
- **出力形式**: PNG・PDF・DOCX・ZIP
- **経緯**: 「波の重ね合わせ 設問作成ソフト」をもとに作りました

## 授業運営

### 座席ルーレット
**ランダム座席替え・グループ分けWebアプリ**

[座席シャッフルを使う](https://phys-ken.github.io/Seat_Roulette/layout_custom.html){ .md-button .md-button--primary }
[グループ分けを使う](https://phys-ken.github.io/Seat_Roulette/group_roulette.html){ .md-button }
[GitHubリポジトリ](https://github.com/phys-ken/Seat_Roulette){ .md-button }

- **機能**: 教室の座席配置をランダム化・グループ分け
- **特徴**: 黒板投影に最適化したシンプルなUI、インストール不要
- **座席シャッフル**: 最大180席（行・列数を自由に設定）、結果をExcelでダウンロード
- **グループ分け**: 最大200人・30グループ対応、PDF出力（生徒ビュー・班ごとビュー・円卓ビューの3種）
- **技術**: Vanilla JavaScript、SheetJS (Excel出力)、jsPDF (PDF出力)

### Google Classroom × Apps Script
**Classroom の作業を GAS で自動化**

[個別配信の解説記事（Qiita）](https://qiita.com/phys-ken/items/269a118df0bc0c895ad4){ .md-button }
[課題の採点スクリプト](https://github.com/phys-ken/classroom_evaluate_script){ .md-button }
[GASのTipsコード集](https://github.com/phys-ken/classroom_gas_tips){ .md-button }

- **個別配信**: 生徒ごとに別の資料を配信し、生徒情報を書き出す
- **採点スクリプト**: Classroom の課題に点数を付ける

## 開発Tips

### VBA Tips
**プリンター設定の自動化**

[Gistで確認](https://gist.github.com/phys-ken/23ef7fcce39e1eb5a8ba2ee27795b2e1){ .md-button }

- **内容**: VBAでアクティブプリンターを設定するコード例

## 旧バージョン（更新終了）

更新を終えたソフトです。新しく使う場合は **採点侍** をおすすめします。

### 採点斬り2021
**採点侍の前身となったデジタル採点ソフト**

[公開ページ](https://phys-ken.github.io/saitenGiri2021/){ .md-button }
[使い方動画（YouTube）](https://www.youtube.com/watch?v=zhaWaxFah2g){ .md-button }

### 採点斬り2021 マルバツ拡張
**採点済みの答案に ○×△ を書き込む拡張ツール**（採点侍に内蔵されました）

[公開ページ](https://phys-ken.github.io/saitenGiri2021-marubatu/){ .md-button }
