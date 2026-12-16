# zmk-config-LalaPadGen2

LaLaPadGen2 用の ZMK ファームウェア設定リポジトリです。

> [!IMPORTANT]
> **ご自身のキーマップ変更・ファームウェアビルドを行う方へ**
> - **Fork（フォーク）ではなく、右上の `Use this template` → `Create a new repository` から自分用のリポジトリを作成してください**（Private リポジトリとしても作成可能です）。
> - **ご自身のキーマップ変更やビルドのために、このリポジトリへ Pull Request を送信する必要はありません。** 作成したご自身のリポジトリの **Actions** タブからビルド成果物をダウンロードしてください。
>
> **Notice for end users**
> - Please use **`Use this template` → `Create a new repository`** (top-right) instead of Forking. Private repositories are supported.
> - You do **NOT** need to open a Pull Request to customize your keymap or build firmware. Download build artifacts from the **Actions** tab of your own repository.

## セントラル側（右手親機／左手親機）の選択 / Selecting Central Side

[Releases](https://github.com/ShiniNet/zmk-config-LalaPadGen2/releases) ページでは、誤書き込み防止のため **右手親機（デフォルト）** と **左手親機（オプション）** を別々の ZIP として配布しています（各 ZIP 直下には左右ファームと `settings_reset.uf2` の 3 ファイルのみ入っています）。ご希望の構成の ZIP だけをダウンロードしてご利用ください。

- **右手親機（デフォルト）**: `firmware_vX.X.X_右手親機（デフォルト）.zip`（`firmware_vX.X.X_right_central.zip`）
- **左手親機（オプション）**: `firmware_vX.X.X_左手親機（オプション）.zip`（`firmware_vX.X.X_left_central.zip`）

ご自身のテンプレートリポジトリでビルドする場合、`build.yaml` はデフォルトで **右手セントラル構成**（`lalapadgen2_right_central` + `lalapadgen2_left_peripheral`）のみビルドするよう設定されています。**左手セントラル構成**をビルドしたい場合は、`build.yaml` のコメントアウトを切り替えてください（左手セントラル構成の 2 行のコメントを外し、右手セントラル構成の 2 行をコメントアウト）。

> [!NOTE]
> 右手親機 ↔ 左手親機を切り替える際は、必ず左右両方に `settings_reset.uf2` を書き込んでから新しい構成のファームウェアを書き込んでください。

## リンク / Links

- **ビルド済みファームウェア（Releases）**: https://github.com/ShiniNet/zmk-config-LalaPadGen2/releases
- **ドキュメント・使い方ガイド（LaLaPadGen2）**: https://github.com/ShiniNet/LaLaPadGen2
