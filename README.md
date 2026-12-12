# Y111Plugins

AI工具搓的小玩具，东抄西搬

## 添加插件源

游戏内 `/xlsettings` → `Experimental` → `Custom Plugin Repositories`，添加下面的地址：

```
https://raw.githubusercontent.com/yyyyyyyy8/Y111Plugins/main/pluginmaster.json
```

保存后打开插件安装器，搜索 **Map Gather** 即可安装 / 更新。

## 插件列表

### Map Gather

自动挖藏宝图，上架。

- 按角色列表顺序自动挖藏宝图，可拖拽调整顺序
- 自动回家、传唤铃选雇员，按本服最低价减降价上架
- 支持「指定模式」与「按当前服务器最高价藏宝图」模式
- 每个角色可单独指定藏宝图与采集职业（采矿工 / 园艺工）

## 版本

| 插件 | 内部名 | 版本 |
| --- | --- | --- |
| Map Gather | MapGather | 1.8.1 |

### v1.8.1

- 修复重新登录后卡在 Lifestream 任务、登录后长时间不传送；重新登录不再误报「角色选择界面未就绪」。

### v1.8

- 修复切换角色卡在雇员界面；眼力技能等采集状态就绪后再用（开窗后 2 秒内重试）。

### v1.7

- 眼力技能按隐藏资源触发；新增诊断日志导出（窗口「导出日志」按钮或 `/mapgather diag`）。

### v1.6

- 开始挖图时关闭 OmniToolbox 的雇员模块（AutoRetainer），流程结束后自动恢复。

### v1.5

- 切换角色不再发送 /logout，改由 Lifestream 登出。

### v1.4

- 优化G18采集点

### v1.3

- 脚本运行期间自动推进普通对话，停止后停用，无需额外配置。
