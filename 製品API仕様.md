# LiveVR 制御チャンネル API 仕様書

- 作成: 2026-11-06（咲耶の指示による草案）。2026-11-07 に咲耶の確認を経て、リポジトリの `docs/` へ投入した（[Issue #1414](https://github.com/VTuber-Lab-dev/livevr-studio/issues/1414)）
- 現行化: 2026-11-07（[Issue #1574](https://github.com/VTuber-Lab-dev/livevr-studio/issues/1574)）。命令一覧を set／get（および clear）の対応が分かる形へ再整理し、全141件・製品経路の許可範囲・`/status` を現行の実装に合わせた
- 現行化: 2026-11-13（[Issue #2290](https://github.com/VTuber-Lab-dev/livevr-studio/issues/2290)）。命令の総数と内訳の表記を、実装の実数（全175件・製品経路144件・常時拒否31件）に合わせて訂正した。あわせて、命令一覧（§3.2）へ記載の無かった実在命令16件の記載を追加し、§2.3 の列挙を実数に揃えた
- 現行化: 2026-11-14（[Issue #2374](https://github.com/VTuber-Lab-dev/livevr-studio/issues/2374)）。プロファイル切り替え命令 `app.profile.switch`（終了系・製品経路では常時拒否）を追加し、総数を全176件・常時拒否32件に合わせた。あわせて `/status` に `profile` を追加した
- 現行化: 2026-11-15（[Issue #2474](https://github.com/VTuber-Lab-dev/livevr-studio/issues/2474)）。命令の総数と内訳を、[PR #2471](https://github.com/VTuber-Lab-dev/livevr-studio/pull/2471)（[Issue #2466](https://github.com/VTuber-Lab-dev/livevr-studio/issues/2466)、`collab.join_target` の追加）着地時点の実装の実数（全210件・製品経路174件・常時拒否36件）に合わせて訂正した。あわせて、命令一覧（§3.2）へ記載の無かった実在命令34件の記載を追加し、§2.3 のカテゴリ表と常時拒否の列挙を実数に揃え、§3.3 へ `inputGuide` と `factoryResetRestore` を追加した
- 現行化: 2026-11-15（[Issue #2476](https://github.com/VTuber-Lab-dev/livevr-studio/issues/2476)）。§1 の提供条件の文言を、2026-11-14 の決定（外部 API の有効化はコラボ DLC に含める）に合わせて訂正した。あわせて §2.1 の有効化の説明を同じ条件に揃えた
- コード基準: `milestone/v0.0.1` 先端 `bd432709d`（0.0.1.104、[PR #2471](https://github.com/VTuber-Lab-dev/livevr-studio/pull/2471) 着地済み）の実装コード（`LiveVRQaControlProtocol.cs` の `CommandNames` 全210件、`LiveVRQaControlTypes.cs` の `LiveVRControlChannelCommandFilter` ほか）と `tools/qa-control/README.md` から実読した内容
- 正本の分担: 本書は製品 API と QA 制御 API の**全体仕様**を1文書にまとめたものである。個別命令の引数の細部・`/status` の値域と null 条件などの**契約の細部は `tools/qa-control/README.md` が正本**であり、本書と README が食い違う場合は README を正とする（§6 参照）

## 1. 概要

LiveVR Studio は、localhost 上の HTTP で状態の読み取り・名前付き操作・ステージ出力フレームの取得を受け付ける「制御チャンネル」を持つ。もとは QA 制御チャンネル（#904。Unity アプリは背面入力が届かず、実画面確認が最前面＋実ポインタに限られていたことへの置き換え）で、#72 で製品 API として公開できる形に格上げした。

チャンネルは1つのサーバー実装を2つの経路で使い分ける。**経路は混ざらない**: セッションは開始したときの経路を最後まで保つ。

| 経路 | 有効化 | ポート | 認証 | 使える命令 |
|---|---|---|---|---|
| 製品 API（#72） | 設定画面の「外部制御」グループのスイッチ（既定オフ、再起動なしで即時反映）＋コラボ DLC の所有（セッション内で確認、§1） | 固定 **17661** | **トークン必須** | カテゴリ別フラグで許可された174件（§2.3）＋読み取り経路 |
| QA 制御 API（#904） | 起動引数 `-livevrQaControl <ポート>` | 引数で指定（1〜65535） | なし（送信元ガードのみ） | 全210件（§3.2） |

共通事項:

- 待ち受けは **127.0.0.1 のみ**。外部インターフェースでは開かない。
- チャンネルのコードは全ビルドに含まれる。待ち受けるのは上記の明示的な有効化があったときだけ。有効化の条件判定は `LiveVRControlChannelPolicy.ProductRouteAllowed` の1か所に集約されている。製品経路の有効化の条件は設定スイッチとコラボ DLC の所有の両方で、**外部 API の有効化はコラボ DLC に含める**（2026-11-14 決定。当初の「無料で DLC にしない」2026-11-04 決定を上書き）。DLC の所有はセッション内で確認できたものだけを数え、保存された値や仮定は使わない（#536 の扱い）。
- 起動引数がある場合は QA 経路が優先され、そのセッションはトークンなしで動く。設定スイッチで止まるのは製品セッションだけ。
- Unity エディタでは製品経路は有効化しない（誤ってポートを掴まないため。QA 経路は引数で使える）。
- 操作は名前付きの命令だけ。任意座標クリックのような汎用自動化は入れていない。
- **命令の基本形は set／get の組**である（2026-11-07 咲耶の指示）。対象ごとに、設定する `*.set`、読み取る get（`settings.get` のような get 系命令、または `GET /status` の対応フィールド）、解除・初期化する `*.clear`／`*.reset` が対になる。本書の命令一覧（§3.2）はこの対応が分かる形で整理してある。
- リクエストボディの上限は 64KB、ヘッダーの上限は 16KB（超過は 400）。
- 各接続は専用スレッドで受け、リクエストはメインスレッドで直列に実行される。メインスレッドの処理待ちが20秒を超えると 504 を返し、そのリクエストは取り消されて後から実行されることはない（#1212）。

### 1.1 経路（ルート）一覧

| 経路 | 用途 | 製品経路 | QA 経路 |
|---|---|---|---|
| `GET /` | チャンネルの情報（版・命令一覧・経路一覧） | 使える（命令一覧は許可リストだけを返す） | 使える（全命令を返す） |
| `GET /status` | 状態 JSON（§3.3） | 使える | 使える |
| `GET /frame.png` | ステージの出力フレームを PNG で返す。**UI は写らない** | 使える | 使える |
| `GET /screen.png` | ウィンドウ全体（**UI を含む**、最後に表示されたフレーム）を PNG で返す | 使える | 使える |
| `POST /command` | 名前付き操作。ボディは `{"command":"...", ...}` の平坦な JSON（値はすべて文字列） | 許可リストのみ | 全命令 |

`GET /` の応答は `{"ok":true,"name":"LiveVR control channel","version":"<アプリ版>","commands":[...],"routes":["GET /","GET /status","GET /frame.png","GET /screen.png","POST /command"]}`。パネル ID の一覧は `GET /status` の `panels` にある。

フレームと画面の使い分け: `/frame.png` はステージ出力のみでモデルや出力映像の確認用。`/screen.png` は UI を含む画面全体で、レイアウトや表示状態の確認用。画面は「最後に表示されたフレーム」を返すため、直前の命令で変えた UI は次のフレームから写る（変更直後は少し待ってから取り直すこと）。

## 2. 製品 API

### 2.1 有効化と接続

- 設定画面の「外部制御」グループで「外部制御を有効にする」をオンにする。既定はオフ。再起動なしで即時に待ち受けが始まる（ただしコラボ DLC の所有がセッション内で確認できている場合に限る。§1）。オフにすると製品セッションの待ち受けだけが止まる。
- 有効化にはコラボDLCの所有が必要です。未所有の間は「外部制御」グループ全体がグレーアウトして操作できず、状態表示にその旨が出ます。所有の確認が取れると操作できるようになります。
- 所有の確認はアプリ起動後に Steam 経由で取れるため、スイッチがオンでも確認が取れるまでは待ち受けは始まりません。確認が取れた時点で自動で始まります。セッションの途中で所有していないことが確定した場合は、製品セッションの待ち受けは止まります（スイッチの設定自体は残ります）。
- 接続先は `http://127.0.0.1:17661/` 固定。設定画面の状態表示にもこの URL が出る。
- 想定クライアントは Stream Deck プラグイン等の外部ツール。許可リスト（§2.3）はカテゴリ別のフラグで決まり、出荷される Stream Deck プラグインが送る命令はその1カテゴリ（プラグイン）として含まれる。

### 2.2 トークン

詳細は §4.1。製品経路では全リクエストにトークンが必須で、無い・一致しない場合は 401。

### 2.3 許可リスト（カテゴリ別フラグ）

製品経路で実行できる命令は、カテゴリ別のフラグで決まる（`LiveVRControlChannelCommandFilter`、#1226）。命令はまずカテゴリに振り分けられ、そのカテゴリのフラグがオフの命令はディスパッチ前に **403** で拒否する。どのカテゴリにも属さない命令（この版が知らない命令を含む）も同様に拒否する（フェイルクローズド）。2026-11-07 の決定で全カテゴリを開けたため、現行では全210命令のうち **174件** が製品経路で実行できる。フラグはフィルタクラス内に集約されたコード上の値で、アプリや設定画面からは変更できない（カテゴリを閉じるにはコードの変更が要る）。`GET /` が返す命令一覧も、製品経路では許可された命令だけになり、フラグに従う。QA 経路はこのフィルタの対象外で、全命令が使える。

| カテゴリ | フラグ | 対象命令 | 初期値 |
|---|---|---|---|
| プラグイン | `AllowPluginCommands` | 出荷される Stream Deck プラグインが送る24件（`hotkey.run` を含む。`syphon.start`／`syphon.stop`、`panel.show`／`panel.close`、`spring.set`、`expression.set`／`expression.clear`、`emergency.hide`、`model.set_hidden`、`model.set`、`background.set`、`pose.set`／`pose.clear`、`calibration.face`／`calibration.body`／`calibration.combined`、`camera.set`、`microphone.set`、`away.set`、`virtualcamera.set`、`gamecapture.set`） | 許可 |
| 設定の読み取り | `AllowSettingsRead` | `settings.list`、`settings.get` | 許可 |
| 設定の書き込み | `AllowSettingsWrite` | `settings.set` | 許可 |
| フレーム・画面の保存 | `AllowCaptureSave` | `frame.save`、`screen.save` | 許可 |
| コラボ操作 | `AllowCollab` | `collab.*`（下記の常時拒否を除く） | 許可 |
| モデルの追加 | `AllowModelAdd` | `model.add`、`model.cancel`、`dance.register`（ダンスの登録） | 許可 |
| モデルの削除 | `AllowModelRemove` | `model.remove`、`model.remove_cancel`、`dance.unregister`（ダンスの登録解除） | 許可 |
| 背景の追加 | `AllowBackgroundAdd` | `background.add`、`background.cancel` | 許可 |
| 背景の削除 | `AllowBackgroundRemove` | `background.remove`、`background.remove_cancel` | 許可 |
| シーン操作 | `AllowScene` | `scene.*`（削除の流れを除く） | 許可 |
| シーンの削除 | `AllowSceneDelete` | `scene.delete`、`scene.delete_confirm`、`scene.delete_cancel` | 許可 |
| プロファイル操作 | `AllowProfile` | `profile.*` | 許可 |
| 姿勢制御 | `AllowPoseControl` | `tracking.pose.face.set`／`tracking.pose.face.get`／`tracking.pose.face.clear`、`tracking.pose.body.set`／`tracking.pose.body.get`／`tracking.pose.body.clear`（#1572。QA の合成注入の製品化で、保持フレーム・検証は `tracking.debug.*` と同一の実体を共用）、および外部入力の各機能の命令（`tracking.input.set`、`vmc.set`、`ifacial.set`、`tdpt.set`、`imu.set`、`glove.set`、`leap.set`、`gaze.configure`／`gaze.submit`／`gaze.clear`、`multicamera.configure`／`multicamera.refresh`／`multicamera.set`／`multicamera.clock`／`multicamera.calibration.start`／`multicamera.calibration.stop`／`multicamera.calibration.solve`。各機能の開始には、自前の機能フラグのゲートも併せて通る必要がある） | 許可 |
| その他の操作 | `AllowOtherOperations` | `framing.*`、`lighting.*`、`attachments.*`、`hotkey.*`／`hotkeys.*`、`custom_expression.*`、`parameter_mapping.*`、`tutorial.*`、`startup.*`、および `background.set_video_limit`、`background.set_playing`、`model.set_favorite`、`model.set_favorites_only`、`colorblend.set`、`help.show`、`help.show_section`、`help.show_terms_article`、`help.search`、`face.reset`、`calibration.hand`、`microphone.vowel_calibrate`、`microphone.vowel_calibrate_sequence`、`microphone.vowel_reset`、`microphone.vowel_cancel`、`microphone.refresh_devices`、`minimap.center`、`stagegizmo.view`、`dance.play`、`dance.stop`、`dance.select`、`dance.set_loop`、`dance.set_music`、`model.move`、`multiangle.set_open`、`multiangle.register`、`multiangle.select`、`inputguide.status` | 許可 |

フラグを持たず、製品経路では常時拒否する命令が **36件** ある。判定は命令名の形と個別の指定で行う（`debug.` で始まる命令、`.debug.` を含む命令、`.test.` を含む命令は、カテゴリ振り分けの前に一律で拒否する）。

- デバッグ・テスト系（28件）: `debug.mark`、`debug.capture`、`tracking.debug.face.set`、`tracking.debug.face.get`、`tracking.debug.face.clear`、`tracking.debug.body.set`、`tracking.debug.body.get`、`tracking.debug.body.clear`、`microphone.debug.synth.set`、`microphone.debug.synth.clear`、`ui.debug.toast.show`、`ui.debug.set_hidden`、`ui.debug.tooltip.hover`、`ui.debug.tooltip.hide`、`gamecapture.debug.inject_failure`、`collab.debug.peer.start`、`collab.debug.peer.stop`、`collab.debug.peer.leave`、`collab.debug.peer.rejoin`、`collab.debug.peer.vanish`、`collab.debug.peer.reoffer`、`collab.debug.peer.set_model`、`collab.debug.peer.voice.set`、`collab.debug.peer.voice_state.set`、`collab.debug.peer.pose.set`、`collab.debug.link.set`、`collab.debug.link.release`、`collab.debug.link.reset`
- 仮想パートナー（2件）: `collab.virtual.show`、`collab.virtual.hide`（QA の試験設備であり、コラボ操作ではない）
- 終了・ライフサイクル系（3件）: `app.quit`、`app.profile.switch`、`app.factory_reset.restore`（再起動を伴う操作は製品 API の対象外）
- 機能フラグ・参加指定（3件）: `inputguide.flag.get`、`inputguide.flag.set`（接続ガイドの内部フラグ `input.guide.enabled` の確認・切替、#2225）、`collab.join_target`（Steam 経由の参加要求について、従ってよい参加対象の指定、#2466）。いずれも検証のための操作であり、製品経路では常時拒否する（ガイドの状態の読み取り `inputguide.status` は製品経路でも使える）

読み取り系の経路（`GET /status`、`GET /frame.png`、`GET /screen.png`）は両経路で使える。ただし製品経路の `GET /status` では、コラボの他人の情報を返さない。参加者・招待・フレンドなどの `id`／`name` を落とし、キック／ブロックの名簿（`kicked`／`blocked`）は丸ごと返さない（自分の `collab.localId`、部屋の状態、参加者の声の状態など、個人を特定しない情報は返す）。QA 経路の `/status` は全項目を返す。

### 2.4 製品経路の利用例

```sh
curl -H "Authorization: Bearer <token>" http://127.0.0.1:17661/status
curl -H "Authorization: Bearer <token>" -X POST http://127.0.0.1:17661/command -d '{"command":"syphon.start"}'
```

## 3. QA 制御 API

### 3.1 起動と接続

- 起動引数 `-livevrQaControl <ポート>` で有効化する。ポート値は必須で、1〜65535。フラグの重複は拒否される（開始せず、Player.log に警告が出る）。
- 例（Mac、設置済みアプリ）: `open -a LiveVRStudio --args -livevrQaControl 17661`
- 開始できると Player.log に `LiveVR control channel: listening on http://127.0.0.1:<ポート>/ (QA route)` と出る。
- QA 経路にトークンは無い。代わりに送信元ガード（§4.2）が両経路共通で効く。
- 試験での標準手順は `tools/qa-control/TEST_METHOD.md` が正本（状態の復元、証跡、初回起動ダイアログの処理を含む）。CLI は `tools/qa-control/qa-control.sh`（環境変数 `LIVEVR_QA_URL` で URL、`LIVEVR_QA_TOKEN` で製品経路のトークンを渡せる）。

### 3.2 命令一覧（全210件）

`POST /command` のボディは `{"command":"<命令名>", ...}` の平坦な JSON で、値はすべて文字列。命令の応答は HTTP 200 ＋ `{"ok":true/false,"command":"<命令名>","panel":<現在のパネルID>, ...状態フィールド}`（失敗時は `"error"` が付く）。状態フィールドは `/status` と同じ形（`ok` と `version` を除く）。

一覧は対象ごとに、**set（設定・実行）／get（読み取り）／clear（解除・戻す）** の対応が分かる形で並べてある。get の列には、その対象の現在値を読む方法（`GET /status` のフィールド、または get 系命令）を書く。校正・招待・保存のような一回きりの実行命令は set の列に「（実行）」と付ける。

#### 出力・接続

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 出力（Syphon／Spout） | `syphon.start` | `/status` の `output` | `syphon.stop` | 引数なし。出力の開始／停止 |
| 仮想カメラ | `virtualcamera.set` | `/status` の `outputs.virtualCamera` | `virtualcamera.set` で `enabled` を `"false"` | `enabled`: 有効／無効 |
| ゲームキャプチャー | `gamecapture.set` | `/status` の `outputs.gameCapture` | `gamecapture.set` で `enabled` を `"false"` | `enabled`: 要求 ON/OFF |
| ゲームキャプチャーの障害注入（QA 経路専用） | `gamecapture.debug.inject_failure`（実行） | `/status` の `outputs.gameCapture` | — | 引数なし。ゲームキャプチャーの合成処理に1回だけ障害が起きるよう予約し、障害の保持と復旧（#534）を実機で再現するための命令。障害の発生と復旧の試行は `/status` の `outputs.gameCapture` で観測できる。ゲームキャプチャーが使えない環境・合成レイヤーの準備ができていない場合は失敗。製品経路では常時拒否（§2.3） |
| フレーム保存 | `frame.save`（実行） | — | — | `path`: アプリのデータフォルダ配下の `Captures` フォルダ内の絶対パス（.png のみ）。出力フレームをアプリ側で PNG 保存する（フォルダは自動作成。Captures の外や .png 以外は 400。#1210） |
| 画面保存 | `screen.save`（実行） | — | — | `path`: 同上。ウィンドウ全体（UI 含む）をアプリ側で PNG 保存する |

#### パネル・ヘルプ

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| パネル | `panel.show` | `/status` の `panel`／`panels` | `panel.close` | `panel.show` は `panel`: パネルID で開く／切り替える。`panel.close` は引数なし |
| ヘルプ | `help.show`（実行） | `/status` の `help` | — | `page`: `index`／`manual`／`licenses`／`terms`／`license`、`key`: 文書キー（`page` が `license` のとき必須。キーは `/status` の `help.licenses[].key`）。`page` が `manual` のときは使い方の領域を先頭（はじめに）で開き、表示中の `page` は `index` になる |
| ヘルプの節 | `help.show_section`（実行） | `/status` の `help` | — | `section`: 節の ID（`intro`／`model`／`tracking`／`lipsync`／`settings`／`background`／`output`／`collab`／`hotkeys`／`appsettings`／`troubleshooting`／`tutorial`／`terms`／`licenses`。一覧は `/status` の `help.sections[]`）。`tutorial` は案内の開始で、表示中の節は変わらない |
| 利用規約の条 | `help.show_terms_article`（実行） | `/status` の `help` | — | `article`: 条の番号（1 始まり。一覧は `/status` の `help.articles[]`）。利用規約を表示し、その条へジャンプする（記事内の「条から探す」ボタンと同じ経路）。直近にジャンプした条は `/status` の `help.article`（利用規約を表示していないときは null、表示中でまだジャンプしていないときは 0） |
| ヘルプの検索 | `help.search`（実行） | `/status` の `help` | — | `query`: 検索語（空文字で検索を解除する。`query` が無い場合は 400）。設定するとヘルプが開き、目次があてはまる節だけに絞り込まれる。検索の対象は見出しと使い方の本文のみ。現在の検索語と絞り込み結果は `/status` の `help.search`／`help.searchMatches` |

#### モデル・表情・ポーズ

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 表示モデル | `model.set` | `/status` の `avatar.model`／`models` | — | `key`: モデルの ID または表示名。切替は非同期で、結果は後続の `/status` で読む |
| モデルの表示 | `model.set_hidden` | `/status` の `avatar.hidden` | `model.set_hidden` で `hidden` を `"false"` | `hidden`: `"true"`／`"false"` |
| モデルの登録 | `model.add`（実行） | `/status` の `models`／`modelDetails` | `model.cancel`（進行中の読込・登録の取消。取り消せる処理が無ければ失敗） | `path`: 絶対パス。VRM は登録、VRChat パッケージは取り込み、`.vrcaster`／`.vrca` は Windows でのみ変換して登録。追加は非同期 |
| モデルの削除 | `model.remove`（実行） | — | `model.remove_cancel`（パネルで開いている削除確認の取りやめ。確認が無ければ失敗） | `key`: モデルの ID または表示名。削除要求と確認を一括で行う。元ファイルと表示中のモデルは残る |
| モデルのお気に入り | `model.set_favorite`（実行） | `/status` の `modelFavorites` | — | `key`: モデルの ID または表示名、`favorite`: `"true"`／`"false"`（真偽でない場合は 400）。パネル各タイルの ★ と同じ保存経路で、状態はライブラリに保存され再起動しても残る（#2265） |
| モデルのお気に入りだけ表示 | `model.set_favorites_only` | `/status` の `modelFavoritesOnly` | `model.set_favorites_only` で `enabled` を `"false"` | `enabled`: `"true"`／`"false"`（必須。真偽でない・欠けている場合は 400）。検索欄の下の「お気に入りだけ表示」チップと同じ操作で、モデル一覧をお気に入りだけに絞る（#2265） |
| モデルの並び替え | `model.move`（実行） | `/status` の `models`（保存順）／`modelDisplayOrder`（表示順） | — | `key`: モデルの ID または表示名、`index`: グループ内の新しい位置（0 始まり）。パネルのカードのドラッグと同じ保存経路で、お気に入りグループの中だけで移動し、グループは跨がない。範囲外の `index` は端に丸める。`index` が整数でない場合は 400（#2362） |
| 表情 | `expression.set` | `/status` の `avatar.expression`／`expressions` | `expression.clear`（通常（normal）へ戻す） | `key`: 表情キー |
| 自作表情 | `custom_expression.save`（保存）、`custom_expression.apply`（適用） | `/status` の `customExpression` | `custom_expression.clear`（解除し、適用前の元の重みへ戻す） | `save` は `name`: 保存名、`w.<キー名>`: `"0"`〜`"1"`（モデルごとに1件。省略したキーは 0 で記録。保存してもライブの重みは変わらない）。`apply` は保存が無ければ失敗 |
| 自作表情のキー | `custom_expression.key.set` | `custom_expression.key.get`（そのキーの現在値と、二値キーかどうかを示す `binary` を応答で返す） | — | `key`: キー名（必須）。`set` は `value`: 0〜1 の数値か、`enabled`: `"true"`／`"false"`（`"true"` は 1、`"false"` は 0 として扱う）のどちらか一方だけを指定する（両方・どちらも無しは 400）。無いキーへの `get` は失敗 |
| 腕ポーズ | `pose.set` | `/status` の `avatar.pose`／`poses` | `pose.clear`（標準へ戻す） | `key`: ポーズ名または表示名。トラッキングが腕を持っている場合は先に手放す。再指定は解除 |
| 緊急非表示 | `emergency.hide`（トグル） | — | `emergency.hide`（トグル） | 引数なし |
| 操作プロファイル | `profile.save`（保存） | `/status` の `operatorProfile.saved` | `profile.restore`（保存した操作設定に戻す。保存済みが無ければ失敗） | 引数なし。保存対象は構図・表情の強さ・キー |
| パラメーターマッピング | `parameter_mapping.set` | `/status` の `parameterMappings`（get 系命令は無い） | `parameter_mapping.remove`（1件削除） | `set` は `input`、`output`、任意で `outputName`／`inputMin`／`inputMax`／`outputMin`／`outputMax`／`limitInput`／`limitOutput`／`invert`／`sensitivity`／`smoothingSeconds`。同じ出力の既存項目は置き換え、最大32件。検証を通らない場合は失敗し、従来のマッピングは変わらない。`remove` は `output`、（`BlendShape` の場合）`outputName` |

#### 背景

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 背景 | `background.set` | `/status` の `background`／`backgrounds` | — | `key`: 背景の ID または表示名、`transparent`、`color`: `#RRGGBB` |
| 背景動画の再生 | `background.set_playing` | `/status` の `background.videoPlaying` | `background.set_playing` で `playing` を `"false"` | `playing`: `"true"`／`"false"`。モデルの設定へ自動保存される |
| 背景動画のサイズ上限 | `background.set_video_limit` | `/status` の `background.videoLimitBytes` | — | `limitMb`: `"1"`〜`"10240"`（D-407）。使用中の動画より小さい上限は拒否される |
| 背景の登録 | `background.add`（実行） | `/status` の `backgrounds` | `background.cancel`（進行中の読込の取消。無ければ失敗） | `path`: 絶対パス |
| 背景の削除 | `background.remove`（実行） | — | `background.remove_cancel`（パネルで開いている削除確認の取りやめ。確認が無ければ失敗） | `key`: 背景の ID または表示名。削除要求と確認を一括で行う |

#### 色馴染ませ・照明

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 色馴染ませ | `colorblend.set` | `/status` の `colorBlend.enabled` | `colorblend.set` で `enabled` を `"false"` | `enabled`: `"true"`／`"false"` |
| 照明 | `lighting.set_enabled`、`lighting.set_type`、`lighting.add`（実行） | `/status` の `lighting` | `lighting.remove`（解除。0灯も可）、`lighting.reset`（1灯・有効・方向ライトの既定値に戻る） | `set_enabled` は `index`: `"0"`〜、`enabled`。`set_type` は `index`、`point`: `"true"`（点光源）／`"false"`（方向ライト）。`add` は最大3灯（それ以上は失敗）。`remove` は `index` |

#### 小物

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 小物の装着 | `attachments.add`（実行） | `/status` の `attachments` | `attachments.remove` | `add` は `path`: 絶対パス（画像。固定先はパネルと同じ Head。追加した小物が選択状態になる。パネルが追加を受け付ける状態でなければ失敗）。`remove` は `key`: 小物の ID または表示名（ファイル名） |
| 小物の選択 | `attachments.select` | `/status` の `selectedAttachment` | — | `key`: 小物の ID または表示名 |
| 小物の配置 | `attachments.set_pose` | `/status` の `attachments[].pose` | — | `key`、`anchor`: `World`／`Head`／`LeftHand`／`RightHand`、`x`／`y`／`z`、`rotationX`／`rotationY`／`rotationZ`（度）、`scale`（正の数）。いずれか1つ以上。数値でない値・0 以下の `scale`・項目なしは 400 |

#### 構図

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 構図 | `framing.set` | `/status` の `framing` | `framing.reset`（ロックされている部分は値を保つ） | `zoom`／`panX`／`panY`／`yaw`／`pitch`／`modelScale`: 数値（いずれか1つ以上）。指定した項目だけを変える。ロックされている項目を含む場合は何も変えずに失敗を返す |
| 構図ロック | `framing.lock.set` | `/status` の `framing` の `cameraLocked`／`moveLocked`／`rotationLocked` | `framing.lock.set` で `enabled` を `"false"` | `lock`: `camera`／`move`／`rotation`、`enabled`: `"true"`／`"false"`。1種類だけ変更する（#1192）。3フィールド以外・空・複数指定・無効値は 400 で全不変 |
| 顔の中央寄せ | `framing.center_face`（実行） | `/status` の `framing` | — | 引数なし。モデルの顔がステージ中央に来るようパンだけを調整する（ズームは変えない。移動ロック中・顔を特定できない場合は失敗） |
| ステージ配置（絶対値、#1700） | `framing.stage.set` | `/status` の `stage` | — | `frameX`／`frameY`／`frameWidth`／`frameHeight`／`modelHeight`／`modelX`／`modelY`: 数値（いずれか1つ以上、単位はメートル）。ステージ（幅 19.2 × 高さ 10.8 m）上の投影枠とモデルの実寸の高さ、モデルの位置（足元点）を絶対値で指定する。枠と位置はステージ内に収まるようクランプされ、幅だけの指定は現在の縦横比で高さを補う。指定は1回の命令でまとめて適用され、一部だけが適用されることはない。枠の変更はカメラロックと移動ロック、`modelHeight` と位置の変更は移動ロックで拒否され、いずれかがロック中なら何も変えずに失敗を返す。項目なし・数値でない値は 400。段階2以降、ライブ経路の正本はこのステージ配置で、従来の `framing`（ズーム／パン／モデルの大きさ）は配置から導出される値として併存する。段階3（#1700）で位置づけを確定した: `framing.set` は互換経路として残し、同じ導出値を指定して配置を書き換える（挙動は変えない）。モデルごとの保存構図（`.camera-presets`）も、カメラ姿勢ではなくこのステージ配置（モデルの位置・高さと投影枠、メートル）で保存する（旧形式は初期化する。シーンからの参照 ID とファイル名は不変） |
| マルチアングル（保存構図8枠） | `multiangle.set_open`、`multiangle.register`（実行）、`multiangle.select`（実行） | `/status` の `multiAngle` | — | 配信用の保存構図8枠（#2355。構図カードと同じ経路）。`set_open` は `open`: `"true"`／`"false"` でプレビュー欄を開閉する（閉じるとプレビュー描画は止まり、出力は現在の画角のまま続く）。`register` は `slot`: 1〜8 で現在の画角をその枠へ登録・上書きする（範囲外は 400。ステージ未準備・保存失敗は失敗を返す）。`select` は `slot`: 1〜8 で登録済み枠の画角へ即時切替する（選択は保存される。未登録の枠・範囲外は失敗し、その場合は画角も戻る） |
| マップの中央寄せ | `minimap.center`（実行） | `/status` の `framing` | — | `x`、`y`: 数値（両方必須）。マップ上の地点が画面中央に来るよう表示位置（パン）を移動する（#1184。ズームは変えない。マップが表示されていない・移動がロックされている場合は失敗。数値でない・欠けている場合は 400） |
| 方向ギズモの視点 | `stagegizmo.view`（実行） | `/status` の `stageGizmo` | `stagegizmo.view` で `facing` を `"front"`（既定の正面へ戻す） | `facing`: `+x`／`-x`／`+y`／`-y`／`+z`／`-z`／`front`。ステージ左上の方向ギズモ（#1702）の円を押すのと同じ視点切替をモニターに対して行う（指定した世界の方向がこちらを向く。`front` はハブと同じで、モニターの視点上書きを解除して既定の正面へ戻す）。配信用カメラ・モデル・保存値は変わらない。ステージ未準備のときは失敗、値が無い・範囲外のときは 400 |

#### 入力（カメラ・マイク・校正・離席）

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| カメラ追跡 | `camera.set` | `/status` の `camera.running`／`camera.state`／`camera.deviceInfo` | `camera.set` で `enabled` を `"false"` | `enabled`。許可まわりの扱いはテスト方法の正本に従う |
| マイク（リップシンク） | `microphone.set` | `/status` の `microphone.running`／`microphone.deviceInfo` | `microphone.set` で `enabled` を `"false"` | `enabled` |
| デバイス一覧 | `microphone.refresh_devices`（実行） | `/status` の `camera.deviceInfo`／`microphone.deviceInfo`（#1193） | — | 引数なし。マイク一覧を再読込する（母音の校正中は失敗）。カメラ・マイクの観測デバイス一覧が更新される |
| 母音の校正 | `microphone.vowel_calibrate`（実行）、`microphone.vowel_calibrate_sequence`（実行） | `/status` の `microphone.vowelCalibration` | `microphone.vowel_cancel`（進行中の校正を取り消し、開始前の設定へ戻す。無ければ失敗）、`microphone.vowel_reset`（校正をリセット。校正中は失敗） | `vowel_calibrate` は `vowel`: `a`／`i`／`u`／`e`／`o`（母音方式でマイクが動いていることが前提）。`vowel_calibrate_sequence` は順番校正（あ→お） |
| 校正 | `calibration.face`（実行）、`calibration.body`（実行）、`calibration.combined`（実行）、`calibration.hand`（実行） | `/status` の `calibration` | — | `face` は顔の校正を開始、`body` は体の校正をその場で実行、`combined` は一括校正（顔→体の順）、`hand` は手のキャリブレーション（前提を満たさない場合は失敗） |
| 顔の動き | — | `/status` の `face` | `face.reset`（可動域・なめらかさ・喪失復帰時間・最低信頼度だけを初期値に戻す） | 引数なし |
| 離席 | `away.set` | `/status` の `away.active` | `away.set` で `enabled` を `"false"` | `enabled`。入力の一時停止の開始／復帰 |
| 揺れもの | `spring.set` | `/status` の `spring.enabled` | `spring.set` で `enabled` を `"false"` | `enabled` |

#### 外部入力

外部入力の各機能の命令。いずれもカテゴリは姿勢制御（§2.3）で、そのうえで各機能の内部フラグ（ゲート）が有効なときだけ開始できる。フラグの切替は QA 経路の `settings.set` でのみ可能で、製品経路からは 403。ゲート無効時の開始は `feature_disabled` で拒否される（停止は常に可）。各機能のカードは外部入力の画面に常時表示される。

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 入力ルーティング（部位別の割当） | `tracking.input.set` | `/status` の `inputRouting` | `tracking.input.set` で `provider` を `default`（その部位の既定経路へ戻す） | `part`: `face`／`head`／`upper_body`／`lower_body`／`left_hand`／`right_hand`、`provider`: `default` またはその部位へ登録済みの入力 ID。未登録・別部位の入力は保存せず拒否する。機器の起動命令ではない。内部フラグ `tracking.input.routing.enabled`（既定は無効、#2224）のゲートが無効なときは両経路とも `feature_disabled` |
| VMC 受信 | `vmc.set` | `/status` の `vmc` | `vmc.set` で `enabled` を `"false"` | `enabled`、`bindAddress`、`senderAddress`、`port`。OSC（VMC 形式）の明示受信の開始／停止。受信開始だけでは部位の選択は変わらず、使う部位は `tracking.input.set` で `provider` に `vmc` を指定する。内部フラグ `input.vmc.enabled`（既定は無効、#2309）のゲートが無効なときは開始を `feature_disabled` で拒否 |
| iFacialMocap 受信 | `ifacial.set` | `/status` の `ifacial` | `ifacial.set` で `enabled` を `"false"` | `enabled`、`bindAddress`、`senderAddress`、`port`。内部フラグ `input.ifacial.enabled`（既定は無効、#2009）のゲートが無効なときは開始を `feature_disabled` で拒否 |
| TDPT 受け口 | `tdpt.set` | `/status` の `tdpt` | `tdpt.set` で `enabled` を `"false"` | `enabled`、`bindAddress`、`senderAddress`、`port`。内部フラグ `input.tdpt.enabled`（既定は無効、#2027）のゲートが無効なときは開始を `feature_disabled` で拒否 |
| IMU トラッカー入力 | `imu.set` | `/status` の `imu` | `imu.set` で `enabled` を `"false"` | `enabled`、`bindAddress`、`senderAddress`、`port`。VMC 形式（OSC/UDP）の骨とルートだけを受ける。骨回転の解釈切替は設定 `input.imu.normalized_bones`（QA 経路のみ読み書き可）。内部フラグ `input.imu.enabled`（既定は無効、#2010）のゲートが無効なときは開始を拒否 |
| データグローブ | `glove.set` | `/status` の `glove` | `glove.set` で `enabled` を `"false"` | `enabled`、`bindAddress`、`senderAddress`、`port`。内部フラグ `input.glove.enabled`（既定は無効、#2028）のゲートが無効なときは開始を `feature_disabled` で拒否 |
| Leap Motion | `leap.set` | `/status` の `leap` | `leap.set` で `enabled` を `"false"` | `enabled`。内部フラグ `input.leap.enabled`（既定は無効、#2025）のゲートが無効なときは開始を `feature_disabled` で拒否（SDK ランタイムが無い環境では、開始しても状態は `sdk_unavailable` になる） |
| 外部視線 | `gaze.configure`、`gaze.submit` | `/status` の `gaze` | `gaze.clear`（現在の入力だけ解除。設定の有効状態は維持）、`gaze.configure` で `enabled` を `"false"`（停止） | `configure` は `enabled`、`maximumAge`、`maximumYaw`、`maximumPitch`。`submit` は `valid`、`x`／`y`／`z`（`valid` が `"false"` で現在の視線を解除）。内部スイッチ `input.external_gaze.enabled`（既定は無効、#2026）のゲートが開いている間だけ有効化できる |
| 複数カメラ | `multicamera.configure`、`multicamera.set`、`multicamera.clock`、`multicamera.calibration.start`（実行）、`multicamera.calibration.solve`（実行） | `/status` の `multiCamera` | `multicamera.set` で `enabled` を `"false"`（停止）、`multicamera.calibration.stop`（撮影の終了） | 1台から8台までの複数カメラ（#1247）。`multicamera.refresh` は機器一覧の再列挙（開始しない）。`configure` は `profile`（設定 JSON。停止中に検証・保存・読戻しを行う）。`set` は `source` と `enabled` で設定済みスロットの開始／停止。`clock` は `source`、`session`、`referenceSample`、`referenceCapture`、`secondsPerTick` で、現在の取得セッションへ測定済みの時計対応を設定する。校正は ChArUco ボード方式で、`calibration.start` は `mode`: `all`（全台）／`single`（1台だけ再校正。`source` が要る）／`check`（ずれチェック）、`calibration.stop` で撮影を終え（`check` ではこの時点でずれ判定を確定する）、`calibration.solve` で校正を計算して設定へ保存する。内部キー `tracking.multicamera.enabled`（既定は無効）のゲートが無効なときは `configure` と `set` の開始を `feature_disabled` で拒否 |
| 接続ガイドと受信診断 | `inputguide.status`（状態の読み取り） | 応答自体が状態（入力ソースごとの `observed`／`diagnosis`／`detail`／`steps`）。`/status` の `inputGuide` にも同じ snapshot の要約が出る | — | 接続ガイドと受信診断（#2225）の状態を、UI・製品 API と同じ観測で返す。製品経路でも使える（カテゴリはその他の操作）。ガイドの状態は常時返す |
| 接続ガイドのフラグ（QA 経路専用） | `inputguide.flag.set` | `inputguide.flag.get`（内部フラグ `input.guide.enabled` の現在値を応答で返す） | — | `flag.set` は `value`: `"true"`／`"false"`（必須。無い場合は 400）。フラグ自体の確認・切替であり、製品経路では常時拒否（§2.3） |

#### シーン

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| シーン | `scene.set`、`scene.save`（保存）、`scene.rename`（名前変更） | `/status` の `scene`／`scenes`／`sceneOps` | `scene.reset`（既定シーンへリセット）、`scene.cancel`（進行中の処理の取消。無ければ失敗） | `set` は `key`: シーンの ID または名前（復元は非同期。復元中やダイアログ表示中などでは失敗）。`save` は `name`: シーン名。`rename` は `key`: シーンの ID または名前、`name`: 新しい名前（ID は変わらない。既定シーンは変更できない） |
| シーンの削除 | `scene.delete`（確認を開く） | `/status` の `sceneOps.removalPending` | `scene.delete_confirm`（確定）、`scene.delete_cancel`（取りやめ。いずれも確認が無ければ失敗） | `key`: シーンの ID または名前。既定シーンは削除できない |

#### ホットキー

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| ホットキー全体 | `hotkeys.set_enabled` | `/status` の `hotkeys.enabled` | `hotkeys.set_enabled` で `enabled` を `"false"` | 現在のモデルの操作プロファイルへ保存される |
| グローバルホットキー | `hotkeys.set_global_enabled` | `/status` の `hotkeys.globalEnabled` | `hotkeys.set_global_enabled` で `enabled` を `"false"` | 全モデル共通の設定へ保存される |
| 行の割り当て | `hotkey.assign`、`hotkey.set_enabled` | `/status` の `hotkeys.fixed`／`hotkeys.extra` | `hotkey.assign` で `key` を `None`（解除） | `assign` は `scope`: `fixed`／`extra`、`index`: 行番号、`key`: キー名（対応しないキーや重複するキーは拒否され、元の割り当ては変わらない）。`set_enabled` は `scope`、`index`、`enabled` |
| 追加行 | `hotkey.add`（実行） | `/status` の `hotkeys.extra` | `hotkey.remove`（追加行を削除。固定行は削除できない）、`hotkey.add_cancel`（追加ダイアログを閉じる。開いていなければ失敗） | `add` は `kind`: `expression`／`model`／`action`／`custom`／`background`／`scene`／`lock`／`screen`／`input`／`adjust`／`output`／`prop`／`view`（`background` 以降は #1970 で追加。`background` の対象は `@transparent`／`@next`／`@prev`／`@video` か背景 ID、`scene` は `@next`／`@prev` かシーン ID、`lock` は `move`／`rotation`／`camera`、`screen` は `ui` かパネル ID、`input` は `camera`／`microphone`／`away`。`adjust` は `calibrate-all`／`face-reset`／`center-face`／`spring`／`color-blend`／`zoom-in`／`zoom-out`／`size-up`／`size-down`／`expression-up`／`expression-down`（表情の強さを0.1刻みで上下。0〜1で止まる）、`output` は `output`／`virtual-camera`／`game-capture`／`logo`／`background-sound`／`collab-mute`、`prop` は `@next`／`@prev` か小物 ID、`view` は `front`／`back`／`right`／`left`／`top`／`bottom`／`reset`／`gizmo`。`input` には `mirror`／`pose-clear`／`pose:ポーズ名` も加わる。割り当てたキーを押すたびに切り替える）、`target`: 対象（追加ダイアログがその種別で提示する対象だけを受け付ける）、`label`: 任意。`remove` は `index` |
| 操作の実行（#1970） | `hotkey.run`（実行） | `/status` の `hotkeys.actions`（実行できる操作の一覧: `kind`／`target`／`label`。ロック・入力・出力など切り替え系の操作には、いま入っているかを示す `on`（真偽値）が付く。Stream Deck の「操作を実行」ボタンはこれで点灯する） | — | `kind` と `target`: ホットキーの追加ダイアログが提示する操作（`hotkey.add` の `kind` のうち `expression`／`model`／`custom` を除く）。ホットキーを押したときと同じ関数を実行する。切り替え系の操作は、実行するたびに入／切が入れ替わる。一覧に無い対象は `ok:false`。確認画面や追加ダイアログが開いているときも `ok:false`。Stream Deck の「操作を実行」ボタンが送る |

#### 起動・チュートリアル

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 初回起動ダイアログ | `startup.set_theme`（回答）、`startup.answer_tutorial`（回答） | `/status` の `startup` | — | `set_theme` は `theme`: `"light"`／`"night"`（#969。ダイアログが出ているときだけ成功。選ぶと即時適用＋保存され、チュートリアル確認ダイアログへ進む）。`answer_tutorial` は `start`: `"true"`／`"false"`（どちらの回答でも保存され、次回以降は聞かれない） |
| 復元監査（旧・回復入口） | `startup.recovery_skip`、`startup.recovery_retry`、`startup.recovery_reselect`（いずれも実行） | `/status` の `recovery` | — | #1650 で起動画面の回復入口（#23）を廃止。復元失敗時はダイアログを出さず、失敗した復元をその起動では破棄してモデル未選択で通常起動する（成功時は従来どおり自動復元）。そのため回復操作は常に対象なしで失敗し、`recovery` は監査結果の読み取り専用になった |
| チュートリアル | `tutorial.start`（実行） | `/status` の `tutorial` | `tutorial.abort`（中断。進捗は保存され、後から再開できる） | `start` は `restart`: `"true"`／`"false"`（省略時は `"false"`）。進行は `tutorial.back`（最初のステップでは失敗）、`tutorial.skip`（最終ステップでは進捗を保ったまま終了）、`tutorial.confirm`（「表示を確認しました」） |

#### 設定

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 設定値 | `settings.set` | `settings.get`、`settings.list`（カタログ） | —（既定値への初期化は設定画面側の操作であり、命令は無い） | 詳細は §3.4。`set` は `key` と `value`（文字列）を受け、実効値を `value` で返す。`get` は `key` の現在値を返す。`list` は `scope`（任意）でカタログを返す |

#### ダンス

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| ダンスの再生 | `dance.play`（実行）、`dance.select` | `/status` の `dance` | `dance.stop`（停止） | `play` は `id`（任意。省略時は選択中を再生し、再生中は停止するトグル）。`select` は `id`（必須）でダンスを選ぶ。内部フラグ `dance.enabled`（#1999）のゲートが無効なときは、どの経路からも再生を開始できず `feature_disabled` を返す。フラグの切替は QA 経路の `settings.set` でのみ可能で、製品経路からの `settings.set` はこのキーだけ 403 で拒否する（ダンス機能自体の命令は、ゲート有効時に製品経路でも使える） |
| ダンスの登録 | `dance.register`（実行） | `/status` の `dance`（`entries`: 同梱サンプルと利用者登録の一覧） | `dance.unregister`（登録解除。利用者登録分のみ） | `register` は `path`（必須。.vrma のみ）、`name`（任意）。`unregister` は `id`（必須）。カテゴリはモデルの追加・削除（§2.3） |
| ダンスの設定 | `dance.set_loop`、`dance.set_music` | `/status` の `dance` | `dance.set_music` で `path` を空文字（音楽の解除） | `set_loop` は `value`（必須）でループ再生の入／切。`set_music` は `path`（必須）で音楽ファイルを指定する |

#### コラボ

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| Steam 接続・部屋 | `collab.connect`（実行）、`collab.host`（実行） | `/status` の `collab.steam`／`collab.room`／`collab.host` | `collab.leave`（部屋から退出） | `host` は既に部屋がある場合は失敗 |
| 招待 | `collab.invite`（実行） | `/status` の `collab.invites`／`collab.friends` | `collab.invite.cancel`（出している招待の取消） | `invite` は `id`: フレンドの Steam ID または表示名。`cancel` は `id`: Steam ID |
| 招待への応答 | `collab.invite.accept`（実行）、`collab.invite.decline`（実行） | `/status` の `collab.invites`／`collab.invitePopupVisible` | — | `id`（任意）: Steam ID。無ければ一番古い招待が対象。`invitePopupVisible` は招待ポップアップ（画面下部中央の参加／辞退バー、#2095）の表示中かどうか |
| 参加対象の指定（QA 経路専用） | `collab.join_target` | `/status` の `collab.joinTarget`／`collab.refusedSteamJoins` | `collab.join_target` で `id` を省略・空（指定の解除） | `id`（任意）: Steam ID。Steam 経由で届く参加要求（Steam クライアントの「参加」や参加リンクで発生し、アプリへ自動で届くもの）について、従ってよい相手を指定する（#2466）。QA 経路で駆動される実体は参加要求を既定では全て拒否し、指定した相手からのものだけを受け付ける（参加要求は Steam アカウント単位で届くため、指定しないと同じアカウントで動く別実体のセッションへ参加してしまう）。そのため、実2拠点の参加確認では参加側の実体へ事前に相手の Steam ID を指定しておく。検証側が自ら命じる参加（`collab.invite.accept`）はこの指定の対象外で、従来どおり行える。`id` が Steam ID として解釈できない場合は失敗し、指定は変わらない。製品経路では常時拒否（§2.3） |
| 参加者管理 | `collab.kick`（実行）、`collab.block`（実行） | `/status` の `collab.participants`／`collab.kicked`／`collab.blocked` | `collab.unblock`（ブロック解除）、`collab.allow_rejoin`（蹴った相手の再参加許可） | `id`: Steam ID。`kick` はホストで参加中のみ・自分は蹴れない。`block` はブロックして部屋から外す（自分はブロックできない） |
| 相手の配置 | `collab.placement.set` | `/status` の `collab.participants[].placement` | `collab.placement.reset`（位置 0／拡大率 1／回転 0 へ戻す）、`collab.placement.reset_row`（全員をいまの並び方で整える）、`collab.formation.set`（並び方の切替 #2121）、`collab.placement_link.set`（部屋主の位置連動スイッチ #2121） | `set` は `id`: Steam ID、`x`／`y`／`z`／`scale`／`rotation`: 小数（文字列、いずれか1つ以上。指定した項目だけが上書きされる。解釈できない値・非有限値・項目なしは 400）。`reset_row` は #1106（参加順に左右交互のスロットへ置き直し、相手の大きさは1・向きは正面へ。自モデルは動かさない）。`formation.set` は `mode`: `default`／`close`／`v`（それ以外と項目なしは 400）。`placement_link.set` は `enabled`: `true`／`false`（それ以外は 400。部屋主の画面でのみ有効で、ゲストでは `ok:false`） |
| 参加者バー（#2115） | `collab.bar.center`（実行）、`collab.bar.lock`、`collab.bar.lockall`、`collab.bar.display`、`collab.bar.formation`、`collab.bar.positionlink`、`collab.bar.reorder` | `/status` の `collab.bar` | `collab.bar.resetformation`（実行。並びを初期値に戻す） | 画面の参加者バーと同じ操作経路。`center` は `index`: バーの並び順（0から）で、その参加者が中央に来るよう表示を移す（バーが出ていない・移動ロック中は失敗）。`lock` は `index` と `on`: `"true"`／`"false"` でその参加者の個別ロック、`lockall` は `on` で全員のロックをまとめて切り替える。`display` は `mode`: `identity`（識別表示）／`thumbnail`（サムネイル表示）。`formation` は `mode`: `normal`（通常）／`close`（密着）／`v`（V）。`positionlink` は `on` で位置連動の切り替え（部屋主だけが変更できる）。`index`・`on`・`mode` が無い、または値が違う場合は 400。`reorder` は `from`／`to`（整数、0から）でその2人の立ち位置だけを入れ替える（バーのドラッグ＆ドロップと同じ操作。入れ替わるのは立ち位置だけで、参加順の番号と識別色はその人に固定のまま。バーが出ていないとき・どちらかがロック中・位置を連動中は失敗を返し、項目なし・数値でない場合は 400。#2363） |
| 相手の声 | `collab.voice.set` | `/status` の `collab.participants[].voice` | — | `id`: Steam ID、`muted`: `"true"`／`"false"`、`volume`: `"0"`〜`"200"` の整数（いずれか1つ以上。どちらも無い場合と範囲外は 400） |
| 自分の声の試し聞き | `collab.voice.set_monitor` | `/status` の `collab.voiceMonitor` | `collab.voice.set_monitor` で `enabled` を `"false"` | `enabled`。揮発性の値 |
| 相手の声の出力先 | `collab.voice.output.set` | `/status` の `collab.voiceOutput`／`collab.voiceOutput.devices` | `collab.voice.output.set` で `id` を空文字（選択解除）、`collab.voice.output.refresh`（一覧の更新） | `id`: 出力機器の endpoint ID（#547。Windows の受信音声のみ対象で、他 OS では未対応として従来の既定出力を維持する。使えない機器は失敗し、別機器や既定出力へ自動では切り替えない）。`refresh` は再生を開始せず、失敗状態は自動解除しない |
| 確認ダイアログ | `collab.dialog.answer`（実行） | `/status` の `collab.dialog` | — | `choice`: `"primary"`／`"secondary"`。それ以外の値は 400 |
| モデル転送 | — | `/status` の `collab.transfer` | `collab.transfer.cancel`（進行中の転送の取消。転送が無い場合は失敗） | 引数なし |
| フレンド一覧 | `collab.friends.refresh`（実行）、`collab.friends.tab`、`collab.friends.search`、`collab.friends.filter`、`collab.friends.others`、`collab.friends.window` | `/status` の `collab.friendList`／`collab.friends` | `collab.friends.search` で `query` を空（検索解除）、`collab.friends.filter` で `filter` を `"all"`（全チップ解除） | `refresh` は Steam 未接続では失敗。`tab` は `tab`: `"invite"`／`"favorites"`／`"history"`／`"blocked"`。`filter` は `filter`: `"all"`／`"favorites"`／`"playing"`／`"online"`／`"history"`、`enabled`（複数チップは AND）。`others` は `expanded`: `"true"`／`"false"`。`window` は `open`（true/false）でフレンド一覧ウィンドウ（#2064）の開閉を設定する（状態は `collab.friendList.windowOpen`） |
| お気に入り | `collab.favorite.set` | `/status` の `collab.friends` | `collab.favorite.set` で `enabled` を `"false"` | `id`: Steam ID、`enabled` |
| 履歴からの再招待 | `collab.history.invite`（実行） | — | — | `index`: 履歴の位置（0＝最新）の整数。そのセッションの相手全員へ招待を送る |

#### コラボ試験・デバッグ（QA 経路専用）

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 仮想の相手 | `collab.virtual.show`（実行） | `/status` の `collab.virtual` | `collab.virtual.hide`（表示していないときは失敗） | `route`: `"fetch"`／`"kept"`、`policy`: `"file"`／`"memory"`（省略時は `"file"`）、`model`: モデルの ID または表示名（省略時は表示中のモデル）。#1100 の解析用（プロセス内にもう1組のコラボセッションを立て、製品と同じ経路を通して表示する。`policy` が `memory` のモデルは保持しないため常に新規転送になり、`route=kept` との組み合わせは 400。実セッション接続中は受け付けない） |
| 仮想ピア | `collab.debug.peer.start`（実行） | `/status` の `collab.debug` | `collab.debug.peer.stop`（仮想ピアと部屋を終了） | `start` は `model`: モデルの ID または表示名（省略時は転送専用のダミーバイト列）、`fetch`: `"true"` でピアが自分のモデルも取りに来る（#1166。Steam 接続済み・部屋が無いときだけ）。進行系: `collab.debug.peer.leave`（退出、Bye 経路）、`collab.debug.peer.rejoin`（新しいセッションで再参加）、`collab.debug.peer.vanish`（Bye なしで消失、ネットワーク切断相当）、`collab.debug.peer.reoffer`（同じモデルを再提示）、`collab.debug.peer.set_model`（`model` でピアのモデルを差し替え） |
| 仮想ピアの合成音声 | `collab.debug.peer.voice.set` | `/status` の `collab.debug.voice` | `collab.debug.peer.voice.set` で `enabled` を `"false"` | `enabled`: `"true"`／`"false"`（必須）、`source`: `sine`／`noise`、`level`: 0〜1（省略時は現在値のまま）。#1473。製品の符号化器でテスト信号を送るため、受信側は実相手の声と同じ経路で処理する |
| 仮想ピアの声の状態 | `collab.debug.peer.voice_state.set` | `/status` の `collab.debug.peerVoiceState` | — | `state`: `on`／`muted`／`no_mic`／`off`（必須。それ以外・欠けている場合は 400）。仮想ピアが名乗る声の状態を切り替え、相手の声の状態に応じた表示や扱いの確認に使う（#1473）。`peer`: 任意（`1`／`2`、または仮想ピアの ID・名前。省略時は既定のピア）。仮想ピアが動いていないときは失敗 |
| 仮想ピアの姿勢 | `collab.debug.peer.pose.set` | `/status` の `collab.debug.pose` | `collab.debug.peer.pose.set` で `enabled` を `"false"` | `enabled`: `"true"`／`"false"`（必須）、`yaw`: -180〜180、`weight`: 0〜1（どちらも任意で、省略時は現在値のまま。範囲外は 400）。仮想ピアから姿勢を送り、動く相手がいる状態を再現する（#1473）。`peer`: 任意（同上）。仮想ピアが動いていないときは失敗 |
| 仮想リンクの障害 | `collab.debug.link.set` | `/status` の `collab.debug.link` | `collab.debug.link.release`（保留中のパケットをすべて流す）、`collab.debug.link.reset`（無障害に戻し、カウンタとキューを消す） | `drop`: 次に落とす reliable パケット数、`refuse`: 次に失敗させる reliable 送信数、`corrupt`: `"next"`、`delayMs`: 全パケットの遅延（ミリ秒）、`hold`: `"true"`／`"false"`、`budget`: ピアからのモデルチャンクを通すバイト数（`-1` で無制限）。複数指定可。drop と refuse は reliable 送信だけが対象 |
| 証跡採取 | `debug.mark`（実行）、`debug.capture`（実行） | —（`capture` の応答がフォルダの `path` と内訳を返す） | — | `mark` は `label`: 任意（#1167。Player.log の現在位置を記録し、`[CollabDiag]` のマーカー行をログ自体へ書く）。`capture` は `label`: 任意、`dir`: 基底フォルダの絶対パス（任意）、`minutes`: `"1"`〜`"1440"`／`seconds`: `"1"`〜`"86400"`（どちらか一方だけ）、`since`: `"marker"`／`"window"`（任意）。証跡一式（`status.json`、`frame.png`、`screen.png`、`collab-log.txt`、`meta.json`）を時刻つきフォルダへ採取する。読み取り専用で、セッション・設定の状態は変えない |

#### 姿勢制御（製品命令、#1572）

AI（外部プログラム）が自分のアバターの姿勢を制御するための製品命令。QA の合成注入（`tracking.debug.face.*`／`tracking.debug.body.*`）の製品化で、保持フレーム・検証・適用経路は debug 側と同一の実体を共用する。製品経路ではカテゴリ「姿勢制御」（`AllowPoseControl`、§2.3）の下で実行でき、QA 経路からも使える。制御中は保持フレームが毎フレーム再送され、ライブトラッキングより優先される（カメラ等のライブ入力自体は止まらない）。解放は clear のみで、タイムアウトによる自動解放はない。状態は `/status` の `synthetic` でも読める。

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 顔の姿勢（頭の向き・瞬き・口） | `tracking.pose.face.set` | `tracking.pose.face.get`（保持フレーム全値）／`/status` の `synthetic.face` | `tracking.pose.face.clear`（未設定の場合は失敗） | 引数は `tracking.debug.face.set` と同一。`hasFace`: `\"true\"`／`\"false\"`、`confidence`: 0〜1、`yaw`／`pitch`／`roll`: -1〜1、`blinkLeft`／`blinkRight`／`mouthOpen`: 0〜1、`x`: -1〜1（すべて任意。省略した項目は現在の保持値を引き継ぎ、初回は顔あり・confidence 1・他は 0 が既定）。設定したフレームは保持され、毎フレーム実カメラと同じライブ経路へ再送される。範囲外・形式不正は 400 で、保持値は変わらない |
| 体・腕・手の姿勢 | `tracking.pose.body.set` | `tracking.pose.body.get`（保持フレーム全値）／`/status` の `synthetic.body`（要約） | `tracking.pose.body.clear`（未設定の場合は失敗） | 引数は `tracking.debug.body.set` と同一。`hasBody`: `\"true\"`／`\"false\"`、`aspect`: 0.05〜20、`world`: ワールドランドマーク33点×3座標（-10〜10）をカンマ区切りで並べた99個の数値、`image`: 正規化ランドマーク33点×3座標（-2〜2）の99個、`visibility`: 33個（0〜1）、`presence`: 6個（0〜1。関節順は 12,14,16,11,13,15）、`handsRan`: `\"true\"`／`\"false\"`、`handLeftImage`／`handRightImage`: 手21点×3座標（-2〜2）の63個、`handLeftWorld`／`handRightWorld`: 手21点×3座標（-10〜10）の63個、`handLeftFound`／`handRightFound`: `\"true\"`／`\"false\"`（すべて任意。省略した項目は現在の保持値を引き継ぐ）。初回（体あり）には `world` と `image` が必要。`visibility` の初回既定は全点 1、`presence` は省略時に該当関節の `visibility` で補う。手は image と world の両方が揃い、かつ found が真のときだけ検出されたものとして流れる（ランドマークを渡した回で found を省略すると真になる）。保持フレームは実カメラの推論結果と同じ受け渡し口から同じ適用経路（点フィルタ・解決・平滑化・所有権の排他切替を含む）へ再送される。個数不一致・範囲外・形式不正は 400 で、保持値は変わらない |

#### 合成注入・一時表示（QA 経路専用、#1490）

実入力が無い環境でも最終描画まで確認できるよう、入力を合成して注入する命令群と、一時表示要素を実際に表示・観測する命令群。いずれもデバッグ系のため、製品経路では常時拒否（§2.3）。

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| 顔トラッキング入力の合成注入 | `tracking.debug.face.set` | `tracking.debug.face.get`（保持フレーム全値）／`/status` の `synthetic.face` | `tracking.debug.face.clear`（未設定の場合は失敗） | `hasFace`: `"true"`／`"false"`、`confidence`: 0〜1、`yaw`／`pitch`／`roll`: -1〜1、`blinkLeft`／`blinkRight`／`mouthOpen`: 0〜1、`x`: -1〜1（すべて任意。省略した項目は現在の保持値を引き継ぎ、初回は顔あり・confidence 1・他は 0 が既定）。設定したフレームは保持され、毎フレーム実カメラと同じライブ経路へ再送されるため、カメラ許可や実カメラが無い環境でも瞬き・口・頭の向きの最終描画まで確認できる。カメラ入力自体は止まらないが、注入中は注入側が高頻度で上書きするため優先される。範囲外・形式不正は 400 |
| マイク入力の合成注入 | `microphone.debug.synth.set` | `/status` の `synthetic.microphone` | `microphone.debug.synth.clear`（未設定の場合は失敗） | `level`: 0〜1（ピーク振幅）、`frequency`: 20〜20000（Hz）。どちらも任意で、省略時は現在値（初回は level 0.5・440Hz）。正弦波をリップシンクの外部入力経路へ継続投入し、口パクの包絡・母音判定・状態表示を実マイクなしで確認できる。注入中は実マイクの口への反映は止まる |
| トースト表示 | `ui.debug.toast.show`（実行） | `/status` の `synthetic.toastVisible`／`synthetic.toastText` | —（表示は時間経過で消える） | `text`: 任意（512文字まで。省略時は QA 確認用の定型文）。トーストを実際に表示する |
| UI 全体の表示 | `ui.debug.set_hidden` | `/status` の `uiHidden`、`synthetic.showUiVisible`（復帰ボタンのアイドル表示） | `ui.debug.set_hidden` で `hidden` を `"false"` | `hidden`: `"true"`／`"false"`（必須）。UI 全体の非表示／再表示をアプリ自身の経路で切り替える。ダイアログ表示中などアプリが切り替えを拒否した場合は失敗する |
| ツールチップ表示 | `ui.debug.tooltip.hover`（実行） | `/status` の `synthetic.tooltipVisible`／`synthetic.tooltipText` | `ui.debug.tooltip.hide`（実行） | `hover` は `name`: 要素名（必須。256文字以内）。指定した要素にホバーした状態を合成し、そのツールチップを実際に表示する（要素が見つからなければ失敗）。表示中のツールチップは、対象の文言が変われば追随して表示し直す（#2268）。`hide` は引数なしでツールチップを隠す |
| 体・腕・手の姿勢の合成注入 | `tracking.debug.body.set` | `tracking.debug.body.get`（保持フレーム全値）／`/status` の `synthetic.body`（要約） | `tracking.debug.body.clear`（未設定の場合は失敗） | [Issue #1573](https://github.com/VTuber-Lab-dev/livevr-studio/issues/1573) で実装済み。姿勢推定（MediaPipe）の推論結果に相当する値を、実入力と同じライブ経路（対応付け・平滑化・所有権の排他切替を含む）へ合成注入する。引数は製品命令 `tracking.pose.body.set` と同一（「姿勢制御（製品命令、#1572）」の節を参照） |

#### アプリ

| 対象 | set（設定・実行） | get（読み取り） | clear（解除・戻す） | 引数と内容 |
|---|---|---|---|---|
| アプリ終了 | `app.quit`（実行） | — | — | 引数なし。応答 `{"ok":true}` が返った後に、通常の終了経路で終了する（強制終了ではない）。製品経路では常時拒否（§2.3、#1386） |
| プロファイル切り替え | `app.profile.switch`（実行） | `/status` の `profile` | — | `profile`: `"normal"`／`"verification"`（必須、#2374）。指定したプロファイルで再起動する（子プロセスが起動し、応答が返った後に現在のプロセスが通常の終了経路で終了する。子は親の終了を待ってから起動処理に入る）。現在のプロファイルと同じ指定は失敗する。検証用への切り替え先は通常プロファイルの隣の固定フォルダ（`LiveVRStudio-verification`）。引き継がれる起動引数は QA 制御ポートだけ。製品経路では常時拒否（終了系、§2.3） |
| 初期化前に戻す | `app.factory_reset.restore`（実行） | `/status` の `factoryResetRestore` | — | 引数なし。最新の完了済み退避（工場出荷時初期化の前に残したもの）へ戻すよう予約し、再起動して起動時にその退避を適用する（適用前に、現在の全対象ファイルが新しい退避として残る。#2437）。戻せる退避が無ければ失敗。製品経路では常時拒否（終了・ライフサイクル系、§2.3） |

### 3.3 `/status` の形式

`GET /status` は `{"ok":true,"version":"<アプリ版>", ...}` の JSON を返す。主なトップレベルフィールド:

| フィールド | 内容 |
|---|---|
| `panel`／`panels` | 現在のパネル ID／パネル ID の一覧 |
| `output` | 出力（Syphon/Spout）の種別・状態・最終エラー（従来形式） |
| `outputs.virtualCamera` | 仮想カメラの状態（`state`: `disabled`／`not-connected`／`starting`／`active`／`failed`／`unavailable`、`enabled`: 有効化スイッチ、`failureReason`: 失敗時の理由＝バックエンドの利用者向け文言。失敗していない間は空） |
| `outputs.gameCapture` | ゲームキャプチャーの要求状態（`requested`）と実際に構成済みか（`active`）、合成レイヤーの故障を保持しているか（`fault`、#534 段階A）と自動復旧の試行回数（`recoveryAttempts`）、復旧が尽きて出力が停止したままか（`faultExhausted`、#534 段階B） |
| `camera` | `running`（追跡が動いているか）、`state`（UI のステータス表示と同じ CameraTrackingStatus の算出結果。`stopped`／`connected`／`receiving-face`／`receiving-no-face`／`stale`／`analysis-error`／`sample-rejected`／`no-frames` のいずれか。#1747）、`deviceInfo`（最後に観測したデバイス一覧の snapshot。#1193） |
| `microphone` | `running`、`vowelCalibration`（校正中の母音・順番校正の進行・校正済みフラグ5件）、`deviceInfo`（#1193）、`detail`（実マイクの詳細: `freshness`＝PCMの鮮度 `waiting`／`fresh`／`stalled`／`rebaseline`／`invalid`、`sampleRate`／`channels`＝録音フォーマット、`inputRms`、`mouthOpen`、`mode`＝`vowels`／`volume`、`source`＝`camera`／`volume`／`mixed`、`status`＝fallback理由を含むリップシンク状態、`vowels`＝母音5値と `valid`。読み取りでは機器を開始しない。#16） |
| `away` | `active`: 離席（入力の一時停止）中かどうか |
| `framing` | 構図の現在値（`zoom`／`panX`／`panY`／`yaw`／`pitch`／`modelScale`）と各ロック（`cameraLocked`／`moveLocked`／`rotationLocked`）。ステージ未準備の間は `null` |
| `stage` | ステージ配置の絶対値（#1700 段階1）。`hasPlacement`（配置が定まっているか）、`modelX`／`modelY`（モデルの足元位置、メートル）、`modelHeight`（モデルの実寸の高さ、メートル）、`frameX`／`frameY`／`frameWidth`／`frameHeight`（投影枠、メートル）。配置が読み取れない間は `null` |
| `stageGizmo` | モニター左上のXYZ方向ギズモ（#1702）。`visible`（画面に出ているか）。表示中のときだけ `x`／`y`／`z` が付く（世界座標の各軸の画面方向を [右, 上, 奥行き] で表したもの。ギズモが実際に描いた値そのもの）。非表示のときは `visible` のみ。表示／非表示は設定キー `global.ui.axis_gizmo`（既定は表示） |
| `tutorial` | チュートリアルの状態（`active`、`step`、`stepIndex`、`chapter`、`totalSteps`、`finished`） |
| `startup` | 起動メニューの記録（`dialog`: `"theme"`／`"tutorial"`／`"none"`、`panel`: 起動時に開かれた初期パネル、`readFailed`: 前回までの記録の読み取りに失敗したか）。`isolation` は QA 隔離（`-livevrLibraryEvidence`）の要求・有効状態（#1982） |
| `profile` | 現在のプロファイル（#2374）。`kind`: `"normal"`／`"verification"`、`name`: 検証用のときの隔離ルートのフォルダ名（通常は `null`）、`root`: 有効な隔離ルート（通常は `null`）、`canSwitch`: この環境でプロファイル切り替えの再起動を提示できるか、`accentVerification`: 検証用プロファイルの警告アクセント（見た目）が UI に適用されているか。`kind`／`name` はデバッグ表示と設定のデバッグ欄に出るのと同じ値 |
| `recovery` | 起動時の復元監査（#23、#1650 で読み取り専用化）の結果（`active`: 常に `false`、`outcome`: `none`／`restored`／`discarded`、`failures`: 失敗した対象 `model`／`background`／`settings` と理由 `unreadable`／`missing` の組） |
| `inputGuide` | 接続ガイドと受信診断の状態（#2225）。`enabled` と、入力ソースごとの `sources[]`（`source`／`diagnosis`）。状態は常時含める（QA・製品の両経路で同じ形） |
| `factoryResetRestore` | 工場出荷時初期化の退避と復元の状態（#2437）。戻せる最新の完了済み退避の有無と、その範囲・完了時刻 |
| `colorBlend` | `enabled`: 色馴染ませの ON/OFF（設定が無い間は `null`）、`useInput`: 背景連動の ON/OFF（設定が無い間は `null`）、`paletteEnabled`: 固定色パレットを操作できるか（背景連動中・編集不可・設定が無い間は `false`、ホスト未接続の間は `null`。#2397） |
| `lighting` | 適用中の照明（`count`: 0〜3、`lights[]`: `index`／`enabled`／`point`）。未準備の間は `null` |
| `spring` | `enabled`: 揺れもの ON/OFF（モデル未表示なら `null`） |
| `background` | 適用中の背景（`mode`: `transparent`／`color`／`image`／`video`／`none`、`active`、`key`、`label`、`color`、`videoLimitBytes`、`videoPlaying`） |
| `backgrounds` | 登録済み背景メディアの一覧（`key`／`label`／`kind`） |
| `face` | 目・口の IN／OUT 範囲（`leftEye`／`rightEye`／`mouth`、各 `inMin`／`inMax`／`outMin`／`outMax`）。モデル未表示なら `face` 自体が `null` |
| `avatar` | `hidden`（モデルが非表示か）、`expression`（有効な表情の添字・キー・表示名）、`model`（表示中モデル）、`pose`（選択中の腕ポーズ） |
| `expressions`／`models`／`poses` | 現在のモデルが使える表情／登録モデル／ポーズプリセットの一覧（各 `key`／`label`） |
| `modelDetails` | 登録モデルの詳細（`key`／`path`＝実ファイルのパス／`lastUsed`＝最終使用日時（UTC、ISO 8601）／`version`＝VRM メタのバージョン／`authors`＝VRM メタの作者） |
| `modelFavorites` | 登録モデルのお気に入り状態（真偽値の配列。`models` と同じ順序で、`modelFavorites[i]` が `models[i]` のお気に入り。#2265） |
| `calibration` | `face`（顔の校正の実行状態）、`combined`（一括校正で体の分が残っているか） |
| `scene`／`scenes` | 適用中のシーン／保存済みシーンの一覧（各 `key`／`label`） |
| `sceneOps` | シーン操作の状態（`busy`、`canEdit`、`removalPending`） |
| `savedView` | 構図の自動保存の状態ラベルの文言（`status`） |
| `operatorProfile` | `saved`: 操作プロファイルがこのモデルに保存済みか |
| `dialogs` | パネル側で開いているダイアログの有無（`modelRemoval`、`backgroundRemoval`、`hotkeyAdd`） |
| `attachments`／`selectedAttachment` | 装着中の小物の一覧（`key`／`label`／`kind`／`pose`）／パネルで選択中の小物の ID |
| `help` | ヘルプの表示ページ（`page`）、表示中の節（`section`、閉じているときは null）、表示中の個別ライセンス文書（`license`）、文書の一覧（`licenses[]`: `key`／`label`）、節の一覧（`sections[]`: `key`／`label`）、検索語（`search`、閉じているときは null）、絞り込み結果の節の一覧（`searchMatches[]`: 節の ID） |
| `hotkeys` | `enabled`（モデルごとの操作プロファイル）、`globalEnabled`（全モデル共通）、固定行 `fixed[]` と追加行 `extra[]`（各 `index`／`key`／`enabled` 等） |
| `customExpression` | 自作表情の状態（`canEdit`、`saved`、`savedName`、`active`、`status`、`keys`、`binaryKeys`、`weights`） |
| `parameterMappings` | 現在のモデルのパラメーターマッピング（最大32件） |
| `collab` | コラボの状態一式（`steam`、`localId`、`room`、`host`、`following`、`formation`／`placementLink`（並び方と位置連動 #2121）、`invite`、`invites`、`invitePopupVisible`（#2095）、`friends`、`invitees`、`participants`（各 `model`／`voice`／`placement`／`health`＝生存確認 #874／`modelDiagnostic`＝読取り診断 #1194）、`kicked`、`blocked`、`dialog`、`transfer`（`active`、`rerequests`、`stalls`、`details` #1194）、`roomLifetimeRemainingSeconds`（部屋の上限までの残り秒数 #2052）、`voiceMonitor`、`voiceOutput`、`test`、`virtual`、`debug`、`friendList`、`joinTarget`（`collab.join_target` で指定した参加対象の Steam ID。指定が無ければ null、製品経路では常に null。#2466）、`refusedSteamJoins`（参加ガードが拒否した Steam 経由の参加要求の件数、累計）） |
| `synthetic` | QA の合成入力と一時表示要素の状態（#1490）。`face` は保持中の合成顔フレーム（未注入なら `null`）、`microphone` は保持中の合成マイク信号（`level`／`frequency`、未注入なら `null`）、`toastVisible`／`toastText` はトーストの表示状態と現在の文言、`showUiVisible` は UI 復帰ボタンがアイドル表示中かどうか。合成入力に対応しない対象では `synthetic` 自体が `null` |
| `uiHidden` | UI 全体が非表示かどうか（`ui.debug.set_hidden` の状態） |
| `settings` | `revision`（API の `settings.set` が成功した回数）、`modelDiagnostics`（モデル設定の読取り診断 snapshot。#1198、未対応なら `null`） |
| `graphics` | `deviceName`／`deviceType`: 使用中 GPU 名と描画 API の読取り値（未取得は `null`。#91） |
| `watermark` | `visible`: 透かしの表示状態（判定できない間は `null`） |

フィールドの値域・null 条件の詳細は `tools/qa-control/README.md` の「`/status` の形式」が正本。

### 3.4 設定 API の詳細

`settings.list`／`settings.get`／`settings.set` で、画面の設定項目をキーで読み書きする。キーの定義（型・範囲・選択肢・既定値）の正本はアプリ側の設定カタログ（`LiveVRSettingsCatalog`）であり、`settings.list` がそのまま返す。

- キーは `<スコープ>.<名前>` の形。スコープは `global`（アプリ全体）、`model`（表示中モデル）、`mic`（マイク）、`partner`（コラボ相手。相手の値はカタログ化せず専用命令で扱うため、`settings.list` で指定すると恒常的に 0 件を返す）。
- すべての値は文字列でやり取りする。真偽値は `"true"`／`"false"` のみ。数値は InvariantCulture 形式（小数点は `.`）。応答側の数値は小数6桁までに整形して返す。文字列は長さ512文字以内で、NUL 文字は使えない（違反は 400）。
- **クランプする項目**（カタログで clamp とされた項目）は、範囲外の値を受け取ると最も近い境界値へ丸めて成功する。**クランプしない項目**は、範囲外の値・型に合わない値を **400** で拒否する。
- 未知キーは **200 で `ok:false`**。対象側の都合による拒否（モデル未表示時の `model.*` 等）も同じく 200 で `ok:false`。判定の順序は「未知キー（200）→ 値の正規化（400）→ 対象側の検証・拒否（200）」。
- `settings.set` の応答の `value` は要求された文字列ではなく**実効値**（クランプや継承の解決を済ませた値）。成功した `settings.set` は `/status` の `settings.revision` を 1 つ進める。
- `model.*` はモデル表示中のみ読み書きできる。`settings.list` の応答には表示中モデルの ID が `modelId` として入る（未表示時は `null`）。
- ログレベルの読み書きも設定 API 経由（`global.log.level`、#1196）。

## 4. 認証とセキュリティ

### 4.1 トークン（製品経路）

- 形式: 32バイトを CSPRNG で生成し、小文字 hex で表した **64文字**。
- 発行: 製品経路を有効化すると自動で発行される（有効なトークンが保存されていれば作り直さない）。設定画面の「外部制御」グループに「APIトークン」として表示される（未発行時は「未発行」）。画面には既定でマスク表示され、平文は利用者が明示的に表示したときだけ出る（設定画面が配信・録画・スクショに写るため、#1232）。
- 渡し方: `Authorization: Bearer <token>` ヘッダー、または `X-LiveVR-Token: <token>` ヘッダー（ヘッダー名は大文字小文字を区別しない）。
- 検証: サーバーはリクエストごとに保存値を読む。**再発行**（設定画面の「トークンを再発行する」）で置き換えた時点で、旧トークンは即時に無効になる。比較は先頭一致で打ち切らない方式。トークンが無い・一致しない場合は **401**。保存済みトークンが無い場合も何も通さない（フェイルクローズド）。
- **寿命**: トークンは再発行の操作をしない限り残り続ける。**設定初期化でも完全初期化でも消えない**（2026-11-06 決定。初期化の保存対象としてコードに明記され、検査で固定されている）。外部制御の有効化スイッチも同様に両方の初期化で保持される。有効化自体が不要になったら、利用者が設定でオフにするか、トークンを再発行する。

### 4.2 送信元ガード（両経路共通、#1211）

- 全リクエストで `Host` ヘッダーが loopback（`127.0.0.1`／`localhost`／`[::1]`、ポート付き可）であることを必須とし、`Origin` ヘッダーがある場合は loopback の http(s) オリジンだけを通す。外れたら **403**。`Host` を送らないリクエストも拒否する（フェイルクローズド）。
- 目的: QA 経路はトークンが無いため、閲覧中の Web ページからのプリフライトなし POST や DNS リバインディングでアプリを操作されないための守り。curl やプラグイン等の通常クライアントは loopback の Host を送り Origin を送らないため影響はない。

### 4.3 経路の分離とその他の境界

- セッションは開始した経路を保つ。QA 経路（起動引数）のセッション中に設定スイッチを切り替えても、経路も認証要否も変わらない。設定スイッチで止まるのは製品セッションだけ。
- 製品経路の命令フィルタ（§2.3）はディスパッチ前に効く。許可リストの判定は命令名だけに依存し、引数の内容では広がらない。
- パスを取る命令の保存先制限（#1210）: `frame.save`／`screen.save` はアプリのデータフォルダ配下の `Captures` フォルダ内の `.png` のみ（外は 400）。UNC パスを通す命令の残件は [Issue #1210](https://github.com/VTuber-Lab-dev/livevr-studio/issues/1210) で追跡中（`model.add`、`background.add`、`attachments.add`、`debug.capture` の4命令。本書のコード基準時点では未修正）。
- 製品経路の `GET /status` の返却範囲は #1226 の決定で絞り込み済みである（§2.3: コラボの他人の `id`／`name` と `kicked`／`blocked` 名簿を返さない。`modelDetails[].path` やフレンド一覧の扱いは決定どおり現行のまま）。

## 5. エラー

### 5.1 応答の作法

- 命令（`POST /command`）の結果は、成功・失敗とも原則 **HTTP 200** ＋ JSON で返す。成功は `{"ok":true,"command":..., ...状態}`、命令側の失敗（前提を満たさない等）は `{"ok":false,"command":...,"error":"<理由>", ...状態}`。
- 形式・経路・認証などの層のエラーは HTTP ステータスコードで返し、本体は `{"ok":false,"error":"<理由>"}` の形。
- 不明な命令名は 400（`不明な命令です: <命令名>`）。

### 5.2 ステータスコード一覧

| コード | 意味 | 発生条件 |
|---|---|---|
| 200 | 正常（命令の成否は本体の `ok` で表す） | 経路が処理できた場合すべて |
| 400 | 形式不正 | JSON でない・平坦でないボディ、`command` が無い、値の形式・範囲違反（命令ごとの検証）、ボディ 64KB・ヘッダー 16KB の超過、不明な命令名、製品経路以外での保存先制限違反（#1210）等 |
| 401 | 認証失敗 | 製品経路でトークンが無い・一致しない（保存済みトークンが無い場合を含む） |
| 403 | 拒否 | 送信元ガード（Host／Origin）違反（両経路）、製品経路で許可リスト外の命令 |
| 404 | 無い経路 | 定義されていないパスへのリクエスト |
| 405 | メソッド違い | `GET` だけの経路への POST、`POST /command` への GET 等 |
| 500 | フレーム取得の失敗／実行時例外 | `/frame.png`・`/screen.png` の取得失敗、メインスレッド実行中の例外（理由は本体の `error` に入る） |
| 503 | アプリ未準備 | アプリの操作対象（アプリシェル）がまだ準備できていない |
| 504 | 処理の時間切れ | メインスレッドの処理待ちが20秒を超えた（#1212）。そのリクエストは取り消され、後から実行されることはない |

### 5.3 設定 API のエラー

§3.4 のとおり。未知キーと対象側の拒否は 200 で `ok:false`、値の正規化に失敗した場合だけ 400。成功時の応答 `value` は実効値。

## 6. 正本の分担・未確認・申し送り

- **正本の役割分担（2026-11-07、#1574 で確定）**: 本書は製品 API と QA 制御 API の全体仕様をまとめた `docs/` 側の仕様書である。個別命令の引数の細部、`/status` の値域・null 条件など**契約の細部は `tools/qa-control/README.md` が正本**であり、本書と README が食い違う場合は **README を正とする**。試験の進め方の正本は `tools/qa-control/TEST_METHOD.md` であり、API 契約は繰り返さない分担になっている。
- **重複・不整合の棚卸し（2026-11-07 時点）**:
  - `docs/specs/livevr-feature-list-20261106.md` §8 は機能一覧としての要約であり、件数（「命令は130件（2026-11-06 時点）」等）は時点スナップショットである。本書・README と食い違う場合は本書・README が正。
  - 草案作成時に記録した README との差異3件（`minimap.center` の欠落、`GET /` のパネル一覧の記述、エラー一覧の 504）は、2026-11-07 の投入 PR（#1414）で README 側を実装に合わせて修正し、解消済み。
  - 本書の旧版（コード基準 `0b751522`）にあった自己矛盾（§3.2 の `frame.save` を「製品経路では使えない」としていた点）は、#1226 の決定・#1467 の実装どおり `AllowCaptureSave` で許可される形に本現行化で直した。
- **申し送り**:
  - 体・腕・手の姿勢合成注入（#1573、実装中）が着地したら、§3.2「合成注入・一時表示」の「実装中」の行を確定した命令名・引数で書き換える。
  - トラッキングビューアの状態（`trackingViewer`）を `/status` へ出す変更（[PR #1569](https://github.com/VTuber-Lab-dev/livevr-studio/pull/1569)、未マージ）が着地したら、§3.3 へ追記する。
  - 本書はコード基準（冒頭に記載の時点）の内容である。命令の追加・変更が着地したら、本書と README の両方を同じ PR で追随させること。
