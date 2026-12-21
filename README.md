# did:evrc DID Method Specification

The specification of the `did:evrc` DID method, used by the EveryCRED
platform to identify credential issuers, holders and subjects.

- Published spec: `https://everycred.github.io/did-evrc-spec/` (once GitHub Pages is on)
- Resolver driver: [EveryCRED/uni-resolver-driver-did-evrc](https://github.com/EveryCRED/uni-resolver-driver-did-evrc)
- W3C DID Method Registry entry: `methods/evrc.json` in [w3c/did-extensions](https://github.com/w3c/did-extensions)

## Repository layout

| File         | Purpose                                         |
|--------------|-------------------------------------------------|
| `index.html` | The specification, written in [ReSpec](https://respec.org/docs/) |
| `LICENSE`    | Apache License 2.0                              |

The whole spec is one HTML file. ReSpec runs in the browser and adds the
table of contents, section numbers, references and styling when the page
loads, so there is no build step.

## Viewing locally

Open `index.html` in a browser. ReSpec loads from the W3C CDN, so you need
an internet connection.

If links or references do not render from a `file://` URL, serve the folder
instead:

```bash
python -m http.server 8000
# then open http://localhost:8000/
```

## Editing the spec

- Each `<section>` with an `<h2>` or `<h3>` becomes a numbered section.
  Give a section an `id` if other sections link to it.
- Link to another section with an empty anchor, `<a href="#read"></a>`.
  ReSpec fills in the section title.
- Cite external specs with double brackets, for example `[[DID-CORE]]`.
  ReSpec looks them up in [Specref](https://www.specref.org/).
- Use `<pre class="example">` for examples and `<div class="note">` for notes.
- Keep examples free of real keys, internal hostnames and personal data.
  Use `example.com` addresses and placeholder key values.
- ReSpec reports errors and warnings in the top-right corner of the page.
  Fix them before opening a pull request.

## Releasing a new version

1. Update the content and set `publishDate` in `respecConfig` to the
   release date.
2. Update the version in the `<title>` element when the change is not
   backward compatible.
3. Merge to `main`. GitHub Pages publishes the change within a few minutes.
4. If the spec URL changes, update the `specification` field of
   `methods/evrc.json` in `w3c/did-extensions` with a pull request.
