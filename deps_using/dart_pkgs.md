# 依存物篇 第1部 | Dart パッケージ

この文書は Cocopha の依存物篇 第1部であり、筆者の Dart プロジェクトにおけるパッケージ選択の傾向を概括するものである。

## [SRV] 調査の範囲

- 2026年12月時点の全リポジトリ調査に基づく。
- 対象は、Dart と判定されたリポジトリ (107件) に含まれる `pubspec.yaml` (122本) の `dependencies` である。`dev_dependencies` は含まない。
- 使用回数は、そのパッケージを `dependencies` に持つ `pubspec.yaml` の数である。全110パッケージが集計された。

## [OVT] 全体の傾向

- 使用は少数のパッケージに集中する。使用回数の上位は、yaml (20)、archive (15)、color (10)、pointycastle (10)、flutter (9)、cupertino_icons (8)、intl (8)、nyxx (8) である。
- 分野ごとに第一選択がほぼ固定している。暗号は pointycastle、文字コードは charset、アーカイブは archive と es_compression、Discord は nyxx 系、国際化は intl、ネットワークは http、という具合である。
- 自作パッケージが複数プロジェクトの共有基盤として再利用される。binary_image と binary_tk (データ形式)、concode_lib (人工言語) がその例である。
- データ形式では YAML が圧倒的であり、INI・TOML・MessagePack が続く。JSON 専用のパッケージは現れない。
- Web では Jaspr が中心であり、Angular 系は少数にとどまる。

## [FLD] 分野別の傾向

### [FLD01] データ形式 (18パッケージ)

yaml (20) が突出する。csv と ini (各4)、自作の binary_image と binary_tk (各3) が続く。バイナリ形式は自作ライブラリで賄われる傾向がある。

### [FLD02] 開発基盤 (16パッケージ)

collection (3) を除いて分散しており、この分野では定番への集中が弱い。自作の拡張ライブラリ (common_extensions、xlib_think_ext) が複数プロジェクトで使われる。

### [FLD03] UI (9パッケージ)

Flutter における cupertino_icons (8) が定番である。その他は案件ごとの選択である。

### [FLD04] Web (9パッケージ)

jaspr (5) が中心である。sitemap と web (各3) が続き、angular と angular_components は各1にとどまる。

### [FLD05] 文字コード (6パッケージ)

charset (7) に集中する。enough_convert (2) が補助的に使われる。

### [FLD06] クラウド・DB (6パッケージ)

Firebase 系 (firebase_core、firebase_database、firebase_node) と gsheets が各2で分散する。

### [FLD07] 日時・暦 (5パッケージ)

和暦系の専門パッケージ (calc_wareki、qreki_dart) を含み、汎用の定番は固定していない。

### [FLD08] ファイル・IO (5パッケージ)

path、file、glob 等の基本パッケージが各1で分散する。

### [FLD09] メディア (4パッケージ)

color (10) が突出する。色の扱いは color に一元化されている。image (4) が続く。

### [FLD10] テキスト処理 (4パッケージ)

markdown (7) が中心である。

### [FLD11] 認証 (4パッケージ)

Firebase Authentication と Google サインインに分かれる。

### [FLD12] 暗号 (3パッケージ)

pointycastle (10) に一元化される。チェックサムは crclib (3) である。

### [FLD13] Discord (3パッケージ)

nyxx (8) とその拡張 (nyxx_interactions (3)、nyxx_commands (1)) で構成が固定している。

### [FLD14] ネットワーク (3パッケージ)

http (7) が定番である。

### [FLD15] 文書 (3パッケージ)

PDF および docx の生成パッケージが各1で分散する。

### [FLD16] アーカイブ・圧縮 (2パッケージ)

archive (15) と es_compression (6) の二つで分野が完結する。

### [FLD17] フレームワーク (2パッケージ)

flutter (9) が中心である。

### [FLD18] 国際化 (2パッケージ)

intl (8) が定番である。

### [FLD19] 数学 (1パッケージ)

matrix2d (5) が使われる。

### [FLD20] 人工言語 (1パッケージ)

自作の concode_lib (3) が複数プロジェクトの基盤である。

### [FLD21] 言語処理 (1パッケージ)

apollovm (1) が使われる。

### [FLD22] 言語データ (1パッケージ)

sealed_languages (1) が使われる。

### [FLD23] ブロックチェーン (1パッケージ)

symbol_sdk (1) が使われる。

### [FLD24] その他 (1パッケージ)

url_launcher (1) が使われる。
