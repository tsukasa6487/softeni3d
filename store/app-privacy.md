# App Privacy の回答

- 状態: 実装とSDKソースを照合して採用した回答。ASC画面への登録・公開は別途確認する。
- 最終更新: 2026-12-05



対象はPostHog・Sentryを含み、以下と一致するマニフェストを持つproductionビルド。Appleの定義では、端末外へ送ってリクエスト処理を超えて保持する情報を収集と扱う。
端末内の戦術・下書き・StoreKitの権利キャッシュだけを根拠に「購入履歴を収集」とは回答しない。

|データ|申告|利用目的|ユーザーへの関連付け|追跡|
|---|---|---|---|---|
|識別子 / デバイスID|匿名のアプリ内IDを送るため申告|アナリティクス・アプリの機能|あり（同じインストールの情報を結ぶID）|なし|
|使用状況 / 製品の操作|仕様の操作イベントを申告|アナリティクス|IDと一緒に送る場合はあり|なし|
|購入 / 購入履歴|購入・復元イベントを送るため申告|アナリティクス|IDと一緒に送る場合はあり|なし|
|診断 / クラッシュデータ・その他の診断|Sentryのエラー・クラッシュとネイティブ診断を申告|アプリの機能|あり（Sentry CocoaのインストールIDに関連付く）|なし|
|診断 / パフォーマンスデータ|性能計測は無効化。申告対象外|—|—|—|
|ユーザーコンテンツ / カスタマーサポート（1.2.0から）|利用者が明示的に送る要望・不具合の文章。版・ビルド番号・日時を添える|アプリの機能|なし（匿名ID・インストールID等を付けない）|なし|
|その他のユーザーコンテンツ|戦術名・メモ・座標は送信しない|—|—|—|
|その他のデータ / その他のデータタイプ（1.3.0から）|初回の案内で選ぶ立場（指導者・選手・そのほか）|アナリティクス|あり（匿名IDと一緒に送る）|なし|
|連絡先・位置・広告ID|収集しない設定。位置権限・広告IDは使わずIPはサービス側で保存しない|—|—|—|

「匿名」であるだけでは「ユーザーに関連付けなし」と断定しない。SDKが付ける識別子、デバイス情報、IPの保持を確認し、不要なものを落とす。
診断にIDやユーザーコンテンツが紛れないようにする。ファイル受信と要望窓口までの実装は17イベント。要望送信にはPostHogイベントを追加しない。1.1.0では `step_list_opened`（開いた場所: panel/preview）と `step_changed`（fix/delete/placement）を追加し、`step_added` に `hand`（fore/back）・`inserted`（true）を追加した。いずれも固定値による操作情報で、製品の操作・アナリティクスに含まれる。データの種類・関連付け・追跡・利用目的は上表から変わらない。App Store Connect の「Appのプライバシー」の回答は変更しない。
1.2.0の受信ファイル対応で `file_opened`（成功した閲覧のみ、属性なし）と、`tactic_imported.source`（`list`／`opened`）を追加する。ファイル名・URL・中身は送らず、見るだけでは読み込みとして数えない。既存の「製品の操作」の範囲で、データの種類・目的・関連付け・追跡は変わらないため、この変更でASC回答やマニフェストの項目は増えない。

App Privacy とプライバシーマニフェストは別々に確認する。

根拠: [Apple App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/)（2026-10-24確認、識別子・関連付け・購入履歴・診断の定義）。作者からの判断委任に基づき、実装に合わせて回答を確定。実機で送信停止・再起動の動作を確認する。

SDK根拠: [Sentry Cocoa 8.58.0 SentryClient.m](https://github.com/getsentry/sentry-cocoa/blob/8.58.0/Sources/Sentry/SentryClient.m) の `setUserIdIfNoUserSet:` が、user未設定のイベントにインストールIDを設定する。JavaScriptエラーはアプリのsanitizeErrorでuserを除去するが、ネイティブ診断も収集するため、診断の関連付けを「あり」として申告する。Device IDの利用目的にはアプリの機能も含める。

## 1.2.0 の審査前に行うASCの変更

- 今回の内部TestFlight配布では、App Store Connectの「Appのプライバシー」は変更しない（2026-11-08 作者指示）。公開中の版は要望窓口の文章をまだ集めない。
- 1.2.0を審査へ提出する前に「ユーザコンテンツ／カスタマーサポート」を追加する。ユーザーに関連付けない、トラッキングに使わない、目的は「アプリの機能」。
- 要望はSDKを起動せず、計測をオフにしていても本人が「送る」を押した1件だけを送る。文章以外はrelease（版・ビルド番号）、environment、日時と、通信に必要な封筒情報だけ。封筒のevent_idは1件ごとのUUIDで利用者や端末を関連付けない。
- マニフェストの `NSPrivacyCollectedDataTypeCustomerSupport` は関連付けfalse、追跡false、目的AppFunctionality。

## 1.3.0 の審査前に行うASCの変更

- 初回の案内で選ぶ立場（`onboarding_answered` の `role`: `coach`／`player`／`other`）は、操作ではなく本人の立場を表すので、「その他のデータ／その他のデータタイプ」として申告する。ユーザーに関連付けあり（匿名IDと一緒に送る）、トラッキングに使わない、目的は「アナリティクス」（2026-12-01 作者承認）。
- マニフェストに `NSPrivacyCollectedDataTypeOtherDataTypes` を、関連付けtrue、追跡false、目的Analyticsで加える。
- ほかに足すイベント（`lines_set`、`onboarding_shown`、`onboarding_closed`、`sample_finished`、`placement_confirmed`、`review_requested`）は固定値による操作情報で、既存の「製品の操作」の範囲。線の形や座標は送らない。評価の依頼は OS の画面で、アプリは評価の内容も画面が出たかも受け取らない。

## 1.4.0 で足す計測

- 足すイベント（`tactic_played`、`player_view_started`、`tactic_duplicated`、`create_left`、`purchase_sheet_closed`、`purchase_failed`、`grid_changed`）は、固定値による操作情報で、既存の「製品の操作」の範囲。`purchase_sheet_closed` の `purchased`／`restored` と `purchase_failed` は、既存の「購入履歴」の範囲。
- すべてのイベントに付ける `app_version` は、アプリのバージョン（数字とドット、ビルド番号なし）で、同じ匿名IDの操作イベントの属性。新しいデータの種類ではない。
- `purchase_sheet_shown` の `reason` から `features` を取り除く。データの種類は変わらない。
- データの種類・関連付け・追跡・利用目的は上表から変わらない。App Store Connect の「Appのプライバシー」の回答とプライバシーマニフェストは変更しない。
