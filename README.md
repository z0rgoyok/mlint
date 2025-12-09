# mlint

`mlint` — простой CLI-линтер для [Mermaid](https://mermaid.js.org/) внутри Markdown-файлов.

Он ищет блоки кода формата:

```markdown
```mermaid
...
```
```

и прогоняет каждый блок через официальный Mermaid CLI (`mmdc`). Если какая‑то диаграмма не парсится, `mlint` вернёт ненулевой exit code и покажет ошибку парсера.

## Установка

Требования:
- установлен Node.js
- установлен Mermaid CLI (`mmdc`):

```bash
npm install -g @mermaid-js/mermaid-cli
```

### Вариант 1: через curl (Linux/macOS)

```bash
curl -fsSL https://raw.githubusercontent.com/z0rgoyok/mlint/main/mlint \
  -o "$HOME/.local/bin/mlint"
chmod +x "$HOME/.local/bin/mlint"
```

Убедитесь, что `$HOME/.local/bin` есть в `PATH` (для zsh, например, в `~/.zshrc`):

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### Вариант 2: клонировать репозиторий

```bash
git clone https://github.com/z0rgoyok/mlint.git
cd mlint
sudo cp mlint /usr/local/bin/
```

## Использование

Проверить один файл:

```bash
mlint docs/diagram.md
```

Прокачать через stdin:

```bash
cat docs/diagram.md | mlint -
```

Выходы:
- код `0` — все ` ```mermaid` блоки успешно распарсились
- код `1` — хотя бы один блок невалидный (ошибки парсера выводятся в stderr)

## Лицензия

MIT
