# zg из исходников — установка и регистрация

Эта папка — клон https://github.com/zvec-ai/zvec-grep.git. Нужен Node 22+.


## 1. Сборка и пересборка после изменений в коде

Первый раз:

```powershell
cd C:\Users\Max\.pi\agent\zg
npm install
npm run build
```

npm 11 пишет `allow-scripts ... not yet covered` — это нормально: install-скрипты
@zvec/zvec, onnxruntime-node и т.д. только проверяют готовые бинарники, а они
приходят пакетами (`@zvec/bindings-win32-x64`, `@vscode/ripgrep-win32-x64`).

После каждой правки в `src\`:

```powershell
cd C:\Users\Max\.pi\agent\zg
npm run build          # src (TypeScript) -> dist
zg --server off          # сервер держит в памяти старый код; поднимется сам при следующем zg
```

- Pi / Claude Code запущены — перезапустить: их процесс `zg --server --stdio` тоже со старым кодом.
- Правка затрагивает индексацию (адаптеры языков, токенизатор, разбиение) — пересобрать индекс
  в нужных проектах: `cd <проект>; zg --index --rebuild`. Правки поиска/вывода этого не требуют.
- Проверка перед коммитом (по желанию): `npm run typecheck`, `npm run test:unit`.


## 2. Глобальная команда `zg` (линковка)

Сервер держит файлы глобального пакета открытыми, поэтому сначала остановить его:

```powershell
zg --server off
npm uninstall -g @zvec/zvec-grep        # если стоит npm-версия
cd C:\Users\Max\.pi\agent\zg
npm link
```

`npm link` кладёт в глобальный `node_modules` ссылку `@zvec\zvec-grep -> эта папка`
и создаёт шимы `zg`, `zg.cmd`, `zg.ps1` в `%APPDATA%\npm`. Проверить:

```powershell
(Get-Command zg).Source              # ...\AppData\Roaming\npm\zg.ps1
npm ls -g @zvec/zvec-grep            # @zvec/zvec-grep@0.2.1 -> .\..\..\..\.pi\agent\zg
zg --version
```

После `npm run build` ссылка подхватывает новый `dist` сама, перелинковывать не нужно.
Снять: `npm unlink -g @zvec/zvec-grep`.


## 3. Регистрация в Pi

`C:\Users\Max\.pi\agent\mcp.json`:

```json
"zvec-grep": {
  "command": "C:\\Program Files\\nodejs\\node.exe",
  "args": ["C:\\Users\\Max\\.pi\\agent\\zg\\dist\\cli\\index.js", "--server", "--stdio"],
  "description": "Local semantic + BM25 search over the current project's zg index (code and docs). Use when wording or location is unknown or the answer spans files; use grep for exact identifiers.",
  "lifecycle": "eager"
}
```

`C:\Users\Max\.pi\agent\extensions\zvec-grep-lifecycle.ts` — останавливает сервер,
когда закрывается последний Pi:

```ts
const ZG = "C:\\Users\\Max\\.pi\\agent\\zg\\dist\\cli\\index.js";
```

Путь прямой, на `npm link` не опирается. После изменения — перезапустить Pi.


## 4. Регистрация в Claude Code

Для всех проектов (scope `user`):

```powershell
claude mcp add --scope user zvec-grep -- "C:\Program Files\nodejs\node.exe" C:\Users\Max\.pi\agent\zg\dist\cli\index.js --server --stdio
```

Только для одного проекта — запускать из папки этого проекта:

```powershell
cd E:\temp\electric

# local (по умолчанию): только у тебя, только в этом проекте; хранится в ~\.claude.json
claude mcp add --scope local zvec-grep -- "C:\Program Files\nodejs\node.exe" C:\Users\Max\.pi\agent\zg\dist\cli\index.js --server --stdio

# project: пишется в .mcp.json в корне проекта — видят все, кто откроет проект (можно коммитить)
claude mcp add --scope project zvec-grep -- "C:\Program Files\nodejs\node.exe" C:\Users\Max\.pi\agent\zg\dist\cli\index.js --server --stdio
```

`--scope project` с абсолютным путём к `C:\Users\Max\...` имеет смысл только на этом ПК;
Claude Code при первом открытии проекта спросит, доверять ли серверам из `.mcp.json`.
При одинаковом имени приоритет: local > project > user.

Проверка и удаление (scope тот же, что при добавлении):

```powershell
claude mcp list                              # zvec-grep: ... - ✓ Connected
claude mcp get zvec-grep                     # покажет, в каком scope записан
claude mcp remove --scope user zvec-grep     # или --scope local / --scope project
```

Инструменты появятся как `mcp__zvec-grep__...`. Сервер общий с Pi (демон на 127.0.0.1:7999).
Claude Code его при выходе не останавливает — при необходимости `zg --server off`.
