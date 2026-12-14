**[English](../../en/clients/codex.md)** | [接続方法に戻る](../connections.md#mcp-bridge)

# OpenAI Codex CLI

[Codex CLI](https://github.com/openai/codex) は OpenAI が提供する公式の AI コーディング CLI です。MCP サーバの登録は `~/.codex/config.toml`（JSON ではなく TOML）で行います。

---

## 設定ファイル位置

| スコープ | パス |
|---|---|
| ユーザー全体 | `~/.codex/config.toml` |

Codex は同じ `mcp_servers` ブロックをすべてのプロジェクトに適用します。プロジェクトごとに別の Bridge を登録したい場合は、サーバキーを区別してください（例：`uaip-GameA`・`uaip-GameB`）。

---

## 設定

`install` が出力した JSON スニペットを TOML に書き換えます：

```toml
[mcp_servers.uaip-MyGame]
command = "E:/MyProjects/MyGame/Plugins/UAIPMCPBridge/uaip-mcp-bridge.exe"

[mcp_servers.uaip-MyGame.env]
UAIP_UE_EDITOR_PATH = "E:/Epic Games/UE_5.8/Engine/Binaries/Win64/UnrealEditor.exe"
UAIP_UPROJECT_PATH  = "E:/MyProjects/MyGame/MyGame.uproject"
```

> **注意**：Codex は TOML を使い、セクション見出しは `[mcp_servers.<サーバキー>]` です。Claude / Cursor / Windsurf の `"mcpServers"` JSON オブジェクトとも、GitHub Copilot の `"servers"` JSON オブジェクトとも形式が異なります。他クライアントのスニペットをそのまま流用しないでください。

- `uaip-MyGame` は自分のサーバキーに置き換えてください
- パスは絶対パスを、フォワードスラッシュ区切りで書いてください（Windows でも TOML 文字列ではフォワードスラッシュを受け付けます）
- `command` は Bridge の実行ファイルそのものです。Python などのランタイムは要りません。`install` はプロジェクトの `EngineAssociation` からエディタを探して `config.json` の `editor_path` に書くので、スニペットの `UAIP_UE_EDITOR_PATH`（`config.json` より優先されます）は省けます。`install` がエディタを見つけられなかったと表示したときは、これを足すか `editor_path` を設定してください（ゲストモードでは不要）

保存できたら、Codex CLI を再起動してください。

---

## AI 利用ガイド

利用ガイドはプラグインに同梱されていて、Bridge が `uaip_read_guide` ツールで返します。AI は入口（`Name: "index"`）を読み、タスクに必要なガイドだけを読みます。Bridge 自身の指示にその旨が入っているので、`AGENTS.md` へコピーや貼り付けをする作業はありません。以前の Bridge のために作ったガイドの写し（`Plugins/UAIPMCPBridge/install/guides/`・`usage.md`・`.cursor/uaip/guides/` など）は、もう何も更新せず、`check-guides` も廃止されました。削除して、それらを指す指示も取り除いてください。

---

## 動作確認

1. プロジェクトディレクトリで Codex CLI を再起動する
2. サーバが認識されているか確認する：Codex の MCP 一覧コマンドに `uaip-MyGame` が connected と表示される
3. Codex に「UAIP の HealthCheck を実行して」と依頼する
4. 初回の呼び出しでエディタが起動します（30〜60 秒ほど）。次回以降は高速です

期待されるレスポンス：

```json
{
  "Success": true,
  "Result": {
    "Status": "OK",
    "UAIPVersion": "1.3.1",
    "EngineVersion": "5.8.0"
  }
}
```

---

## トラブルシューティング

| 症状 | 対処 |
|---|---|
| Codex でサーバが Failed と表示される | `<パス>/uaip-mcp-bridge.exe version` を直接実行してみてください。起動しないなら Windows に止められている可能性があります（[トラブルシューティング](../troubleshooting.md)）。起動するなら `command` のパスを確認してください |
| Codex に MCP 関連の機能が出てこない | Codex CLI のバージョンが MCP サーバに対応しているか確認してください（`codex --version`）。古い場合はアップデート |
| Codex 起動時に TOML パースエラー | セクション見出しは `[mcp_servers.<キー>]` と `[mcp_servers.<キー>.env]` の形式が必要です。文字列はダブルクォートで囲んでください |
| エディタが起動しない | `[mcp_servers.<キー>.env]` ブロックの `config.json` の `editor_path`（またはそれより優先される `UAIP_UE_EDITOR_PATH`）と `UAIP_UPROJECT_PATH` を再確認してください |
| Codex が UAIP のガイダンスを無視する | `AGENTS.md` が作業ディレクトリまたは `~/.codex/` に置かれていない可能性があります。Codex が読み取っている場所にあるか確認してください |

完全なエラーコードリファレンスは [トラブルシューティング](../troubleshooting.md) を参照してください。
