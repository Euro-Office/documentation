# Euro-Office Documentation

Our documentation is automatically deployed at https://euro-office.github.io/documentation/

Source for the Euro-Office documentation site, built with
[MkDocs](https://www.mkdocs.org/) and the
[Material](https://squidfunk.github.io/mkdocs-material/) theme.

## Build locally

The fastest path is the Makefile, which bootstraps a `.venv` on first use:

```bash
make serve               # live preview at http://127.0.0.1:8000
make build               # production build into ./site (strict)
```

If you prefer not to use `make`:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

mkdocs serve
mkdocs build --strict
```

`--strict` is what CI runs — it fails on broken links, missing pages, and
unused config keys.

## Authoring guidelines

- Never hard-code "Euro-Office", use `{{ brand.name }}` so rebranders inherit the change automatically.
- Internal component names (`DocService`, `FileConverter`, `sdkjs`) are
  product-internal and stay literal.
- Prefer Material's [admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/),
  [content tabs](https://squidfunk.github.io/mkdocs-material/reference/content-tabs/),
  and [code annotations](https://squidfunk.github.io/mkdocs-material/reference/code-blocks/#adding-annotations)
  over plain prose where they aid scanning.

## Licence

Documentation is licensed under [CC BY-SA 4.0](LICENSE). Code is under AGPL-3.0-only unless a file says otherwise; `REUSE.toml` has the exact mapping. Code snippets in the documentation (fenced code blocks) are also available under [0BSD](https://spdx.org/licenses/0BSD.html); you may use them under either licence, so you can copy them into your own scripts and configurations without attribution. The Euro-Office name and logos in `docs/assets/` are trademarks; the licence grants no trademark rights (CC BY-SA 4.0 section 2(b)(2)).
