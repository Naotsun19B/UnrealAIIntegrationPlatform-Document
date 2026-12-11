**[日本語](../ja/paseo-plugin.md)** | [Back to README](../../README.md)

# Paseo Plugin (`uaip`)

A [Paseo](https://paseo.sh) plugin that redraws the timeline rows of UAIP MCP tool calls. By default, Paseo shows the tool name and the raw JSON for each call, and an image the editor captured can only be seen by opening a folder on the PC. This plugin draws a summary of which command ran and how it ended, and shows captured images as thumbnails in place, on the desktop and on a phone alike.
**Only the drawing changes: the result the agent reads is left exactly as the bridge returned it.**

It is for Claude Code agents that run in Paseo and reach UAIP through the [MCP Bridge](connections.md#mcp-bridge). It is the Paseo counterpart of the [Result View](uaip-result-view.md) Mod for Claude Code and shares its summary rules. The two are separate packages; install whichever matches the app you watch the session in.

---

## Requirements

- **Paseo 0.18.1 or later.** Paseo refuses an older version when you install.
- **UAIP 1.2.0 or later** in the Unreal project. An older UAIP does not name the session in an image's response, so the images of its rows cannot be looked up (the summary still works).
- The agent's working folder has to be the Unreal project (or a folder inside it). See [When an image cannot be found](#when-an-image-cannot-be-found).

Verified environments: the Paseo desktop app and Android. iOS has not been verified.

---

## Install

The plugin ships as its own zip, with no packages to fetch.

1. Download `UAIP-Paseo-<X.Y.Z>.zip` and the `.sha256` file from the [Releases](../../../releases) of this repository (tag `Paseo-v<X.Y.Z>`) and verify the checksum.
2. Extract it to a permanent folder that only you can write to, outside the UE project folder and outside any agent's working folder. Do not delete the folder afterwards. The zip holds one top-level folder, `UAIPPaseoPlugin`.
3. Install that `UAIPPaseoPlugin` folder (the one holding `paseo-plugin.json`, not the folder you extracted into) as a Paseo plugin with the id `uaip`:

   ```
   paseo plugin install <extracted folder>\UAIPPaseoPlugin --id uaip
   ```

From then on, UAIP rows are drawn as summaries. Paseo does not need to be stopped.

## Update

1. **Delete everything inside the folder you extracted to.** Extracting over it leaves the files of the old version behind.
2. Extract the new version to the same folder.
3. Run `paseo plugin reload uaip`.

## Remove

```
paseo plugin remove uaip
```

---

## What it shows

Once a call has completed or failed, its row becomes a summary: `✓ Success` (or a red `✗ <ErrorCode>: <ErrorMessage>`), the `📎` lines of its artifacts, and a `▸ Details` section that opens the main fields of the result. Images appear as thumbnails (up to 4 per row; the rest are counted as `+N`). Tapping a thumbnail opens an enlarged view in Paseo's standard modal; whether it appears as a bottom sheet or a centered dialog is up to the host, and the plugin cannot choose. The enlarged image is a reduced copy of at most 2048 px on the long side; open the file on the PC for the original. Rows that are still running or were interrupted, and rows whose shape the plugin does not recognize, stay as Paseo's standard rows.

Codex agents are not covered: their rows stay standard.

---

## When an image cannot be found

The summary and Details are always readable. In the place of the thumbnail the plugin shows one line:

| Situation | What you see |
|---|---|
| The artifact was removed by UAIP's artifact cleanup | `Image not found. It may have been removed by artifact cleanup, or saved where this plugin does not look.` |
| The location of the project's `Saved/UAIP` folder was changed with `AllowedArtifactDirectory` | The line above, or `No Unreal project with a Saved/UAIP folder was found above the agent's working folder.` This version cannot look in a changed location. |
| The agent works in a **git worktree** | The editor writes images in the main checkout, not in the worktree, so the plugin does not find them. Use an agent whose working folder is the project folder. |
| The agent's working folder is **above the project**, or nine or more levels below it | `No Unreal project with a Saved/UAIP folder was found above the agent's working folder.` |
| `Saved`, the UAIP folder, a session or kind folder, or the image file is a **link** | `The artifact folder or file is a link; it is not followed.` The plugin never reads through links. Open the image on the PC. |
| The agent was deleted | The row's images do not load, and `[Retry]` does not help. |
| The response has no `SessionId` (a tool the bridge answers itself, or an old UAIP) | `This response does not name a UAIP session, so its images cannot be looked up.` Use UAIP 1.2.0 or later. |

Other one-line reasons (more than one file with the same id, not stored as an image, too large, unsupported format, damaged file, too many artifacts) never change on a retry, so no button is shown. Temporary failures (a weak connection, a file in use, a busy PC) show `[Retry]`. In every case the `📎` line of the summary carries the path, so you can open the file on the PC.

---

## A removed image can still be shown for a while

The plugin keeps the reduced copies it has made in memory and does not watch for files being deleted. After you delete an artifact, its thumbnail can keep appearing until the app is reopened and the Paseo daemon forgets it (it restarts, or newer images push it out).

If something must disappear at once, for example because it showed something it should not have, run `paseo plugin reload uaip` or restart the Paseo daemon, and then reopen the app.

---

## Trust

A device paired with your Paseo daemon can read the images of any agent on that daemon, by agent id, not only the agents it is watching. The images of UAIP can contain whatever was on the editor's screen. Pair only devices you trust.

---

## Relationship to the Result View Mod

[Result View](uaip-result-view.md) does the same job inside Claude Code (VS Code extension, desktop app, terminal). The two share the summary rules, so a row reads the same in either place, but they are separate packages with their own versions (`ResultView-v<X.Y.Z>` and `Paseo-v<X.Y.Z>`). Installing one does not install the other.

---

## License

MIT. The license text ships inside the release archive as `LICENSE`.
