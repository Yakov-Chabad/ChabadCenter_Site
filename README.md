# ChabadCenter_Site

Site-wide custom CSS for thechabadcenter.org (ChabadOne), hosted on GitHub Pages.

- `Forms.css` holds per-form styling sections, each scoped to one form by its
  ChabadOne Article/Document ID (AID) via
  `html:has(meta[name="scope-aid"][content="<AID>"])`, so styling one form
  never affects any other form or page.
- The file is linked once from ChabadOne Settings > General Settings >
  Custom Header Code:

  ```html
  <link rel="stylesheet" href="https://yakov-chabad.github.io/ChabadCenter_Site/Forms.css">
  ```

- To style a new form: create the form in ChabadOne as usual, then add a
  section to `Forms.css` with that form's AID and colors matched to its flyer,
  commit, and push. GitHub Pages serves the update within a few minutes.
  No ChabadOne settings are touched again.
- This repo only changes appearance. It cannot create forms.
