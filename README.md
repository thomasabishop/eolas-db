# eolas-db

A Python application that parses Markdown entries in my technical knowledge
base, extracts the content and metadata and inserts it into an SQLite database.

### Related projects

#### [eolas-api](https://github.com/thomasabishop/eolas-api)

#### [eolas-app](https://github.com/thomasabishop/eolas-app)

## Usage:

```sh
python3 app.py --source="/my-zettelkasten-entries" --target="/tmp/zettelkasten-output-dir"

```

- `--source`
  - The directory containing the Markdown files
- `--target`
  - The location where the resulting SQLite file should be saved

## Local development

```sh
source venv/bin/activate
python3 src/app.py --source="/my-zettelkasten-entries" --target="/tmp/zettelkasten-output-dir"
```

## Production

### Generate single executable

```sh
source venv/bin/activate
pip install pyinstaller
pyinstaller --onefile --paths src --name="eolas-db" --distpath /tmp src/app.py
```

### Run executable

```sh
/usr/local/bin/eolas-db/app --source="/my-zettelkasten-entries" --target="/tmp/zettelkasten-output-dir"
```

## Use of AI

I originally wrote this project myself. Since November 2026 I have also used
[Claude Code](https://claude.ai/code), to make some changes to it. Going
forward, development will probably be a mix.

For a clean and transparent history, changes produced by the agent are submitted
as pull requests, which I review and approve before merging. Commits generated
by the agent are authored and committed as `Claude <noreply@anthropic.com>`.
