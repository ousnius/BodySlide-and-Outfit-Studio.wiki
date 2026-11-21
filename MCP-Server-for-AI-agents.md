Outfit Studio has a built-in MCP (Model Context Protocol) server. With it, AI agents on your computer, such as Claude Code, Codex, Gemini CLI or GitHub Copilot, can control the open Outfit Studio window. They can convert, fit and fix outfits, measure the result and build it with BodySlide.

Everything an agent does shows up in the window while you watch, and most changes can be undone there.

## Contents
* [Enabling the server](#enabling-the-server)
* [Security](#security)
* [Connecting a client](#connecting-a-client)
  * [Claude Code](#claude-code)
  * [Codex](#codex)
  * [Gemini CLI](#gemini-cli)
  * [GitHub Copilot](#github-copilot)
  * [Other clients](#other-clients)
* [Using it](#using-it)
* [Troubleshooting](#troubleshooting)
* [Notes for AI agents](#notes-for-ai-agents)

## Enabling the server
Turn the server on in one of these ways:

* **For this session only:** check **File > MCP Server** in Outfit Studio. Uncheck it to stop the server.
* **Every time Outfit Studio starts:** open **File > Settings** and check **MCP Server**. The number next to it is the port (default **47823**). The server also starts right away when you click **OK**, and changing the port there restarts a running server on the new port.
* **From the command line:** start Outfit Studio with `--mcp`, and add `--mcp-port <port>` to use another port. `--mcp-port` alone doesn't start the server, but at launch it changes the port of a server turned on in the settings. Turning the server on later from the **File** menu or the settings uses the port from the settings. A server started with `--mcp` keeps running when the setting is off.
  ```
  OutfitStudio.exe --mcp
  OutfitStudio.exe --mcp --mcp-port 47824
  ```

Headless automation runs (`--automation`) never start the server. See [[Command‐line arguments]].

Once the server is running, the status bar shows its address:

```
http://127.0.0.1:47823/mcp
```

The server belongs to that Outfit Studio window and works with that window's game (the target game in the settings, shared by BodySlide and Outfit Studio). To use several games at once, run one Outfit Studio per game, each on its own port, e.g. 47823 for Skyrim SE and 47824 for Fallout 4. When the port is already taken and the server is turned on in the settings, the second Outfit Studio says so in the status bar and runs without the server. Started with `--mcp`, from the **File** menu or by clicking **OK** in the settings, it shows an error message instead.

If you start Outfit Studio through a mod manager (Mod Organizer 2, Vortex), start it the same way as always. The agent then sees the same files that you do.

## Security
* Only programs on the same computer can connect. The server listens on `127.0.0.1` only.
* Web pages in your browser can't use it: requests from websites are refused. Only pages served from your own computer (`localhost`, `127.0.0.1`) are let through, like any other local program.
* Any program on your computer can still connect. To require a password (a bearer token), close Outfit Studio, open `OutfitStudio.xml` in the BodySlide folder and add a `Token` to the `MCP` section:
  ```xml
  <MCP>
      <Enabled>true</Enabled>
      <Port>47823</Port>
      <Token>any-long-random-text</Token>
  </MCP>
  ```
  Clients then have to send the header `Authorization: Bearer any-long-random-text`. The examples below show where it goes for each client.
* An agent can do what you can do in Outfit Studio, including saving projects and writing files. Tell it which files it may change and where to save. Saving over an existing project needs an explicit overwrite, and loading another project with unsaved changes needs an explicit discard. A careful agent asks you first.

## Connecting a client
The server uses the **Streamable HTTP** transport. Outfit Studio has to be running with the server on when the client starts, or the client has to reconnect afterwards. The examples use the default port 47823 and the name `outfit-studio`. Any name works, and using several names helps to tell games apart (e.g. `outfit-studio-sse` and `outfit-studio-fo4`).

### Claude Code
Add the server once, in a terminal:

```
claude mcp add --transport http outfit-studio http://127.0.0.1:47823/mcp
```

This adds it to the current folder only. Add `--scope user` to use it in every folder. With a token:

```
claude mcp add --transport http outfit-studio http://127.0.0.1:47823/mcp --header "Authorization: Bearer any-long-random-text"
```

Or put it into a `.mcp.json` file in the folder you start Claude Code in:

```json
{
  "mcpServers": {
    "outfit-studio": {
      "type": "http",
      "url": "http://127.0.0.1:47823/mcp"
    }
  }
}
```

Type `/mcp` in Claude Code to see whether it's connected, and to reconnect after you started or restarted Outfit Studio.

The VS Code extension and the **Code** tab of the Claude desktop app use the same settings. The desktop app itself can't add the server, though: its **+** menu and **Connectors** only add connectors, and Claude reaches those from Anthropic's servers on the internet over HTTPS, not from your computer. A connector can't reach `http://127.0.0.1`. Add the server with the `claude mcp add` command above, or write it into `.mcp.json` (or `~/.claude.json`, `%USERPROFILE%\.claude.json` on Windows, for every folder) by hand. The desktop app then picks it up in its local Code sessions.

### Codex
Add the server once:

```
codex mcp add outfit-studio --url http://127.0.0.1:47823/mcp
```

Or add it to `~/.codex/config.toml` (`%USERPROFILE%\.codex\config.toml` on Windows):

```toml
[mcp_servers.outfit-studio]
url = "http://127.0.0.1:47823/mcp"
tool_timeout_sec = 600
```

Some tools (conforming sliders, copying weights, quality checks) can run for minutes. `tool_timeout_sec` raises Codex's time limit for a tool call, which is 60 seconds by default. With a token, put it into an environment variable and name that variable:

```toml
bearer_token_env_var = "OUTFIT_STUDIO_TOKEN"
```

Type `/mcp` in Codex to see the connected servers. If Codex doesn't accept `url`, update it: older versions only supported servers that they start themselves.

### Gemini CLI
Add the server once:

```
gemini mcp add --transport http outfit-studio http://127.0.0.1:47823/mcp
```

Or add it to `~/.gemini/settings.json` (`%USERPROFILE%\.gemini\settings.json` on Windows), or to `.gemini/settings.json` in a project folder:

```json
{
  "mcpServers": {
    "outfit-studio": {
      "httpUrl": "http://127.0.0.1:47823/mcp",
      "timeout": 600000
    }
  }
}
```

Use `httpUrl`, not `url` (which is for the older SSE transport). With a token, add `"headers": {"Authorization": "Bearer any-long-random-text"}`. Type `/mcp` in Gemini CLI to see the server and its tools.

### GitHub Copilot
**In VS Code**, run **MCP: Add Server** from the command palette, choose **HTTP** and enter the URL. Or create `.vscode/mcp.json` in your workspace (or run **MCP: Open User Configuration** to use it everywhere):

```json
{
  "servers": {
    "outfit-studio": {
      "type": "http",
      "url": "http://127.0.0.1:47823/mcp"
    }
  }
}
```

With a token, add `"headers": {"Authorization": "Bearer any-long-random-text"}`. Switch the Copilot chat to **Agent** mode to use MCP tools. The server has well over 100 tools, and Copilot limits how many tools one request can use. If it warns about too many tools, turn off tools of other servers in the **Configure Tools** picker of the chat.

**In Copilot CLI**, type `/mcp add` and follow the prompts, or add the server to `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "outfit-studio": {
      "type": "http",
      "url": "http://127.0.0.1:47823/mcp",
      "tools": ["*"]
    }
  }
}
```

### Other clients
Any MCP client that supports HTTP servers ("Streamable HTTP") can connect with the URL `http://127.0.0.1:47823/mcp`.

## Using it
Talk to the agent like you would to someone sitting next to you at Outfit Studio. For example:

* "Convert this dress from CBBE SE to CBBE 3BA. Save it as a new project and don't touch the original."
* "The top clips through the body with the Breasts slider at 100%. Find out where and fix it only there."
* "Copy the bone weights from the body to the skirt and check it in a sitting pose."
* "Bring this Fallout 4 outfit over to Skyrim SE CBBE, including the textures."
* "Give this ponytail SMP physics."

Tips:
* Close dialogs before you ask the agent to do something. Its tools don't wait: they report that Outfit Studio is busy while a dialog is open (the [[Automation Dialog]] too), while you're painting with a brush or moving the transform tool, while an animation plays and while another operation shows its progress bar.
* You can keep working in the window, but not at the same time as the agent.
* Ask the agent to save under a new name, and check the result in Outfit Studio and in game before you replace anything.
* After updating Outfit Studio, reconnect the client so it picks up new and changed tools.

## Troubleshooting
* **The client can't connect.** Check that the status bar or **File > MCP Server** shows the server running, and that the port in the client matches the one in the settings. Start Outfit Studio before the client, or reconnect the client (`/mcp` in most CLIs).
* **"The MCP server couldn't start, its port is in use."** Another program, often a second Outfit Studio, already uses the port. Close it or pick another port in the settings.
* **401 "Missing or wrong bearer token".** `OutfitStudio.xml` has a token, and the client doesn't send it or sends a different one.
* **A tool is busy.** A dialog is open in Outfit Studio, you're painting, an animation plays or another operation is running. Close the dialog or wait, and let the agent try again.
* **A tool call timed out.** It may still finish in Outfit Studio. Raise the client's tool timeout (see Codex and Gemini CLI above) for long tasks. The server itself gives up waiting on a call after 10 minutes (20 for `auto_fix_clipping`) and tells the client so, while the call keeps running in the window.
* The log (`Log_OS.txt` in the BodySlide folder) records when the server starts and stops, and the warnings and errors of each tool call.

***

## Notes for AI agents
This section is for AI agents that connect to Outfit Studio. People can skip it.

**What you're connected to.** The server controls one running Outfit Studio window. It has one project open at a time: outfit shapes, sliders, bone weights and masks, plus a reference body that the outfit is fitted or converted to. The user can see every change, may be working in the same window, and can undo most of your changes there. The game (Skyrim, Fallout 4, Starfield, …) is set in the settings, not by you. Different games run as different Outfit Studio windows on different ports, so check which server you're talking to.

**Start here.**
1. Call `get_status`. It describes the open project, its shapes, reference body, slider count and the slider being edited, and what the next save would use. Call it again after any error or timeout.
2. Call `get_guide` without a topic. It lists the guides with a summary each.
3. Read `get_guide` `basics` before the first task. It has the ground rules, undo and snapshots, masks, measuring, rendering, saving and pitfalls.
4. Before a task, read its guide, e.g. `body-conversion`, `conform-sliders`, `fix-clipping`, `bone-weights`, `cross-game`, `external-models`, `posing` or `physics-chains`. The guides say which tools to use in which order, what to check, and what goes wrong. They hold what was learned from real conversions. Follow them rather than guessing from the tool list.

The tool list, with each tool's description and arguments, comes from the server (`tools/list`). Read it there rather than from this page.

**What it can do**, in broad terms:
* **Projects and files:** open BodySlide sets and projects, import NIF, OBJ, FBX and TRI files, browse and load meshes and textures from the game's BSA/BA2 archives, and import from another game.
* **Fitting:** load reference bodies and templates, conform sliders, convert outfits between bodies and between games, fit models from other programs onto a game body, and make add-ons and variants of existing projects without editing them.
* **Editing:** shapes, vertices, masks, brush strokes, smoothing, transforms, mesh refinement, sliders and their morphs, shaders, textures, materials, partitions and segments.
* **Bones and physics:** copy and fix bone weights, add bones (also at a point on the mesh, with `globalPosition`), pose the skeleton, and make SMP physics bone chains and their XML.
* **Checking:** measure clipping, gaps, morph quality, weights and symmetry, show heatmaps, render images of the view from any angle, pose or slider value, and run the SMP physics simulation without the window to catch bones that explode, sag, stretch, jitter or don't come back (`simulate_physics`).
* **Automation:** run Outfit Studio automation steps and scripts, to do the same steps on many outfits in one call.
* **Output:** check a project for problems in game, save it, export files, and build the result with BodySlide into a scratch folder.

**Ground rules.**
* **Don't overwrite the user's work.** Save conversions under a new name, never over the source project unless the user asks. Don't pass `overwrite` or `discardChanges` without asking. To add sliders or zaps to someone else's body or outfit, make an add-on (`create_derived_project`) instead of editing their project.
* **Snapshots are your safety net.** Tools that the window can't undo take an automatic snapshot first and name it in `autoSnapshot`. `snapshot_save` before experiments, `snapshot_restore` to go back, and `snapshot_diff` to see what an edit really changed. Tools that replace the project, delete snapshots or write files (`load_project`, `new_project`, `save_project`, exports, builds, …) can't be taken back with a snapshot. Their annotations mark them destructive, together with the tools that take an automatic snapshot.
* **A busy error isn't a bug.** The user has a dialog open, is painting, plays an animation or another operation is running. Ask them, or try again later.
* **A call that timed out may still finish.** The server stops waiting after 10 minutes (20 for `auto_fix_clipping`). Check `get_status` before repeating it.
* **Measure, then look.** Measure before and after every edit, and compare with the source, since many released outfits already clip a little. Confirm what the numbers point at with `render_view`. Images cost tokens: 384–512 px is enough for checks.
* **Limit fixes with masks.** Masked vertices are left alone by almost every editing tool. Mask everything but the area that needs a fix, and start gently.
* **Paths** can be absolute or relative to the BodySlide folder. **Units** are NIF units, and slider values run from 0 to 1 (0–100% in BodySlide).
* **Many outfits:** do the first one with single tools to settle the steps, then batch the rest with an automation script (see `basics`, "Many outfits at once").
* Long calls send progress notifications when the client asks for them.
