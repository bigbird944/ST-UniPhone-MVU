# UP 小手机 · 资料库联动试验版

**对应 UP 原版 v1.2.8**，基于 [LiarMTTT/ST-UniPhone 的 9381dff](https://github.com/LiarMTTT/ST-UniPhone/commit/9381dff67f02921ec0768be0c065e3dc3782b4a4)。联动功能由 bigbird944 维护，配套[资料库 a79e71c](https://github.com/bigbird944/mvu-archive-kit/commit/a79e71c96386a91033e3b962111bcbe076e310a4)。本仓库包含完整手机，安装后只需启用这一份手机。

## 安装

在 SillyTavern 的扩展管理中选择「安装扩展」，每次粘贴一个地址。资料库已安装的玩家先检查更新即可。两者一起使用建议采用 SillyTavern 1.18.0 或以上版本。

1. 安装或更新资料库。

   ```text
   https://github.com/bigbird944/mvu-archive-kit
   ```

2. 已装 UP 原版或旧联动测试版时，先停用它们并刷新页面。保留原有数据。
3. 安装本联动版，刷新页面。在扩展列表确认「UP 小手机 · 资料库联动试验版（原版 v1.2.8）」已启用。

   ```text
   https://github.com/bigbird944/ST-UniPhone-MVU
   ```

## 第一次开聊

适用于没有自带 MVU 变量的普通角色卡。先用新聊天试用，保留原卡和旧聊天。

1. 在资料库中选择原卡和「全面向」预设。
2. 勾选「UP 联动（试验）」，点击「复制一份并安装」。
3. 打开生成的副本，新建聊天，等变量初始化后打开手机查看角色和资产。

这张副本不需要再次注入 UP、自动搭桥或安装「UP 附加」。已有 UP 原生卡继续用原来的「UP 附加」流程。手机冻结只影响手机侧状态，角色归档由资料库管理。手机中编辑近期事件会保存批注，资料库保留原始记事。

## 更新与限制

- 在酒馆的扩展管理中分别检查资料库与本联动版更新。本版保留原版版本号，关闭自动更新。手动更新跟随本仓库的 main 分支。请勿用上游原版覆盖本目录。
- 正式长档和全部应用的每个操作仍待验证。遇到异常请保留原卡与聊天备份，向[联动版问题页](https://github.com/bigbird944/ST-UniPhone-MVU/issues)反馈。请勿上传密钥或私人聊天。
- 原作者为 TavernWeave UniPhone。见[原版说明](README-UP.md)及[上游项目](https://github.com/LiarMTTT/ST-UniPhone)。原版说明中的安装地址和注入步骤适用于原版。
- 本版接入资料库的全面向变量读写、手机回滚和独立更新来源。资料库提供的联动代码适用[资料库许可](LICENSE-MVU.txt)，其余上游内容保留原作者署名与权利。
