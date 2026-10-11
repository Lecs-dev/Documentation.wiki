Разместите всю папку `local-qwen` в одном постоянном месте, например **`D:\Tools\local-qwen`**, и включите короткие команды через **`.\setup.cmd`**. Копировать папку внутрь каждого проекта не требуется.

## 1. Установка через Path

1. Распакуйте `local-qwen-portable.zip` в выбранное место. В примере архив распакован в `D:\Tools`, а файлы лежат в `D:\Tools\local-qwen`.
2. Откройте PowerShell, перейдите в папку клиента и один раз выполните:

   ```powershell
   Set-Location "D:\Tools\local-qwen"
   .\setup.cmd
   ```

3. **Полностью закройте терминал и откройте его заново.** Скрипт добавляет фактическое расположение папки в пользовательский **`Path`**, сохраняя остальные записи. Права администратора не нужны.
4. Перейдите в корень любого проекта и запустите:

   ```powershell
   Set-Location "D:\Projects\my-project"
   codex-local
   ```

После настройки достаточно **`codex-local`** из каталога проекта — в PowerShell и cmd. Рабочим каталогом Codex становится текущая папка с исходниками и `AGENTS.md`. Параметр `--cd ..` для этого запуска не нужен.

Для настройки без повторного открытия текущего PowerShell можно выполнить **`.\setup.ps1`** вместо `setup.cmd`: скрипт сохраняет пользовательский `Path` и обновляет текущую сессию. Если запуск `.ps1` заблокирован, используйте основной способ с `.\setup.cmd`. Для временной настройки только текущего терминала: `.\setup.ps1 -SessionOnly` в PowerShell либо `setup.cmd --session-only` в cmd.

## 2. Перенос и зависимости

Скопируйте **всю папку `local-qwen`** на другой компьютер или в новое место. Из нового расположения снова выполните **`.\setup.cmd`** и заново откройте терминал. Setup определяет путь по своему расположению; редактировать абсолютный путь внутри скриптов не требуется.

Конфигурация и запускатели переносятся вместе с папкой. Windows хранит `Path` отдельно, поэтому после перемещения настройку нужно повторить. Удалённую старую копию можно убрать из пользовательского `Path`.

На новом компьютере нужны **Python 3.11+**, **Node.js с npm**, **Codex CLI** и доступ к серверу `172.30.30.100:8080` через сеть или VPN. Проверенная версия Codex CLI — **0.162.0**:

```cmd
npm install -g @openai/codex@0.162.0
```

Для одного текстового клиента достаточно Python 3.10+. Веса модели остаются на сервере; Ollama и пакет Python `openai` для переносимых клиентов не нужны. Чистый архив содержит шаблоны и исходную конфигурацию; рабочих секретов, сессий и истории в нём нет.

## Варианты подключения к локальной Qwen

Обзор актуализирован **10.10.2026** по документации `local-qwen`. Проверки подключений, описанные ниже на странице, выполнены **09.10.2026**. Модель работает на сервере `172.30.30.100`; клиентскому компьютеру нужен доступ к нему через локальную сеть или VPN.

