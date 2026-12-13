# EduSDK 公开问题追踪

这里集中管理 EduSDK 在线课堂的缺陷、性能、跨平台验证、文档和教学体验建议。欢迎开发者、老师和集成团队提供可复现的反馈。

[首轮问题索引](INDEX.md) · [浏览全部问题](https://github.com/eduskit/eduskit-issues/issues) · [提交反馈](https://github.com/eduskit/eduskit-issues/issues/new/choose)

[优先处理的 P0](https://github.com/eduskit/eduskit-issues/issues?q=is%3Aissue+is%3Aopen+label%3AP0) · [缺陷](https://github.com/eduskit/eduskit-issues/issues?q=is%3Aissue+is%3Aopen+label%3Abug) · [性能](https://github.com/eduskit/eduskit-issues/issues?q=is%3Aissue+is%3Aopen+label%3Aperformance) · [待验证](https://github.com/eduskit/eduskit-issues/issues?q=is%3Aissue+is%3Aopen+label%3Avalidation) · [文档](https://github.com/eduskit/eduskit-issues/issues?q=is%3Aissue+is%3Aopen+label%3Adocs) · [改进](https://github.com/eduskit/eduskit-issues/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement)

## 如何反馈

1. 先搜索同平台、同版本、同一操作的已有问题。可在原帖补充不同设备或网络下的现象。
2. 写明 SDK 和适配器版本、平台与系统版本、课堂角色、操作顺序、预期和实际结果。
3. 尽量提供最小示例、合成数据、已脱敏截图或测量结果。性能反馈请标明设备、测量起止点、样本数和统计口径。

**这是公开仓库。** 请勿上传令牌、密钥、真实课堂标识、学生信息、未脱敏日志或课堂录音录像。涉及安全或隐私的敏感问题请通过已有的私下支持渠道联系维护者。

## 阅读与分诊

- **P0** 直接阻碍对应场景的正常接入或课堂正确性，优先复核。
- **P1** 影响稳定性、规模、易用性或交付信心，扩大使用前处理。
- **P2** 功能完善、体验改进和产品验证，按实际需求排序。

标签代表建议优先级和证据类型。受控复现、代码审查、待验证场景与产品建议分别列出。测试样本不代表所有已发布版本，验收目标也不构成服务承诺。

此仓库仅存放反馈说明、提交模板和公开证据，SDK 源码与发行包由各自的项目维护。
