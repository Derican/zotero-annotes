# Zotero Annotes

Zotero Annotes turns a new text highlight into a child note under the parent library item in **Zotero 7**. The highlight stays in the PDF.

## Install and try it

1. Download **zotero-annotes.xpi** from the [beta.2 release](https://github.com/Derican/zotero-annotes/releases/tag/v0.0.2-beta.2).
2. Open **Tools → Plugins** in Zotero. From the gear menu, choose **Install Plugin From File…** and select the XPI.
3. Open a PDF attached to a library item and highlight a sentence. Expand the item in your library to see the new note.

Annotes listens for newly added annotations. It skips standalone attachments and annotations without selected text. It does not import existing highlights or sync later edits. Zotero 8 is untested and outside this release’s compatibility range.

## 简体中文

Zotero Annotes 会把新增高亮的文字保存为所属文献下的子笔记，同时保留 PDF 中的原始批注。

1. 从 [beta.2 发布页](https://github.com/Derican/zotero-annotes/releases/tag/v0.0.2-beta.2) 下载 **zotero-annotes.xpi**。
2. 在 Zotero 7 中打开 **工具 → 插件**，点击齿轮菜单，选择从文件安装插件，选中下载的 XPI。
3. 打开文献条目下的 PDF，高亮一句话。回到文献库，展开该条目即可看到新笔记。

插件会跳过独立附件和没有选中文字的批注。已有高亮不会自动导入，后续编辑也不会同步。本版仅支持 Zotero 7，尚未测试 Zotero 8。

## Development

Run `npm ci` and `npm run build` to produce `build/zotero-annotes.xpi`.

Built with [Zotero Plugin Toolkit](https://github.com/windingwind/zotero-plugin-toolkit) and [Zotero Plugin Template](https://github.com/windingwind/zotero-plugin-template). Licensed under [AGPL-3.0-or-later](LICENSE).
