# Building and testing

```sh
git clone https://github.com/kontell/plugin.video.kofin.git
cd plugin.video.kofin
python3 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
```

## The gate

Everything CI checks, in one command:

```sh
tox                       # black, mypy, pytest
```

Or individually:

```sh
pytest tests/unit -q
black --check --diff .
mypy
```

CI runs the same three on every pull request and push to `main`, and uploads an installable zip as a build artifact.

## Running it in Kodi

```sh
tools/dev-install.sh      # rsync the working tree into ~/.kodi/addons and reload
tools/build.py [OUTDIR]   # a Kodi-installable zip (default ./dist)
```

A change to the background service needs the add-on disabled and re-enabled to take effect. A new `strings.po` id needs a full Kodi restart — Kodi caches add-on strings for the life of the process.

## Translations

English lives in `resources/language/resource.language.en_gb/strings.po`. **The other 26 locales are generated — never edit them by hand.** Translations are authored as JSON under `tools/i18n/tr/` and rendered by `tools/i18n/gen.py`; `tools/i18n/README.md` has the recipes. The test suite validates them, so a locale left out of step fails CI rather than shipping.

## Contributing

Issues and pull requests: [github.com/kontell/plugin.video.kofin](https://github.com/kontell/plugin.video.kofin).

Kodi behaviour that is not specific to this add-on belongs in [kodi-drive](https://github.com/kontell/kodi-drive) instead, so it gets found once rather than rediscovered.
