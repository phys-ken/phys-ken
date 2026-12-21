# 授業ツール

授業や生徒実験で使えるWebアプリ・教材を作って公開しています。ほとんどがインストール不要で、ブラウザだけで動きます。

!!! note "利用について"
    すべて趣味で作ったものです。授業で使っていただいても構いませんが、**自己責任**でお願いします。

## 物理：実験・データ解析

### 動画モーショントラッカー
**動画から運動（位置・速度・加速度）を測る解析ツール**

[ツールを使う](https://phys-ken.github.io/video-motion-tracker/){ .md-button .md-button--primary }
[GitHubリポジトリ](https://github.com/phys-ken/video-motion-tracker){ .md-button }

- **機能**: 撮影した動画の物体の位置を追い、位置・速度・加速度を求める
- **特徴**: インストール不要、動画は端末内で処理（外部に送信しない）

### web_r_for_physics
**ブラウザで動く R のデータ解析ツール**

[ツールを使う](https://phys-ken.github.io/web_r_for_physics/){ .md-button .md-button--primary }
[GitHubリポジトリ](https://github.com/phys-ken/web_r_for_physics){ .md-button }

- **機能**: 測定データを表に入力（Excel・CSV の取り込みも可）し、R のスクリプトで解析・グラフ化
- **特徴**: webR を使い、iPad の Safari / Chrome でも動作。RStudio 風の画面

### M5StickC Plus2 距離ロガー
**ToF センサーで距離を測り、phyphox でリアルタイムにグラフ化**

[ドキュメントサイト](https://phys-ken.github.io/M5StickCPlus2_VL53L0X_Phyphox_Logger/){ .md-button .md-button--primary }
[GitHubリポジトリ](https://github.com/phys-ken/M5StickCPlus2_VL53L0X_Phyphox_Logger){ .md-button }

- **機能**: VL53L0X センサーで 0〜2 m の距離を測り、本体画面とスマホの phyphox に同時表示
- **ドキュメント**: 生徒向け・教師向け・技術仕様のガイド付き

### シンプル低周波発振器
**物理実験・音響実験用のブラウザ発振器**

[発振器を使う](https://phys-ken.github.io/simple_audio_app/teisyuha_buturikiso.html){ .md-button .md-button--primary }
[GitHubリポジトリ](https://github.com/phys-ken/simple_audio_app){ .md-button }

- **周波数範囲**: 1Hz〜20000Hz（0.1Hz単位で設定可能）
- **特徴**: インストール不要、スマートフォン・タブレット・PCで動作
- **用途**: 音の物理実験（共鳴・うなりなど）での発振源に

## 物理：シミュレーション・教材

### 投射シミュレーション
**黒板・スクリーンに大きく映して使う、水平投射・斜方投射のシミュレーション**

[シミュレーションを使う](https://phys-ken.github.io/projectile-board/){ .md-button .md-button--primary }
[GitHubリポジトリ](https://github.com/phys-ken/projectile-board){ .md-button }

- **水平投射**: 初速度の違う球を最大5個同時に投げ、落下時間が同じことを確かめる
- **斜方投射**: 初速度・角度・初めの高さを変えて、最高点・着地点を比べる
- **操作**: 再生・コマ送り・ストロボ・ベクトル表示

### エネルギー棒グラフ
**物理基礎「力学的エネルギー」をエネルギーの棒グラフで考える教材**

[演習アプリ](https://phys-ken.github.io/energy-bar/){ .md-button .md-button--primary }
[シミュレーション](https://phys-ken.github.io/energy-bar/sim.html){ .md-button }
[GitHubリポジトリ](https://github.com/phys-ken/energy-bar){ .md-button }

- **演習アプリ**: 10問の演習。結果は QR コード付きの画像で提出でき、先生用の照合ページもあります
- **シミュレーション**: 15の場面で、系の選び方と仕事・エネルギーの出入りを確かめる

### 幾何光学シミュレーション
**レンズ・鏡を通る光線をシミュレーション**

[シミュレーション](https://phys-ken.github.io/Optics/README.html){ .md-button .md-button--primary }
[GitHubリポジトリ](https://github.com/phys-ken/Optics){ .md-button }

![光学シミュレーション](../fig/lens.JPG){ width="420" }

- **内容**: 光線モデル・凸レンズ・凹面鏡・鏡・眼の仕組み
- **特徴**: PC用・スマートフォン用・作図練習用のページ

## 化学

### 電子配置を学ぼう！
**原子番号1〜20の元素とイオンの電子配置を学ぶアプリ**

[アプリを使う](https://phys-ken.github.io/electron_app_for_education/){ .md-button .md-button--primary }
[GitHubリポジトリ](https://github.com/phys-ken/electron_app_for_education){ .md-button }

- **学習モード**: 周期表から元素を選んで電子配置を表示。イオンになったときの変化も確認
- **クイズモード**: 電子配置クイズ・イオンクイズ（3問・5問・10問）

## 更新終了のツール

以前作ったツールです。更新は終えていますが、公開ページはそのまま使えます。

| ツール | 内容 |
|------|------|
| [Web Serial API 物理実験ツール](https://phys-ken.github.io/webserial_app/) | Chromebook でセンサーのデータをリアルタイムにグラフ化（[2022年の論文](../papers/index.md#2022)で紹介） |
| [電気回路の電位可視化](https://phys-ken.github.io/Circuit_App/) | 回路内の電位の高低を色とアニメーションで表示 |
| [定常波の形成アニメーション](https://phys-ken.github.io/Resonance_Mov/Slide.html) | 進行波と反射波が重なって定常波ができる様子 |
| [ばねのエネルギーシミュレーション](https://phys-ken.github.io/spring_energy_system/) | 弾性エネルギーと運動エネルギーの変換（試作版） |
| [音量感応LEDシステム](https://phys-ken.github.io/volume_led2/README.html) | マイクで拾った音量に応じてLEDの明るさが変わる |
| [超音波距離センサー（M5Stack）](https://github.com/phys-ken/M5Stack_SonicDist) | M5Stack と超音波センサーで距離を測定・記録 |
