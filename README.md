# Pantry default catalog

This is the catalog the [Pantry](https://github.com/gxmas/pantry) app
starts with. It can list any kind of component Pantry installs. Today it
holds fourteen skills written here, under this catalog's license:
`brief-skill`, `write-skill`, `tldr`, `plain`, `summarize`, `moonshot`,
`over-the-top`, `core-intent`, `higher-scope`, `pr-slices`, `plan-scope`, `plan-done`, `plan-approach`, and `plan-issue`. You can remove it from
Pantry or add other catalogs next to it.

[docs/pipeline.md](docs/pipeline.md) shows how the planning skills
`core-intent`, `moonshot`, `higher-scope`, `over-the-top`, and `pr-slices`
chain together before you hand work to a coding agent.

Browse the entries at <https://gxmas.github.io/pantry-catalog/>. CI
rebuilds that page with `pantry site` after each push to `main`.

The entries live in `catalog.yaml`. The format is documented in the Pantry
repo, in [docs/catalog-format.md](https://github.com/gxmas/pantry/blob/main/docs/catalog-format.md).

## Adding a component

1. Write its entry in `catalog.yaml`.
2. For a stored entry, put the files in `components/<name>/` with a
   `LICENSE`: the upstream license file for a copy, or this catalog's
   `LICENSE` for a component written here.
3. Run `pantry validate`.

## License

[MIT](LICENSE). Entries written here, with no `source`, use this license.
Stored copies of upstream components keep their own `LICENSE` in their
folder.
