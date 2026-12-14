**[English](../../en/clients/cursor.md)** | [接続方法に戻る](../connections.md#mcp-bridge)

# Cursor

[Cursor](https://cursor.sh/) は VS Code ベースの AI ファースト IDE です。MCP サーバの登録は `mcp.json` 経由で行います。

---

## 設定ファイル位置

| スコープ | パス |
|---|---|
| ユーザー全体 | `~/.cursor/mcp.json` |
| プロジェクト | `.cursor/mcp.json`（`.uproject` の隣） |

プロジェクトスコープがおすすめです — 複数の UE プロジェクトを使い分けても衝突しません。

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

保存できたら、**Cursor → Settings → Cursor Settings → Features → MCP** に `uaip-MyGame` が表示されているはずです。表示されない場合は、更新アイコンをクリックするか Cursor を再起動してみてください。

---

## AI 利用ガイド

利用ガイドはプラグインに同梱されていて、Bridge が `uaip_read_guide` ツールで返します。AI は入口（`Name: "index"`）を読み、タスクに必要なガイドだけを読みます。Bridge 自身の指示にその旨が入っているので、ルールへコピーや貼り付けをする作業はありません。以前の Bridge のために作ったガイドの写し（`Plugins/UAIPMCPBridge/install/guides/`・`usage.md`・`.cursor/uaip/guides/` など）は、もう何も更新せず、`check-guides` も廃止されました。削除して、それらを指す指示も取り除いてください。

---

## 動作確認

1. Cursor を再起動するか、サーバ横の更新アイコンをクリックする
2. Cursor のチャットパネルを開く
3. 「UAIP の HealthCheck を実行して」と依頼する
4. Cursor が UAIP を呼び出すタイミングで、tool-use インジケータが表示されます

---

## トラブルシューティング

| 症状 | 対処 |
|---|---|
| サーバが Settings → MCP に表示されない | JSON の構文エラーかパスの誤りが原因です。JSON を検証してから Cursor を再起動してください |
| サーバは表示されるが "Failed to start" になる | サーバ名をクリックすると stderr を確認できます。`<パス>/uaip-mcp-bridge.exe version` を直接実行し、起動しないなら Windows に止められている可能性があります（[トラブルシューティング](../troubleshooting.md)）。起動するなら `command` のパスを確認してください |
| ツール呼び出しは成功するが、AI がガイドに従わない | `.cursor/rules/uaip.mdc` が無い、拡張子が `.mdc` でない、または `alwaysApply: true` が無い可能性があります。修正してから再起動してください |
| 初回呼び出しでエディタが起動しない | `env` ブロックの `config.json` の `editor_path`（またはそれより優先される `UAIP_UE_EDITOR_PATH`）と `UAIP_UPROJECT_PATH` を再確認してください |

完全なエラーコードリファレンスは [トラブルシューティング](../troubleshooting.md) を参照。
