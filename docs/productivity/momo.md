# Momo

**Momo** is VNote's built-in quick-capture memo note type, introduced in [VNote 5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0). A `.momo` note stores a stream of timestamped Markdown memos in one plain file, with a distraction-free **Capture** mode for jotting down thoughts and a card-based **Browse** mode for filtering, searching, and editing past entries.

## Create or open a Momo note { #create-or-open }

1. Select a notebook folder and choose **New Note**.
2. Set **Type** to **Momo**, enter a name, and create the note. The note uses the `.momo` extension.
3. Open the note from the notebook tree. Existing `.momo` files also open in the native Momo view.

Momo notes are backed by plain Markdown and require unencrypted files; they do not support [note-body encryption](../managing-notes/encrypted-notes.md). The view toolbar provides **Capture** and **Browse** mode toggles, plus **Attachments** (when the buffer supports attachments) and **Links Graph** (for indexed notes in open bundled notebooks).

For quick capture directly from the Home tab, use the [Momo dashboard sticker](../getting-started/dashboard.md#momo-sticker), which binds to `My Momos.momo` by default or any `.momo` file you choose.

## Capture mode { #capture-mode }

**Capture** is the default mode when opening a `.momo` note. It presents a centered Markdown composer powered by VNote's embedded Markdown editor:

- Write plain text or Markdown, including `#tags` (with nested tags such as `#work/vnote`), links, and images.
- Unfinished text is saved automatically as a trailing draft so closing the tab or switching modes does not lose your work.
- Click **Record** or press `Ctrl+Enter` to append the memo with a UTC timestamp and clear the composer for the next thought.

## Browse mode { #browse-mode }

Switch to **Browse** in the toolbar to review and organize recorded memos. Staying in Capture mode avoids parsing historical entries until you open Browse mode.

- **Quick filters (left sidebar):** narrow the stream to **All Memos**, **Today**, **Last 7 Days**, or **Untagged**, with live counts beside each item.
- **Hierarchical tag tree:** browse `#tags` extracted from memo bodies; parent tags roll up counts from nested `#parent/child` tags. Click a tag in the sidebar or on any memo card to filter by it, and click the active tag chip above the stream to clear the filter.
- **Search and sort:** type in **Search memos...** to filter entries in real time, and use the **Sort By** icon button to switch between **Newest first** and **Oldest first**.
- **Draft resume banner:** if you switched to Browse mode with an unfinished draft in the composer, a banner at the top offers **Resume Draft** to jump back to Capture mode.

### Card actions and inline editing { #card-actions }

Each memo card renders its Markdown body and clickable `#tag` chips, and offers actions on the card and in its context menu:

- **Edit:** opens an inline Markdown editor directly on the card. Press `Ctrl+Enter` or click **Save** to commit changes (recording an updated timestamp), or press `Esc` or click **Cancel** to discard them. If the backing file changes externally while you have unsaved inline edits, VNote preserves your text and blocks accidental overwrites.
- **Copy:** copies the memo's body to the clipboard with brief **Copied** confirmation feedback.
- **Delete:** removes the memo after confirmation.
