# Component Inventory and Attribution Standard

Governing license terms and attribution notices for this project live in [LICENSING.md](../LICENSING.md) and the formal notice files.

## 1. Component and Release Inventory

- For every bundled component, record path, upstream URL, author, version/commit, license identifier, notice location, local modifications, and redistribution basis.
- Track code, fonts, tools, documentation, translations, artwork layers, and generated media separately.
- In mixed translation files, clearly distinguish original game text from contributor translations—a project license never transfers rights over underlying commercial content.
- Inspect generated outputs alongside input license terms; local generation alone does not grant blanket redistribution permission.
- Prefer deltas, patches, and locally generated payloads whenever original game assets must remain user-supplied; never commit complete proprietary executables, archives, media, or commercial fonts without explicit permission.
- Apply the same inventory audit to release packages and CI artifacts, retain required attribution in shipped notice files, and document uncertain components rather than marking such components redistributable by default.

## 2. Upstream Attribution and Contributions

- Preserve upstream notices and compatible licenses (including source-available or EULA terms where applicable), crediting technical reverse-engineering discoveries as well as code.
- Contributors follow the governing licenses defined in the formal project notice files; project-specific exceptions are documented by path and material without claiming to override third-party rights.
