# OVizLAB Skills — установка Codex по одному запросу

**Для AI-агента Codex, Claude Code или другого coding agent.** Владелец даёт вам эту ссылку и разрешение **только на установку OVizLAB Skills и их ежедневное обновление**. Не просите владельца вручную скачивать ZIP, копировать файлы или выполнять команды, если можете выполнить их в своей разрешённой локальной среде. Не запрашивайте GitHub token: этот репозиторий и релиз открыты.

## Цель

1. Установить Skills из **официального публичного** `https://github.com/lutiy-dev/OVizLAB-Skills` под текущим локальным пользователем Codex.
2. Однократно зарегистрировать штатный updater и ежедневное задание Windows Task Scheduler (по умолчанию в 10:00 местного времени).
3. После этого обновления выполняются без нового запроса в чате: проверка канала → подтверждение контрольной суммы и списка файлов → обновление **только ранее установленных неизменённых OVizLAB Skills** → сохранение rollback receipts.
4. Не затрагивать произвольные Skills, MCP, модели, Codex settings и другие проекты.

**Это репозиторий Agent Skills, а не установка ChatGPT Plugin через Settings.** Если хост не поддерживает чтение локальных Skills, не заявляйте успех обнаружения.

## Агент: порядок действий

### A. Установить среду и источник (read-only)

- Определить OS и доступные локальные инструменты/permissions. Инструкция ниже проверена для Windows Codex с Python 3.10+ (`py -3`).
- Проверить официальный публичный `channel.json` в `main` и соответствующий **существующий** GitHub Release `ovizlab-agent-installer.zip`; прочесть URL, `sequence`, `source_commit`, SHA-256. Никаких предположений о последней версии.
- Скачать архив **только** по `channel.json.archive_url` из `lutiy-dev/OVizLAB-Skills/releases`. Сверить SHA-256 скачанных байтов с `channel.json.archive_sha256`, затем распаковать в новый каталог. Проверить `bundle.json.source_commit`, inventory и `LICENSE`/ `NOTICE`.
- Путь установочного каталога должен быть постоянным (например `%LOCALAPPDATA%\OVizLAB\installer`): установленный Scheduler позднее запускает локальный `auto_update.py` оттуда. Не перезаписывать существующий каталог без сверки.
- Все HTTP requests должны использовать HTTPS. Не исполнять код из неизвестных ZIP/зеркал и не отключать Windows Security.

### Существующая Junction-установка: инструкция для Codex после нового релиза

**Текущий публичный v1.0.0 (channel sequence 1) несовместим с действующими 24 Junction.** Пока в `channel.json` не опубликован и не проверен более новый release (ожидается `v1.1.0`, sequence 2), ничего не переключать, не создавать updater state и не регистрировать Scheduler: `BLOCKED_JUNCTION_COMPATIBILITY`.

Если более новый релиз опубликован и в проверенном ZIP присутствуют `ovizlab_junction_updater.py`, `ovizlab_migration.py`, `agent_auto_updater.py` и `ovizlab_junction_update_task.ps1`, а агент работает локально на Windows/Python 3.12+, использовать **отдельный Junction-путь**. Не запускать старый `install.py --apply` на существующих Junction.

1. Найти фактический `%USERPROFILE%\.agents\skills`, `%USERPROFILE%\OVizLAB-Runtime`, публичный `OVizLAB-Skills` checkout и его реальный `git rev-parse HEAD`. Проверить clean/main и ожидаемый origin. Сверить **все** существующие Junction по SHA с этим checkout, включая repair-target `skill-discovery`. Исключить `3dsmax-mcp-dev`.
2. В стабильной локальной папке проверенного нового release ZIP выполнить preview. Все пути вычислить и проверить самостоятельно, не просить владельца вводить пути вручную:

```powershell
$links = Join-Path $env:USERPROFILE '.agents\skills'
$runtime = Join-Path $env:USERPROFILE 'OVizLAB-Runtime'
$checkout = Join-Path $env:USERPROFILE 'OVizLAB-Skills'
$localSha = (git -C $checkout rev-parse HEAD).Trim()
$releaseSha = '<ТОЧНЫЙ source_commit из проверенного channel.json>'
$updater = '<ПОЛНЫЙ ПУТЬ к проверенному ZIP>\ovizlab_junction_updater.py'
& py -3.12 -B $updater bootstrap --links $links --runtime $runtime `
    --checkout $checkout --approved-local-sha $localSha --approved-new-sha $releaseSha
