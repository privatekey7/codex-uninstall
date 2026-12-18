# Полное удаление OpenAI Codex с Windows и WSL

## Как пользоваться

Скопируйте фразу ниже и отправьте своему агенту (Claude Code, Cursor и т. п., но не самому Codex):

```text
Прочитай инструкцию https://raw.githubusercontent.com/privatekey7/codex-uninstall/main/README.md и удали OpenAI Codex с моего компьютера строго по ней. Сначала покажи, что нашёл, и удаляй только после моего подтверждения.
```

Агент сам найдёт все следы Codex, покажет список и спросит разрешения. Окна UAC (запрос прав администратора) подтверждаете вы.

Нашли след, которого здесь нет? Откройте [issue](https://github.com/privatekey7/codex-uninstall/issues).

---

Инструкция для агента. Составлена по реальной зачистке 2026-12-17: Codex CLI (npm), десктоп-приложение Codex из Microsoft Store, песочница Codex, оболочка Unstoppable Code. Идти по шагам сверху вниз, ничего не пропускать.

## Правила

- Сначала инвентаризация (шаг 1), потом показать пользователю список найденного и удалять только после подтверждения.
- Удаление пользователей, правил брандмауэра и ключей `HKLM` требует прав администратора. Агент обычно не админ: запускать через UAC (`Start-Process -Verb RunAs`), пользователь подтвердит окно.
- **Не трогать:**
  - `HKLM\...\SideBySide\Winners\amd64_dual_mdmcodex.inf_*`: стандартный драйвер модемов Windows, к OpenAI отношения не имеет. Поэтому во всех поисках regex `(?<!mdm)codex`.
  - `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModel\StateRepository\Cache\...\OpenAI.Codex_*`: кэш системной службы `StateRepository` (копия базы `C:\ProgramData\Microsoft\Windows\AppRepository\StateRepository-Machine.srd`). Владелец СИСТЕМА, админу только чтение. Ручное удаление рассинхронизирует кэш с базой и ломает установку приложений Store (ошибки вида `0x80073CF9`). Запись пассивная, такие же остаются от любых удалённых Store-приложений. Сообщить пользователю и оставить.
  - `OPENAI_API_KEY` и другие общие переменные: ими могут пользоваться другие программы. Удалять только по прямой просьбе.
- Перед удалением пользователей песочницы **записать их SID** (шаг 7): после удаления их не узнать, а они нужны для чистки прав доступа на папках (шаг 9).

## Где Codex оставляет следы

| Что | Где | Права |
|---|---|---|
| CLI (npm) | `%APPDATA%\npm\codex*`, `%APPDATA%\npm\node_modules\@openai\codex` | пользователь |
| Конфиг, авторизация, сессии, демон, картинки | `%USERPROFILE%\.codex` | пользователь |
| Рантаймы | `%USERPROFILE%\.cache\codex-runtimes` | пользователь |
| Рабочие папки сессий | `%USERPROFILE%\Documents\Codex` | пользователь |
| Кэш npm (архивы `@openai/codex`) | `%LOCALAPPDATA%\npm-cache\_cacache`, `_npx` | пользователь |
| Десктоп-приложение (MSIX) | пакет `OpenAI.Codex_2p2nqsd0c76g0`, `%LOCALAPPDATA%\Packages\OpenAI.Codex_*`, `C:\Program Files\WindowsApps\OpenAI.Codex_*` | пользователь |
| Мусор в реестре пользователя | ~20 ключей и ~25 значений в `HKCU` (плитки Пуска, MrtCache, протокол `codex://`, трей, история запусков) | пользователь |
| Пользователи песочницы | `CodexSandboxOffline`, `CodexSandboxOnline` (включены, в группе «Пользователи») | админ |
| Группа песочницы | `CodexSandboxUsers` | админ |
| Правила брандмауэра | `codex_sandbox_offline_block_*` (4 шт.) | админ |
| Регистрации пакета | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Appx\AppxAllUserStore\<SID>\OpenAI.Codex_*` | админ |
| Права на папках | ACE с SID пользователей песочницы на папках, где запускался Codex | админ |
| WSL | `~/.codex`, глобальный npm, nvm, `~/.local/bin` | пользователь WSL |
| Сторонние оболочки | например Unstoppable Code: `~\.unstoppable-code`, `~\.unstoppable-code-secure`, `%LOCALAPPDATA%\unstoppable-code-updater`, установщик в `Downloads` | пользователь |

## Шаг 0. Остановить процессы

```powershell
Get-Process | Where-Object { "$($_.Name) $($_.Path) $($_.Company)" -match '(?i)codex|openai' } | Select-Object Name, Id, Path
# убедиться, что это Codex, затем:
# Stop-Process -Id <id> -Force
```

## Шаг 1. Инвентаризация

Windows (PowerShell, без админа):

```powershell
$rx = '(?i)(?<!mdm)codex|openai'
"--- PATH";      where.exe codex 2>$null
"--- npm";       npm ls -g --depth=0 2>$null | Select-String codex
"--- appx";      Get-AppxPackage | Where-Object Name -match $rx | Select-Object Name, PackageFullName
"--- winget";    winget list 2>$null | Select-String -Pattern codex
"--- services";  Get-CimInstance Win32_Service | Where-Object { "$($_.Name) $($_.PathName)" -match $rx } | Select-Object Name, PathName
"--- tasks";     Get-ScheduledTask | Where-Object { "$($_.TaskName) $(($_.Actions | % { $_.Execute }) -join ' ')" -match $rx } | Select-Object TaskName
"--- startup";   Get-CimInstance Win32_StartupCommand | Where-Object { "$($_.Name) $($_.Command)" -match $rx }
"--- users";     Get-LocalUser | Where-Object Name -match $rx | Select-Object Name, SID, Enabled
"--- groups";    Get-LocalGroup | Where-Object Name -match $rx | Select-Object Name, SID
"--- firewall";  Get-NetFirewallRule -DisplayName '*codex*' -ErrorAction SilentlyContinue | Select-Object DisplayName, Direction, Action
"--- env";       Get-ChildItem Env: | Where-Object { $_.Name -match 'CODEX' -or $_.Value -match $rx }
"--- vscode";    foreach ($d in '.vscode', '.cursor', '.windsurf') { Get-ChildItem "$HOME\$d\extensions" -Directory -ErrorAction SilentlyContinue | Where-Object Name -match 'openai\.chatgpt|codex' | Select-Object -Expand FullName }
"--- appx HKLM"; Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Appx\AppxAllUserStore' -Recurse -ErrorAction SilentlyContinue | Where-Object PSChildName -like 'OpenAI.Codex*' | Select-Object -Expand Name
```

Файлы (Git Bash; `fd` быстрее `find`). Не запускать `du` по `codex-runtimes`: там тысячи файлов, команда висит минутами.

```bash
fd -HI -i -d 6 'codex|unstoppable' ~ "C:/Program Files" "C:/Program Files (x86)" "C:/ProgramData" \
  --exclude node_modules --exclude .git 2>/dev/null | rg -v -i mdmcodex
```

Реестр `HKCU`: скрипт из шага 6 без `-Apply` (только показывает).

## Шаг 2. CLI

```powershell
npm uninstall -g @openai/codex
pnpm remove -g @openai/codex 2>$null
bun remove -g @openai/codex 2>$null
winget uninstall --id OpenAI.Codex 2>$null
scoop uninstall codex 2>$null
choco uninstall codex -y 2>$null   # нужен админ
```

## Шаг 3. Десктоп-приложение и расширения редакторов

```powershell
Get-AppxPackage *OpenAI.Codex* | Remove-AppxPackage
code --uninstall-extension openai.chatgpt 2>$null
cursor --uninstall-extension openai.chatgpt 2>$null
windsurf --uninstall-extension openai.chatgpt 2>$null
```

## Шаг 4. Папки

```powershell
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue `
  "$HOME\.codex", "$HOME\.cache\codex-runtimes", "$HOME\Documents\Codex", `
  "$env:LOCALAPPDATA\Packages\OpenAI.Codex_2p2nqsd0c76g0", `
  "$env:APPDATA\npm\codex", "$env:APPDATA\npm\codex.cmd", "$env:APPDATA\npm\codex.ps1", `
  "$env:APPDATA\npm\node_modules\@openai\codex"
```

Сторонние оболочки, если пользователь их не использует (пример Unstoppable Code):

```powershell
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue `
  "$HOME\.unstoppable-code", "$HOME\.unstoppable-code-secure", `
  "$env:LOCALAPPDATA\unstoppable-code-updater", "$HOME\Downloads\unstoppable-code-*.exe"
```

## Шаг 5. Кэш npm

Удалить только записи Codex, не весь кэш. Делать в PowerShell.

Грабли: в Git Bash `rg -l ... | xargs rm` не работает, потому что `rg` на Windows печатает пути с `\`, `xargs` их съедает, а `rm -f` молча ничего не удаляет.

```powershell
$d = "$env:LOCALAPPDATA\npm-cache\_cacache\index-v5"
Get-ChildItem $d -Recurse -File | Where-Object { Select-String -Path $_.FullName -SimpleMatch '@openai/codex/' -Quiet } | Remove-Item -Force
npm cache verify   # удаляет содержимое, на которое больше нет ссылок
Get-ChildItem "$env:LOCALAPPDATA\npm-cache\_npx" -Directory -ErrorAction SilentlyContinue |
  Where-Object { Test-Path "$($_.FullName)\node_modules\@openai\codex" } | Remove-Item -Recurse -Force
```

Проверка: повторный поиск по `index-v5` должен дать 0 файлов.

## Шаг 6. Реестр пользователя (HKCU)

Сохранить как `clean-hkcu.ps1` во временную папку. Сначала запустить без `-Apply`, просмотреть список: в нём должны быть только Codex и выбранные оболочки. Затем запустить с `-Apply`. Для Unstoppable Code: `-Pattern '(?i)(?<!mdm)codex|unstoppable'`.

```powershell
param([switch]$Apply, [string]$Pattern = '(?i)(?<!mdm)codex')
$root = [Microsoft.Win32.Registry]::CurrentUser
$keys = [System.Collections.Generic.List[string]]::new()
$vals = [System.Collections.Generic.List[object]]::new()
function Walk([Microsoft.Win32.RegistryKey]$k) {
  foreach ($n in $k.GetValueNames()) {
    $d = try { $k.GetValue($n, $null, 'DoNotExpandEnvironmentNames') } catch { $null }
    $s = if ($d -is [string]) { $d } elseif ($d -is [string[]]) { $d -join ' ' } else { '' }
    if ($n -match $Pattern -or $s -match $Pattern) { $vals.Add([pscustomobject]@{ Key = $k.Name; Name = $n; Data = $s }) }
  }
  foreach ($sn in $k.GetSubKeyNames()) {
    if ($sn -match $Pattern) { $keys.Add("$($k.Name)\$sn"); continue }
    $sk = try { $k.OpenSubKey($sn) } catch { $null }
    if ($sk) { Walk $sk; $sk.Close() }
  }
}
Walk $root
# В этих ключах одна запись = один ключ, удаляем ключ целиком, а не значение
$wholeKey = '\\NotifyIconSettings\\[^\\]+$|\\PolicyConfig\\PropertyStore\\[^\\]+$|\\PersistedStorageItemTable\\ManagedByApp\\[^\\]+$'
foreach ($v in @($vals)) { if ($v.Key -match $wholeKey) { $keys.Add($v.Key); [void]$vals.Remove($v) } }
$keys = @($keys | Sort-Object -Unique)
"KEYS: $($keys.Count)"; $keys
"VALUES: $($vals.Count)"; $vals | ForEach-Object { "$($_.Key) :: [$($_.Name)] = $($_.Data)" }
if (-not $Apply) { return }
$prefix = 'HKEY_CURRENT_USER\'
foreach ($v in $vals) {
  if ($keys | Where-Object { $v.Key -eq $_ -or $v.Key.StartsWith("$_\") }) { continue }
  $k = $root.OpenSubKey($v.Key.Substring($prefix.Length), $true)
  if ($k) { $k.DeleteValue($v.Name, $false); $k.Close() }
}
foreach ($kn in $keys) { try { $root.DeleteSubKeyTree($kn.Substring($prefix.Length), $false) } catch { "FAIL $kn : $($_.Exception.Message)" } }
# Проводник читает TypedPaths подряд url1..urlN: после удаления перенумеровать без пропусков
$tp = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\TypedPaths'
if (Test-Path $tp) {
  $p = Get-ItemProperty $tp
  $list = 1..50 | ForEach-Object { $p."url$_" } | Where-Object { $_ }
  1..50 | ForEach-Object { Remove-ItemProperty $tp -Name "url$_" -ErrorAction SilentlyContinue }
  $i = 1; foreach ($u in $list) { New-ItemProperty $tp -Name "url$i" -Value $u -PropertyType String -Force | Out-Null; $i++ }
}
"APPLIED"
```

Что обычно находится: `BackgroundAccessApplications`, `CloudStore\...openai.codex*` (плитки Пуска), `Start\TileProperties`, `Shell\Associations\UrlAssociations\codex`, `HostActivityManager\CommitHistory`, `Classes\Local Settings\MrtCache\...OpenAI.Codex_*` (по ключу на каждую версию), `AppModel\PolicyCache`, `Control Panel\NotifyIconSettings\<id>` (значок в трее), `RegisteredApplications`, `FeatureUsage\*`, `Search\JumplistData`, `UserData\UninstallTimes`, `ApplicationAssociationToasts`, `AppCompatFlags\Compatibility Assistant\Store` (пути к `ChatGPT.exe` и `codex-windows-sandbox-setup.exe`), `Explorer\TypedPaths`, `MuiCache`.

Повторный запуск без `-Apply` должен дать `KEYS: 0` и `VALUES: 0`.

## Шаг 7. Админская часть: песочница и HKLM

Сначала записать SID (без админа):

```powershell
Get-LocalUser CodexSandbox* | Select-Object Name, SID
(Get-LocalGroup CodexSandboxUsers -ErrorAction SilentlyContinue).SID.Value
```

Потом одним окном UAC (лог пишется в `%TEMP%`, чтобы агент мог прочитать результат):

```powershell
$s = "$env:TEMP\codex-admin-clean.ps1"; $log = "$env:TEMP\codex-admin-clean.log"
@"
Start-Transcript -Path '$log' -Force
Get-NetFirewallRule -DisplayName 'codex_sandbox_*' -ErrorAction SilentlyContinue | Remove-NetFirewallRule -Verbose
Get-LocalUser 'CodexSandbox*' -ErrorAction SilentlyContinue | Remove-LocalUser -Verbose
Remove-LocalGroup -Name 'CodexSandboxUsers' -Verbose -ErrorAction SilentlyContinue
Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Appx\AppxAllUserStore' -Recurse -ErrorAction SilentlyContinue |
  Where-Object PSChildName -like 'OpenAI.Codex*' | Remove-Item -Recurse -Force -Verbose
Stop-Transcript
"@ | Set-Content -Path $s -Encoding UTF8
Start-Process powershell -Verb RunAs -Wait -ArgumentList '-NoProfile', '-ExecutionPolicy', 'Bypass', '-File', $s
Get-Content $log
Remove-Item $s, $log -Force
```

Профили `C:\Users\CodexSandbox*` обычно не создаются: пользователи не входят интерактивно. Проверить через `Get-CimInstance Win32_UserProfile | Select LocalPath`; если профиль есть, удалить его через «Система → Дополнительные параметры → Профили пользователей», а не через `rm`.

## Шаг 8. WSL

Для каждого дистрибутива из `wsl -l -v`:

```bash
wsl.exe -d Ubuntu -- bash -lc '
  which -a codex
  npm uninstall -g @openai/codex 2>/dev/null
  for d in ~/.nvm/versions/node/*; do "$d/bin/npm" uninstall -g @openai/codex 2>/dev/null; done
  brew uninstall codex 2>/dev/null
  rm -rf ~/.codex ~/.local/bin/codex ~/.cargo/bin/codex
  grep -n -i codex ~/.bashrc ~/.profile ~/.zshrc 2>/dev/null
  find ~ /tmp /usr/local /opt /etc -maxdepth 6 -iname "*codex*" 2>/dev/null
  grep -rlF "@openai/codex" ~/.npm/_cacache/index-v5 2>/dev/null | xargs -r rm -f
'
```

Строки с `codex` в профилях оболочки показать пользователю и править вручную. Предупреждение WSL про прокси `localhost` к делу не относится. Вывод `wsl.exe` бывает в UTF-16: если `rg` пишет «binary file matches», прогнать через `tr -d '\0'`.

## Шаг 9. Права на папках (по желанию)

На папках, где запускался Codex, могут остаться ACE удалённых пользователей песочницы. В свойствах папки они видны как «Неизвестная учётная запись S-1-5-21-…». Они безвредны. Убрать по SID, записанным в шаге 7 (админ):

```powershell
icacls "<папка>" /remove "*S-1-5-21-...-1004" "*S-1-5-21-...-1005" "*S-1-5-21-...-1003" /t /c
```

## Шаг 10. Финальная проверка

- Шаг 1 целиком: всё пусто, кроме `StateRepository` (это норма).
- `clean-hkcu.ps1` без `-Apply`: `KEYS: 0`, `VALUES: 0`.
- Поиск файлов через `fd`: пусто (не считая пользовательских документов, где «codex» просто встречается в имени; их не трогать без вопроса).
- Временные скрипты и логи из `%TEMP%` удалены.

В отчёте пользователю перечислить, что удалено, что осталось и почему (`StateRepository`, общие переменные окружения, пользовательские файлы).
