<div align="center">

[繁體中文](../zh-TW/mcp.md) · **English** · [日本語](../ja/mcp.md)

</div>

<div align="center">

← [Agents](agents.md) · [Contents](README.md) · [Data setup](data.md) →

</div>

---
# MCP

![MCP](../assets/mcp.png)

This screen detects MCP servers this key can use on the channel, then writes local tools and channel servers into agent configs. Finish Connection (including a saved service key) first.

| Button | What it does |
|---|---|
| **Detect again** | Ask the channel for the current list |
| **Apply to agents** | Write enabled items into assistant config files. The **next launch** picks them up |

## Local library

Tagged **Local**. Toggle it, then apply. With it on, an assistant can:

| What | Details |
|---|---|
| Search imported documents | Works once the vector database is ready and files exist in [Data library](library.md). Answers cite the document and page or section |
| Read files directly | Turns PDF, Word, PowerPoint, Excel, CSV and circuit-board files in the project into text, **without** storing them. Which formats work depends on the modules in [Data setup](data.md) |
| Look at images | Describes screenshots, diagrams, charts and photos, and transcribes the text in them |
| Import and tidy up | **When you ask**, the assistant can import files or whole folders into a dataset, or delete one document |

- Ask in plain words, e.g. "read pages 3–5 of spec.pdf" or "import the docs folder into the Product manuals dataset".
- Folder imports take installed formats only; hidden, build-output and dependency folders are skipped.
- Imports run in the background and the assistant reports progress on large batches. Closing the assistant stops an unfinished import; importing again skips files that already finished.
- Files an assistant imported appear in [Data library](library.md) after you switch screens once.
- A long PDF can take a few minutes the first time it is read.

## Web pages

Tagged **Local**. Built in and on by default; no download or key needed. With it on, an assistant can read public web pages as text and list a page's links to read further. To keep assistants off outside pages, turn it off and apply.

## Optional local tools: Browser control

On screen: **Browser control**, product line **Browser Use MCP**, badge **Optional**.

1. Click **Download and install** if it says **Not downloaded**.
2. When it says **Downloaded — ready to enable**, turn the switch on.
3. Click **Apply to agents**.
4. Launch the assistant again. It can open a local browser, walk through pages, and read what is on screen.

**Download again** reinstalls the tool. The trash control is **Remove**: it deletes this tool’s install files only.

If the app asks for Node.js 22 or newer, install that, reopen AI Forge, then download.

## Channel services

After the key is verified, servers allowed for this key appear here, tagged **Channel**. Items you cannot use show **Key not allowed**. The list depends on your administrator; it is not the same for everyone.

<div align="center">

[繁體中文](../zh-TW/mcp.md) · **English** · [日本語](../ja/mcp.md)

</div>

<div align="center">

← [Agents](agents.md) · [Contents](README.md) · [Data setup](data.md) →

</div>

---
