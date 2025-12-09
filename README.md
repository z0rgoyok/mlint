# mlint

`mlint` is a small CLI linter for [Mermaid](https://mermaid.js.org/) diagrams inside Markdown files.

It looks for code blocks of the form:

```markdown
```mermaid
...
```
```

and runs each block through the official Mermaid CLI (`mmdc`).  
If any diagram fails to parse, `mlint` returns a non‑zero exit code and prints the parser error.

## Installation

Requirements:
- Node.js installed
- Mermaid CLI (`mmdc`) installed:

```bash
npm install -g @mermaid-js/mermaid-cli
```

### Option 1: via curl (Linux/macOS)

```bash
mkdir -p "$HOME/.local/bin"
curl -fsSL https://raw.githubusercontent.com/z0rgoyok/mlint/main/mlint \
  -o "$HOME/.local/bin/mlint"
chmod +x "$HOME/.local/bin/mlint"
```

Make sure `$HOME/.local/bin` is in your `PATH` (for zsh, e.g. in `~/.zshrc`):

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### Option 2: clone the repository

```bash
git clone https://github.com/z0rgoyok/mlint.git
cd mlint
sudo cp mlint /usr/local/bin/
```

## Usage

Lint a single file:

```bash
mlint docs/diagram.md
```

Lint from stdin:

```bash
cat docs/diagram.md | mlint -
```

Exit codes:
- `0` — all ```mermaid code blocks parsed successfully
- `1` — at least one block is invalid (parser errors are printed to stderr)

## License

MIT
