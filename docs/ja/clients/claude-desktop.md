**[English](../../en/clients/claude-desktop.md)** | [接続方法に戻る](../connections.md#mcp-bridge)

# Claude Desktop

Claude Desktop はスタンドアロンのデスクトップチャットアプリです。MCP サーバの登録は `claude_desktop_config.json` 経由で行います。

---

## 設定ファイル位置

| OS | パス |
|---|---|
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |

ファイルがなければ作成してください。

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

保存できたら、システムトレイから **Claude Desktop を完全に終了** したうえで再起動してください。

---

## AI 利用ガイド

利用ガイドはプラグインに同梱されていて、Bridge が `uaip_read_guide` ツールで返します。AI は入口（`Name: "index"`）を読み、タスクに必要なガイドだけを読みます。Bridge 自身の指示にその旨が入っているので、会話やカスタム指示へコピーや貼り付けをする作業はありません。以前の Bridge のために作ったガイドの写し（`Plugins/UAIPMCPBridge/install/guides/`・`usage.md`・`.cursor/uaip/guides/` など）は、もう何も更新せず、`check-guides` も廃止されました。削除して、それらを指す指示も取り除いてください。

---

## 動作確認

1. Claude Desktop を一度終了して、再度起動する
2. 新規チャットを開始したときに入力欄の下に **🔌 1 MCP server connected** が表示されることを確認する
3. 「UAIP の HealthCheck を実行して」と依頼する
4. 初回はエディタの起動に 30〜60 秒ほどかかります。次回以降は高速です

---

## トラブルシューティング

| 症状 | 対処 |
|---|---|
| 🔌 が 0 サーバと表示される | 設定ファイルのパス、もしくは JSON の構文に誤りがあります。JSON を検証してから Claude Desktop を再起動してください |
| サーバアイコンが赤になっている | アイコンをクリックすると stderr が確認できます。`<パス>/uaip-mcp-bridge.exe version` を直接実行し、起動しないなら Windows に止められている可能性があります（[トラブルシューティング](../troubleshooting.md)）。起動するなら `command` のパスを確認してください |
| AI が UAIP コマンドを認識しない | 利用ガイドがロードされていません。会話の冒頭で `usage.md` の内容をインライン貼り付けしてください |

完全なエラーコードリファレンスは [トラブルシューティング](../troubleshooting.md) を参照。
