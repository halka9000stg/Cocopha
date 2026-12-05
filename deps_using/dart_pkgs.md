# 依存物篇 第1部 | Dart パッケージ

この文書は Cocopha の依存物篇 第1部であり、筆者の Dart プロジェクトにおけるパッケージ選択の傾向を概括するものである。

## [SRV] 調査の範囲

- 2026年12月時点の全リポジトリ調査に基づく。
- 対象は、Dart と判定されたリポジトリ (107件) に含まれる `pubspec.yaml` (122本) の `dependencies` である。`dev_dependencies` は含まない。
- 使用回数は、そのパッケージを `dependencies` に持つ `pubspec.yaml` の数である。全110パッケージが集計された。

## [OVT] 全体の傾向

- 使用は少数のパッケージに集中する。使用回数の上位は、yaml (20)、archive (15)、color (10)、pointycastle (10)、flutter (9)、cupertino_icons (8)、intl (8)、nyxx (8) である。
- 分野ごとに第一選択がほぼ固定している。暗号は pointycastle、文字コードは charset、アーカイブは archive と es_compression、Discord は nyxx 系、国際化は intl、ネットワークは http、という具合である。
- フレームワーク系のパッケージは、フレームワークを単位として一式で選択される。Flutter、Jaspr、Firebase、Angular がその例である。
- 自作パッケージが複数プロジェクトの共有基盤として再利用される。binary_image と binary_tk (データ形式)、concode_lib (人工言語) がその例である。
- データ形式では YAML が圧倒的であり、INI・TOML・MessagePack が続く。JSON 専用のパッケージは現れない。
- Web では Jaspr が中心であり、Angular 系は少数にとどまる。

## [FLD] 分野別の傾向

### [FLD01] データ形式 (18パッケージ)

yaml (20) が突出する。csv と ini (各4)、自作の binary_image と binary_tk (各3) が続く。バイナリ形式は自作ライブラリで賄われる傾向がある。

### [FLD02] 開発基盤 (15パッケージ)

collection (3) を除いて分散しており、この分野では定番への集中が弱い。自作の拡張ライブラリ (common_extensions、xlib_think_ext) が複数プロジェクトで使われる。

### [FLD03] Flutter (11パッケージ)

flutter (9) と cupertino_icons (8) が定番の構成である。flutter_svg、flutter_colorpicker、flutter_launcher_icons、foundation、google_fonts、animations 等、フレームワーク内のパッケージが一式で使われる。

### [FLD04] Web (6パッケージ)

sitemap と web (各3) が中心である。html (2) が続き、サーバ側の aqueduct (1) もある。フレームワーク系は Jaspr と Angular の各節に分かれる。

### [FLD05] Firebase (6パッケージ)

firebase_core、firebase_database、firebase_node (各2) と、cloud_firestore、firebase_auth、firebase_auth_web (各1) で構成される。認証も Firebase 側に寄せられる。

### [FLD06] 文字コード (6パッケージ)

charset (7) に集中する。enough_convert (2) が補助的に使われる。

### [FLD07] Jaspr (5パッケージ)

jaspr (5) を本体として、jaspr_router と jaspr_localizations、コンポーネント集の awesome_jaspr_components と shadcn_jaspr が揃う。フレームワークとその周辺が一式で選択される。

### [FLD08] 日時・暦 (5パッケージ)

和暦系の専門パッケージ (calc_wareki、qreki_dart) を含み、汎用の定番は固定していない。

### [FLD09] ファイル・IO (5パッケージ)

path、file、glob 等の基本パッケージが各1で分散する。

### [FLD10] テキスト処理 (4パッケージ)

markdown (7) が中心である。

### [FLD11] 暗号 (3パッケージ)

pointycastle (10) に一元化される。チェックサムは crclib (3) である。

### [FLD12] Discord (3パッケージ)

nyxx (8) とその拡張 (nyxx_interactions (3)、nyxx_commands (1)) で構成が固定している。

### [FLD13] ネットワーク (3パッケージ)

http (7) が定番である。

### [FLD14] 文書 (3パッケージ)

PDF および docx の生成パッケージが各1で分散する。

### [FLD15] アーカイブ・圧縮 (2パッケージ)

archive (15) と es_compression (6) の二つで分野が完結する。

### [FLD16] クラウド・DB (2パッケージ)

gsheets (2) と supabase (1) が使われる。Firebase 系は Firebase の節に分かれる。

### [FLD17] 認証 (2パッケージ)

google_sign_in と google_sign_in_web (各1) が使われる。

### [FLD18] メディア (2パッケージ)

color (10) が突出する。色の扱いは color に一元化されている。image (4) が続く。

### [FLD19] Angular (2パッケージ)

angular (1) と angular_components (1) の構成である。Web フレームワークとしては Jaspr が中心であり、Angular 系は少数にとどまる。

### [FLD20] 国際化 (1パッケージ)

intl (8) が定番である。

### [FLD21] 数学 (1パッケージ)

matrix2d (5) が使われる。

### [FLD22] 人工言語 (1パッケージ)

自作の concode_lib (3) が複数プロジェクトの基盤である。

### [FLD23] 言語処理 (1パッケージ)

apollovm (1) が使われる。

### [FLD24] 言語データ (1パッケージ)

sealed_languages (1) が使われる。

### [FLD25] ブロックチェーン (1パッケージ)

symbol_sdk (1) が使われる。

### [FLD26] その他 (1パッケージ)

url_launcher (1) が使われる。
