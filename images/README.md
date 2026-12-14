# Book images

Store images used in the book's chapters in this directory. Keep the existing
`cover.png` at the project root for the book cover; this directory is for
figures embedded in chapter content.

## Conventions

- Use lowercase, descriptive filenames with hyphens, such as
  `job-dispatch-overview.svg` or `workflow-example.png`.
- Prefer SVG for diagrams and plots with text or line art. Use PNG for
  screenshots or images that need lossless pixels, and JPEG for photographic
  images. Optimize raster images to keep the repository and rendered book
  manageable.
- Keep editable/source files with the exported image where practical. For
  generated figures, document the generating code or command in the relevant
  chapter or source file.
- Reference images from a chapter with a path relative to that chapter, for
  example `![Job dispatch overview](images/job-dispatch-overview.svg)`.
- Give every figure useful alternative text that conveys its purpose. For a
  decorative image, use empty alt text (`![](images/decorative-mark.svg)`).
- Add a caption when the figure needs a title or explanation; use a Quarto
  figure identifier when the text needs to cross-reference it, for example:

  ```markdown
  ![Job dispatch overview](images/job-dispatch-overview.svg){#fig-dispatch}

  See @fig-dispatch.
  ```

Do not commit rendered book output or temporary exports here.
