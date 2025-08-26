# ⚙️ Configuração de Ferramentas
## pyproject.toml
```
[tool.poetry]
name = "pythonsectraapi"
version = "1.0.0"
description = ""
packages = [{include = "nome-do-pacote", from = "src"}]
authors = []
readme = "README.md"
license = "MIT"
homepage = "https://github.com/empresa/pythonsectraapi"
repository = "https://github.com/empresa/pythonsectraapi"
documentation = "https://pythonsectraapi.readthedocs.io"

[tool.poetry.dependencies]
python = "^3.13"

[tool.poetry.group.dev.dependencies]
black = "^25.1.0"
pre-commit = "^4.3.0"
isort = "^6.0.1"
flake8 = "^7.3.0"
commitizen = "^4.8.3"
pytest = "^8.3.0"
pytest-cov = "^5.0.0"

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"

[tool.black]
line-length = 88
target-version = ['py313']

[tool.commitizen]
name = "cz_conventional_commits"
version = "1.0.0"
tag_format = "v$version"
version_files = [
    "pyproject.toml:version",
    "src/seu_pacote/__init__.py:__version__"
]
update_changelog_on_bump = true
changelog_file = "CHANGELOG.md"
changelog_format = "auto"
push = false  # Segurança - push manual após revisão

[tool.commitizen.customize]
message_template = "chore: bump version to $current_version"

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--cov=src --cov-report=html"
```

## .pre-commit-config.yaml
```
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
      - id: detect-private-key
      - id: mixed-line-ending

  - repo: https://github.com/psf/black
    rev: 25.1.0
    hooks:
      - id: black
        args: [--config=pyproject.toml]

  - repo: https://github.com/pycqa/isort
    rev: 6.0.1
    hooks:
      - id: isort
        name: isort (python)

  - repo: https://github.com/pycqa/flake8
    rev: 7.3.0
    hooks:
      - id: flake8

  - repo: https://github.com/commitizen-tools/commitizen
    rev: v4.8.3
    hooks:
      - id: commitizen
        stages: [commit-msg]
  
  - repo: local
    hooks:
      - id: pytest-check
        name: pytest check
        entry: poetry run pytest
        language: system
        pass_filenames: false
        stages: [push]

```

## .pre-commit-ignore
```
# Config
/setup.cfg
/pyproject.toml

# Directories
/venv/
/.venv/
/build/
/dist/
/.eggs/
/.git/
/.github/
/.mypy_cache/
/.pytest_cache/
/__pycache__/

# Files
/migrations/
*.sql
*.html
*.css
*.js
*.json
*.md

```

## isort.cfg
```
[settings]
profile = black
known_first_party = PythonSectraAPI
line_length = 88
multi_line_output = 3
include_trailing_comma = True
force_grid_wrap = 0
use_parentheses = True
ensure_newline_before_comments = True
```

## .flake8
```
[flake8]
max-line-length = 88
extend-ignore = E203
max-complexity = 18
select = B,C,E,F,W,T4,B9
ignore = W503 # Regra não segue o padrão da PEP8
exclude =
    .git,
    __pycache__,
    .venv,
    .mypy_cache,
    .pytest_cache,
    build,
    dist

```