| Вариант | Подключение и запуск | Возможности | Авторизация и настройки |
| --- | --- | --- | --- |
| **Codex CLI на локальной Qwen** | `codex-local.cmd` → адаптер на localhost → `http://172.30.30.100:8080/v1/responses` | Агент читает файлы проекта, выполняет команды и вносит изменения. Доступны интерактивный диалог и разовое задание через `exec`. | API key и вход не нужны. Настройки: `codex-home/config.toml` и `codex-home/models.json`. |
| **Обычный чат в терминале** | `local-qwen.cmd` → `http://172.30.30.100:8080/v1/chat/completions` | Разговор с контекстом до выхода; команды `/clear`, `/multi`, `/exit`. Клиент сам не выполняет команды и не изменяет файлы проекта. | Ключ и вход не нужны. Запускатель выбирает `.env.direct.example`. |
| **Клиент через Open WebUI** | `qwen-client.cmd chat` или `qwen-client.cmd ask` → `http://172.30.30.100:3000/api/chat/completions` | Интерактивный чат либо отдельное задание из файла с сохранением ответа. | Настройки в `.env` рядом с `qwen.py`: адрес Open WebUI и один из способов авторизации ниже. |
| **Прямой API из своей программы** | OpenAI SDK или HTTP-клиент → `http://172.30.30.100:8080/v1/chat/completions` | Подключение собственных скриптов, приложений и интеграций. Контекст и выполнение действий организует вызывающая программа. | На проверенном сервере ключ не требуется; в примере OpenAI SDK задана непустая заглушка `not-needed`. |
| **Hermes в Telegram** | `@lecs_local_llm_bot` → Qwen на `172.30.30.100:8080/v1` | Агент с инструментами; подключение Qwen, отчёт об очереди и токенах, задания cron. | Команды и правила выбора сессии — в разделе [Команды Hermes в Telegram](#команды-hermes-в-telegram). |

### Команды после установки через Path

Один раз выполните **`.\setup.cmd`** из постоянной папки клиента и заново откройте терминал, как описано в разделе 1. Затем из каталога любого проекта используйте:

```powershell
codex-local
local-qwen
qwen-client chat
qwen-client ask --input task.txt --output answer.txt
```

`qwen-client` использует `.env` рядом с клиентом. Для прямого подключения без ключа перед командой задайте полный путь: `qwen-client --env "D:\Tools\local-qwen\.env.direct.example" models`.

### Авторизация через Open WebUI

Доступны три способа:

1. **API key в `.env`**: заполните `QWEN_API_KEY`; команда `login` не нужна. Подходит для автоматизации и переноса клиента.
2. **Вход с паролем в терминале**: выполните `qwen-client.cmd login`, введите email и пароль. Сессия сохраняется в `.session.token`; под Windows она зашифрована DPAPI и привязана к компьютеру и пользователю. На другом компьютере требуется новый вход.
3. **Email и пароль в `.env`**: заполните `QWEN_EMAIL` и `QWEN_PASSWORD`, затем выполните `qwen-client.cmd login`. Это вход без интерактивного ввода; после получения сессии пароль можно убрать из файла.

Непустой `QWEN_API_KEY` имеет приоритет над сохранённой сессией. Эти способы относятся к Open WebUI на порту **3000**; прямое подключение на **8080** настроено без авторизации.

### Пример прямого API

Для этого отдельного примера установите пакет `openai` в окружение своего скрипта. Переносимый клиент `qwen.py` работает на стандартной библиотеке Python.

```python
from openai import OpenAI

client = OpenAI(base_url="http://172.30.30.100:8080/v1", api_key="not-needed")
response = client.chat.completions.create(
    model="/mnt/models/Qwen3.8-35B-A3B-Distill/Qwen3.8-35B-A3B-Q4_K_M.gguf",
    messages=[{"role": "user", "content": "Объясни назначение этого запроса 1С."}],
)
print(response.choices[0].message.content)
```

### Вызов Qwen другим агентом

Другой агент запускает `codex-local exec` из корня проекта: отдельный процесс Codex работает на Qwen со своими инструментами. Либо агент передаёт подготовленное задание и выбранный контекст через `qwen-client.cmd ask --input ... --output ...`, читает ответ, проверяет его и применяет изменения сам.

Вызов клиента не переключает основную модель вызывающего агента и не передаёт Qwen историю его чата или доступ к файлам автоматически. Для разовых запросов `ask` нужный контекст включают в файл задания. Подробные инструкции приведены ниже и в блоках `AGENT_INSTRUCTIONS.md` и `CHAT_CLIENT.md` в разделе «Файлы для установки со страницы Wiki».

## 3. Короткие команды

| Команда | Назначение |
| --- | --- |
| `codex-local` | Codex CLI на Qwen: читает файлы, выполняет команды и меняет текущий проект. |
| `local-qwen` | Обычный чат через прямой сервер без ключа, с контекстом до выхода. |
| `qwen-client chat` | Чат с настройками из `.env` рядом с `qwen.py`. |
| `qwen-client models` | Проверка подключения и список моделей. |
| `qwen-client status` | Настройки без секретов; обращения к серверу нет. |
| `qwen-client ask --input task.txt --output answer.txt` | Задание из файла и сохранение ответа. |

Имя `qwen-client` не конфликтует с отдельно установленным Qwen Code (`qwen`). После настройки суффикс `.cmd` вводить не требуется. Команды внутри обычного чата: `/exit`, `/clear`, `/multi`. Текстовый клиент сам не выполняет команды и не меняет файлы проекта.

### Команды Hermes в Telegram

Рабочие файлы Hermes с 11.10.2026 находятся в `D:\_projects_\hermes-agent`: скрипты настройки и диагностики, исходники плагина мониторинга, инструкции, данные Telegram и локальный файл `доступ.txt`. Параметры подключения Qwen сохранены отдельно в `config/qwen-connection.json`, назначение канала и групп — в `config/telegram-chats.json`; перечень перенесённых файлов и контрольные суммы — в `migration-manifest.json`. Содержимое файлов доступа в Wiki не публикуется. Установка и действующие настройки остаются в `D:\Tools\Hermes` и `D:\Tools\Hermes\data`; cron и автозапуск Windows используют эти прежние пути. Клиент локальной Qwen и материалы проекта 1С сохранены в исходном проекте.

Hermes работает с Qwen на сервере `172.30.30.100:8080`; бот в Telegram — `@lecs_local_llm_bot`. Следующие команды настроены в установленном Hermes 11.10.2026 и вводятся в чате с ботом или в группе, где он подключён.

| Команда | Что делает |
| --- | --- |
| `/qwen` | Переключает текущую сессию на сервер Qwen `http://172.30.30.100:8080/v1`. |
| `/model` | Показывает текущую модель и подключение. |
| `/modelstats` или `/modelstats all` | Показывает общий отчёт о Qwen, DeepSeek и запросах Hermes. |
| `/modelstats qwen` | Показывает очередь Qwen, выполняющиеся запросы, слоты, контекст, токены и скорость сервера. |
| `/modelstats deepseek` | Проверяет доступность API DeepSeek и показывает запросы и токены Hermes для этого подключения. |
| `/cron list` | Читает список заданий Hermes напрямую из планировщика: расписание, состояние, последний и следующий запуск. |

Если короткая команда не доходит до бота в группе, укажите его имя в самой команде:

```text
/qwen@lecs_local_llm_bot
/modelstats@lecs_local_llm_bot qwen
/cron@lecs_local_llm_bot list
```

**Выбор Qwen.** `/qwen` обрабатывается шлюзом без обращения к модели и задаёт подключение к серверу Qwen для текущей сессии. Если в этой сессии уже выполняется генерация, команда прерывает её; Qwen используется для следующих сообщений. Настройка сохраняется после перезапуска шлюза для этой сессии. Другие сессии сохраняют свои настройки.

**Отчёт при занятой модели.** `/modelstats` и `/cron list` работают без генерации ответа моделью, в том числе при занятом агенте, и не прерывают текущую задачу. Если Qwen долго не отвечает, сначала отправьте `/modelstats qwen`, чтобы проверить очередь и активные запросы.

#### Как читать отчёт о модели

Очередь Qwen — число запросов, ожидающих свободного слота; выполняющиеся запросы и занятые слоты показывают текущую нагрузку. Эти данные поступают от llama.cpp и относятся ко всем клиентам сервера. Накопительные токены ввода, кэша и генерации также общие для всех клиентов со старта сервера. Скорость выводится в токенах в секунду по серверным метрикам последних обработок и не является прогнозом времени ожидания.

Для активного слота отчёт показывает ID задачи, заполнение контекста, лимит генерации и количество сгенерированных токенов, если сервер предоставляет это число. Значение лимита `-1` означает отсутствие ограничения генерации. В свободном слоте могут оставаться числа предыдущей задачи: они не означают, что эта задача продолжает выполняться. Если состояние изменилось между чтением слотов и метрик, повторите отчёт.

Статистика **Hermes** ведётся отдельно с момента установки плагина `model-monitor`: количество попыток вызова API, активные и успешные запросы, ошибки, прерванные или незавершённые попытки, вспомогательные вызовы и среднее время успешного ответа. Для активных запросов показываются самое длительное ожидание и оценка входных токенов. Фактические токены берутся из `usage` завершённых ответов; кэш входит во ввод, reasoning — в выход. Если данных нет, выводится «н/д», а не нулевой расход.

**Внутренняя очередь DeepSeek недоступна через используемый API.** Для него отчёт показывает доступность подключения и статистику вызовов самого Hermes. Отсутствие данных об облачной очереди не означает, что она пуста.

Модель может получить тот же структурированный отчёт через инструмент `model_report` с параметром `target`: `all`, `qwen` или `deepseek`. В Telegram для диагностики ожидания используйте `/modelstats`: эта команда не требует, чтобы занятая модель сначала вызвала инструмент. Проверки выполняют только GET-запросы к диагностическим endpoints, не запускают генерацию и не занимают слот. В отчёт и базу учёта не включаются тексты сообщений, промпты, ответы и API-ключи.

Исходники плагина находятся в `plugins/model-monitor` относительно каталога данных Hermes. Учёт хранится в `model-monitor/requests.sqlite3`, последний JSON-отчёт — в `model-monitor/latest.json`. После обновления Hermes проверьте сохранность команд переключения и обхода занятой сессии; локальные изменения сохранены в `model-shortcuts.patch`, `cron-list-command.patch` и `model-monitor-busy-commands.patch`.

Подробности задания сбора JSON без модели: [Сбор триггеров в суточный лог](Обмены→Выгрузка‐триггеров#сбор-триггеров-в-суточный-лог).

## 4. Подключение и конфигурация

```text
codex-local → адаптер на localhost → 172.30.30.100:8080/v1/responses → Qwen
```

Модель — **Qwen3.8-35B-A3B-Q4_K_M**, идентификатор:

```text
/mnt/models/Qwen3.8-35B-A3B-Distill/Qwen3.8-35B-A3B-Q4_K_M.gguf
```

Настройки Codex — **`codex-home/config.toml`**, каталог модели — **`codex-home/models.json`**. История и служебные данные остаются в `codex-home` рядом с запускателем. Исходники и `AGENTS.md` берутся из текущего проекта. Адаптер запускается вместе с Codex, слушает localhost, объединяет системные сообщения для совместимости с Qwen и завершается при выходе.

Прямой сервер на порту **8080** принимает проверенное подключение без ключа. `codex login` и вход OpenAI/Open WebUI для него не нужны. Ответы генерирует локальный сервер; автоматического перехода на облачную модель нет. По умолчанию включены `workspace-write` и подтверждения `on-request`.

`local-qwen` использует **`.env.direct.example`**: `http://172.30.30.100:8080/v1`, `QWEN_API_STYLE=openai`, `QWEN_AUTH=none`. Для `qwen-client` тот же режим можно выбрать явно:

```powershell
qwen-client --env "D:\Tools\local-qwen\.env.direct.example" models
qwen-client --env "D:\Tools\local-qwen\.env.direct.example" ask --input task.txt --output answer.txt
```

Для Open WebUI используются `.env` рядом с `qwen.py`, адрес `http://172.30.30.100:3000` и авторизация. Доступны API key в `QWEN_API_KEY`, интерактивный вход `qwen-client login` либо email/пароль в `.env` с последующим `login`. Под Windows сохранённая сессия DPAPI привязана к пользователю и компьютеру: после переноса нужен новый вход. Подробности — в `CHAT_CLIENT.md`.

Настройки загружаются из папки клиента. Относительные пути `--input` и `--output` отсчитываются от текущего каталога терминала; путь после `--env` из другого каталога указывайте полностью.

## 5. Разовое задание и другой агент

Из корня рабочего проекта:

```powershell
codex-local exec -s workspace-write --skip-git-repo-check "Прочитай AGENTS.md и объясни структуру проекта. Не меняй файлы и не запускай git."
```

Для задания UTF-8 из файла в cmd:

```cmd
codex-local exec -s workspace-write --skip-git-repo-check - < D:\Tasks\task.txt
```

Другому агенту передайте `AGENT_INSTRUCTIONS.md` и расположение клиента. Он запускает отдельный Codex на Qwen в рабочем проекте либо вызывает `qwen-client ask`. Основная модель, история чата и инструменты вызывающего агента автоматически не передаются.

`--skip-git-repo-check` позволяет работать вне Git-репозитория; запрет git задаётся правилами проекта. Соблюдайте `AGENTS.md`, включая ограничения на PowerShell и команды git.

## 6. Проверки и ошибки

Ответ модели и операции с тестовыми файлами проверены на Windows 09.10.2026 с Codex CLI 0.162.0. Переносимая настройка коротких команд в PowerShell и cmd проверена 10.10.2026 на копии папки с пробелами в пути.

| Ситуация | Решение |
| --- | --- |
| `codex-local` не найден | Из фактической папки клиента выполнить `.\setup.cmd`, полностью закрыть и заново открыть терминал. Проверить `where.exe codex-local`. |
| PowerShell блокирует `setup.ps1` | Использовать `.\setup.cmd` и заново открыть терминал. |
| После переноса запускается старая копия | Повторить setup из нового места; проверить `where.exe codex-local`. |
| Codex CLI not found | Установить Codex CLI и открыть новый терминал. |
| Python not found | Установить Python либо задать `QWEN_PYTHON` полным путём к `python.exe`. |
| Local Qwen request failed / timeout | Проверить сеть, порт `8080` и работу llama.cpp. |
| Открылся обычный Codex или Qwen Code | Использовать `codex-local` для локального Codex и `qwen-client` для текстового клиента. |
| Команды отклонены в read-only | Для `exec` явно добавить `-s workspace-write`. |


## Файлы для установки со страницы Wiki

Сохраните файлы ниже в одной постоянной папке `local-qwen`, а файлы конфигурации — в подпапке `codex-home`. Сохраните основную инструкцию выше как `README.md`. Один раз выполните **`.\setup.cmd`** из этой папки и заново откройте терминал. После этого запускайте **`codex-local`** из корня любого проекта.

### codex-local.cmd

<details>
<summary>Показать полный файл codex-local.cmd</summary>

```bat
@echo off
setlocal
if not exist "%~dp0codex-home\config.toml" (
  echo Missing codex-home\config.toml beside this launcher. 1>&2
  exit /b 1
)
if defined QWEN_PYTHON goto custom_python
if exist "%~dp0..\.graph-tests-venv\Scripts\python.exe" goto project_python
where py >nul 2>nul
if not errorlevel 1 goto python_launcher
where python >nul 2>nul
if not errorlevel 1 goto system_python
echo Python 3.11+ not found. Install Python or set QWEN_PYTHON. 1>&2
exit /b 1
:custom_python
"%QWEN_PYTHON%" "%~dp0codex_local.py" %*
exit /b %errorlevel%
:project_python
"%~dp0..\.graph-tests-venv\Scripts\python.exe" "%~dp0codex_local.py" %*
exit /b %errorlevel%
:python_launcher
py -3 "%~dp0codex_local.py" %*
exit /b %errorlevel%
:system_python
python "%~dp0codex_local.py" %*
exit /b %errorlevel%
```

</details>

### codex_local.py

<details>
<summary>Показать полный файл codex_local.py</summary>

```python
"""Start the real Codex CLI with a local Responses compatibility adapter."""
import json
import os
from pathlib import Path
import shutil
import subprocess
import sys
import threading
import urllib.error
import urllib.parse
import urllib.request
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

ROOT = Path(__file__).resolve().parent

def normalize(payload):
    instructions = []
    if payload.get('instructions'):
        instructions.append(payload.pop('instructions'))
    remaining = []
    for item in payload.get('input', []):
        if item.get('role') in ('system', 'developer'):
            content = item.get('content', '')
            if isinstance(content, list):
                instructions.extend(part.get('text', '') for part in content)
            else:
                instructions.append(content)
        else:
            remaining.append(item)
    if instructions:
        remaining.insert(0, {'type': 'message', 'role': 'system', 'content': [{'type': 'input_text', 'text': '\n\n'.join(instructions)}]})
    payload['input'] = remaining
    return payload

def main():
    if sys.version_info < (3, 11):
        raise RuntimeError('Codex local launcher requires Python 3.11+ (tomllib).')
    import tomllib
    home = ROOT / 'codex-home'
    config = tomllib.loads((home / 'config.toml').read_text(encoding='utf-8-sig'))
    provider_id = config['model_provider']
    provider = config['model_providers'][provider_id]
    backend = provider['base_url'].rstrip('/')
    parsed = urllib.parse.urlsplit(backend)
    if parsed.hostname != '172.30.30.100' or parsed.port != 8080 or parsed.scheme != 'http':
        raise RuntimeError('This launcher is configured for local Qwen at http://172.30.30.100:8080/v1; check codex-home/config.toml.')
    codex = (shutil.which('codex.exe') or shutil.which('codex.cmd')) if os.name == 'nt' else shutil.which('codex')
    if not codex:
        raise RuntimeError('Codex CLI not found. Install with npm install -g @openai/codex.')
    opener = urllib.request.build_opener(urllib.request.ProxyHandler({}))

    class Handler(BaseHTTPRequestHandler):
        protocol_version = 'HTTP/1.1'
        def log_message(self, *args):
            pass
        def do_POST(self):
            if self.path.split('?', 1)[0] != '/v1/responses':
                self.send_error(404, 'Only local Responses inference is supported')
                return
            try:
                raw = self.rfile.read(int(self.headers.get('Content-Length', 0)))
                if self.headers.get('Content-Encoding') not in (None, '', 'identity'):
                    self.send_error(415, 'Compressed request not supported by local adapter')
                    return
                payload = normalize(json.loads(raw))
                if payload.get('model') != config['model']:
                    self.send_error(400, 'This launcher only supports the configured local Qwen model')
                    return
                body = json.dumps(payload, ensure_ascii=False).encode('utf-8')
                req = urllib.request.Request(backend + '/responses', data=body, headers={'Content-Type': 'application/json', 'Accept': self.headers.get('Accept', 'text/event-stream')})
                try:
                    response = opener.open(req, timeout=300)
                except urllib.error.HTTPError as error:
                    response = error
                with response:
                    self.send_response(response.code)
                    self.send_header('Content-Type', response.headers.get('Content-Type', 'application/json'))
                    self.send_header('Connection', 'close')
                    self.end_headers()
                    while True:
                        chunk = response.readline()
                        if not chunk:
                            break
                        self.wfile.write(chunk)
                        self.wfile.flush()
                    self.close_connection = True
            except (BrokenPipeError, ConnectionResetError):
                pass
            except (OSError, ValueError, KeyError) as error:
                body = json.dumps({'error': {'message': 'Local Qwen request failed: ' + str(error), 'type': 'local_backend_error'}}).encode('utf-8')
                try:
                    self.send_response(502)
                    self.send_header('Content-Type', 'application/json')
                    self.send_header('Content-Length', str(len(body)))
                    self.end_headers()
                    self.wfile.write(body)
                except OSError:
                    pass

    server = ThreadingHTTPServer(('127.0.0.1', 0), Handler)
    server.daemon_threads = True
    thread = threading.Thread(target=server.serve_forever, daemon=True)
    thread.start()
    env = dict(os.environ)
    env['CODEX_HOME'] = str(home)
    for name in ('OPENAI_API_KEY', 'CODEX_API_KEY', 'OPENAI_BASE_URL'):
        env.pop(name, None)
    env['NO_PROXY'] = '127.0.0.1,localhost,172.30.30.100'
    args = ['--no-daemon', '-c', f'model_providers.{provider_id}.base_url=http://127.0.0.1:{server.server_port}/v1',
            '-c', f'model_provider={provider_id}', '-c', f'model={config["model"]}',
            '-c', f'model_catalog_json={home / "models.json"}'] + sys.argv[1:]
    if os.name == 'nt' and codex.lower().endswith('.cmd'):
        entry = Path(codex).parent / 'node_modules' / '@openai' / 'codex' / 'bin' / 'codex.js'
        node = shutil.which('node.exe')
        if not node or not entry.is_file():
            raise RuntimeError('Cannot locate the npm Codex entrypoint. Reinstall with npm install -g @openai/codex.')
        command = [node, str(entry), *args]
    else:
        command = [codex, *args]
    print('Codex CLI → локальная Qwen', flush=True)
    print(f"Модель: {config['model']}", flush=True)
    print(f'Сервер модели: {backend}; адаптер: 127.0.0.1:{server.server_port}', flush=True)
    try:
        result = subprocess.run(command, env=env)
        return result.returncode
    except KeyboardInterrupt:
        return 130
    finally:
        server.shutdown()
        server.server_close()

if __name__ == '__main__':
    sys.stdout.reconfigure(encoding='utf-8')
    try:
        sys.exit(main())
    except (RuntimeError, OSError, ValueError, KeyError) as error:
        print(f'Codex local: {error}', file=sys.stderr)
        sys.exit(1)
```

</details>

### codex-home/config.toml

<details>
<summary>Показать полный файл codex-home/config.toml</summary>

```toml
model = "/mnt/models/Qwen3.8-35B-A3B-Distill/Qwen3.8-35B-A3B-Q4_K_M.gguf"
model_provider = "local_qwen"
model_context_window = 262144
web_search = "disabled"
approval_policy = "on-request"
sandbox_mode = "workspace-write"

[windows]
sandbox = "unelevated"

[model_providers.local_qwen]
name = "Local Qwen via llama.cpp"
base_url = "http://172.30.30.100:8080/v1"
wire_api = "responses"
requires_openai_auth = false
supports_websockets = false

[tui]
screen_reader_detection_done = true
```

</details>

### codex-home/models.json

<details>
<summary>Показать полный файл codex-home/models.json</summary>

```json
{
  "models": [
    {
      "slug": "/mnt/models/Qwen3.8-35B-A3B-Distill/Qwen3.8-35B-A3B-Q4_K_M.gguf",
      "display_name": "Local Qwen3.8-35B-A3B-Q4_K_M",
      "description": "Local Qwen on 172.30.30.100:8080; no OpenAI inference.",
      "default_reasoning_level": "medium",
      "supported_reasoning_levels": [],
      "shell_type": "unified_exec",
      "visibility": "list",
      "supported_in_api": true,
      "priority": 0,
      "additional_speed_tiers": [],
      "service_tiers": [],
      "available_access_programs": {
        "cyber": [
          "standard"
        ]
      },
      "availability_nux": null,
      "upgrade": null,
      "model_messages": null,
      "include_skills_usage_instructions": false,
      "include_plugin_usage_instructions": false,
      "include_apps_usage_instructions": false,
      "default_reasoning_summary": "none",
      "support_verbosity": false,
      "default_verbosity": "low",
      "apply_patch_tool_type": "freeform",
      "web_search_tool_type": "text_and_image",
      "truncation_policy": {
        "mode": "tokens",
        "limit": 10000
      },
      "supports_image_detail_original": false,
      "context_window": 262144,
      "max_context_window": 262144,
      "comp_hash": null,
      "effective_context_window_percent": 95,
      "experimental_supported_tools": [],
      "input_modalities": [
        "text"
      ],
      "supports_search_tool": false,
      "supports_experimental_context": false,
      "use_responses_lite": false,
      "supports_reasoning_effort_updates": false,
      "node_repl_auto_review_required": true,
      "node_repl_disabled": false,
      "tool_mode": null,
      "multi_agent_version": null,
      "multi_agent_reasoning_effort": null,
      "base_instructions": "You are a coding agent running in Codex CLI with a local Qwen model. Answer in Russian unless the user requests another language. Complete authorized tasks using tools. Read and follow AGENTS.md in the working project. Inspect files before editing and verify results. Never claim to have run a command or changed a file without actually using a tool. On Windows always call exec_command with shell C:\\Windows\\System32\\cmd.exe and login false. Never launch PowerShell directly; follow the project hidden PowerShell wrapper if required. Do not run git commands or create agents unless the user explicitly asks. Do not reveal passwords or tokens. Keep replies concise, explain results and material limitations."
    }
  ]
}
```

</details>

### setup.ps1

<details>
<summary>Показать полный файл setup.ps1</summary>

```powershell
param([switch]$SessionOnly)

$ErrorActionPreference = 'Stop'
$clientFolder = $PSScriptRoot
$pythonArguments = @()
if ($env:QWEN_PYTHON) {
    $pythonExecutable = $env:QWEN_PYTHON
} elseif (Test-Path -LiteralPath (Join-Path $clientFolder '..\.graph-tests-venv\Scripts\python.exe')) {
    $pythonExecutable = Join-Path $clientFolder '..\.graph-tests-venv\Scripts\python.exe'
} elseif (Get-Command py.exe -ErrorAction SilentlyContinue) {
    $pythonExecutable = 'py.exe'
    $pythonArguments += '-3'
} elseif (Get-Command python.exe -ErrorAction SilentlyContinue) {
    $pythonExecutable = 'python.exe'
} else {
    throw 'Python not found. Install Python or set QWEN_PYTHON.'
}
$pythonArguments += Join-Path $clientFolder 'setup_path.py'
if ($SessionOnly) { $pythonArguments += '--session-only' }
& $pythonExecutable @pythonArguments
if ($LASTEXITCODE -ne 0) { throw 'Portable PATH setup failed.' }

$pathEntries = @($env:Path -split ';' | Where-Object {
    $_ -and $_.Trim().Trim('"').TrimEnd('\') -ine $clientFolder.TrimEnd('\')
})
$env:Path = (@($clientFolder) + $pathEntries) -join ';'
Write-Host 'Commands ready in this PowerShell: codex-local, local-qwen, qwen-client'
```

</details>

### setup.cmd

<details>
<summary>Показать полный файл setup.cmd</summary>

```bat
@echo off
setlocal
if defined QWEN_PYTHON goto custom_python
if exist "%~dp0..\.graph-tests-venv\Scripts\python.exe" goto project_python
where py >nul 2>nul
if not errorlevel 1 goto python_launcher
where python >nul 2>nul
if not errorlevel 1 goto system_python
echo Python 3.10+ not found. Install Python or set QWEN_PYTHON. 1>&2
exit /b 1
:custom_python
"%QWEN_PYTHON%" "%~dp0setup_path.py" %*
goto completed
:project_python
"%~dp0..\.graph-tests-venv\Scripts\python.exe" "%~dp0setup_path.py" %*
goto completed
:python_launcher
py -3 "%~dp0setup_path.py" %*
goto completed
:system_python
python "%~dp0setup_path.py" %*
:completed
if errorlevel 1 exit /b 1
endlocal & set "PATH=%~dp0;%PATH%"
echo Commands ready in cmd: codex-local, local-qwen, qwen-client
echo If you ran setup.cmd from PowerShell, close and reopen the terminal.
exit /b 0
```

</details>

### setup_path.py

<details>
<summary>Показать полный файл setup_path.py</summary>

```python
"""Register this portable folder in the current user's Windows PATH."""
from pathlib import Path
import argparse
import ctypes
import os
import sys
import winreg

ROOT = Path(__file__).resolve().parent


def path_with_folder(value):
    target = os.path.normcase(os.path.normpath(str(ROOT)))
    entries = []
    for entry in value.split(';'):
        normalized = os.path.normcase(os.path.normpath(os.path.expandvars(entry.strip().strip('"'))))
        if entry.strip() and normalized != target:
            entries.append(entry)
    return ';'.join([str(ROOT), *entries])


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('--session-only', action='store_true', help='Skip persistent user PATH registration; used by the shell wrappers.')
    args = parser.parse_args()
    for name in ('codex-local.cmd', 'qwen-client.cmd', 'local-qwen.cmd'):
        if not (ROOT / name).is_file():
            raise RuntimeError('Missing portable launcher: ' + name)
    if not args.session_only:
        with winreg.CreateKeyEx(winreg.HKEY_CURRENT_USER, 'Environment', 0, winreg.KEY_QUERY_VALUE | winreg.KEY_SET_VALUE) as key:
            try:
                current, kind = winreg.QueryValueEx(key, 'Path')
            except FileNotFoundError:
                current, kind = '', winreg.REG_EXPAND_SZ
            updated = path_with_folder(current)
            if updated != current:
                winreg.SetValueEx(key, 'Path', 0, kind, updated)
        result = ctypes.c_size_t()
        broadcast = ctypes.windll.user32.SendMessageTimeoutW
        broadcast.argtypes = [ctypes.c_void_p, ctypes.c_uint, ctypes.c_size_t, ctypes.c_wchar_p, ctypes.c_uint, ctypes.c_uint, ctypes.POINTER(ctypes.c_size_t)]
        broadcast.restype = ctypes.c_ssize_t
        broadcast(0xFFFF, 0x001A, 0, 'Environment', 0x0002, 3000, ctypes.byref(result))
        print('User PATH configured for: ' + str(ROOT))
    else:
        print('Session PATH folder: ' + str(ROOT))
    return 0


if __name__ == '__main__':
    try:
        sys.exit(main())
    except (OSError, RuntimeError) as error:
        print('Portable setup failed: ' + str(error), file=sys.stderr)
        sys.exit(1)
```

</details>

### qwen.py

<details>
<summary>Показать полный файл qwen.py</summary>

```python
"""Portable Open WebUI client. Python 3.10+; standard library only."""
import argparse
import ctypes
from ctypes import wintypes
import getpass
import json
import os
from pathlib import Path
import sys
import urllib.error
import urllib.parse
import urllib.request

ROOT = Path(__file__).resolve().parent

def load_settings(env_file):
    values = {}
    if env_file.exists():
        for number, raw in enumerate(env_file.read_text(encoding='utf-8-sig').splitlines(), 1):
            line = raw.strip()
            if not line or line.startswith('#'):
                continue
            if '=' not in line:
                raise ValueError(f'{env_file.name}:{number}: expected NAME=value')
            key, value = line.split('=', 1)
            key, value = key.strip(), value.strip()
            if len(value) >= 2 and value[0] == value[-1] and value[0] in ('"', "'"):
                value = value[1:-1]
            values[key] = value
    values.update({key: value for key, value in os.environ.items() if key.startswith('QWEN_')})
    api_style = values.get('QWEN_API_STYLE', 'openwebui').lower()
    auth = values.get('QWEN_AUTH', 'auto').lower()
    if api_style not in ('openwebui', 'openai') or auth not in ('auto', 'none'):
        raise ValueError('QWEN_API_STYLE must be openwebui/openai; QWEN_AUTH must be auto/none.')
    if api_style == 'openwebui' and auth == 'none':
        raise ValueError('This client requires authorization for Open WebUI; use QWEN_AUTH=auto.')
    base = values.get('QWEN_BASE_URL', '').rstrip('/')
    if not base:
        raise ValueError(f'QWEN_BASE_URL is missing. Copy .env.example to {env_file} and configure it.')
    parsed = urllib.parse.urlsplit(base)
    if parsed.scheme not in ('http', 'https') or not parsed.netloc or parsed.username or parsed.query or parsed.fragment:
        raise ValueError('QWEN_BASE_URL must be an HTTP(S) server URL without credentials, query or fragment.')
    token_file = Path(values.get('QWEN_TOKEN_FILE') or '.session.token')
    if not token_file.is_absolute():
        token_file = env_file.parent / token_file
    return {
        'base_url': base,
        'api_style': api_style,
        'auth': auth,
        'model': values.get('QWEN_MODEL', ''),
        'api_key': values.get('QWEN_API_KEY', ''),
        'email': values.get('QWEN_EMAIL', ''),
        'password': values.get('QWEN_PASSWORD', ''),
        'token_file': token_file.resolve(),
        'timeout': int(values.get('QWEN_TIMEOUT') or '180'),
        'max_tokens': int(values.get('QWEN_MAX_TOKENS') or '4096'),
        'use_proxy': values.get('QWEN_USE_PROXY', 'false').lower() in ('1', 'true', 'yes'),
    }

class Blob(ctypes.Structure):
    _fields_ = [('cbData', wintypes.DWORD), ('pbData', ctypes.POINTER(ctypes.c_ubyte))]

def windows_protect(data, decrypt=False):
    buffer = (ctypes.c_ubyte * len(data)).from_buffer_copy(data)
    source, target = Blob(len(data), buffer), Blob()
    crypt32 = ctypes.WinDLL('crypt32', use_last_error=True)
    kernel32 = ctypes.WinDLL('kernel32', use_last_error=True)
    kernel32.LocalFree.argtypes = [ctypes.c_void_p]
    kernel32.LocalFree.restype = ctypes.c_void_p
    fn = crypt32.CryptUnprotectData if decrypt else crypt32.CryptProtectData
    second_type = ctypes.c_void_p if decrypt else wintypes.LPCWSTR
    fn.argtypes = [ctypes.POINTER(Blob), second_type, ctypes.POINTER(Blob), ctypes.c_void_p, ctypes.c_void_p, wintypes.DWORD, ctypes.POINTER(Blob)]
    description = None if decrypt else 'Local Qwen session'
    if not fn(ctypes.byref(source), description, None, None, None, 1, ctypes.byref(target)):
        raise RuntimeError('Cannot decrypt session on this Windows account/computer. Run login here again.')
    try:
        return ctypes.string_at(target.pbData, target.cbData)
    finally:
        kernel32.LocalFree(ctypes.cast(target.pbData, ctypes.c_void_p))

def save_session(config, token):
    path = config['token_file']
    path.parent.mkdir(parents=True, exist_ok=True)
    record = {'base_url': config['base_url'], 'token': token}
    data = json.dumps(record).encode('utf-8')
    if os.name == 'nt':
        data = b'DPAPI\n' + windows_protect(data)
    else:
        data = b'JSON\n' + data
    fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600)
    with os.fdopen(fd, 'wb') as file:
        file.write(data)
    if os.name != 'nt':
        path.chmod(0o600)

def access_token(config):
    if config['auth'] == 'none':
        return None
    if config['api_key']:
        return config['api_key']
    path = config['token_file']
    if not path.exists():
        raise RuntimeError('Authorization missing. Set QWEN_API_KEY in .env or run login.')
    data = path.read_bytes()
    if data.startswith(b'DPAPI\n'):
        if os.name != 'nt':
            raise RuntimeError('This session belongs to Windows. Run login on this computer.')
        record = json.loads(windows_protect(data[6:], decrypt=True))
    elif data.startswith(b'JSON\n'):
        record = json.loads(data[5:])
    else:
        raise RuntimeError('Unknown session file format. Run login again.')
    if record.get('base_url') != config['base_url']:
        raise RuntimeError('Session belongs to a different server. Run login for the configured QWEN_BASE_URL.')
    return record['token']

def request(config, path, payload=None, authenticated=True, timeout=None):
    headers = {'Accept': 'application/json'}
    if authenticated:
        token = access_token(config)
        if token:
            headers['Authorization'] = 'Bearer ' + token
    body = None
    if payload is not None:
        headers['Content-Type'] = 'application/json'
        body = json.dumps(payload, ensure_ascii=False).encode('utf-8')
    req = urllib.request.Request(config['base_url'] + path, data=body, headers=headers)
    opener = urllib.request.build_opener() if config['use_proxy'] else urllib.request.build_opener(urllib.request.ProxyHandler({}))
    try:
        with opener.open(req, timeout=timeout or config['timeout']) as response:
            return json.load(response)
    except urllib.error.HTTPError as error:
        if error.code == 401:
            detail = 'Check QWEN_API_KEY or run login again; for login, check email/password.'
        elif error.code == 403:
            detail = 'Check account permissions and API endpoint restrictions in Open WebUI.'
        else:
            detail = 'Check server availability, model ID and Open WebUI logs.'
        raise RuntimeError(f'HTTP {error.code} at {path}. {detail}') from None
    except urllib.error.URLError:
        raise RuntimeError('Cannot reach Open WebUI. Check QWEN_BASE_URL, network/VPN and server.') from None

def run_chat(config, args):
    model = args.model or config['model']
    if not model:
        raise ValueError('QWEN_MODEL is missing. Run models and configure it first.')
    messages = [{'role': 'system', 'content': args.system}] if args.system else []
    print('Qwen — чат в терминале')
    print(f"Сервер: {config['base_url']}")
    print(f'Модель: {model}')
    print('Пишите сообщения и нажимайте Enter. /exit — выход, /clear — новый разговор, /multi — несколько строк.')
    while True:
        try:
            text = input('\nВы> ').strip()
        except (EOFError, KeyboardInterrupt):
            print('\nЧат завершён.')
            return
        if not text:
            continue
        if text.lower() in ('/exit', '/quit'):
            print('Чат завершён.')
            return
        if text.lower() == '/clear':
            messages = [{'role': 'system', 'content': args.system}] if args.system else []
            print('Начат новый разговор.')
            continue
        if text.lower() == '/help':
            print('/exit — выход; /clear — очистить контекст; /multi — ввод до строки с одной точкой.')
            continue
        if text.lower() == '/multi':
            print('Вводите текст. Одна точка на отдельной строке завершает ввод.')
            lines = []
            try:
                while True:
                    line = input('... ')
                    if line == '.':
                        break
                    lines.append(line)
            except KeyboardInterrupt:
                print('\nВвод отменён.')
                continue
            except EOFError:
                print('\nЧат завершён.')
                return
            text = '\n'.join(lines).strip()
            if not text:
                continue
        pending = messages + [{'role': 'user', 'content': text}]
        try:
            print('Qwen думает...', flush=True)
            result = request(config, '/api/chat/completions' if config['api_style'] == 'openwebui' else '/chat/completions', {
                'model': model, 'messages': pending, 'stream': False,
                'max_tokens': args.max_tokens or config['max_tokens'],
            }, timeout=args.timeout)
            choices = result.get('choices') or []
            answer = choices[0].get('message', {}).get('content') if choices else None
            if not isinstance(answer, str) or not answer.strip():
                raise RuntimeError('Модель не вернула текст. Увеличьте --max-tokens или проверьте сервер.')
            messages = pending + [{'role': 'assistant', 'content': answer}]
            print('\nQwen> ' + answer, flush=True)
        except KeyboardInterrupt:
            print('\nЗапрос прерван. Можно написать другое сообщение.')
        except (RuntimeError, OSError, ValueError, KeyError) as error:
            print(f'Ошибка: {error}', file=sys.stderr)

def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('--env', type=Path, default=ROOT / '.env', help='Config file; default: .env beside qwen.py (independent of working directory).')
    sub = parser.add_subparsers(dest='command', required=True)
    sub.add_parser('status', help='Show server/config/auth method without exposing secrets.')
    login = sub.add_parser('login', help='Sign in interactively or with QWEN_EMAIL/QWEN_PASSWORD; save a session token.')
    login.add_argument('--stdin', action='store_true', help='Read one email/password JSON object from stdin instead of prompting.')
    login.add_argument('--email', help='Account email (password is never accepted as a CLI argument).')
    sub.add_parser('models', help='List model IDs visible to your account.')
    chat = sub.add_parser('chat', help='Interactive terminal conversation with in-memory context; /exit to quit.')
    chat.add_argument('--model', help='Override QWEN_MODEL.')
    chat.add_argument('--system', help='Optional instruction for the whole conversation.')
    chat.add_argument('--max-tokens', type=int, help='Override QWEN_MAX_TOKENS.')
    chat.add_argument('--timeout', type=int, help='Override QWEN_TIMEOUT.')
    ask = sub.add_parser('ask', help='Send text to the model; return answer to stdout or a file.')
    prompt = ask.add_mutually_exclusive_group(required=True)
    prompt.add_argument('--prompt', help='Short prompt text.')
    prompt.add_argument('--input', help='UTF-8 prompt file, or - for stdin.')
    ask.add_argument('--output', type=Path, help='Write the text answer to this file.')
    ask.add_argument('--system', help='Optional system instruction.')
    ask.add_argument('--model', help='Override QWEN_MODEL.')
    ask.add_argument('--max-tokens', type=int, help='Override QWEN_MAX_TOKENS.')
    ask.add_argument('--timeout', type=int, help='Override QWEN_TIMEOUT, in seconds.')
    ask.add_argument('--json', action='store_true', help='Print full response JSON to stdout (output file still contains answer text).')
    args = parser.parse_args()
    config = load_settings(args.env.resolve())
    if args.command == 'status':
        print(json.dumps({
            'env_file': str(args.env.resolve()), 'base_url': config['base_url'], 'model': config['model'],
            'api_style': config['api_style'],
            'auth': 'none' if config['auth'] == 'none' else ('api_key' if config['api_key'] else ('session_file' if config['token_file'].exists() else 'not_configured')),
            'token_file': str(config['token_file']), 'timeout': config['timeout'], 'max_tokens': config['max_tokens'],
            'status_checks_network': False,
        }, ensure_ascii=False, indent=2))
    elif args.command == 'login':
        if config['api_style'] != 'openwebui':
            raise RuntimeError('login is for Open WebUI only. For a direct API use QWEN_AUTH=none or its server API key.')
        if args.stdin:
            credentials = json.loads(sys.stdin.readline())
            email, password = credentials['email'], credentials['password']
            credentials.clear()
        else:
            email = args.email or config['email']
            password = config['password']
            if not email and sys.stdin.isatty():
                email = input('Open WebUI email: ').strip()
            if not password and sys.stdin.isatty():
                password = getpass.getpass('Open WebUI password: ')
            if not email or not password:
                raise RuntimeError('Login needs a terminal prompt, QWEN_EMAIL/QWEN_PASSWORD, or login --stdin with JSON. Do not pass passwords on the command line.')
        result = request(config, '/api/v1/auths/signin', {'email': email, 'password': password}, authenticated=False, timeout=30)
        token = result.get('token')
        if not token:
            raise RuntimeError('Server did not return a login token.')
        save_session(config, token)
        print(json.dumps({'authenticated': True, 'token_file': str(config['token_file']), 'storage': 'Windows DPAPI' if os.name == 'nt' else 'file permissions 0600', 'expires_at': result.get('expires_at'), 'api_key_takes_priority': bool(config['api_key'])}, ensure_ascii=False))
    elif args.command == 'models':
        result = request(config, '/api/models' if config['api_style'] == 'openwebui' else '/models', timeout=30)
        print(json.dumps([{'id': model.get('id'), 'name': model.get('name')} for model in result.get('data', [])], ensure_ascii=False, indent=2))
    elif args.command == 'chat':
        run_chat(config, args)
    else:
        model = args.model or config['model']
        if not model:
            raise ValueError('QWEN_MODEL is missing. Run models and put the exact id in .env.')
        if args.input == '-':
            text = sys.stdin.read()
        elif args.input:
            text = Path(args.input).read_text(encoding='utf-8-sig')
        else:
            text = args.prompt
        if not text.strip():
            raise ValueError('Prompt is empty.')
        messages = []
        if args.system:
            messages.append({'role': 'system', 'content': args.system})
        messages.append({'role': 'user', 'content': text})
        result = request(config, '/api/chat/completions' if config['api_style'] == 'openwebui' else '/chat/completions', {
            'model': model, 'messages': messages, 'stream': False,
            'max_tokens': args.max_tokens or config['max_tokens'],
        }, timeout=args.timeout)
        choices = result.get('choices') or []
        answer = choices[0].get('message', {}).get('content') if choices else None
        if not isinstance(answer, str) or not answer.strip():
            raise RuntimeError('No answer text returned. Check model availability or increase --max-tokens.')
        if args.output:
            args.output.parent.mkdir(parents=True, exist_ok=True)
            args.output.write_text(answer, encoding='utf-8')
        print(json.dumps(result, ensure_ascii=False) if args.json else answer)

if __name__ == '__main__':
    sys.stdin.reconfigure(encoding='utf-8')
    sys.stdout.reconfigure(encoding='utf-8')
    sys.stderr.reconfigure(encoding='utf-8')
    try:
        main()
    except (RuntimeError, OSError, ValueError, KeyError, IndexError) as error:
        print(f'Qwen client: {error}', file=sys.stderr)
        sys.exit(1)
```

</details>

### qwen-client.cmd

<details>
<summary>Показать полный файл qwen-client.cmd</summary>

```bat
@echo off
setlocal
if "%~1"=="" goto interactive
if defined QWEN_PYTHON goto custom_python
if exist "%~dp0..\.graph-tests-venv\Scripts\python.exe" goto project_python
where py >nul 2>nul
if not errorlevel 1 goto python_launcher
where python >nul 2>nul
if not errorlevel 1 goto system_python
echo Python 3.10+ not found. Install Python or set QWEN_PYTHON to python.exe. 1>&2
exit /b 1
:custom_python
"%QWEN_PYTHON%" "%~dp0qwen.py" %*
exit /b %errorlevel%
:project_python
"%~dp0..\.graph-tests-venv\Scripts\python.exe" "%~dp0qwen.py" %*
exit /b %errorlevel%
:python_launcher
py -3 "%~dp0qwen.py" %*
exit /b %errorlevel%
:system_python
python "%~dp0qwen.py" %*
exit /b %errorlevel%
:interactive
call "%~dp0qwen-client.cmd" --env "%~dp0.env.direct.example" chat
exit /b %errorlevel%
```

</details>

### local-qwen.cmd

<details>
<summary>Показать полный файл local-qwen.cmd</summary>

```bat
@echo off
setlocal
call "%~dp0qwen-client.cmd" --env "%~dp0.env.direct.example" chat %*
exit /b %errorlevel%
```

</details>

### .env.example

<details>
<summary>Показать полный файл .env.example</summary>

```dotenv
# Copy this file to .env beside qwen.py. Environment variables override this file.
QWEN_API_STYLE=openwebui
QWEN_AUTH=auto
QWEN_BASE_URL=http://172.30.30.100:3000
QWEN_MODEL=/mnt/models/Qwen3.8-35B-A3B-Distill/Qwen3.8-35B-A3B-Q4_K_M.gguf

# Option A: API key from Open WebUI Settings > Account (no login command needed).
QWEN_API_KEY=

# Option B: login command. Password can be entered interactively; storage is optional.
QWEN_EMAIL=
QWEN_PASSWORD=
# Relative to this .env; created by login. Windows encrypts it with DPAPI.
QWEN_TOKEN_FILE=.session.token

QWEN_TIMEOUT=180
QWEN_MAX_TOKENS=4096
# Direct connection by default; set true only if this server requires your HTTP proxy.
QWEN_USE_PROXY=false
```

</details>

### .env.direct.example

<details>
<summary>Показать полный файл .env.direct.example</summary>

```dotenv
# Direct llama.cpp API. On this server it was tested without authorization.
# This file can be used directly: qwen.cmd --env .env.direct.example models
QWEN_API_STYLE=openai
QWEN_BASE_URL=http://172.30.30.100:8080/v1
QWEN_MODEL=/mnt/models/Qwen3.8-35B-A3B-Distill/Qwen3.8-35B-A3B-Q4_K_M.gguf
QWEN_AUTH=none
QWEN_API_KEY=
QWEN_TIMEOUT=180
QWEN_MAX_TOKENS=4096
QWEN_USE_PROXY=false
```

</details>

### .gitignore

<details>
<summary>Показать полный файл .gitignore</summary>

```gitignore
.env
.session.token
*.token
*.dpapi
__pycache__/
work/
codex-home/*
!codex-home/config.toml
!codex-home/models.json
```

</details>

### AGENT_INSTRUCTIONS.md

<details>
<summary>Показать полный файл AGENT_INSTRUCTIONS.md</summary>

```markdown
# Работа агента с локальной Qwen

## Размещение и настройка

Папка `local-qwen` размещается в одном постоянном месте, например `D:\Tools\local-qwen`. Копировать её внутрь каждого проекта не требуется. Скрипты настройки переносятся вместе с папкой.

Один раз из фактической папки клиента выполни `setup.cmd` (в PowerShell — `.\setup.cmd`) и полностью закрой и заново открой терминал. Setup добавляет расположение папки в пользовательский `Path`, сохраняя остальные записи. После переноса повтори setup из нового расположения.

Для текущего PowerShell без повторного открытия можно выполнить `.\setup.ps1`. Временная настройка только текущей сессии — `.\setup.ps1 -SessionOnly`. Для инструмента выполнения команд можно передать окружение с папкой клиента в `PATH` без изменения пользовательского Path.

## Codex CLI на Qwen

Запускай **`codex-local` из корня нужного проекта**; для инструмента выполнения команд задай каталог проекта как `workdir`. Не добавляй `--cd ..`: текущий каталог уже является проектом. Из другого каталога укажи `--cd "<проект>"`. До настройки Path можно вызвать полный путь к `codex-local.cmd` с рабочим каталогом проекта.

Для отдельного задания: `codex-local exec -s workspace-write --skip-git-repo-check "<задание>"`. Для файла UTF-8 в cmd: `codex-local exec -s workspace-write --skip-git-repo-check - < "<файл задания>"`.

Запуск использует отдельный `CODEX_HOME` в папке клиента, каталог только с Qwen и адаптер к `http://172.30.30.100:8080/v1/responses`. API key и вход OpenAI/Open WebUI не нужны. Настройки Codex — в `codex-home/config.toml`; `.env` относится к текстовому клиенту. Не подменяй локальную Qwen облачной моделью, обычным Codex или Qwen Code.

Соблюдай `AGENTS.md` рабочего проекта. Не запускай PowerShell напрямую, не выполняй git и не создавай агентов без явного задания пользователя. Запуск создаёт отдельный процесс Codex; основная модель вызывающего агента не меняется.

## Обычный чат и текстовые задания

Для разговора запускай **`local-qwen`**: прямой сервер, `.env.direct.example`, ключ не нужен, контекст сохраняется до `/exit`. Для клиента с настройками `.env` используй **`qwen-client`**; имя `qwen` относится к отдельно установленному Qwen Code.

Команды: `qwen-client status`, `qwen-client models`, `qwen-client chat`, `qwen-client ask --input "<задание>" --output "<ответ>"`. Для прямого режима перед командой поставь `--env "<абсолютный путь к клиенту>\.env.direct.example"`.

Настройки загружаются рядом с `qwen.py`; относительные пути задания и ответа отсчитываются от рабочего каталога процесса. Не выводи `.env`, пароли или токены в чат и журналы. Для Open WebUI используй разрешённый API key либо попроси владельца выполнить `login`; на другом компьютере DPAPI-сессия требует нового входа.

Подготовь UTF-8 файл с целью, выбранным контекстом и ожидаемым результатом. Для больших ответов используй `--max-tokens 8192`, для долгих запросов — `--timeout 300`. Клиент сам не выполняет код и не получает историю чата или доступ к файлам автоматически. Проверь ответ по исходникам и правилам проекта, затем применяй изменения. Не выдавай собственный ответ за результат Qwen.
```

</details>

### CHAT_CLIENT.md

<details>
<summary>Показать полный файл CHAT_CLIENT.md</summary>

````markdown
# Чат-клиент Qwen: установка через Path

Разместите всю папку `local-qwen` в одном постоянном месте, например **`D:\Tools\local-qwen`**. Копировать её внутрь каждого проекта не требуется.

Один раз откройте PowerShell в этой папке и выполните:

```powershell
.\setup.cmd
```

**Полностью закройте и заново откройте терминал.** Setup добавляет фактическую папку в пользовательский **`Path`**. После этого из любого проекта доступны `codex-local`, `local-qwen` и `qwen-client`.

Для обычного чата через прямой сервер без ключа выполните:

```powershell
local-qwen
```

Для чата с настройками `.env` рядом с `qwen.py`: `qwen-client chat`. Контекст текущего разговора хранится до выхода. Команды: `/exit`, `/clear`, `/help`; `/multi` включает ввод нескольких строк, который завершается отдельной строкой с точкой.

При переносе папки снова выполните `setup.cmd` из нового расположения и заново откройте терминал. Конфигурация и скрипты остаются рядом с клиентом. Windows хранит `Path` отдельно от папки.

## Прямое подключение к llama.cpp без API key

На нашем сервере доступны два подключения: Open WebUI на порту `3000` с авторизацией и llama.cpp на порту `8080` с OpenAI-совместимым API. 09.10.2026 прямой запрос к `http://172.30.30.100:8080/v1/chat/completions` принят без заголовка Authorization и вернул ответ Qwen. Для этого подключения получать ключ Open WebUI не требуется.

Из папки клиента можно сразу выполнить:

```cmd
qwen-client.cmd --env .env.direct.example models
qwen-client.cmd --env .env.direct.example ask --input examples\task.txt
```

Чтобы сделать прямое подключение основным, сохраните текущий `.env`, если он нужен, и скопируйте `.env.direct.example` в `.env`. Далее выполняйте обычные `qwen-client.cmd models` и `qwen-client.cmd ask ...` без `--env` и без `login`. Для этого режима нужны значения:

```dotenv
QWEN_API_STYLE=openai
QWEN_BASE_URL=http://172.30.30.100:8080/v1
QWEN_MODEL=/mnt/models/Qwen3.8-35B-A3B-Distill/Qwen3.8-35B-A3B-Q4_K_M.gguf
QWEN_AUTH=none
```

`QWEN_AUTH=none` отключает передачу ключа и чтение файла сессии. Если авторизация включена на самом сервере llama.cpp, задайте `QWEN_AUTH=auto` и его реальный ключ в `QWEN_API_KEY`; ключ Open WebUI относится к другому сервису. [Документация llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md).

Другие программы могут использовать OpenAI SDK напрямую. Для отдельного Python-скрипта установите пакет командой `python -m pip install openai`, затем сохраните и запустите:

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://172.30.30.100:8080/v1",
    api_key="not-needed",
)
response = client.chat.completions.create(
    model="/mnt/models/Qwen3.8-35B-A3B-Distill/Qwen3.8-35B-A3B-Q4_K_M.gguf",
    messages=[{"role": "user", "content": "Сколько будет 17 + 25?"}],
)
print(response.choices[0].message.content)
```

`not-needed` здесь — непустая заглушка для SDK. На проверенном прямом сервере ключ не проверяется. Основной переносимый клиент `qwen.py` по-прежнему работает без установки пакета `openai`.

Шаги ниже описывают подключение через Open WebUI; для прямого режима используйте шаблон `.env.direct.example` вместо `.env.example` и пропустите раздел авторизации.

## 1. Быстрый запуск после setup

Из каталога любого проекта:

```powershell
local-qwen
```

Для настроенного подключения из `.env` рядом с `qwen.py`:

```powershell
qwen-client status
qwen-client models
qwen-client ask --input task.txt --output answer.txt
```

`status` показывает настройки без секретов и не обращается к серверу. `models` проверяет сеть и авторизацию. Если требуется прямой режим, перед командой укажите `--env "D:\Tools\local-qwen\.env.direct.example"`.

## 2. Что установить на новом компьютере

Нужен **Python 3.10 или новее**. Если команда `py -3 --version` или `python --version` уже показывает подходящую версию, установка не требуется. В текущем проекте используется существующий `.graph-tests-venv`; в новом проекте создавать такой каталог не нужно.

Для Windows установите Python с [официальной страницы](https://www.python.org/downloads/windows/), откройте новый терминал после установки и проверьте:

```cmd
py -3 --version
```

Если Python доступен только командой `python`, проверьте `python --version`. Запускатель умеет использовать оба варианта.

`pip install`, виртуальное окружение, OpenAI SDK, Ollama и загрузка весов на клиентский компьютер не нужны. Скрипт использует только стандартную библиотеку Python.

## 3. Постоянная папка клиента

Распакуйте `local-qwen-portable.zip` в любое постоянное место. В примере файлы лежат в **`D:\Tools\local-qwen`**, включая `setup.cmd`, `setup.ps1`, `setup_path.py`, запускатели, `qwen.py`, шаблоны `.env` и `codex-home`.

Из этой папки один раз выполните **`.\setup.cmd`** в PowerShell либо `setup.cmd` в cmd, затем заново откройте терминал. Если исходники берутся со страницы Wiki, сохраните файлы под указанными именами в одной папке с подпапкой `codex-home`; выполните тот же setup.

## 4. Создать и заполнить .env

На новом компьютере откройте cmd в папке клиента:

```cmd
cd /d D:\Tools\local-qwen
if not exist .env copy .env.example .env
notepad .env
```

Файл должен называться **`.env`**, а не `.env.txt`. Его расположение — рядом с `qwen.py`. Содержимое для нашего сервера:

```dotenv
QWEN_BASE_URL=http://172.30.30.100:3000
QWEN_MODEL=/mnt/models/Qwen3.8-35B-A3B-Distill/Qwen3.8-35B-A3B-Q4_K_M.gguf
QWEN_API_KEY=
QWEN_EMAIL=
QWEN_PASSWORD=
QWEN_TOKEN_FILE=.session.token
QWEN_TIMEOUT=180
QWEN_MAX_TOKENS=4096
QWEN_USE_PROXY=false
```

Адрес указывается без `/api` и `/chat/completions`: клиент добавляет пути сам. `QWEN_MODEL` — точный **API id**, а не краткое название в интерфейсе. Значения с пробелами можно заключать в одинарные или двойные кавычки. Подстановка переменных и комментарии в конце строки не поддерживаются; комментарий должен занимать отдельную строку с `#`.

Настройте **один** способ авторизации из следующего раздела.

## 5. Авторизация

### Вариант A — API key в .env для агентов и переноса

1. Откройте Open WebUI в браузере и войдите в свою учётную запись.
2. Откройте **Settings → Account → API keys**, раскройте **Show** рядом с Secrets и скопируйте существующий ключ; если ключа ещё нет, создайте его.
3. В `.env` заполните `QWEN_API_KEY=ваш_ключ`. Поля `QWEN_EMAIL` и `QWEN_PASSWORD` оставьте пустыми.
4. Сохраните файл и выполните `qwen-client.cmd models`. Команда `login` для этого варианта не нужна.

Если API keys отсутствует, администратор проверяет **Settings → Admin → Authentication → API Keys** и разрешение API Keys для вашей группы. Создание нового ключа заменяет предыдущий ключ того же аккаунта — для уже работающего подключения используйте имеющийся. [Настройка API keys Open WebUI](https://docs.openwebui.com/features/authentication-access/api-keys/).

Ключ в `.env` читается клиентом автоматически; отдельно «активировать» или импортировать `.env` в терминале не требуется. Этот способ подходит для другого агента без интерактивного ввода и для нового компьютера. `.env` с ключом является секретным файлом; `.gitignore` в папке исключает его из отслеживания, но не шифрует файл.

### Вариант B — вход с паролем в терминале

Если API key не настроен, оставьте `QWEN_API_KEY` пустым и выполните:

```cmd
qwen-client.cmd login
```

Введите email, затем пароль при запросе. При вводе пароль не отображается и в файлы не записывается. После успешного входа появится `.session.token`; затем выполните:

```cmd
qwen-client.cmd models
```

Под Windows `.session.token` зашифрован DPAPI и привязан к пользователю Windows на этом компьютере. Другой терминал и другой агент под тем же пользователем могут использовать его сразу. На другом компьютере или под другой учётной записью Windows снова выполните `login`. На Linux/macOS сессия записывается как секретный файл с правами `0600`.

### Вариант C — email и пароль в .env для входа без диалога

Для среды, где невозможно ответить на приглашение, можно заполнить:

```dotenv
QWEN_API_KEY=
QWEN_EMAIL=your-account@example.org
QWEN_PASSWORD=your-password
```

Затем выполните `qwen-client.cmd login` и `qwen-client.cmd models`. Команда `login` прочитает email и пароль из `.env` и сохранит сессию. Команды `ask` и `models` сами не выполняют вход; после истечения сессии надо снова запустить `login`.

Пароль в таком `.env` хранится открытым текстом. После входа можно очистить `QWEN_PASSWORD`, сохранив токен. Для постоянной автоматизации удобнее вариант A.

**Приоритет авторизации:** непустой `QWEN_API_KEY` используется первым; иначе используется `.session.token`. Если ключ неверный, `login` не исправит вызовы, пока вы не замените или не очистите `QWEN_API_KEY`.

## 6. Проверить подключение

```cmd
qwen-client.cmd status
qwen-client.cmd models
qwen-client.cmd ask --input examples\task.txt --output work\answer.txt
```

Если нужная модель имеет другой `id`, скопируйте значение из вывода `models` в `QWEN_MODEL` в `.env`. Повторите запрос. Все команды при успехе завершаются с кодом `0`, при ошибке — с ненулевым кодом и сообщением в stderr.

## 7. Отправить своё задание

Создайте файл задания в UTF-8:

```cmd
notepad work\task.txt
```

Вставьте цель, исходные данные или нужный фрагмент кода, ограничения и ожидаемый формат ответа. Сохраните файл и выполните:

```cmd
qwen-client.cmd ask --input work\task.txt --output work\answer.txt --max-tokens 8192 --timeout 300
type work\answer.txt
```

Короткий вопрос можно передать прямо в командной строке:

```cmd
qwen-client.cmd ask --prompt "Ответь кратко: сколько будет 17 + 25?"
```

Для программного разбора ответа добавьте `--json`: stdout будет содержать полный JSON ответа. `--output` при этом сохраняет только текст ответа. Через `--system "текст"` можно добавить системную инструкцию для конкретного запроса.

Каждый вызов `ask` передаёт новый запрос с указанным текстом. История предыдущих вызовов `ask`, содержимое проекта и файлы из текущего каталога автоматически не добавляются. Если нужен предыдущий ответ или исходники, включите их в следующий файл задания. Интерактивный режим `chat` сохраняет контекст текущего разговора в памяти.

## 8. Path и перенос

Основная настройка: **`.\setup.cmd`** из фактической папки клиента и повторное открытие терминала. Она регистрирует текущее расположение в пользовательском `Path`. После копирования в новое место повторите setup оттуда.

Для настройки в текущем PowerShell без его повторного открытия используйте `.\setup.ps1`. Временный вариант без сохранения пользовательского Path: `.\setup.ps1 -SessionOnly` либо `setup.cmd --session-only` в cmd.

Настройки загружаются из папки клиента, а относительные пути `--input` и `--output` — из текущего каталога проекта. Файл настроек из другого каталога выбирайте полным путём: `qwen-client --env "D:\Tools\local-qwen\.env.direct.example" models`.

## 9. Подключить другого агента

Другому агенту нужен доступ к этой папке, Python и возможность запускать команды. Запускайте команды с рабочим каталогом нужного проекта. Дайте ему файл `AGENT_INSTRUCTIONS.md` или поместите следующий текст в инструкции своего проекта:

```text
Для задач через локальную Qwen используй клиент <абсолютный путь>/local-qwen/qwen.py.
Настройки и авторизация находятся в соседнем .env; содержимое секретов не выводи.
Проверь подключение командами status и models.
Создай UTF-8 файл с заданием и выбранным контекстом проекта.
Запусти ask --input <абсолютный файл задания> --output <абсолютный файл ответа>.
Прочитай результат, проверь и примени изменения по правилам проекта.
Для каждого агента используй отдельные файлы заданий и ответов.
```

Например, агент в Windows может выполнить:

```cmd
"D:\Tools\local-qwen\qwen-client.cmd" ask --input "D:\Tasks\agent-1-task.txt" --output "D:\Tasks\agent-1-answer.txt" --max-tokens 8192
```

Агент под другой учётной записью Windows выполняет свой `login` или использует разрешённый ему API key. Агент внутри контейнера, WSL или на другом компьютере использует пути и Python **своей среды**, а также должен видеть сервер по сети. Windows DPAPI-сессию для этих сред перенести нельзя; используйте вариант A или новый вход.

Этот клиент позволяет агенту обращаться к Qwen как к отдельной модели. Он не переключает основную модель самого агента и не передаёт Qwen инструменты доступа к вашим файлам автоматически.

## 10. Другой проект или компьютер

Для другого проекта на том же компьютере перейдите в его каталог и используйте короткие команды. Копировать папку клиента в проект не требуется.

Для другого компьютера или нового расположения скопируйте всю папку, выполните **`.\setup.cmd`** из нового места и заново откройте терминал. На новом компьютере установите Python; для `codex-local` также нужны Node.js и Codex CLI. Проверьте доступ к серверу через сеть или VPN.

Рабочий `.env` с API key можно перенести по защищённому каналу; сессия Windows DPAPI на другом компьютере или под другим пользователем требует нового `login`. Чистый архив не содержит рабочих секретов и сессий. На сервере адрес и модель остаются прежними.

В Linux/macOS пользовательский Windows Path и `.cmd` не применяются: клиент вызывается как `python3 /path/to/local-qwen/qwen.py`. Эта среда здесь не проверялась.

## 11. Ошибки и что делать

| Сообщение или ситуация | Действие |
| --- | --- |
| Python not found | Установить Python, открыть новый терминал или задать `QWEN_PYTHON` |
| QWEN_BASE_URL is missing | Создать `.env` рядом с `qwen.py` или указать `--env` |
| Authorization missing | Заполнить API key или выполнить `login` |
| HTTP 401 | Проверить API key; для сессии выполнить новый `login`; при входе проверить email/пароль |
| HTTP 403 | Проверить права аккаунта, разрешение API keys и ограничения маршрутов; клиенту нужны `/api/models` и `/api/chat/completions` |
| Cannot decrypt session | Выполнить `login` под текущим пользователем на текущем компьютере |
| Session belongs to a different server | Выполнить `login` после изменения `QWEN_BASE_URL` |
| Cannot reach Open WebUI или timeout | Открыть адрес в браузере, проверить LAN/VPN, порт 3000 и работу сервера; при долгом ответе увеличить `--timeout` |
| Модель не найдена или HTTP 400/404/500 | Выполнить `models`, проверить точный id и журнал сервера |
| No answer text returned | Проверить модель и увеличить `--max-tokens`, если лимит исчерпан до текстового ответа |
| Из другого каталога не найден файл задания | Указать абсолютные `--input` и `--output` |
| Настройки неожиданно отличаются | Проверить путь `.env` через `status` и переопределения `QWEN_*` в окружении |

## 12. Проверки и протокол

В режиме `QWEN_API_STYLE=openwebui` клиент использует `POST /api/v1/auths/signin` для входа, `GET /api/models` для списка моделей и `POST /api/chat/completions` для запроса. Авторизация передаётся как Bearer token. [Описание API Open WebUI](https://docs.openwebui.com/reference/api-endpoints/).

В режиме `QWEN_API_STYLE=openai` к базовому URL с `/v1` добавляются `/models` и `/chat/completions`. При `QWEN_AUTH=none` заголовок авторизации не отправляется; команда `login` в этом режиме не используется.

Файл `.env` не требует отдельного пакета: чтение реализовано в клиенте. По умолчанию запросы к локальному серверу идут без системного HTTP-прокси; `QWEN_USE_PROXY=true` включает его при необходимости.

Актуальность: 09.10.2026. Проверены настройки из `.env`, запуск из другого каталога, копирование папки в путь с пробелами, использование сессии и Bearer token через `QWEN_API_KEY`, получение списка моделей и тестового ответа.
````

</details>

### examples/task.txt

<details>
<summary>Показать полный файл examples/task.txt</summary>

```text
Ответь одной строкой: Подключение Qwen работает. 17 + 25 = 42.
```

</details>

