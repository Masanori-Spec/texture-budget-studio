# TextureBudget Studio — 実ブラウザ検証済み

[検証済みZIPを入手](TextureBudgetStudio-v0.1.0-dev.zip) · [SHA-256](TextureBudgetStudio-v0.1.0-dev.zip.sha256)

[English](README.en.md) · [MIT](LICENSE)

**場面切替で同時に保持するテクスチャを、画質候補と予算から設計する。** 小規模ゲーム・デジタル制作で素材共有と場面の重なりを確認し、機種プロファイル別に明示の候補だけから最適な論理payload設定を選ぶローカルスタジオです。

**正式検証済み成果物。** [GitHub Actions 実Chromium合格](https://github.com/Masanori-Spec/texture-budget-studio/actions/runs/52309110301)（[合格job](https://github.com/Masanori-Spec/texture-budget-studio/actions/runs/52309110301/job/161774911018)、commit 14a23d3ce640826046c0282683b89c8b0fe1545f）。Chromium 151.0.7922.34で10受入ブロック、64画面幅/言語/経路と16 accessible name、実IndexedDB復元/競合・実ファイル出力・独立59,049候補総当たり、外部通信試行/送信/page errorすべて0。別途実Godot 18正常合成 Image の104 mip/72,322 byte・offset一致。**実VRAM・端末対応・画質の測定ではありません。** 撮影画像の手動目視、物理端末、他ブラウザ、手動スクリーンリーダーは未確認。

配布物は合格した同一ZIP（ファイル名・同梱版表記は v0.1.0-dev）を変更せず案内します。94,575 bytes、SHA-256 aa0f299b4a60296bd780db097fa66d11ec3320d2fa281896422183cceb925517、manifest 45件。内部の開発時点のREADME/証跡は歴史的記録として保持し、実CI合格は本リポジトリREADMEと上記runで確認できます。ZIP/workflowの改名や再ビルドによる別成果物はありません。データは全て合成・非個人・非機密。

## 起動

Python 3.10以上、ブラウザ。Node 20以上はテスト用。インターネット・アカウント・API・追加実行時依存不要。

    python3 tools/serve.py

http://127.0.0.1:8771/ を開く。file:// は非対応、日本語既定、英語表示も可能。保存はブラウザプロファイルとorigin単位。

## 合成港・地図の制作シナリオ

1. 概要で置換を明示して閉塞デモ。5素材、港/地図の2シーン、切替時同時保持1場面、デスクトップ/ポータブルの架空2プロファイル。既定の共通HUDは同一素材IDなので同時保持時も一度だけ数える。現候補の切替payload14,680,824B。
2. 基準版比較で初期状態を保存。素材・mip設定で「mask」→「compact」を選び、513×257の奇数寸法、BC4端blockのceilとfloor半分の各mipを確認。元寸法、候補寸法、mip段数、format、作者が入力したコストを編集可能。透明意図にBC1を使う等は拒否。
3. シーン・同時保持を確認。背景とキャラ、共通HUD、地図、マスクの5独立IDが重なりに含まれる。機種プロファイルの対応formatは架空の明示宣言で、実端末に一致するとは限らない。
4. デスクトップの切替予算400,000Bは明示許可候補の最低payload 2,491,964Bを下回りINFEASIBLE。予算を例として4,194,304Bに修正。ポータブル側3,145,728Bはそのまま。各機種で原画/素材を変えず、許可候補から宣言コスト最小9、3設定変更で切替payload2,971,820B、全3場面予算以内。デスクトップにBC1/3、ポータブルにETC2 RGB/RGBAの許可候補を選びます。圧縮画質の同値を主張しない。
5. キャラ選択をfullの一択にするとデスクトップ再閉塞。復元して計画。機種に非対応の現候補は明示し、勝手なfallbackを仮定しません。最適計画の適用には理由と明示確認が必要、設定宣言だけを変更。基準画面で旧→新の予算・payload差分を確認。
6. 適用後に素材・同時保持・対応format、作者申告コスト、配布範囲を3レビュー。**汎用recipe.json** と完全証跡JSONをダウンロード。実際のエンジンへの変換/importer設定操作は行いません。独立Python検証は元の適用案と現設定の両方を再計算。編集するとstale、元の同一内容に戻れば既存hashが再結合。
7. 保存・復元で完全モデルJSON編集（素材やシーン/機種の追加削除）、重複key拒否、バックアップ、直前版、監査を確認。新しい構造は参照関係ごと一括JSON編集で検証。作成済み素材の内容・設定、シーン、機種、コスト、候補の許可は構造別UIでも編集可能。

## 技術の要点

- 素材IDは作者が同一データとして指定した同時保持単位。各sceneと2–3 sceneの明示重なりの参照集合を作り、重複除去。別コピーなら別IDを指定。場面遷移を自動推定しない。
- 各mipは前段幅/高さをfloorで半分、最小1、圧縮ではblock幅/高さでceilしてbyte計算。1×1の末尾も1block。非圧縮は1×1単位。RGBA8/RGB8/R8/RG8、BC1/3/4/5/7、ETC2 RGB/RGBA、ASTC 4×4/6×6/8×8。RGB8は論理3byteでdriver内部変換未考慮。
- 対応formatと素材ごとの許可候補の交差だけを取る。各素材最小byteの選択は全場面で同時に最低payloadになるため、一つでも予算超過なら数理的に不成立。全候補組合せ65,536以下の場合は、残り候補の最低byteと最低コスト・変更数下界で安全に枝刈りし、最小コスト→変更数→素材ID順の候補辞書順を厳密に探索。上限超えはHOLD、最適とは言わない。
- PythonはJSの枝探索を流用せず、独立mip算術・集合構築・全Cartesian候補総当たり。各場面の寄与・下界・全最適候補の決定・適用元receipt/適用先世界・recipe・レビューhashを検証。JS固有カウンタと監査構造/基準差分の完全再構築はJS側が行う。SHAは整合性であって署名や事実の保証ではない。
- 原本全モデル・最適計画の完全receipt・適用先hash・理由・3レビュー・基準版を保持。IndexedDBの単一write transactionでcurrent/previousを保存、prior-hash相違の別タブは上書き拒否。未保存版退避と再読込、明示復旧、メモリfallback。ブラウザデータ消去や容量不足にはバックアップが必要。

## 検証と再現

- Node12本：奇数mip端block、透明/マスク用途、同時保持の共有、下界/計画、非対応候補、HOLD/辞書順、参照拒否、stale/復元、完全recipe改変拒否、日英8画面の仮想DOM・ラベル・出力gate、実測native offsetのJS再計算。
- 独立Python62 packet（INFEASIBLE40/OPTIMAL21/HOLD1、57診断/5レビュー済、122プロファイル、186場面）、現在計画60,475候補、適用元364候補の総当たり、下界、payload、recipe整合済hash書換え拒否。
- 10素材×3候補=59,049通り、3場面、コスト46、9変更、重なり2,983,520B。JS探索2終端・4,601安全枝刈り、独立全候補一致。Node実測13ms解析・13ms packet、31,009B（合成例・速度保証なし）。
- 実Godot 4.8 stable：独自合成18画像、R8/RG8/RGB8/RGBA8（奇数含む）と実S3TC BC1/BC3（2の累乗寸法）、104段mip・72,322byteと実Image offsetがJS/Pythonと一致。実GPUメモリ、画質、BC4/5/7・ETC2・ASTCの実データ確認ではない。docs/evidence/native-payload.json。
- ローカルHTTP16 exact bytes・厳格CSP/Referrer/DNS/Content-Type。上記実Chromium10全ブロック合格：日英・閉塞下界、mip実画面と末尾block・編集拒否/draft保持、共有素材同時保持・重複拒否、機種予算修正・固定条件閉塞・非対応現設定の明示、厳格JSONと明示適用・基準差分、3レビュー・実JSON/recipe出力・独立元案/現案の完全総当たり・整合済改変拒否、stale復元、実IndexedDB/別タブ競合、320/390/768/1440×8画面×2言語の64検証（ルートoverflow非隠蔽、幅一致）と16 accessible name・meterラベル/キーボード表、実browser 59,049候補総当たりproof（コスト46・9変更、2,983,520B、実測10ms分析/10ms packet、31,009B、特定合成例で速度保証なし）。外部試行/送信/page errorすべて0。

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/blocked-packet.json examples/proposed-packet.json examples/reviewed-packet.json
    python3 tools/check_http.py

既に公式Godot実行ファイルが導入済みの場合のみ追加のnative再検証：

    python3 tools/check_native.py --out /tmp/texture-native.json

実ブラウザ（導入済み公式実行ファイル指定）：

    TEXTUREBUDGET_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/texture-budget-acceptance

[公式無料標準CI](.github/workflows/browser-ci.yml)は公開repoのみ Ubuntu24.04、contents:read、20分timeout、cache/artifact/有料runnerなし。完全ZIP SHA・manifest・外部/同梱workflow一致を確認し実行。上記runで実ブラウザ受入合格。

## 制限

静的2D素材の宣言payloadだけ。実画像解析/変換、GPU測定、ゲーム実機解析、driver padding/tiling、mip streaming、メモリの追加copy、framebuffer、実圧縮品質や色空間、実端末format対応、エンジンfallback、実印刷、画像の自動品質評価は対象外。利用者が実機検証・実装要件を必ず別途確認。16素材、6候補/素材、12シーン、16重なり、4機種、2–3シーン/重なり、8192幅/高、65,536候補/機種、監査2000、backup4MiB・packet12MiB。複雑な制約の最適性、任意ゲームの性能改善、需要/新規性は保証しない。合成データのみ。

一次資料・既存との差 (ZIP: TextureBudgetStudio/docs/PRIMARY-SOURCES.md) · アーキテクチャ (ZIP: TextureBudgetStudio/docs/ARCHITECTURE.md) · ブラウザ受入 (ZIP: TextureBudgetStudio/docs/CI-BROWSER-GATE.md) · 設定レシピ (ZIP: TextureBudgetStudio/examples/recipe.json) · 独立Godot証跡 (ZIP: TextureBudgetStudio/docs/evidence/native-payload.json)
