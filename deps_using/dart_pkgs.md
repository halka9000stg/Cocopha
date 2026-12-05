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

各節では、パッケージ数が3以下の分野については全パッケージを、4以上の分野については使用回数2以上の、集中しているパッケージを挙げる。フレームワーク系の分野については、フレームワーク自身のパッケージをまず全て挙げ、それ以外のパッケージについては使用回数2以上のものを挙げる。

### [FLD01] データ形式 (18パッケージ)

yaml (20) が突出する。csv と ini (各4)、自作の binary_image と binary_tk (各3) が続く。バイナリ形式は自作ライブラリで賄われる傾向がある。

主なパッケージ:

- yaml (20)
- csv (4)
- ini (4)
- binary_image (3)
- binary_tk (3)
- binary (2)
- excel (2)

### [FLD02] 開発基盤 (15パッケージ)

collection (3) を除いて分散しており、この分野では定番への集中が弱い。自作の拡張ライブラリ (common_extensions、xlib_think_ext) が複数プロジェクトで使われる。

主なパッケージ:

- collection (3)
- args (2)
- common_extensions (2)
- xlib_think_ext (2)

### [FLD03] Flutter (12パッケージ)

flutter (9) と cupertino_icons (8) が定番の構成である。flutter_svg、flutter_colorpicker、flutter_launcher_icons、foundation、google_fonts、animations 等、フレームワーク内のパッケージが一式で使われる。

主なパッケージ:

- flutter (9)
- cupertino_icons (8)
- flutter_svg (1)
- google_fonts (1)
- flutter_launcher_icons (1)
- shared_preferences (1)

### [FLD04] Web (6パッケージ)

sitemap と web (各3) が中心である。html (2) が続き、サーバ側の aqueduct (1) もある。フレームワーク系は Jaspr と Angular の各節に分かれる。

主なパッケージ:

- sitemap (3)
- web (3)
- html (2)

### [FLD05] Firebase (6パッケージ)

firebase_core、firebase_database、firebase_node (各2) と、cloud_firestore、firebase_auth、firebase_auth_web (各1) で構成される。認証も Firebase 側に寄せられる。

主なパッケージ:

- firebase_core (2)
- firebase_database (2)
- cloud_firestore (1)
- firebase_auth (1)
- firebase_auth_web (1)
- firebase_node (2)

### [FLD06] 文字コード (6パッケージ)

charset (7) に集中する。enough_convert (2) が補助的に使われる。

主なパッケージ:

- charset (7)
- enough_convert (2)

### [FLD07] Jaspr (5パッケージ)

jaspr (5) を本体として、jaspr_router と jaspr_localizations、コンポーネント集の awesome_jaspr_components と shadcn_jaspr が揃う。フレームワークとその周辺が一式で選択される。

主なパッケージ:

- jaspr (5)
- jaspr_router (1)
- jaspr_localizations (1)
- awesome_jaspr_components (1)
- shadcn_jaspr (1)

### [FLD08] 日時・暦 (5パッケージ)

和暦系の専門パッケージ (calc_wareki、qreki_dart) を含み、汎用の定番は固定していない。

主なパッケージ:

- timezone (1)
- duration (1)
- calc_wareki (1)

### [FLD09] ファイル・IO (4パッケージ)

path、file、glob 等の基本パッケージが各1で分散する。

主なパッケージ:

- path (1)
- file (1)
- common_files (1)

### [FLD10] テキスト処理 (4パッケージ)

markdown (7) が中心である。

主なパッケージ:

- markdown (7)
- ansi_escape_codes (3)
- yosina (2)

### [FLD11] 暗号 (3パッケージ)

pointycastle (10) に一元化される。チェックサムは crclib (3) である。

パッケージ:

- pointycastle (10)
- crclib (3)
- adler32 (1)

### [FLD12] Discord (3パッケージ)

nyxx (8) とその拡張 (nyxx_interactions (3)、nyxx_commands (1)) で構成が固定している。

パッケージ:

- nyxx (8)
- nyxx_interactions (3)
- nyxx_commands (1)

### [FLD13] ネットワーク (3パッケージ)

http (7) が定番である。

パッケージ:

- http (7)
- ftpconnect (1)
- googleapis (1)

### [FLD14] 文書 (3パッケージ)

PDF および docx の生成パッケージが各1で分散する。

パッケージ:

- docx_creator (1)
- dpdf (1)
- pdf (1)

### [FLD15] アーカイブ・圧縮 (2パッケージ)

archive (15) と es_compression (6) の二つで分野が完結する。

パッケージ:

- archive (15)
- es_compression (6)

### [FLD16] クラウド・DB (2パッケージ)

gsheets (2) と supabase (1) が使われる。Firebase 系は Firebase の節に分かれる。

パッケージ:

- gsheets (2)
- supabase (1)

### [FLD17] 認証 (2パッケージ)

google_sign_in と google_sign_in_web (各1) が使われる。

パッケージ:

- google_sign_in (1)
- google_sign_in_web (1)

### [FLD18] メディア (2パッケージ)

color (10) が突出する。色の扱いは color に一元化されている。image (4) が続く。

パッケージ:

- color (10)
- image (4)

### [FLD19] Angular (2パッケージ)

angular (1) と angular_components (1) の構成である。Web フレームワークとしては Jaspr が中心であり、Angular 系は少数にとどまる。

パッケージ:

- angular (1)
- angular_components (1)

### [FLD20] 国際化 (1パッケージ)

intl (8) が定番である。

パッケージ:

- intl (8)

### [FLD21] 数学 (1パッケージ)

matrix2d (5) が使われる。

パッケージ:

- matrix2d (5)

### [FLD22] 人工言語 (1パッケージ)

自作の concode_lib (3) が複数プロジェクトの基盤である。

パッケージ:

- concode_lib (3)

### [FLD23] 言語処理 (1パッケージ)

apollovm (1) が使われる。

パッケージ:

- apollovm (1)

### [FLD24] 言語データ (1パッケージ)

sealed_languages (1) が使われる。

パッケージ:

- sealed_languages (1)

### [FLD25] ブロックチェーン (1パッケージ)

symbol_sdk (1) が使われる。

パッケージ:

- symbol_sdk (1)

### [FLD26] その他 (1パッケージ)

url_launcher (1) が使われる。

パッケージ:

- url_launcher (1)
