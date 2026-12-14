<div align="center">

[繁體中文](../zh-TW/library.md) · **English** · [日本語](../ja/library.md)

</div>

<div align="center">

← [Data setup](data.md) · [Contents](README.md) · [FAQ](faq.md) →

</div>

---
# Data library

![Data library](../assets/library.png)

The sidebar is **Data library**. Pick a dataset on the left, import files, then inspect them as a **file list**.

If a dataset cannot be created yet, the page lists the vector database, document processing, and the vectorizing check. The title names only the open step.

## Create a dataset

Type a name under **New dataset**, click **Create**. Width comes from the vectorizing service on the channel; there is no field to edit. The red **Delete** button removes the whole dataset.

## Import files

1. Select a dataset.
2. Click the **Add files** area (**Choose files**).
3. Click **Start import**. **Clear** drops the selection.

Stages: **Reading** → **Reading figures** → **Vectorizing** → **Writing**. Several files can run together; one failure does not always stop the others.

## Inspect and delete a document

![Document contents](../assets/library-view.png)

Click a row to open **Document contents**. Search passages, then read **Searchable text**. **Original** appears only when it differs from the searchable text. Some formats cannot be previewed; the app shows a location instead.

**Delete document** removes every passage of that file from the dataset. Other files stay.

Then enable **Local library** on [MCP](mcp.md), apply, and ask from [Agents](agents.md).

You can also ask an assistant to import for you, e.g. "import the manuals folder into the Manuals dataset". Files it imports show up here after you switch screens once.

<div align="center">

[繁體中文](../zh-TW/library.md) · **English** · [日本語](../ja/library.md)

</div>

<div align="center">

← [Data setup](data.md) · [Contents](README.md) · [FAQ](faq.md) →

</div>

---
