# cloudstudio_pluginBUG_for_codebuddy
CloudStudio 中插件 CodeBuddy的bug

# CodeBuddy / Cloud Studio 命令 not found 排障记录

日期：2026-11-28
环境：Cloud Studio（基于 VS Code 1.95.3 的云端 IDE），扩展 `tencent-cloud.coding-copilot`
工作目录：`/workspace/watermark_2`

---

## 1. 问题现象

先后出现过以下报错：

1. `command 'tencentcloud.codingcopilot.codebuddy.settings.show' not found`
2. `command 'tencentcloud.codingcopilot.chatHistory' not found`
3. `command 'codebuddy.sessionBusV2.list' not found`
4. `command 'tencentcloud.codingcopilot.setBackgroundThrottling' not found`
5. 弹窗：扩展远程主机在过去 5 分钟内意外终止了 3 次
6. 命令面板搜不到"历史对话记录"

用户报告：在报错出现前**抢先发了一条"你好"**，问题随即消失。

---

## 2. 根因分析

### 2.1 真正的故障：旧版扩展抢占 + 僵死锁

排查发现两个叠加的真实问题：

| 问题 | 证据 | 后果 |
|---|---|---|
| 用户级旧扩展 v3.1.11 抢占内置版 v4.11 | `extensions.json` 中 `tencent-cloud.coding-copilot` 指向 `tencent-cloud.coding-copilot-3.1.11`；内置版位于 `/.PlnPyKFp4CRfFtgC1/vendor/modules/code-oss-dev/extensions/Tencent-Cloud.coding-copilot`，版本 `4.11.37554360` | 旧版命令命名体系为 `Tencent-Cloud.coding-copilot.*`，不含新版 `tencentcloud.codingcopilot.*` 系列命令，导致命令 not found |
| `vscode.lock` 僵死锁 | 锁文件 `{"pid":102544,"willReleaseAt":0}`，PID 102544 已不存在；每次启动报 `EEXIST: file already exists, open '.../vscode.lock'` | extension host 启动即冲突，被反复 SIGKILL，触发"5 分钟内终止 3 次" |

### 2.2 "你好"为什么能解决——真相是竞态，不是命令被修复

日志时间线（`exthost5/.../腾讯云代码助手.log`）：

```
00:18:04  exthost5 启动
00:18:04  genie.requestInitialSettings not found（初始化同步，warning，skipping）
00:18:08  RemoteSessionApplyListener reconcile attempt 0 failed: sessionBusV2.list not found
00:18:08  ChatWebviewBridge: setBackgroundThrottling not found
00:18:09~25  reconcile attempt 1/2/3/4 依次失败（每次间隔约 1 秒）
00:18:26  用户发送"你好" → 新建会话 f338146db...，创建 ACP connection，注册各类 notifier，Agent 启动
00:18:26  出现 sessionBusV2.upsert / session.upsert not found（但标记为 "ignored" / "skipping"）
00:19:xx  所有 not found 报错消失（仅剩 2 条无关项）
```

关键结论：

1. **这些 not found 本身是无害的 warning**，日志里明确写着 `skipping` / `ignored` / `non-IDE mode relies on settingsToConfig`。它们来自前端 webview 在扩展完全激活前发起的"远程会话同步"调用（`RemoteSessionApplyListener` 的 reconcile），此时命令尚未注册完成。
2. **reconcile 是有限重试**（attempt 0~4，共 5 次），到 00:18:25 第 5 次耗尽后自然停止。
3. **"你好"的真实作用**：创建了第一个活跃会话，系统从"无会话的远程同步探测路径"切换到"本地会话工作路径"（conversation f338146 存在、router 已创建），不再发起那些找不到的远程同步命令。
4. 时间点巧合：报错在 00:18:25 已自行耗尽，"你好"在 00:18:26 发出，看起来像是它"修好了"，实际是**重试耗尽 + 会话建立**共同作用。

> 所以：`chatHistory` 等命令并没有被"你好"修复——它在内置 v4.11 中本来就是正确注册的（见 3.3）。"你好"只是让前端不再走报错路径。

---

## 3. 完整纠错步骤（可复现）

### 3.1 确认实际加载的扩展版本

```bash
cloudstudio --list-extensions --show-versions | grep -i coding
python3 -c "
import json
d=json.load(open('/root/.local/share/code-server/extensions/extensions.json'))
for e in d:
    if 'coding-copilot' in e['identifier']['id'].lower():
        print(e['identifier']['id'], e['version'], e['location']['path'])
"
```

若 `version` 为 `3.1.11` 且路径在用户目录，即为旧版抢占。

### 3.2 移除旧版，让内置 v4.11 生效

CLI 会拒绝卸载（`扩展是内置扩展，无法卸载`），需手动操作，务必先备份：

```bash
REG=/root/.local/share/code-server/extensions/extensions.json
OLD=/root/.local/share/code-server/extensions/tencent-cloud.coding-copilot-3.1.11
OLD_BAK=/root/.local/share/code-server/extensions/.coding-copilot-3.1.11.bak  # 实际使用的备份名

# 备份目录（注意：本次实际备份为隐藏文件 .coding-copilot-3.1.11.bak）
mv "$OLD" "$OLD_BAK"
# 备份注册表
cp "$REG" "$REG.bak"
# 移除旧版条目（保留其余扩展）
python3 -c "
import json
p='$REG'
d=json.load(open(p))
d=[e for e in d if e['identifier']['id'].lower()!='tencent-cloud.coding-copilot']
json.dump(d, open(p,'w'), ensure_ascii=False, separators=(',',':'))
"
python3 -c "import json;json.load(open('$REG'));print('JSON 有效')"
```

