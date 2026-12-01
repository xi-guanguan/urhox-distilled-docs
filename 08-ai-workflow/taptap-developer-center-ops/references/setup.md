# 新设备与入口

## 安装与只读验证

1. 把归档中的整个 `taptap-developer-center-ops` 目录放到 Codex 用户 Skill 目录。按 [Codex Skills 官方文档](https://developers.openai.com/codex/skills/) 使用 `$HOME/.agents/skills`；Windows 中 `$HOME` 是当前用户主目录。只想在一个仓库使用时可放在仓库根的 `.agents/skills` 内。目录下一层应直接有 `SKILL.md`，不要多套一层。若未识别，重开 Codex 再用 `$taptap-developer-center-ops` 调用。
2. 从 [TapTap CLI 官方安装文档](https://developer.taptap.cn/v3/cli/#安装) 或 [TapTap 官方 CLI 仓库](https://github.com/taptap/cli) 选择当前系统的安装方式。已有 npm 时可用 `npm i -g @taptap/cli --registry=https://registry.npmjs.org/`。不要复制旧设备的 CLI 可执行文件、`./tap` 符号链接或本机配置；不为不同 CLI 版本预先安装整套 Skill，CLI 内置版本可直接读取。
3. 运行下列本地发现命令。需要授权时使用 `taptap-cli auth login`，由用户在官方页面完成；不读取凭证、不迁移旧 Token、Cookie 或浏览器档案。再用 `taptap-identity` 找到厂商和应用，验证新设备看到了预期目标。

```text
taptap-cli --version
taptap-cli skills list
taptap-cli skills read taptap-cli
taptap-cli skills read taptap-identity
taptap-cli overview --page-size 50
```

`overview` 按厂商只抽取至多 50 个游戏，不是全量导出。需要全量时，按核实的厂商用 `app +list` 的全分页能力，先看 `taptap-cli app +list --help`，注意页数上限。多厂商筛选前不要依赖某台设备曾经选中的默认 scope。如果当前版本没这个快捷命令，用所读 identity Skill 给的替代方法。报告按实际回包核对汇总，记下查询时点和统计口径。

## 官方网页交接

- 首选 [TapTap 开发者中心](https://developer.taptap.cn/) 的现行入口。符合本业务的官方文档从 [TapTap CLI 文档中心](https://developer.taptap.cn/v3/cli/) 或 [TapTap 小游戏文档](https://developer.taptap.cn/minigameapidoc/quick-start/document-guide/) 向下找。浏览器缺失或未授权时，只完成可独立进行的准备；如有可验证深链按 CLI 交接规范给出，否则给实际核实的导航，不能用历史路径猜。
- 这个包迁移的是流程，不迁移账号、游戏清单、未办完事项或源工程。续办时从当前后台回读状态；用户另行提供的旧收据仅用于匹配工单或版本，不代表今日状态或自动授予写权限。
