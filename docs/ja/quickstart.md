**[English](../en/quickstart.md)** | [概要に戻る](overview.md)

# クイックスタート — 5 分で AI から最初のコマンドを実行する

このページは、まっさらな状態から AI クライアント経由で UAIP コマンドを実行できるようになるまでの最短ルートをまとめたものです。所要時間はおよそ 5 分です。詳細なインストール手順・トラブルシューティング・クライアント別の設定は [MCP Bridge のドキュメント](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/overview.md) を参照してください。

---

## 必要なもの

- **UE 5.7 / 5.8 / 5.9** のプロジェクト（Windows）
- 以下のいずれかの AI クライアント：**Claude Code** / **Codex CLI** / **Cursor** / **Windsurf** / **GitHub Copilot Chat**（その他 MCP 対応クライアントも可）

---

## 1. プラグインを配置する（30 秒）

### デモ版（無償）

[Releases](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-Document/releases) から最新の `UAIP-Demo-UE<バージョン>-Win64.zip` をダウンロードし、以下のパスに展開してください：

```
<プロジェクト>/Plugins/UnrealAIIntegrationPlatform/
```

### 製品版

製品版は **[Fab で公開中](https://www.fab.com/listings/0eedf909-00ac-4d95-b109-8fda51800fff)** です。Fab からインストールして同じパスに配置してください。

---

## 2. プラグインを有効化する（30 秒）

`.uproject` を UE で開き、**Edit > Plugins** から **UnrealAIIntegrationPlatform** が有効になっていることを確認してください。フォルダを置いただけの場合は、エディタを一度再起動する必要があります。

デモ版を使う場合は、リリース zip 内の `Config/DefaultUAIP.ini` をプロジェクトの `Config/` フォルダにコピーしてください。このファイルは、デモが使う SafetyPolicy のスイッチ（ログのダンプ・キーボード入力・コンテキストメニューの操作・PIE の開始を許可する）を設定し、コンソール変数のコマンド用に `RuntimeCVarRead` を付与します。観測・UI 自動化・PIE 制御（`EditorWidgetInspect`・`EditorUIAutomationControl`・`RuntimePIEControl`）は DefaultAllow なので、記述は不要です。エディタの UI を操作するコマンド（`ClickWidget`・`InputText`・`FillForm` など）は例外で、`EditorUIAutomationExecute` も必要ですが、このファイルは付与していません。使うには `[UAIP.SafetyPolicy]` に `+AllowedCapabilities=EditorUIAutomationExecute` を追加してください。任意の処理の実行を許可することになります。

---

## 3. MCP Bridge をインストールする（1 分）

Bridge は AI クライアントと UE Editor をつなぐ単一の Windows 実行ファイル（`uaip-mcp-bridge.exe`）です。エディタが起動していなければ自動で立ち上げる役割も担います。Python などのランタイムは不要です。**Bridge はプラグイン本体とは別配布** — [Bridge 専用のリポジトリの Releases](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/releases) から zip（UE バージョン非依存の単一 zip）をダウンロードし、sha256 と Attestations を確かめ（[ダウンロードの確認](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/installation.md#ダウンロードの確認)）、作業用のフォルダ（例：`Downloads`）に展開して `install` コマンドを実行してください：

```powershell
cd <展開したフォルダ>
.\uaip-mcp-bridge.exe install --project "<プロジェクト>/<プロジェクト>.uproject"
```

> **Windows が実行ファイルを止めることがあります。** 実行ファイルはコード署名されていません。ブラウザでダウンロードしたファイルには「インターネットから取得した」印が付き、Smart App Control は署名のない実行ファイルを起動ごと拒否することがあります。[ダウンロードの確認](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/installation.md#ダウンロードの確認)と[トラブルシューティング](troubleshooting.md)を参照してください。

> **対応プラットフォーム**：v1.0 は **Windows (Win64) のみ** が対象です。macOS / Linux 対応は将来検討項目です。

`install` は実行ファイルを `<プロジェクト>/Plugins/UAIPMCPBridge/`（UAIP プラグインと同階層）に置き、`config.json` を作り、最後にコピペできる MCP クライアント登録用スニペットを表示します。実行の前に計画を表示して確認を求めます（計画だけ見るなら `--dry-run`）。後で更新するときは、新しい zip を展開して `repair` コマンドを実行します（[更新と修復](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/installation.md#更新と修復)）。

---

## 4. AI クライアントに MCP サーバを登録する（1 分）

`install` が表示したスニペットを、利用する AI クライアントの MCP 設定ファイルに貼り付けます。設定ファイルの正確なパスはクライアントごとに異なるので、[クライアント別の手順](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-MCPBridge/blob/main/docs/ja/installation.md#ステップ-4--ai-クライアントに-mcp-サーバーを登録) を参照してください。形式は次の通り：

```json
{
  "mcpServers": {
    "uaip": {
      "command": "<プロジェクト>/Plugins/UAIPMCPBridge/uaip-mcp-bridge.exe",
      "env": {
        "UAIP_UE_EDITOR_PATH": "<UnrealEditor.exe の絶対パス>",
        "UAIP_UPROJECT_PATH":  "<your.uproject の絶対パス>"
      }
    }
  }
}
```

設定を反映するため、AI クライアントを再起動してください。

> **ヒント**：`install` はプロジェクトのパスを埋めたスニペットを表示します。`install` はプロジェクトの `EngineAssociation` から探したエディタを `config.json` の `editor_path` に書きます。上の `UAIP_UE_EDITOR_PATH` の行は省けます（`config.json` より優先されます）。`install` がエディタを見つけられなかったと表示したときは、この行を残すか `editor_path` を設定してください。

---

## 5. 動作を確認する（30 秒）

AI クライアントで次のように依頼してみてください：

> 「UAIP の HealthCheck を実行して」

エージェントが `uaip_execute(CommandName="UAIP.Core.HealthCheck")` を呼び、次のような結果を返します：

```json
{
  "Success": true,
  "Result": {
    "Status": "OK",
    "UAIPVersion": "1.3.1",
    "EngineVersion": "5.8.0",
    "BuildConfig": "Development"
  }
}
```

エディタは初回呼び出し時に自動で起動します。初回は 30〜60 秒程度かかります。

---

## 動作確認完了。次に何をすればよいですか？

| 目的 | 移動先 |
|---|---|
| UAIP で何ができるかを実例で見たい | [使用例集 / レシピ集](cookbook.md) |
| AI から Editor / PIE をシナリオで動かしたい | [シナリオ実行](scenario.md) |
| 特定のコマンドを調べたい | [コマンドリファレンス](commands.md) |
| MCP 以外（HTTP / WebSocket / CLI）を使いたい（製品版） | [接続方法](connections.md) |
| 編集系の Capability を有効化する前に安全モデルを理解しておきたい | [Safety & Capabilities](safety.md) |
| うまく動かない、エラーが出る | [トラブルシューティング](troubleshooting.md) |

---

> **デモ版と製品版**：デモ版は MCP 接続・観測・PIE 制御・シナリオ実行・UI 自動化・アサーションが利用可能で、AI エージェントをレビューやテストのワークフローに組み込むのに十分な機能をそろえています。Editor 編集（Blueprint・Level・アセットなど）・Runtime ワールド編集（Spawn・GAS・Input など）・HTTP / WebSocket / CLI トランスポート・Python スクリプト実行が必要なら、[デモ版ガイド](demo.md) を参照のうえ製品版（[Fab で公開中](https://www.fab.com/listings/0eedf909-00ac-4d95-b109-8fda51800fff)）もご検討ください。
