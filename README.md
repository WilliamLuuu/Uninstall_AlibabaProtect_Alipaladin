# 彻底卸载 AlibabaProtect + AliPaladin

`AlibabaProtect` 不是单个后台服务，而是由**主服务、内核过滤驱动、计划任务、安装目录**组成的“四件套”。之所以出现删不掉、停不掉、禁用后又自动恢复的情况，核心原因是内核驱动在锁死目录，计划任务在后台定时拉起服务。

只要严格按照 **先卸驱动 → 再删服务 → 最后清文件和任务** 的顺序执行，全程无需重启，也不用修改注册表权限。卸载后不影响淘宝/优酷等桌面端运行。

> **运行环境：** 请以**管理员身份**运行 **PowerShell 7** 执行以下所有命令（请勿在 Git Bash 中执行，以免 `/deny` 等参数被自动转换路径而报错）。

## 1. 为什么常规方法会失败

* **服务停不掉（报错 1052）：** 服务本身没有实现响应“停止指令”的逻辑，`net stop` 或 `sc stop` 均会直接报错，控制面板和自带卸载程序也无法推进。
* **目录删不掉（Access denied）：** 拦截者是文件系统过滤驱动 `AliPaladin`（对应 `AliPaladinEx64.sys`），它挂在系统底层直接阻断了文件写入与删除，与普通文件夹权限无关。
* **禁用后自动恢复：** 系统内存在名为 `AliProctectUpdate` 的计划任务（官方拼写自带一个多余的 `c`），会定时触发更新程序，把被禁用的服务重新改回开机自启。

## 2. 卸载步骤

操作前可选建系统还原点（若系统还原已关闭或命令提示不支持，直接跳过执行第一步）：

```powershell
Checkpoint-Computer -Description "before-aliprotect" -ErrorAction SilentlyContinue
```

### 第一步：卸载内核过滤驱动

卸掉底层驱动以解除目录写入限制，并确认其已停止：

```powershell
fltmc unload AliPaladin
sc.exe query AliPaladin
```

* **成功标志：** 输出状态显示为 `STOPPED`。此时原安装目录立刻恢复可写。

### 第二步：停止进程并删除两个服务

**必须先删驱动服务，再杀进程并删主服务**，避免主服务在窗口期内被系统重新拉起：

```powershell
# 1. 禁用并删除驱动服务
sc.exe config AliPaladin start= disabled
sc.exe delete AliPaladin

# 2. 结束主进程，等待 2 秒后删除主服务
Get-Process AlibabaProtect -ErrorAction SilentlyContinue | Stop-Process -Force
Start-Sleep -Seconds 2
sc.exe delete AlibabaProtect
```

* **成功标志：** 执行 `sc.exe query AlibabaProtect` 和 `sc.exe query AliPaladin` 均提示“指定的服务未安装”（错误 1060）。

### 第三步：清理计划任务与残留文件

移除定时唤醒的计划任务，并删除硬盘上的残留目录与驱动文件（使用通配符兼容不同版本的驱动文件名）：

```powershell
Unregister-ScheduledTask -TaskName 'AliProctectUpdate' -Confirm:$false -ErrorAction SilentlyContinue

Remove-Item 'C:\Program Files (x86)\AlibabaProtect' -Recurse -Force
Remove-Item 'C:\Windows\System32\drivers\AliPaladin*.sys' -Force
```

> 若删除文件时仍提示“拒绝访问”，说明仍有过滤驱动未卸载干净，请返回第一步运行 `fltmc filters` 复查。

## 3. 复查验证

等待约 30 秒后运行以下检查，确认组件未在后台复活：

```powershell
# 1. 确认服务与计划任务已清空（均应无输出或报 1060）
sc.exe query AlibabaProtect
sc.exe query AliPaladin
Get-ScheduledTask | Where-Object { $_.TaskName -match 'AliPro' -or ($_.Actions.Execute -match 'AlibabaProtect') }

# 2. 确认文件已清除（均应返回 False）
Test-Path 'C:\Program Files (x86)\AlibabaProtect'
Test-Path 'C:\Windows\System32\drivers\AliPaladin*.sys'

# 3. 确认无残留进程与驱动挂载（应返回 0 和空）
(Get-Process AlibabaProtect,AliProtectUpdate -ErrorAction SilentlyContinue).Count
fltmc filters | Select-String paladin
```

*(注：驱动占用的少量内核态内存将在下次正常重启后完全释放，所有进程与文件锁在当前已彻底清除。)*

## 4. 占位防复发

安装或更新阿里系软件（如钉钉、阿里云盘、优酷、UC 等）时，可能会重新下发该组件。在原路径建立一个不可写入的空文件夹，可将后续静默安装阻断为写入失败：

```powershell
$p = 'C:\Program Files (x86)\AlibabaProtect'
New-Item -ItemType Directory -Path $p -Force | Out-Null

# 使用通用 SID (*S-1-1-0 代表 Everyone) 拒绝所有写入、修改和删除权限
icacls $p /deny "*S-1-1-0:(OI)(CI)(DE,DC,WD,AD,WEA,WA,WDAC,WO)"
```

* **防护边界：** 该方式仅针对此默认历史路径生效；具备最高权限且主动执行“夺取所有权”的安装程序仍可将其覆盖。（如需验证占位是否生效，请务必在执行完上述 `icacls` 命令后再测试删除）。
* **撤销占位：** 日后如需清理此空目录，先拿回所有权并移除拒绝规则即可：

```powershell
takeown /f "C:\Program Files (x86)\AlibabaProtect" /a
icacls "C:\Program Files (x86)\AlibabaProtect" /remove:d "*S-1-1-0"
Remove-Item "C:\Program Files (x86)\AlibabaProtect" -Force
```


---

本文采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh) 协议发布，欢迎转载与修改，请保留原作者署名。