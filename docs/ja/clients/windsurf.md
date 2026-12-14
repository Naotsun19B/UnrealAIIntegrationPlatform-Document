**[English](../../en/clients/windsurf.md)** | [接続方法に戻る](../connections.md#mcp-bridge)

# Windsurf

[Windsurf](https://codeium.com/windsurf) は Codeium が開発する AI ファースト IDE です。MCP サーバの登録は `mcp_config.json` 経由で行います。

---

## 設定ファイル位置

| スコープ | パス |
|---|---|
| ユーザー全体 | `~/.codeium/windsurf/mcp_config.json` |

Windsurf は現状ユーザー全体の設定 1 つしかサポートしていないため、複数の UE プロジェクトを使う場合も同じ `mcpServers` セクションに並べる形になります。

---

## 設定

`install` が表示したスニペットを貼り付けます：

```json
{
  "mcpServers": {
    "uaip-MyGame": {
      "command": "E:/MyProjects/MyGame/Plugins/UAIPMCPBridge/uaip-mcp-bridge.exe",
      "env": {
        "UAIP_UE_EDITOR_PATH": "E:/Epic Games/UE_5.8/Engine/Binaries/Win64/UnrealEditor.exe",
        "UAIP_UPROJECT_PATH":  "E:/MyProjects/MyGame/MyGame.uproject"
      }
    }
  }
}
```

- `uaip-MyGame` は自分のサーバキーに置き換えてください
- パスは **絶対パスを、フォワードスラッシュ区切りで** JSON に書いてください
- `command` は Bridge の実行ファイルそのものです。Python などのランタイムは要りません。`install` はプロジェクトの `EngineAssociation` からエディタを探して `config.json` の `editor_path` に書くので、スニペットの `UAIP_UE_EDITOR_PATH`（`config.json` より優先されます）は省けます。`install` がエディタを見つけられなかったと表示したときは、これを足すか `editor_path` を設定してください（ゲストモードでは不要）

複数のプロジェクトを扱う場合は、`mcpServers` 配下にプロジェクトごとに別のキー（`uaip-GameA`・`uaip-GameB` など）でエントリを追加してください。

---

## AI 利用ガイド

利用ガイドはプラグインに同梱されていて、Bridge が `uaip_read_guide` ツールで返します。AI は入口（`Name: "index"`）を読み、タスクに必要なガイドだけを読みます。Bridge 自身の指示にその旨が入っているので、`.windsurfrules` へコピーや貼り付けをする作業はありません。以前の Bridge のために作ったガイドの写し（`Plugins/UAIPMCPBridge/install/guides/`・`usage.md`・`.cursor/uaip/guides/` など）は、もう何も更新せず、`check-guides` も廃止されました。削除して、それらを指す指示も取り除いてください。

---

## 動作確認

1. Windsurf を再起動する
2. Cascade パネルを開く
3. パネル上部の MCP サーバステータスに `uaip-MyGame ✓` が表示されているか確認する
4. 「UAIP の HealthCheck を実行して」と依頼する

---

## トラブルシューティング

| 症状 | 対処 |
|---|---|
| Cascade にサーバが表示されない | JSON の構文エラーかパスの誤りが原因です。JSON を検証してから Windsurf を再起動してください |
| サーバが赤く表示される | Windsurf のログ（`~/.codeium/windsurf/logs/`）で Bridge の stderr を確認してください。`<パス>/uaip-mcp-bridge.exe version` を直接実行し、起動しないなら Windows に止められている可能性があります（[トラブルシューティング](../troubleshooting.md)） |
| ツール呼び出しは成功するが、AI が UAIP コンテキストを無視している | `.windsurfrules` がワークスペースルートにないか、内容が追記されていない可能性があります。`Add-Content` を再実行してください |
| エディタが起動しない | `config.json` の `editor_path`（またはそれより優先される `UAIP_UE_EDITOR_PATH`）と `UAIP_UPROJECT_PATH` を再確認してください |

完全なエラーコードリファレンスは [トラブルシューティング](../troubleshooting.md) を参照。
