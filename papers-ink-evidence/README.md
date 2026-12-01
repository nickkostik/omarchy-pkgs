# Reproduce the missing Pencil stroke in a saved PDF

I drew one blue stroke on a sample page in GNOME Papers and saved the same drawing twice. **Save Editable Copy** stores the stroke as an ink annotation. **Save As** in the patched viewer writes it into the page as a vector path. The page contains the text “Sample document text.” Both PDFs are synthetic. [Omarchy Packages PR #3395](https://github.com/omacom/omarchy-pkgs/pull/3395)

## What a viewer sees with annotations hidden

| Save Editable Copy | Save As |
| --- | --- |
| ![Page text with an empty space below it](annotation-copy-hidden.png) | ![The same page text with one blue handwritten stroke below it](page-content-copy-hidden.png) |
| [Editable PDF](annotation-copy.pdf) | [PDF with ink embedded in the page](page-content-copy.pdf) |

## Run the comparison

Download both PDFs into the same directory. These Poppler commands render the full first page at 144 dpi with annotations hidden. The output files are `editable.png` and `embedded.png`.

```sh
pdftoppm -r 144 -hide-annotations -png -singlefile annotation-copy.pdf editable
pdftoppm -r 144 -hide-annotations -png -singlefile page-content-copy.pdf embedded
```

Only the embedded copy shows the blue stroke. Both PDFs still contain the original text. To read it directly, run these commands.

```sh
pdftotext annotation-copy.pdf -
pdftotext page-content-copy.pdf -
```

The PR describes the independent printing fix, the save error and retry test, and the checks on forms and older review ink. [Pull request](https://github.com/omacom/omarchy-pkgs/pull/3395) · [Earlier test notes](https://github.com/nickkostik/omarchy-pkgs/blob/cddd8b69f75b58a89de5794fce2a008f26c3488f/papers-ink-evidence/README.md)