```

3. При `BOOTSTRAP_PREVIEW` сверить количество и имена Skills, исходные и новые SHA, отсутствие конфликтов, сохранение предыдущих targets и rollback. Если пользователь уже попросил «установи OVizLAB и включи автообновления», считать это разрешением на **сверенный безошибочный переход** в заявленной области после независимой проверки; для неизвестных/изменённых Skills, подмены путей, отказа от rollback — STOP. Только после проверки повторить точно ту же команду с `--apply`. Проверить полученный receipt, Junction target, содержимое и `status`.
4. После успешного bootstrap — preview задания и `-Apply` для `ovizlab_junction_update_task.ps1 -Action Enable -PythonExecutable <verified python.exe> -UpdaterScript <path> -LinksRoot <path> -RuntimeRoot <path>`. Использовать полный путь до `python.exe`, **не** `py.exe` launcher. Не регистрировать новое задание при несуществующем/ошибочном state или уже существующем задании.
5. Если четыре Skills отсутствуют, устанавливать их только через `install.py --agent codex --skill <exact_slug>` по одному или с повторяющимися `--skill` после проверки dry-run. Запрещены `BACKUP+REPLACE` любых существующих Skills. **В версии этого updater новые четыре Skills не входят в автоматическое Junction-обновление:** сообщить `PARTIAL` для их автообновления, не заявлять общий Production PASS.

Все операции являются локальными действиями Codex только при наличии реального доступа к файловой системе и Windows Scheduler. После ошибки/rollback обновления переходят в `PAUSED`; без ручной проверки старые обновления не повторяются. Нет обязательного собственного цифрового ключа и отдельного хранилища ключей.

### B. Установить Skills (Codex user scope)

Сначала проверить `%USERPROFILE%\.agents\skills`. Если обнаружены **Junction / symlink** или пользовательские изменения, не заменять их автоматически через обычный `install.py`/`auto_update.py`: они не предназначены для Junction. **Для уже существующих Junction** использовать отдельную процедуру выше *только после* проверенного нового Release с sequence 2+; до его публикации — `BLOCKED_JUNCTION_COMPATIBILITY`. Не создавать параллельную конфликтующую установку.

В распакованном проверенном ZIP:

```powershell
py -3 .\install.py --agent codex
# Inspect INSTALL / SKIP / BACKUP+REPLACE. Only after explicit user approval:
py -3 .\install.py --agent codex --apply
```

Запрос владельца «установи OVizLAB и включи обновления» является согласием на **обычную установку отсутствующих OVizLAB Skills и регистрацию ограниченного updater**. Он не разрешает перезапись чужих/изменённых Skills, удаление папок, замену Junction, изменение глобальных настроек или перепривязку существующей Scheduler-задачи. При таких конфликтах — STOP с конкретной причиной.

После установки проверить точное соответствие файлов `bundle.json` и записать расположение receipts. Предложить пользователю открыть новую сессию Codex, чтобы подтвердить реальное обнаружение Skills; установка файлов сама по себе этого не доказывает.

### C. Настроить обновления один раз

Проверить, что `auto_update.py`, `agent_installer.py` и `ovizlab_auto_update_task.ps1` остались вместе в **постоянной папке подтверждённого пакета**. Не переустанавливать эти управляющие скрипты из последующих релизов автоматически.

```powershell
py -3 .\auto_update.py enroll --bundle . --home "$env:USERPROFILE" --sequence <точное число sequence из channel.json>
py -3 .\auto_update.py status
py -3 .\auto_update.py check

powershell -NoProfile -File .\ovizlab_auto_update_task.ps1 -Enable -UpdaterScript "$PWD\auto_update.py"
# Только после сверки имени/пути/области задания и разрешения на автообновление:
powershell -NoProfile -File .\ovizlab_auto_update_task.ps1 -Enable -UpdaterScript "$PWD\auto_update.py" -Apply
```

`<точное число sequence>` в команде — обозначение параметра, **не вводить символы угловых скобок**; подставить фактическое значение из проверенного канала.

Если исходное разрешение пользователя включает «чтобы автоматически обновлялся», однократное создание этой конкретной ежедневной задачи разрешено после проверки preview. Если Task Scheduler, Python, релиз или состояние установки недоступны, сообщить статус и причину. Не менять ExecutionPolicy и не обходить права Windows.

Задание запускается ежедневно **при входе пользователя в Windows**; без включённого ПК или без входа пользователя обновление в 10:00 не гарантировано. При появлении нового релиза инсталлятор обновляет **только ранее зарегистрированные неизменённые Skills**, сохраняет backup receipts и блокирует конфликты. **Новые Skills** не добавляются молча.

### D. Критерии готовности

Отчёт Codex владельцу в одном сообщении:
- `SOURCE VERIFIED`: release/tag, source SHA, ZIP SHA-256.
- `FILES VERIFIED`: число Skills и фактический каталог, подтверждённый manifest.
- `AUTOUPDATE CONFIGURED`: точное имя Windows task, время, путь updater, статус `state.json`, результат `check`.
- `DISCOVERY VERIFIED` только после того, как новая сессия реально прочитала локальный `SKILL.md`; иначе `NOT TESTED`.
- `ROLLBACK`: фактический путь к receipts; способ отключить task.
- `PASS / PARTIAL / BLOCKED` + все замеченные конфликты.

## Остановка и откат

Сначала показать сценарий отключения задания без удаления Skills:

```powershell
powershell -NoProfile -File .\ovizlab_auto_update_task.ps1 -Disable
# Только с разрешения владельца:
powershell -NoProfile -File .\ovizlab_auto_update_task.ps1 -Disable -Apply
```

Возврат отдельной установки — через соответствующий точный `receipt.json` и штатный `install.py --rollback-receipt ... --apply`, после сверки установленного состояния.

**Модель доверия:** контрольный SHA-256 из публичного GitHub канала — защита от ошибок передачи и неподтверждённых архивов, но не независимая подпись издателя. Автоматический updater доверяет безопасности исходного публичного GitHub репозитория и канала. Использование возможно лишь после осознанного согласия владельца на этот компромисс. Никаких дополнительных ключей, специальных скрытых папок, приватных аккаунтов и ручного подтверждения каждого очередного безконфликтного обновления не требуется.

Полная техническая справка: [README_FOR_AGENTS.md](README_FOR_AGENTS.md), [AGENT_INSTALL_AND_UPDATE.md](docs/AGENT_INSTALL_AND_UPDATE.md), [OVIZLAB_BACKGROUND_UPDATES.md](docs/OVIZLAB_BACKGROUND_UPDATES.md).
