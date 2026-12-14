**[English](../../en/clients/claude-code.md)** | [接続方法に戻る](../connections.md#mcp-bridge)

# Claude Code

[Claude Code](https://claude.com/claude-code) は Anthropic が提供する CLI / IDE 拡張です。本ページで紹介しているクライアントのなかでも MCP サポートがもっとも成熟しており、プロジェクトローカルの `.mcp.json` を自動で読み込んでくれます。

---

## 前提

[接続方法 → MCP Bridge ステップ 1〜2](../connections.md#ステップ-1--bridge-zip-をダウンロードして展開) を完了済み。Bridge は `<UAIP-parent>/UAIPMCPBridge/`（UAIP プラグインと同階層）に展開され、`config.json` は以下に存在：

```
Plugins/UAIPMCPBridge/config.json
```

---

## オプション A — プロジェクト毎（推奨）

`install` が表示したスニペットを `.uproject` の隣の `.mcp.json` に貼り付けます。形式：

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

- `uaip-MyGame` は自分のサーバキーに置き換えてください（[接続方法 → MCP Bridge ステップ 3](../connections.md#ステップ-3--mcp-サーバーキーを決定) を参照）
- パスは **絶対パスを、フォワードスラッシュ区切りで** 書いてください（Windows でも JSON ではフォワードスラッシュをそのまま受け付けます）
- `command` は Bridge の実行ファイルそのものです。Python などのランタイムは要りません。`install` はプロジェクトの `EngineAssociation` からエディタを探して `config.json` の `editor_path` に書くので、スニペットの `UAIP_UE_EDITOR_PATH`（`config.json` より優先されます）は省けます。`install` がエディタを見つけられなかったと表示したときは、これを足すか `editor_path` を設定してください（ゲストモードでは不要）

Claude Code は次回プロジェクトディレクトリから起動したときに、この設定を読み込みます。

---

## オプション B — グローバル（複数プロジェクトで共通のサーバを使う）

`~/.claude.json` を編集し、トップレベルに同じ `mcpServers` ブロックを追加します。ただしこれが有効なのは、`UAIP_UE_EDITOR_PATH` と `UAIP_UPROJECT_PATH` が複数プロジェクトで共通になる場合に限られます — 通常はそうならないので、プロジェクトごとの設定（オプション A）が無難です。

---

## AI 利用ガイド

利用ガイド（シナリオ・Capability・Artifact・グラフ編集・安全性）はプラグインに同梱されていて、Bridge が `uaip_read_guide` ツールで返します。`~/.claude/` へコピーする作業はありません。Claude は `uaip_read_guide`（`Name: "index"`）で入口を読み、タスクに必要なガイドだけを読みます（Bridge 自身の指示にその旨が入っています）。

### `~/.claude/` にガイドの写しがある場合

`~/.claude/uaip/guides/`（または旧い `~/.claude/rules/uaip/`）の写しは、もう何も更新せず、`check-guides` も廃止されました。`install` / `repair` は（手を入れている可能性があるので）消しません。`~/.claude/CLAUDE.md` の `@uaip/guides/index.md`（または `@rules/uaip/...`）の行を削除し、要らなければ写しも削除して、新しいセッションを開始してください。`~/.claude/rules/` 配下のファイルはすべてのセッションで読み込まれるため、旧い写しをそこに残すと指示ファイルのサイズの警告が出続けます。

---

## 動作確認

1. プロジェクトディレクトリで Claude Code を新しいセッションとして起動する
2. サーバが認識されているか `claude mcp list` で確認する（`uaip-MyGame: ✔ connected` が表示されれば OK）
3. Claude に「UAIP の HealthCheck を実行して」と依頼する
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
| 起動時に、`.claude\rules\uaip\` 配下のファイルを挙げて指示ファイルのサイズ上限超過が警告される | ガイドの旧い写しが残っています。[`~/.claude/` にガイドの写しがある場合](#claude-にガイドの写しがある場合) を参照してください |
| `claude mcp list` でサーバが Failed と表示される | `<パス>/uaip-mcp-bridge.exe version` を直接実行してみてください。起動しないなら Windows に止められている可能性があります（[トラブルシューティング](../troubleshooting.md)）。起動するなら `command` のパスを確認してください |
| `HealthCheck` は 1 回成功したのに、その後ハングする | エディタがクラッシュして Bridge が再接続中の可能性があります。60 秒ほど待つか `Saved/Crashes/` を確認してください |
| エディタ再起動後に "Couldn't reach MCP" になる | `uaip_get_editor_status()` の `Data.Lock`（[接続方法 → ロック診断](../connections.md#ロック診断)）を確認してください。保持していたプロセスがどう終了しても OS がその瞬間にロックを解放するため、`mcp_proxy.lock` が残っていること自体は原因になりません。別のブリッジが本当にロックを保持したままで起動が断られている場合は正常な動作です。ロックファイルを削除するのではなく、該当セッションの切断・停止で復帰してください |

完全なエラーコードリファレンスは [トラブルシューティング](../troubleshooting.md) を参照。