### 3.3 验证命令已在内置版注册

```bash
BUILTIN=/.PlnPyKFp4CRfFtgC1/vendor/modules/code-oss-dev/extensions/Tencent-Cloud.coding-copilot
python3 -c "
import json
d=json.load(open('$BUILTIN/package.json'))
cmds=[c['command'] for c in d.get('contributes',{}).get('commands',[])]
for t in ['tencentcloud.codingcopilot.codebuddy.settings.show',
          'tencentcloud.codingcopilot.chatHistory']:
    print(t, '✓' if t in cmds else '✗')
"
```

运行时一致性：`out/extension/index.js` 中 `COMMAND_ID_PREFIX="tencentcloud.codingcopilot."`，
`Commands.CHAT_HISTORY = getCommandId("chatHistory")`，即 `tencentcloud.codingcopilot.chatHistory`，
与 `package.json` 声明一致。

命令面板显示名（来自 `package.nls.zh-cn.json`）：
- `tencentcloud.codingcopilot.chatHistory` → **历史对话记录**（分类：腾讯云代码助手 CodeBuddy）

### 3.4 清理僵死锁

```bash
find /root/.local/share/code-server -name 'vscode.lock' -print -exec cat {} \;
```

对每个锁文件，取出其中的 `pid`，确认进程不存在后备份并删除：

```bash
LOCK=/root/.local/share/code-server/User/workspaceStorage/5bb859cf/vscode.lock
# 确认 PID 已死（无输出即已死）
python3 -c "import json;print(json.load(open('$LOCK'))['pid'])" | xargs -I{} ps -p {} -o pid=
cp "$LOCK" "$LOCK.bak"
rm -f "$LOCK"
```

### 3.5 重载窗口（**必须在浏览器前端做，服务端 CLI 无此能力**）

```
Ctrl+Shift+R           # 硬刷新，丢弃 CDN 前端旧缓存
Ctrl+Shift+P → Developer: Reload Window
```

### 3.6 验证结果

```bash
LOG=$(ls -t /root/.local/share/code-server/logs/*/exthost*/Tencent-Cloud.coding-copilot/*.log | head -1)
grep -iE "settings.show|chatHistory|not found|Connection" "$LOG" | tail -20

# 确认 extension host 正常
pgrep -af type=extensionHost
# 确认无残留锁
find /root/.local/share/code-server -name 'vscode.lock'
# 确认命令注册
# （同 3.3）
```

判定标准：
- `vscode.lock` 数量为 0
- extension host 进程数 ≥ 1 且稳定
- 新日志中不再有 `codebuddy.settings.show` / `chatHistory` 的 not found
- 命令面板可搜到"历史对话记录"

---

## 4. 最终状态（2026-11-28 约 00:20 核验）

| 检查项 | 结果 |
|---|---|
| 内置版命令 `tencentcloud.codingcopilot.codebuddy.settings.show` | ✓ 已注册 |
| 内置版命令 `tencentcloud.codingcopilot.chatHistory` | ✓ 已注册 |
| 用户版 v3.1.11 注册表条目 | 0（已移除，备份保留） |
| 僵死锁 | 历史僵死锁已清理（备份保留） |
| extension host | 正常（当前 PID 113989，`vscode.lock` 中的 PID 与之相符，属正常活性锁而非僵死锁） |
| 新日志目标命令报错 | 0 |

> 注意：`vscode.lock` 文件存在本身不代表故障——只要其中的 PID 对应活着的 extension host 进程就是正常的。只有 PID 已死却残留锁文件（如当时的 PID 102544）才是导致 `EEXIST` 的僵死锁。判定方法见 3.4。

---

## 5. 结论与建议

- 命令 ID 问题**不是缓存问题**，根因是旧版扩展抢占 + 僵死锁。清缓存/刷新窗口只是辅助，真正生效的是 3.2 与 3.4。
- 启动初期的 `sessionBusV2.list` / `setBackgroundThrottling` / `genie.requestInitialSettings` not found 属于**前端与扩展激活时序的无害 warning**，会自行停止，无需处理。
- 若"终止 3 次"再次出现，先看 `remoteagent.log` 中的 `Extension Host Process exited with ... signal: SIGKILL`——SIGKILL 多为重载时强杀旧进程，非自然崩溃。
- 若命令面板仍搜不到命令，优先检查前端 CDN 构建版本（`vscode-club` commit）与扩展 API 是否匹配，这属于 Cloud Studio 平台侧问题，需向平台反馈。
- 回滚方式：把 `.coding-copilot-3.1.11.bak` 移回 `tencent-cloud.coding-copilot-3.1.11`、用 `extensions.json.bak` 覆盖注册表。（注意备份目录名以隐藏文件 `.coding-copilot-3.1.11.bak` 为准，而非 `tencent-cloud.coding-copilot-3.1.11.bak`。）

---

## 附：关键日志路径

- 扩展日志：`/root/.local/share/code-server/logs/<会话>/exthost<N>/Tencent-Cloud.coding-copilot/腾讯云代码助手.log`
- 扩展宿主日志：`/root/.local/share/code-server/logs/<会话>/exthost<N>/remoteexthost.log`
- Agent 日志：`/root/.local/share/code-server/logs/<会话>/remoteagent.log`
- 扩展注册表：`/root/.local/share/code-server/extensions/extensions.json`
- 内置扩展：`/.PlnPyKFp4CRfFtgC1/vendor/modules/code-oss-dev/extensions/Tencent-Cloud.coding-copilot`
