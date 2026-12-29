# Review formats

## TOML and YAML

Use `revlet annotate review.toml deploy.yaml jobs.yml --export notes.json` to review settings without editing the files. Keep the original syntax and extension so sections, lists and multiline text stay linked to the correct lines. See [configuration annotations](annotation.md#review-toml-and-yaml-settings) for examples, fallback behavior and limits.

## Markdown proposal

Use the optional [proposal](../assets/proposal.md) as a starting point. A useful proposal usually contains the decision, scope, mechanism, tradeoffs and unresolved questions. These are editorial prompts, not required headings.

Use fenced `mermaid` blocks; diagrams anchor as a whole. Ordinary blocks anchor to source lines. Repeated headings remain distinct. Raw HTML in Markdown is excluded from the preview; use a `.html` artifact when native HTML is needed. Math syntax is plain text unless you provide a self-contained HTML representation.

```sh
revlet design.md api.md
revlet --driver claude --parent "$CLAUDE_SESSION_ID" design.md
revlet --standalone --driver pi --model openai/gpt-4o-mini design.md
```

In File Edit mode, one invocation creates one review across all selected files. `revlet resume rvw_0123456789abcdef` continues the saved review conversation. A second invocation with file paths starts a new review.

## Edit source in File Edit

Cmd+click a rendered `.md` or `.markdown` block (Ctrl+click on Windows or Linux) or select its pencil. If Revlet cannot isolate the block, the same action opens the whole file at a suggested line. Toolbar **Edit source** opens the whole file, including for `.html` and `.htm`.

Press Enter or **Save & close** to save the draft in `work/` without calling the reviewer. Shift+Enter inserts a newline. Click outside or press Escape before submitting to discard the buffer. If the file changes while you edit, the editor keeps your text and offers **Copy draft** and **Open latest**. Use **Recover draft** in the same tab to reopen a parked buffer after Finish.

An active File Edit link grants access to raw source and draft editing, including when shared over Tailscale. Annotation, website, live, and inbox previews stay read-only.

## Compare drafts in File Edit

After the first draft edit, open **Changes** beside the file name to compare the latest edit with the immediately preceding draft. Choose an earlier entry or click **View change** under the reply that produced it. The unified diff shows Markdown or HTML source and highlights small word changes. Entries identify **Human edit**, **Reviewer edit**, **Undo**, **Redo**, and **Restore**.

The toolbar's **Undo last draft change** and **Redo last undo** act on the open file. Use **Restore before** or **Restore after** to recover either side of a retained entry. A save or restore that changes the draft clears Redo for that file.

Each pending pass retains up to ten visible changes per file, within a 64 MiB compressed budget across the review. Revlet also protects one predecessor per changed file for Undo or Redo. Reload and resume keep this history within the same pass. A new pass starts its history from the current draft. Save and Restore receipts remain available for their original pass. After an interrupted **Finish & apply**, reopen the review and choose **Retry Finish** to continue from the saved targets.

## Self-contained HTML brief

Copy the optional [brief](../assets/brief.html). Prefer semantic headings, short labeled sections, inline CSS, SVG diagrams, readable tables and native `details` for optional evidence. Include responsive wrapping and meaningful accessible labels.

```html
<section data-review-id="retry-policy">
  <h2>Approve three attempts</h2>
  <p>Only idempotent operations may retry.</p>
  <details><summary>Failure evidence</summary><p>After attempt three, fail this item.</p></details>
</section>
```

Inline styles, SVG, MathML, text inputs and native details can be reviewed. In File Edit mode, Cmd/Ctrl+click an element in the preview or choose **Edit source** to edit the whole HTML file. Save to refresh the preview.

Semantic IDs improve stability. Elements without IDs receive deterministic DOM-path anchors. Duplicate IDs receive distinct suffixes. Clicking inside an SVG initially selects the whole SVG when no deeper anchor exists.

## Interactive HTML prototype

Save this as `prototype.html` and open it with `revlet annotate prototype.html`. Click **Retry request** to increment the count. Select the retry section to anchor a note.

```html
<!doctype html>
<meta charset="utf-8">
<title>Retry prototype</title>
<section data-review-id="retry-demo">
  <h2>Retry prototype</h2>
  <button type="button" onclick="document.getElementById('attempts').value++">
    Retry request
  </button>
  <p>Attempts: <output id="attempts" aria-live="polite">0</output></p>
</section>
```

Revlet runs trusted HTML in an opaque-origin sandbox. Inline scripts, event handlers, classic scripts and module scripts work in active reviews and inbox **Preview**. Use paths such as `./assets/app.js` and `./assets/theme.css` to load scripts and stylesheets from the document folder or a subfolder. The preview blocks form submission, embedded frames and navigation of the parent page.
