## 文件检查

安装不以已安装资源的 SHA-256、CRC、大小或版本作为门槛。保留补丁自身完整性、备份和复制结果检查。

下载更新及构建发行包仍检查汉化包自身完整性。本次重新生成语言资源及对应的资源清单，资源摘要随内容正常变化，不伪装成原版文件。清单替换仅用于匹配重建后的资源，不改变游戏自身的校验逻辑。

## 备份与还原

首次替换前自动备份当前文件，已有备份不覆盖，请勿手动删除

更新游戏或启动器前，建议先还原文件。

报错时请查看窗口提示；本次操作日志位于 `tools/logs`。

CRC 工具目录包含资源分析、构建、校验脚本及报告；部分脚本依赖原始资源、外部库和本地路径，不能直接作为独立程序运行。

## 问题反馈

- 台服或日服，以及游戏或启动器版本。
- 操作选项和完整报错。
- 对应日志，或未汉化位置的截图。

## 致谢

- [taisiringo](https://github.com/taisiringo)：[AzurPromilia-NoFog](https://github.com/taisiringo/AzurPromilia-NoFog)，提供日服反虚化资源及相关工具（[#10](https://github.com/xiayuan0817/Azur-Promilia-Chinese-Translation-Script/pull/10)）。
- [liuli-zzzz](https://github.com/liuli-zzzz)：[#4](https://github.com/xiayuan0817/Azur-Promilia-Chinese-Translation-Script/pull/4) 改进脚本稳定性、CRC 校验、交互及隔离测试；[#7](https://github.com/xiayuan0817/Azur-Promilia-Chinese-Translation-Script/pull/7) 提交小幅热更适配与资源分段重定位改进建议。
- [尔安](https://github.com/xiayuan0817):原repo author。

## 许可说明

项目源码许可见 [LICENSE](https://github.com/xiayuan0817/Azur-Promilia-Chinese-Translation-Script/blob/main/LICENSE)。

游戏及第三方资源归原权利人所有，源码许可不代表对游戏资源的授权。

