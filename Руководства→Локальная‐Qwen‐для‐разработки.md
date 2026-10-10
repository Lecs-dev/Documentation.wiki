`codex-local.cmd` запускает настоящий Codex CLI с моделью **Qwen3.8-35B-A3B-Q4_K_M** на вашем сервере `172.30.30.100:8080`. Вы задаёте задания в терминале; Codex читает файлы проекта, выполняет команды и вносит изменения через свои инструменты. Ответы генерирует локальная Qwen. Квота облачных моделей OpenAI для этих запросов не используется.

## Варианты подключения к локальной Qwen

Обзор актуализирован **10.10.2026** по документации `local-qwen`. Проверки подключений, описанные ниже на странице, выполнены **09.10.2026**. Модель работает на сервере `172.30.30.100`; клиентскому компьютеру нужен доступ к нему через локальную сеть или VPN.

| Вариант | Подключение и запуск | Возможности | Авторизация и настройки |
| --- | --- | --- | --- |
| **Codex CLI на локальной Qwen** | `codex-local.cmd` → адаптер на localhost → `http://172.30.30.100:8080/v1/responses` | Агент читает файлы проекта, выполняет команды и вносит изменения. Доступны интерактивный диалог и разовое задание через `exec`. | API key и вход не нужны. Настройки: `codex-home/config.toml` и `codex-home/models.json`. |
| **Обычный чат в терминале** | `local-qwen.cmd` → `http://172.30.30.100:8080/v1/chat/completions` | Разговор с контекстом до выхода; команды `/clear`, `/multi`, `/exit`. Клиент сам не выполняет команды и не изменяет файлы проекта. | Ключ и вход не нужны. Запускатель выбирает `.env.direct.example`. |
| **Клиент через Open WebUI** | `qwen-client.cmd chat` или `qwen-client.cmd ask` → `http://172.30.30.100:3000/api/chat/completions` | Интерактивный чат либо отдельное задание из файла с сохранением ответа. | Настройки в `.env` рядом с `qwen.py`: адрес Open WebUI и один из способов авторизации ниже. |
| **Прямой API из своей программы** | OpenAI SDK или HTTP-клиент → `http://172.30.30.100:8080/v1/chat/completions` | Подключение собственных скриптов, приложений и интеграций. Контекст и выполнение действий организует вызывающая программа. | На проверенном сервере ключ не требуется; в примере OpenAI SDK задана непустая заглушка `not-needed`. |

### Команды запуска

Выберите размещение клиента. **Папка внутри проекта:** скопируйте всю папку `local-qwen` в корень нужного проекта, затем перейдите в неё и запускайте команды оттуда. В cmd:

```cmd
cd /d D:\Projects\my-project\local-qwen
codex-local.cmd --cd ..
local-qwen.cmd
```

`--cd ..` задаёт Codex корень проекта — родительскую папку клиента с исходниками и `AGENTS.md`. В PowerShell при запуске из папки клиента используйте `.\codex-local.cmd --cd ..` и `.\local-qwen.cmd`.

**Общая папка через `Path`:** положите всю папку в `D:\Tools\local-qwen`, один раз выполните **`.\setup.ps1`** из этой папки. Она сама добавит текущую папку в пользовательский `Path` и включит короткие команды в текущем PowerShell. Копировать клиент в каждый проект не требуется. Перейдите в корень нужного проекта:

```cmd
cd /d D:\Projects\my-project
codex-local.cmd
local-qwen.cmd
```

В этом варианте Codex использует текущий каталог проекта; **`--cd ..` не добавляйте**. Настройки и история остаются в общей папке клиента. После настройки можно вводить `codex-local`, `local-qwen` и `qwen-client` без `.cmd`. При переносе повторите `setup.ps1` из нового расположения. Порядок настройки и запасной `setup.cmd` приведены в разделе «1. Запустить сейчас».

Для клиента через Open WebUI сначала настройте `.env` рядом с `qwen.py` на адрес `http://172.30.30.100:3000` и авторизацию. Из папки клиента либо через `Path` запустите чат или разовое задание:

```cmd
qwen-client.cmd chat
qwen-client.cmd ask --input D:\Tasks\task.txt --output D:\Tasks\answer.txt
```

Тот же `qwen-client.cmd` поддерживает прямое подключение к llama.cpp. Из папки клиента укажите `--env .env.direct.example`; при общей установке через `Path` задайте полный путь к настройкам:

```cmd
qwen-client.cmd --env D:\Tools\local-qwen\.env.direct.example models
```

