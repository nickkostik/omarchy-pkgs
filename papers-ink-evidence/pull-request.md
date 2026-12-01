# Keep handwritten signatures visible in PDFs saved with Papers

## Why I’m proposing this

I signed a PDF with the Pencil tool in Omarchy’s Document Viewer (GNOME Papers) and emailed it. The recipients couldn’t see my signature. I could see it in the same Gmail attachment on my iPhone and print it from there. A desktop print could leave it out. Turning the page into an image got the signature across, but I lost the selectable text.

In Papers 51.1 with Poppler 26.10, the stroke I tested was a PDF `/Ink` annotation. It lacked both the Print flag and a stored appearance. A viewer can draw that ink on screen and skip it when printing. A viewer that displays only page content skips it altogether. [Upstream printing issue](https://gitlab.gnome.org/GNOME/papers/-/work_items/645)

## What changes when you save

1. **Printing new annotations.** The first patch backports the GNOME fix that sets the Print flag. Viewers that print annotations can then include the stroke. [Upstream fix](https://gitlab.gnome.org/GNOME/papers/-/merge_requests/823)
2. **Sharing a signed page.** On **Save As**, the second patch uses qpdf to write ordinary Pencil strokes drawn in this session into the page as vector paths. It removes each matching annotation so the stroke appears once. The dialog explains that the ink can become permanent. **Save Editable Copy** keeps the new ink editable for later.

Older review ink stays editable with its original print settings. The saved PDF supports text selection, links, and interactive form fields. Encrypted PDFs, PDFs with a certificate signature, and saves with no new eligible strokes use Papers’ existing save path.

## See the difference

I drew one blue stroke on a synthetic document and saved the same page both ways. These are full-page renders with annotations hidden. [Sample PDFs and commands to reproduce](https://github.com/nickkostik/omarchy-pkgs/blob/ce5584a820f9cc9070f6d3dc2d7c91044245cda9/papers-ink-evidence/README.md)

| Save Editable Copy | Save As |
| --- | --- |
| ![Sample text with a blank space underneath](https://raw.githubusercontent.com/nickkostik/omarchy-pkgs/ce5584a820f9cc9070f6d3dc2d7c91044245cda9/papers-ink-evidence/annotation-copy-hidden.png) | ![The same text with a blue handwritten stroke underneath](https://raw.githubusercontent.com/nickkostik/omarchy-pkgs/ce5584a820f9cc9070f6d3dc2d7c91044245cda9/papers-ink-evidence/page-content-copy-hidden.png) |
| [Editable PDF](https://github.com/nickkostik/omarchy-pkgs/blob/ce5584a820f9cc9070f6d3dc2d7c91044245cda9/papers-ink-evidence/annotation-copy.pdf) | [PDF with embedded ink](https://github.com/nickkostik/omarchy-pkgs/blob/ce5584a820f9cc9070f6d3dc2d7c91044245cda9/papers-ink-evidence/page-content-copy.pdf) |

## How I tested it

- On x86_64, all 10 Meson test groups passed in a local `makepkg --check` build of `papers 51.1-1.2`. Stock Papers 51.1 fails the page-content test. The tests cover existing ink, rotated and cropped pages, form fields, undo and redo, and repeated saves. An opaque form widget can cover page ink where the two overlap.
- I reopened the saved PDF in Chromium, rendered it with Ghostscript, and checked Papers’ **Print to File** output. The printed PDF showed the stroke once. The Epson reported one completed page, and I verified the blue stroke in the data sent to it. A visual check of the sheet is still pending.
- I forced a save error in the close dialog. Papers kept the drawing open, and retrying to a writable destination produced a valid PDF. In a separate test, the certificate signature on an earlier revision still validated after an editable save.

## Upstream and maintenance

The recipe tracks qpdf for rebuilds and keeps Papers updates manual so both patches can be checked against each release. The Print flag backport can come out when Papers ships commit `91ea1c3`. The save patch and qpdf dependency can come out when Papers ships an equivalent way to share the drawing.

I also tested the Print flag backport on its own. If Omarchy prefers to take just that patch, I’d bring these two PDFs to GNOME Papers and propose **Save Flattened Copy** for the sharing case.
