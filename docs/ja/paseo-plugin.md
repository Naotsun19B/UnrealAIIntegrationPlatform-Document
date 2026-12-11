**[English](../en/paseo-plugin.md)** | [概要に戻る](overview.md)

# Paseo Plugin（`uaip`）

UAIP の MCP ツール呼び出しの行を、タイムライン上で描き替える [Paseo](https://paseo.sh) のプラグインです。Paseo の
既定の表示は、呼び出しごとにツール名と生の JSON で、エディタが撮った画像は PC のフォルダを開かないと見られません。
このプラグインは、どのコマンドを呼びどう終わったかを要約で描き、撮った画像をその場にサムネイルで出します。PC でもスマホでも同じです。
**変わるのは描画だけで、エージェントが読む結果はブリッジが返したままです。**

Paseo で動かす Claude Code のエージェントが、[MCP Bridge](connections.md#mcp-bridge) 経由で UAIP を使うセッション向けです。
Claude Code 向けの Mod [Result View](uaip-result-view.md) の Paseo 版で、要約の規則を共有しています。
2 つは別のパッケージなので、セッションを見るアプリに合うほうを導入してください。

---

## 前提

- **Paseo 0.18.1 以上**。それより古い版には、Paseo が導入の時点で断ります
- Unreal プロジェクトの UAIP 1.2.0 以降。それより古い UAIP は、応答に画像のセッションの情報を載せないので、その行の画像は探せません（要約は使えます）
- エージェントの作業フォルダが UE プロジェクト（またはその中）であること。[画像を探せない場合](#画像を探せない場合)を参照

確認済みの環境: Paseo のデスクトップアプリと Android。iOS は未確認です。

---

## インストール

このプラグインは独自の zip で配布します。パッケージの取得などの追加作業は要りません。

1. このリポジトリの [Releases](../../../releases)（タグ `Paseo-v<X.Y.Z>`）から `UAIP-Paseo-<X.Y.Z>.zip` と `.sha256` ファイルをダウンロードし、チェックサムを検証します
2. 自分だけが書き込める恒久的なフォルダに展開します。UE プロジェクトのフォルダや、エージェントの作業フォルダの外にしてください。展開後にそのフォルダを消さないでください。zip の中身は `UAIPPaseoPlugin` フォルダ 1 つです
3. その `UAIPPaseoPlugin` フォルダ（`paseo-plugin.json` が入っているフォルダ。展開先のフォルダではありません）を、id `uaip` の Paseo プラグインとして導入します

   ```
   paseo plugin install <展開したフォルダ>\UAIPPaseoPlugin --id uaip
   ```

以後、UAIP の行が要約で出ます。Paseo を止める必要はありません。

## 更新

1. 展開したフォルダの**中身を消します**。上書きして展開すると、古い版のファイルが残ります
2. 新しい版を同じフォルダへ展開します
3. `paseo plugin reload uaip` を実行します

## 削除

```
paseo plugin remove uaip
```

---

## 表示

完了または失敗した呼び出しの行が要約に変わります。見出し（`✓ Success`、または赤字の `✗ <ErrorCode>: <ErrorMessage>`）、成果物の `📎` の行、結果の主な項目を開く `▸ Details` が出ます。画像はサムネイルで出ます（1 行に最大 4 枚。残りは `+N` の件数）。サムネイルを押すと、Paseo の標準のモーダルで拡大表示が開きます。下からのシートか中央のダイアログかはホストが決め、プラグインからは指定できません。拡大表示の画像は長辺 2048px までの縮小版です。原寸は PC でファイルを開いてください。実行中・中断した行と、形を認識できない行は、Paseo 標準の行のままです。

Codex のエージェントの行は対象外で、標準のまま出ます。

---

## 画像を探せない場合

要約と Details は常に読めます。サムネイルの位置には 1 行の理由が出ます。

| 状況 | 表示 |
|---|---|
| UAIP の保存期限の整理で成果物が削除された | `Image not found. It may have been removed by artifact cleanup, or saved where this plugin does not look.` |
| `AllowedArtifactDirectory` でプロジェクトの `Saved/UAIP` の場所を変えている | 上の表示、または `No Unreal project with a Saved/UAIP folder was found above the agent's working folder.`。この版は変えた場所を探せません |
| エージェントが **git worktree** で動いている | エディタは画像を本体のチェックアウト側に書くので、worktree からは見つかりません。プロジェクトのフォルダを作業フォルダにしたエージェントなら見られます |
| 作業フォルダが**プロジェクトより上の階層**、またはプロジェクトより 9 段以上下 | `No Unreal project with a Saved/UAIP folder was found above the agent's working folder.` |
| `Saved`・UAIP の保存先・セッションや種類のフォルダ・画像のファイルが**リンク** | `The artifact folder or file is a link; it is not followed.` リンクの先は読みません。画像は PC で直接開いてください |
| エージェントを削除した | その行の画像は出ず、`[Retry]` でも出ません |
| 応答に `SessionId` が無い（ブリッジ自身が答えたツール、古い UAIP） | `This response does not name a UAIP session, so its images cannot be looked up.` UAIP 1.2.0 以降にしてください |

そのほかの 1 行の理由（同じ id のファイルが複数ある・画像として保存されていない・大きすぎる・対応していない形式・ファイルが壊れている・成果物が多すぎる）は、再試行しても変わらないのでボタンは出ません。一時的な失敗（回線が不安定・ファイルが使用中・PC が重い）には `[Retry]` が出ます。どの場合も、要約の `📎` の行にパスが出ているので、PC でファイルを直接開けます。

---

## 消した画像がしばらく出続けることがある

プラグインは作った縮小版をメモリに覚えていて、ファイルの削除は見ません。artifact を消した後も、アプリを開き直し、かつ Paseo のデーモンが覚えていなくなる（再起動するか、新しい画像に押し出される）までは、サムネイルが出続けることがあります。

映ってはいけないものが映ったなど、すぐ見えなくしたいときは、`paseo plugin reload uaip` を実行するか、Paseo のデーモンを再起動したうえで、アプリを開き直してください。

---

## 信頼の前提

Paseo のデーモンにペアリングした端末からは、見ているエージェントに限らず、そのデーモン上のどのエージェントの画像も agentId で読めます。UAIP の画像には、エディタの画面に映ったものがそのまま含まれえます。信頼できる端末だけをペアリングしてください。

---

## Result View（Mod）との関係

[Result View](uaip-result-view.md) は同じ役割を Claude Code の中（VS Code 拡張・デスクトップアプリ・ターミナル）で担います。要約の規則を共有しているので、どちらでも行は同じ読み方になります。ただし別のパッケージで、版も別です（`ResultView-v<X.Y.Z>` と `Paseo-v<X.Y.Z>`）。片方を導入しても、もう片方は入りません。

---

## ライセンス

MIT。ライセンス本文はリリースアーカイブに `LICENSE` として同梱されます。
