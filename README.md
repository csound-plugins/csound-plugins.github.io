# csound-plugins.github.io

Source of the Csound Plugins website, built with [Zensical](https://zensical.org/).
The rendered site is published to <https://csound-plugins.github.io/>.

## Local development

```sh
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
zensical serve
```

## Publishing

```sh
zensical build --strict
ghp-import -n -p -f site
```
