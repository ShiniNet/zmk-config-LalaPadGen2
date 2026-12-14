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

## セントラル側（右手／左手）の切り替え / Switching Central Side

ビルド済みリリース ZIP には、用途に合わせて選べる 2 種類のファームウェアセット（`right_central/`・`left_central/`）を同梱しています。

ご自身のテンプレートリポジトリでビルドする場合、`build.yaml` はデフォルトで **右手セントラル構成**（`lalapadgen2_right_central` + `lalapadgen2_left_peripheral`）のみビルドするよう設定されています。**左手セントラル構成**をビルドしたい場合は、`build.yaml` のコメントアウトを切り替えてください（左手セントラル構成の 2 行のコメントを外し、右手セントラル構成の 2 行をコメントアウト）。

> [!NOTE]
> 右手セントラル ↔ 左手セントラルを切り替える際は、必ず左右両方に `settings_reset.uf2` を書き込んでから新しいファームウェアを書き込んでください。

## リンク / Links

- **ビルド済みファームウェア（Releases）**: https://github.com/ShiniNet/zmk-config-LalaPadGen2/releases
- **ドキュメント・使い方ガイド（LaLaPadGen2）**: https://github.com/ShiniNet/LaLaPadGen2