Локальный текстовый клиент переименован в **`qwen-client.cmd`**, чтобы не конфликтовать с глобальным Qwen Code (`qwen.cmd`). Для Codex на локальной модели используйте `codex-local.cmd`.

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

Другой агент может запустить `codex-local.cmd exec --cd ..` из `<проект>\local-qwen` либо `codex-local.cmd exec` из корня проекта при общей установке через `Path`: отдельный процесс Codex будет работать на Qwen со своими инструментами. Либо агент передаёт подготовленное задание и выбранный контекст через `qwen-client.cmd ask --input ... --output ...`, читает ответ, проверяет его и применяет изменения сам.

Вызов клиента не переключает основную модель вызывающего агента и не передаёт Qwen историю его чата или доступ к файлам автоматически. Для разовых запросов `ask` нужный контекст включают в файл задания. Подробные инструкции приведены ниже и в блоках `AGENT_INSTRUCTIONS.md` и `CHAT_CLIENT.md` в разделе «Файлы для установки со страницы Wiki».

## 1. Запустить сейчас

Есть два способа размещения: **папка внутри проекта** или **общая папка через пользовательский `Path`**. Для первого способа сначала скопируйте всю папку `local-qwen` внутрь нужного проекта, затем откройте терминал и перейдите в неё. Например, для проекта `D:\Projects\my-project` файлы должны лежать в `D:\Projects\my-project\local-qwen`:

```text
my-project/
    AGENTS.md
    src/
    local-qwen/
        codex-local.cmd
        codex_local.py
        codex-home/
        README.md
```

В уже открытом PowerShell выполните:

```powershell
Set-Location "D:\Projects\my-project\local-qwen"
.\codex-local.cmd --cd ..
```

В cmd:

```cmd
cd /d D:\Projects\my-project\local-qwen
codex-local.cmd --cd ..
```

Откроется интерактивный интерфейс Codex. Напишите, например: «Прочитай AGENTS.md и объясни структуру проекта. Файлы пока не меняй». Дальше продолжайте диалог обычным вводом. `Ctrl+C` завершает запуск.

**При размещении клиента внутри проекта команды запуска выполняйте из `<проект>\local-qwen`.** Параметр `--cd ..` задаёт Codex рабочий корень — родительскую папку проекта, где находятся исходники и `AGENTS.md`. Без этого параметра при запуске из `local-qwen` рабочим каталогом Codex станет сама папка клиента. Команда `codex` сама по себе использует обычную конфигурацию установленного Codex; здесь используйте **`codex-local.cmd --cd ..`** (в PowerShell — `.\codex-local.cmd --cd ..`).

### Общая папка: переносимая настройка коротких команд

Поместите всю папку `local-qwen` в любое постоянное место, например `D:\Tools\local-qwen`. Настройка лежит **в самой папке** и определяет её путь при запуске. Копировать клиент в каждый проект не требуется.

Один раз откройте PowerShell в этой папке и выполните:

```powershell
.\setup.ps1
```

Готово: команды **`codex-local`**, **`local-qwen`** и **`qwen-client`** доступны в этом PowerShell сразу, а также в новых терминалах. Администраторские права не нужны: настройка добавляет текущую папку в пользовательский `Path`, сохраняя остальные записи.

Перейдите в корень любого проекта и запустите:

```powershell
Set-Location "D:\Projects\my-project"
codex-local
```

**При запуске из корня проекта `--cd ..` не добавляйте:** Codex использует текущий каталог проекта. Другой каталог можно задать явно: `codex-local --cd "D:\Projects\my-project"`. Для разового задания: `codex-local exec -s workspace-write --skip-git-repo-check "<задание>"`.

Обычный чат через прямой сервер без ключа:

```powershell
local-qwen
```

Клиент с настройками `.env` рядом с `qwen.py`:

```powershell
qwen-client models
qwen-client chat
qwen-client ask --input task.txt --output answer.txt
```

Для прямого режима без ключа укажите полный путь к шаблону:

```powershell
qwen-client --env "D:\Tools\local-qwen\.env.direct.example" models
```

**При переносе папки на другой компьютер или в другое место снова выполните `setup.ps1` из её нового расположения.** Windows хранит `Path` отдельно от папки; эта команда регистрирует новый путь. Скрипты и конфигурация переносятся вместе с папкой, абсолютный путь компьютера в них не закреплён. На новом компьютере также должны быть установлены Python и Codex CLI.

Если PowerShell блокирует запуск `.ps1`, выполните **`.\setup.cmd`** из этой же папки, затем полностью закройте и заново откройте терминал. В cmd настройка запускается командой `setup.cmd` и сразу обновляет текущую сессию cmd.

