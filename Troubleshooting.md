# Troubleshooting

## Reader command is missing after installation

Run **Developer: Reload Window**, then reopen the PDF. Confirm the installed
extension is named **Inleaf Reader**.

## VSIX packaging says `package.json` is missing

Run packaging commands from the repository, not from your reading folder:

```bash
cd /path/to/inleaf-reader
npm run compile
```

If packaging fails, the later installation command will also fail because no
VSIX was created.

## PDF opens but text cannot be selected

The PDF probably lacks a text layer. Perform OCR first and open the resulting
PDF. A scanned page image alone cannot provide selectable text.

## Selection text looks incorrect

OCR text may differ from the visible page. Open the annotation editor and
correct **Original text**. Header, footer, page-number, and figure exclusion is
heuristic and can vary between PDFs.

## Translation fails

Run **Inleaf Reader: Diagnose Translation Setup**.

- ECDICT requires no Python and should work offline for English words.
- Argos requires a compatible Python executable and installed language model.
- LibreTranslate requires a reachable endpoint.
- DeepSeek requires a configured API key and network access.

## Reader performance is poor

- Keep VS Code and Inleaf Reader updated.
- Test whether the problem occurs only with a very large scanned PDF.
- Close duplicate reader tabs for the same large document.
- Report repeatable cases with the PDF page count, approximate file size,
  operating system, VS Code version, and steps to reproduce.

## Annotations appear to be missing

Look for `.inleaf-reader` beside the PDF and check the matching
`*.annotations.json` and `.bak` files. If the PDF was moved, reopen it once so
the recovery index can locate missing sidecars. Recovery never overwrites an
existing destination file.

If the issue persists, open a
[GitHub issue](https://github.com/WORMMMMMM/inleaf-reader/issues).
