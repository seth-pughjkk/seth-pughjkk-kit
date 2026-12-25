# seth-pughjkk-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m seth_pughjkk_kit.cli --help
```

```python
from seth_pughjkk_kit.core import SethPughjkkTool

tool = SethPughjkkTool()
print(tool)
```

## Layout

```
seth_pughjkk_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 seth-pughjkk