Чтобы включить короткие команды только в текущем терминале без сохранения пользовательского `Path`, используйте `.\setup.ps1 -SessionOnly` в PowerShell либо `setup.cmd --session-only` в cmd.

Настройки `.env`, `codex-home/config.toml` и история Codex остаются в общей папке клиента. Относительные пути `--input` и `--output` отсчитываются от текущего каталога терминала; путь после `--env` из другого каталога указывайте полностью. Локальный клиент называется `qwen-client`; имя `qwen` относится к отдельно установленному Qwen Code.

## 2. Что установить на другом компьютере

1. Установите [Node.js LTS с npm](https://nodejs.org/en/download) и [Python для Windows](https://www.python.org/downloads/windows/) **3.11 или новее**. После установки откройте новый терминал. Проверьте `node --version`, `npm --version`, `py -3 --version` либо `python --version`.
2. Установите настоящий Codex CLI:

   ```cmd
   npm install -g @openai/codex@0.162.0
   codex --version
   ```

3. Выберите размещение. Для общей папки распакуйте архив в `D:\Tools` и выполните `setup.ps1` из `D:\Tools\local-qwen` по инструкции выше. Для размещения внутри проекта распакуйте `local-qwen-portable.zip` **в корень нужного проекта**, например `D:\Projects\my-project`. Получится `D:\Projects\my-project\local-qwen`. Если папка уже подготовлена, скопируйте её целиком внутрь проекта. Проверьте, что файлы находятся непосредственно в `<проект>\local-qwen`, без лишней вложенной папки `local-qwen\local-qwen`.
4. Убедитесь, что компьютер видит `172.30.30.100:8080` через вашу сеть или VPN.
5. Для общей папки через `Path` перейдите в корень проекта и выполните `codex-local.cmd`. Для папки внутри проекта перейдите в `<проект>\local-qwen` и выполните `codex-local.cmd --cd ..` в cmd либо `.\codex-local.cmd --cd ..` в уже открытом PowerShell.

Веса модели, Ollama, пакет Python `openai` и виртуальное окружение на клиентском компьютере для этого запуска не нужны. Скрипт использует стандартную библиотеку Python. На текущем компьютере Codex и Python уже установлены.

## 3. Что находится в переносимой папке

```text
local-qwen/
    codex-local.cmd         одна команда запуска для Windows
    setup.ps1               настройка коротких команд в PowerShell
    setup.cmd               настройка для cmd и запасной запуск из PowerShell
    setup_path.py           регистрация пути текущей папки
    codex_local.py          запуск Codex и адаптер к серверу Qwen
    codex-home/
        config.toml        адрес сервера, модель и настройки Codex
        models.json        каталог с единственной локальной Qwen
    README.md              эта инструкция
    AGENT_INSTRUCTIONS.md  инструкция запуска для другого агента
    CHAT_CLIENT.md         дополнительный обычный чат и Open WebUI
```

Остальные файлы `qwen.py`, `qwen-client.cmd`, `local-qwen.cmd` и `.env.*` относятся к дополнительному чат-клиенту. Для Codex используйте первые четыре файла и эту инструкцию.

Codex сохраняет собственную историю и служебные данные в `codex-home` рядом со скриптом. Архив содержит только исходные настройки: история, рабочие сессии и секреты в него не включены. Выберите папку внутри проекта либо общую папку через `Path` и соблюдайте соответствующий порядок запуска из раздела 1. На новом компьютере распакуйте архив и установите зависимости из шага 2.

## 4. Настройки и авторизация

Настройки Codex находятся в **`codex-home/config.toml`**, а не в `.env`:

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
```

Прямой сервер llama.cpp на порту **8080** проверен: он принимает запросы без ключа. Генерировать API key, указывать пароль Open WebUI или выполнять `codex login` для этого подключения не требуется. Web UI на порту **3000** — отдельный сервис; его учётные данные этому запуску не нужны.

Запускатель использует отдельный `CODEX_HOME`, удаляет `OPENAI_API_KEY`, `CODEX_API_KEY` и `OPENAI_BASE_URL` из окружения дочернего процесса. Обычная конфигурация Codex в профиле пользователя не меняется. Каталог `models.json` содержит только вашу Qwen, поэтому в этом запуске нет списка облачных моделей.

Адрес `172.30.30.100:8080` закреплён также в проверке `codex_local.py`. При переносе в другой проект менять его не нужно. Если переносится сам сервер на другой IP, измените адрес в `config.toml` и проверку адреса в `codex_local.py`; при смене модели обновите её точный `model` и `slug` в `models.json`.

## 5. Как устроено подключение

```text
Codex CLI → адаптер 127.0.0.1:<свободный порт> → 172.30.30.100:8080/v1/responses → Qwen
```

Codex этой версии использует Responses API. Сервер принимает этот API, но шаблон Qwen отклоняет несколько системных сообщений Codex. Адаптер объединяет сообщения `system` и `developer` в одно начальное сообщение и передаёт остальное на сервер. Он запускается вместе с Codex, слушает только localhost и завершается при выходе. Отдельно запускать или устанавливать службу не нужно.

Генерация идёт только через закреплённый локальный сервер. Если он недоступен, запрос завершается ошибкой; автоматического перехода на облачную модель нет. Счётчики `input_tokens` и `output_tokens` в выводе Codex — объём работы локальной Qwen, а не расход квоты OpenAI.

Codex использует правила рабочего проекта, включая `AGENTS.md`: при запуске из `<проект>\local-qwen` проект задаётся через `--cd ..`, а при запуске через `Path` из корня проекта используется текущий каталог. Общие инструкции локальной модели также требуют cmd с `login=false`, запрещают прямой запуск PowerShell и запрещают git без явного задания пользователя. Изменения выполняются в выбранном рабочем проекте. По умолчанию включены `workspace-write` и подтверждения `on-request`.

Официальная справка: [собственные провайдеры и CODEX_HOME](https://learn.chatgpt.com/docs/config-file/config-advanced), [параметры CLI](https://learn.chatgpt.com/docs/cli/reference).

## 6. Разовое задание и запуск другим агентом

При общей установке через `Path` из корня проекта выполните `codex-local.cmd exec -s workspace-write --skip-git-repo-check "<задание>"`. При размещении внутри проекта в уже открытом PowerShell перейдите в папку клиента:

```powershell
Set-Location "D:\Projects\my-project\local-qwen"
.\codex-local.cmd exec --cd .. -s workspace-write --skip-git-repo-check "Прочитай AGENTS.md и объясни структуру проекта. Не меняй файлы и не запускай git."
```

Для UTF-8 задания из файла используйте в cmd:

```cmd
cd /d D:\Projects\my-project\local-qwen
codex-local.cmd exec --cd .. -s workspace-write --skip-git-repo-check - < D:\Tasks\task.txt
```

Другому агенту передайте `AGENT_INSTRUCTIONS.md` и путь к `<проект>\local-qwen`. Для папки внутри проекта он выполняет `exec --cd ..` с рабочим каталогом процесса `<проект>\local-qwen`; для общей установки через `Path` — `exec` из корня проекта. `--skip-git-repo-check` позволяет работать вне Git-репозитория; эта опция сама не запрещает модели команды git, поэтому соответствующее ограничение задаётся в инструкциях.

## 7. Проверки и ошибки

Проверено 09.10.2026 на Windows с Codex CLI **0.162.0** и вашим сервером llama.cpp: ответ модели через настоящий Codex, чтение тестового файла, создание второго файла и проверка содержимого инструментом выполнения команд. Проектные исходники в этих тестах не менялись.

| Ситуация | Что сделать |
| --- | --- |
| Codex CLI not found | Установить `npm install -g @openai/codex` и открыть новый терминал |
| Python 3.11+ not found | Установить подходящий Python или задать `QWEN_PYTHON` полным путём к `python.exe` |
| Local Qwen request failed / timeout | Проверить сеть, порт 8080 и работу llama.cpp на сервере |
| При запуске появился выбор облачных моделей | Проверить, что запущен именно `codex-local.cmd`, а не `codex` или глобальный `qwen-client.cmd` |
| Команды отклонены в режиме read-only | Выбрать `workspace-write`; для `exec` явно добавить `-s workspace-write` |
| После обновления Codex ошибка каталога или API | Проверить совместимость новой версии; текущая проверенная версия — 0.162.0 |

Ручной выбор Python в cmd:

```cmd
set "QWEN_PYTHON=C:\Path\To\Python\python.exe"
cd /d D:\Projects\my-project\local-qwen
codex-local.cmd --cd ..
```

В Linux/macOS возможен запуск `python3 /path/to/local-qwen/codex_local.py` с установленным `codex`, но эта среда здесь не проверялась; Windows-настройку sandbox при переносе следует пересмотреть.


## Файлы для установки со страницы Wiki

Создайте папку `local-qwen` в корне проекта либо в общей папке, например `D:\Tools\local-qwen`, и подпапку `codex-home` внутри неё. Для запуска настоящего Codex с локальной Qwen сохраните первые четыре блока в UTF-8 под указанными именами. Сохраните руководство выше как `README.md`. Для папки внутри проекта перейдите в `<проект>\local-qwen` и выполните `codex-local.cmd --cd ..`; для общей папки сохраните также `setup.ps1`, `setup.cmd` и `setup_path.py`, один раз выполните `setup.ps1` из этой папки и запускайте `codex-local` из корня проекта. Остальные блоки предоставляют дополнительный обычный чат-клиент `qwen-client.cmd`; `.env` и вход через Open WebUI для Codex не нужны. Для имён с точкой выберите в редакторе «Все файлы», чтобы не появился суффикс `.txt`.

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

## Основной запуск: настоящий Codex CLI

Для папки внутри проекта сначала скопируй всю папку `local-qwen` внутрь нужного проекта. **В этом варианте команды клиента запускай с рабочим каталогом `<проект>\local-qwen`.** Для cmd перейди туда командой `cd /d "<проект>\local-qwen"`; для инструмента выполнения команд задай этот путь как `workdir`.

**Общая папка через `Path`:** клиент может лежать, например, в `D:\Tools\local-qwen`, зарегистрированной командой `setup.ps1` из этой папки. При переносе сначала повтори настройку из нового расположения; настройка без изменения пользовательского Path доступна через `setup.ps1 -SessionOnly`. Запускай `codex-local.cmd` из корня нужного проекта, без `--cd ..`. Для разового задания: `codex-local.cmd exec -s workspace-write --skip-git-repo-check "<задание>"`. Для обычного чата: `local-qwen.cmd`; для команд клиента: `qwen-client.cmd`. Настройки остаются в общей папке, а относительные пути задания и ответа отсчитываются от рабочего каталога процесса. Для прямого режима путь после `--env` задавай абсолютным.

Пользователю нужен Codex CLI, работающий на локальной модели Qwen и использующий свои инструменты доступа к проекту. При размещении внутри проекта из папки клиента запускай `codex-local.cmd --cd ..`. В уже открытом PowerShell: `.\codex-local.cmd --cd ..`. Параметр `--cd ..` задаёт рабочим корнем Codex родительскую папку проекта с исходниками и `AGENTS.md`. Для отдельного задания: `codex-local.cmd exec --cd .. -s workspace-write --skip-git-repo-check "<задание>"`. Для файла UTF-8 в cmd: `codex-local.cmd exec --cd .. -s workspace-write --skip-git-repo-check - < "<файл задания>"`.

Этот запуск использует отдельный CODEX_HOME в `codex-home`, каталог только с Qwen и локальный адаптер к `http://172.30.30.100:8080/v1/responses`. Модель: `/mnt/models/Qwen3.8-35B-A3B-Distill/Qwen3.8-35B-A3B-Q4_K_M.gguf`. API key и вход OpenAI/Open WebUI не нужны. `.env` относится к дополнительному клиенту, а настройки Codex — к `codex-home/config.toml`. Не переключай запуск на облачные модели, Qwen Code или обычный текстовый клиент, если пользователь просит Codex.

Используй `codex-local.cmd` для Codex на Qwen и `qwen-client.cmd` для текстового клиента. Имя `qwen.cmd` относится к отдельно установленному Qwen Code. В PowerShell при запуске из папки клиента указывай префикс `.\`; при запуске через `Path` он не нужен. Соблюдай AGENTS.md рабочего проекта. Не запускай PowerShell напрямую, не выполняй git и не создавай агентов без явного задания пользователя. Проверь результат локальной модели; не выдавай ответ текущего облачного агента за ответ Qwen. Этот запуск создаёт отдельный процесс Codex и не переключает модель уже открытой сессии.

## Дополнительный обычный чат-клиент

Для человека, которому нужен обычный чат в терминале, из `<проект>\local-qwen` запускай `local-qwen.cmd` в cmd или `.\local-qwen.cmd` в уже открытом PowerShell. Локальный запускатель подключается к прямому серверу по `.env.direct.example`, показывает сервер и модель, затем `Вы>` и сохраняет контекст до выхода `/exit`. Не предлагай человеку повторять `ask --prompt` для каждого сообщения, если ему нужен разговор.

Для прямого подключения к llama.cpp без ключа используй `--env <папка клиента>/.env.direct.example` перед командой `models` или `ask`. В этом режиме адрес — `http://172.30.30.100:8080/v1`, `QWEN_API_STYLE=openai`, `QWEN_AUTH=none`; вход `login` не нужен. Шаблон можно скопировать в `.env`, чтобы использовать прямой режим по умолчанию.

Клиент находится в этой переносимой папке, файл `qwen.py`. Адрес, модель и способ авторизации заданы в соседнем `.env`; файл загружается относительно скрипта, независимо от текущего рабочего каталога. Не выводи `.env`, пароли или токены в чат и журналы.

Из папки клиента в Windows запускай `qwen-client.cmd status`, затем `qwen-client.cmd models` (в PowerShell — `.\qwen-client.cmd`). В Linux/macOS сначала перейди в `<проект>/local-qwen`, затем запускай `python3 qwen.py status` и `python3 qwen.py models`. `status` показывает настройки без секретов; доступ к серверу проверяет `models`.

Для задачи создай отдельный UTF-8 файл с целью, выбранным контекстом и ожидаемым результатом, затем вызови `ask --input "<файл задания>" --output "<файл ответа>"`. Для больших ответов используй `--max-tokens 8192`, для долгих запросов — `--timeout 300`. При параллельной работе создавай разные файлы задания/ответа для каждого агента.

Клиент передаёт текст задачи Qwen через Open WebUI; инструменты и история твоего чата автоматически не передаются. Читай ответ, проверяй его по исходникам и правилам проекта, затем применяй изменения своим обычным способом. Клиент сам не выполняет предложенный код.

При отсутствии авторизации используй настроенный API key или попроси владельца выполнить `login` в терминале. На новом компьютере или под другим пользователем Windows зашифрованная сессия требует нового `login`; API key из `.env` не привязан к Windows. Неполадки сети/авторизации сообщай явно; не выдавай свой ответ за результат Qwen.
```

</details>

### CHAT_CLIENT.md

<details>
<summary>Показать полный файл CHAT_CLIENT.md</summary>

````markdown
# Дополнительный чат-клиент Qwen и Open WebUI

Эта папка содержит готовый клиент к Qwen через Open WebUI и прямой сервер llama.cpp. Выберите размещение: скопируйте всю папку `local-qwen` в корень проекта и запускайте команды из `<проект>\local-qwen` либо поместите её в общую папку и добавьте эту папку в пользовательский `Path`. Инструкция общей установки приведена в разделе 8. Клиент читает `.env` рядом с собой. Для нового компьютера нужны Python, доступ к серверу и собственная настройка авторизации.

Клиент вызывает модель на сервере `http://172.30.30.100:3000`. Он не устанавливает модель на новый компьютер: GGUF-файл и сервер остаются на прежнем сервере. Новый компьютер должен иметь доступ к этому адресу через локальную сеть или VPN.

## Обычный чат в терминале

При размещении внутри проекта сначала скопируйте всю папку `local-qwen` в корень нужного проекта. Чтобы общаться с Qwen, откройте cmd, перейдите в эту папку и выполните (замените путь своим):

```cmd
cd /d D:\_projects_\1c\EMIS_all\emis_dev01\local-qwen
local-qwen.cmd
```

Появится приглашение `Вы>`. Введите сообщение и нажмите Enter. После ответа появится следующее приглашение: продолжайте разговор, повторно запускать программу не нужно. Предыдущие сообщения и ответы передаются модели как контекст текущего разговора.

```text
Вы> Привет, помоги разобраться с запросом 1С.
Qwen> ...
Вы> А теперь объясни подробнее последний пункт.
Qwen> ...
Вы> /exit
```

`local-qwen.cmd` запускает чат через прямой сервер `172.30.30.100:8080`. Настройки этого запуска находятся в `.env.direct.example` рядом со скриптом; ключ и вход не нужны. В начале отображаются адрес и точный идентификатор выбранной модели. После копирования папки в другой проект перейдите в её новое расположение и выполните ту же команду `local-qwen.cmd`.

В уже открытом PowerShell перейдите в `<проект>\local-qwen` и выполните `.\local-qwen.cmd`. При общей установке через `Path` из корня любого проекта выполняйте `local-qwen.cmd` без префикса `.\`.

Для чата с вашими настройками `.env` используйте `./qwen-client.cmd chat`; для другого файла настроек — `./qwen-client.cmd --env "путь-к-настройкам.env" chat`.

Команды внутри чата: `/exit` — закончить, `/clear` — начать новый разговор, `/help` — помощь. Для вставки нескольких строк введите `/multi`, затем текст; завершите ввод отдельной строкой с одной точкой `.`. Ответ появляется после завершения генерации. История хранится в памяти до выхода и не записывается в файлы. Для длинного разговора можно начать заново через `/clear`, когда контекст становится слишком большим.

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

## 1. Быстрый запуск на уже настроенном компьютере

Сейчас папка находится здесь:

```text
D:\_projects_\1c\EMIS_all\emis_dev01\local-qwen
```

В ней уже есть настроенный `.env` и зашифрованная сессия. Под тем же пользователем Windows повторный вход пока не нужен. Откройте **cmd** или вкладку «Командная строка» Windows Terminal и выполните:

```cmd
cd /d D:\_projects_\1c\EMIS_all\emis_dev01\local-qwen
qwen-client.cmd status
qwen-client.cmd models
qwen-client.cmd ask --input examples\task.txt --output work\answer.txt
type work\answer.txt
```

`status` показывает выбранный `.env`, адрес, модель и способ авторизации без секретов. Эта команда не обращается к серверу. `models` проверяет сеть и авторизацию; в ответе должен быть `id` модели. Последние команды отправляют тестовое задание и читают ответ: «Подключение Qwen работает. 17 + 25 = 42.»

Следующие разделы объясняют установку с нуля и перенос.

## 2. Что установить на новом компьютере

Нужен **Python 3.10 или новее**. Если команда `py -3 --version` или `python --version` уже показывает подходящую версию, установка не требуется. В текущем проекте используется существующий `.graph-tests-venv`; в новом проекте создавать такой каталог не нужно.

Для Windows установите Python с [официальной страницы](https://www.python.org/downloads/windows/), откройте новый терминал после установки и проверьте:

```cmd
py -3 --version
```

Если Python доступен только командой `python`, проверьте `python --version`. Запускатель умеет использовать оба варианта.

`pip install`, виртуальное окружение, OpenAI SDK, Ollama и загрузка весов на клиентский компьютер не нужны. Скрипт использует только стандартную библиотеку Python.

## 3. Куда поместить файлы

Скопируйте **всю папку** `local-qwen` в корень нужного проекта, например:

```text
D:\Projects\another-project\local-qwen\
    qwen.py                 клиент
    qwen-client.cmd                запускатель для Windows
    local-qwen.cmd          отдельное имя для локального чата, без конфликта с Qwen Code
    .env.example            шаблон настроек без секретов
    .env.direct.example     прямое подключение на порт 8080 без ключа
    .env                    ваши рабочие настройки
    .session.token          создаётся командой login
    .gitignore              исключает секреты и рабочие задания
    README.md               эта инструкция
    AGENT_INSTRUCTIONS.md   инструкции для другого агента
    examples\task.txt       тестовое задание
    work\                   задания и ответы, создаётся при работе
```

Для чистой установки распакуйте `local-qwen-portable.zip` в корень проекта и перейдите в `<проект>\local-qwen`. Для общей установки распакуйте архив в `D:\Tools` и выполните `setup.ps1` из `D:\Tools\local-qwen`. Архив содержит скрипты, шаблон и инструкции; рабочих секретов и сессии в нём нет.

Если у вас только страница Wiki, исходники необходимых файлов приведены в разделе «Файлы для установки со страницы Wiki» внизу страницы. Сохраните каждый блок под указанным именем в одну папку; установите Python и продолжайте со следующего шага.

## 4. Создать и заполнить .env

На новом компьютере откройте cmd в папке клиента:

```cmd
cd /d D:\Projects\another-project\local-qwen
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

## 8. Общая папка и запуск из любого проекта через Path

### Общая папка: переносимая настройка коротких команд

Поместите всю папку `local-qwen` в любое постоянное место, например `D:\Tools\local-qwen`. Настройка лежит **в самой папке** и определяет её путь при запуске. Копировать клиент в каждый проект не требуется.

Один раз откройте PowerShell в этой папке и выполните:

```powershell
.\setup.ps1
```

Готово: команды **`codex-local`**, **`local-qwen`** и **`qwen-client`** доступны в этом PowerShell сразу, а также в новых терминалах. Администраторские права не нужны: настройка добавляет текущую папку в пользовательский `Path`, сохраняя остальные записи.

Перейдите в корень любого проекта и запустите:

```powershell
Set-Location "D:\Projects\my-project"
codex-local
```

**При запуске из корня проекта `--cd ..` не добавляйте:** Codex использует текущий каталог проекта. Другой каталог можно задать явно: `codex-local --cd "D:\Projects\my-project"`. Для разового задания: `codex-local exec -s workspace-write --skip-git-repo-check "<задание>"`.

Обычный чат через прямой сервер без ключа:

```powershell
local-qwen
```

Клиент с настройками `.env` рядом с `qwen.py`:

```powershell
qwen-client models
qwen-client chat
qwen-client ask --input task.txt --output answer.txt
```

Для прямого режима без ключа укажите полный путь к шаблону:

```powershell
qwen-client --env "D:\Tools\local-qwen\.env.direct.example" models
```

**При переносе папки на другой компьютер или в другое место снова выполните `setup.ps1` из её нового расположения.** Windows хранит `Path` отдельно от папки; эта команда регистрирует новый путь. Скрипты и конфигурация переносятся вместе с папкой, абсолютный путь компьютера в них не закреплён. На новом компьютере также должны быть установлены Python и Codex CLI.

Если PowerShell блокирует запуск `.ps1`, выполните **`.\setup.cmd`** из этой же папки, затем полностью закройте и заново откройте терминал. В cmd настройка запускается командой `setup.cmd` и сразу обновляет текущую сессию cmd.

Чтобы включить короткие команды только в текущем терминале без сохранения пользовательского `Path`, используйте `.\setup.ps1 -SessionOnly` в PowerShell либо `setup.cmd --session-only` в cmd.

Настройки `.env`, `codex-home/config.toml` и история Codex остаются в общей папке клиента. Относительные пути `--input` и `--output` отсчитываются от текущего каталога терминала; путь после `--env` из другого каталога указывайте полностью. Локальный клиент называется `qwen-client`; имя `qwen` относится к отдельно установленному Qwen Code.

При размещении внутри проекта команды выполняйте из `<проект>\local-qwen`. При общей установке через `Path` команды выполняйте из корня нужного проекта. `qwen-client.cmd --env "D:\Private\qwen.env" models` выбирает другой файл настроек; `--env` указывается перед командой. Переменные окружения `QWEN_*` имеют приоритет над полями `.env`; команда `status` показывает настройки без секретов.

## 9. Подключить другого агента

Другому агенту нужен доступ к этой папке, Python и возможность запускать команды. Для клиента внутри проекта задай рабочий каталог `<проект>\local-qwen`; для общей установки через `Path` — корень нужного проекта. Дайте ему файл `AGENT_INSTRUCTIONS.md` или поместите следующий текст в инструкции своего проекта:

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
"D:\Projects\another-project\local-qwen\qwen-client.cmd" ask --input "D:\Tasks\agent-1-task.txt" --output "D:\Tasks\agent-1-answer.txt" --max-tokens 8192
```

Агент под другой учётной записью Windows выполняет свой `login` или использует разрешённый ему API key. Агент внутри контейнера, WSL или на другом компьютере использует пути и Python **своей среды**, а также должен видеть сервер по сети. Windows DPAPI-сессию для этих сред перенести нельзя; используйте вариант A или новый вход.

Этот клиент позволяет агенту обращаться к Qwen как к отдельной модели. Он не переключает основную модель самого агента и не передаёт Qwen инструменты доступа к вашим файлам автоматически.

## 10. Перенести в другой проект или на другой компьютер

| Куда переносим | Что копировать | Что сделать после копирования |
| --- | --- | --- |
| Другой проект, тот же компьютер и пользователь Windows | Всю папку, включая `.env` и `.session.token` | Запустить `qwen-client.cmd models`; новый вход обычно не требуется |
| Другой компьютер или пользователь Windows, сессия от login | Папку со скриптами и `.env`; прежняя сессия там не расшифруется | Установить Python, проверить сеть, выполнить новый `login`, затем `models` |
| Другой компьютер, API key в .env | Папку и рабочий `.env` по защищённому каналу | Установить Python, проверить сеть, выполнить `models` |
| Чистая установка без передачи секретов | `local-qwen-portable.zip` | Распаковать, создать `.env`, настроить свою авторизацию, выполнить тест |

После копирования пути внутри `.env` менять не надо, если `QWEN_TOKEN_FILE=.session.token` и адрес сервера прежний. При смене сервера измените `QWEN_BASE_URL`, выполните новый вход и уточните `QWEN_MODEL`.

Для Linux/macOS используется тот же `qwen.py`, `.env.example` и `.env`; `qwen-client.cmd` не нужен:

```sh
cd /path/to/local-qwen
cp .env.example .env
# Заполните .env выбранным способом авторизации.
python3 qwen.py login
python3 qwen.py models
python3 qwen.py ask --input examples/task.txt --output work/answer.txt
```

При API key команду `login` пропустите. Установка и перенос проверены на Windows; запуск Linux/macOS в этой работе не проверялся.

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

