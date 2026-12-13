# EduSDK 课堂问题与验收索引

2026-12-14 · 76 项 · 覆盖接入、课堂状态、跨平台、教学、性能与体验。

**P0** 7　·　**P1** 62　·　**P2** 7

**缺陷** 16　·　**性能** 9　·　**文档** 8　·　**验证** 29　·　**改进** 14

缺陷有可观察的异常或明确实现冲突。验证项包括待复核的历史现象，改进项包含新能力和体验建议。优先级为建议，未标注计划上线日期。

## 接入体验 · 9

|优先级|类型|问题|
|---|---|---|
|P0|缺陷|[#1 五种语言的双人建课示例省略 maxOnStage，低额度应用首次建课被拒绝](https://github.com/eduskit/eduskit-issues/issues/1)|
|P1|文档|[#8 Web 本地示例文档的三项环境变量与实际登录票据流程不一致](https://github.com/eduskit/eduskit-issues/issues/8)|
|P1|文档|[#9 HarmonyOS 安装示例缺少 EduSdk.create 必需的 context 参数](https://github.com/eduskit/eduskit-issues/issues/9)|
|P1|改进|[#13 提供不依赖内部示例应用的一师一生最小工程和小班试课流程](https://github.com/eduskit/eduskit-issues/issues/13)|
|P1|验证|[#12 为接入示例增加权限撤回、录制告知与诊断脱敏的发布验收](https://github.com/eduskit/eduskit-issues/issues/12)|
|P1|改进|[#14 把真实依赖加载、弹窗策略与移动浏览器关键路径纳入合并检查](https://github.com/eduskit/eduskit-issues/issues/14)|
|P1|文档|[#74 Electron 的 UI Kit 概览仍写复用 Web UI，与 Qt Launcher 安装指南矛盾](https://github.com/eduskit/eduskit-issues/issues/74)|
|P1|文档|[#10 统一 Web 安装文档、发行示例和源码的版本说明](https://github.com/eduskit/eduskit-issues/issues/10)|
|P1|文档|[#11 课堂场景文档仍把全员禁言写成必然失败，与现有管理命令不一致](https://github.com/eduskit/eduskit-issues/issues/11)|

## 共享核心 · 9

|优先级|类型|问题|
|---|---|---|
|P0|缺陷|[#2 晚到的成员目录覆盖新上台状态，同版本重放无法恢复席位](https://github.com/eduskit/eduskit-issues/issues/2)|
|P1|缺陷|[#15 白板待发队列满时会丢掉一笔操作的首片，仍返回成功](https://github.com/eduskit/eduskit-issues/issues/15)|
|P1|缺陷|[#16 白板 UTF-8 内容未超字节上限却被切成 129 片，接收端拒收](https://github.com/eduskit/eduskit-issues/issues/16)|
|P1|性能|[#17 每收到一条聊天消息，WASM 都返回两份完整的 200 条历史记录](https://github.com/eduskit/eduskit-issues/issues/17)|
|P1|性能|[#18 仅聊天内容变化时，WASM 仍重复返回整份未变的成员目录](https://github.com/eduskit/eduskit-issues/issues/18)|
|P1|性能|[#19 教学工具倒计时更新仍携带未变化的课堂数据](https://github.com/eduskit/eduskit-issues/issues/19)|
|P1|验证|[#20 区分本地采集失败与单端收流失败，实测设备提示及恢复范围](https://github.com/eduskit/eduskit-issues/issues/20)|
|P1|验证|[#21 区分在线用户、成员总数和累计进房次数，核验多设备及重进计数](https://github.com/eduskit/eduskit-issues/issues/21)|
|P1|验证|[#22 实课核验主讲预留席、并发审批和不同角色的结课权限](https://github.com/eduskit/eduskit-issues/issues/22)|

## Web 界面 · 9

|优先级|类型|问题|
|---|---|---|
|P1|缺陷|[#23 桌面浅色工具栏的开麦与关摄图标对比度只有 1.46∶1 和 1.68∶1](https://github.com/eduskit/eduskit-issues/issues/23)|
|P1|改进|[#28 桌面视频卡“移下台”字号和操作区域偏小，需降低误操作风险](https://github.com/eduskit/eduskit-issues/issues/28)|
|P1|缺陷|[#24 320 × 568 竖屏的缩略图引导按钮被裁切，中心点击落到容器外](https://github.com/eduskit/eduskit-issues/issues/24)|
|P1|改进|[#29 手机讲题时为课件保留更多可读空间，减少缩略图和引导遮挡](https://github.com/eduskit/eduskit-issues/issues/29)|
|P2|缺陷|[#68 短屏英文状态与计时同时省略，中文短课仍展示零天零时](https://github.com/eduskit/eduskit-issues/issues/68)|
|P1|缺陷|[#25 移动 Web 综合回归仍按固定四按钮断言，遇到“更多”时提前退出](https://github.com/eduskit/eduskit-issues/issues/25)|
|P1|缺陷|[#26 移动 Web 成员弹窗回归直接点击禁用的第一行，等待 30 秒超时](https://github.com/eduskit/eduskit-issues/issues/26)|
|P2|验证|[#69 Flutter Web 默认 Wasm 优化构建曾失败，需验证发布配置](https://github.com/eduskit/eduskit-issues/issues/69)|
|P1|性能|[#27 移动 Web 参与者面板一次挂载全部已加载成员，千行列表生成 12,001 个子孙元素](https://github.com/eduskit/eduskit-issues/issues/27)|

## 小程序 · 7

|优先级|类型|问题|
|---|---|---|
|P0|缺陷|[#3 微信小程序默认 TRTC 适配器把类当函数调用，首次 enterRoom 抛错](https://github.com/eduskit/eduskit-issues/issues/3)|
|P0|缺陷|[#4 小程序默认白板依赖缺少课堂内嵌所需的五个接口](https://github.com/eduskit/eduskit-issues/issues/4)|
|P1|缺陷|[#30 小程序白板已发出就绪通知，模板仍显示不可内嵌](https://github.com/eduskit/eduskit-issues/issues/30)|
|P1|缺陷|[#31 小程序课件列表固定禁用，具备切换权限的教师也无法选课件](https://github.com/eduskit/eduskit-issues/issues/31)|
|P1|验证|[#34 分别验收三种小程序分发包的听课、连麦和互动能力](https://github.com/eduskit/eduskit-issues/issues/34)|
|P1|性能|[#32 小程序计时只变两个字段，仍向 setData 提交完整课堂投影](https://github.com/eduskit/eduskit-issues/issues/32)|
|P1|性能|[#33 小程序计时刷新后重复调用 bindUserVideo 绑定未变化的视频视图](https://github.com/eduskit/eduskit-issues/issues/33)|

## 平台接入 · 17

|优先级|类型|问题|
|---|---|---|
|P1|验证|[#35 复核 Qt 和 iOS 直播播放凭据请求的 HTTP 409 与重试时机](https://github.com/eduskit/eduskit-issues/issues/35)|
|P1|验证|[#36 大班直播需验证旁听转连麦、集中重连和长课性能](https://github.com/eduskit/eduskit-issues/issues/36)|
|P1|验证|[#75 为 Electron 宿主补齐签名 Qt 产物的启动、成功入课和切课验收](https://github.com/eduskit/eduskit-issues/issues/75)|
|P1|改进|[#49 HarmonyOS 示例缺少能进入真实课堂的 Provider 装配路径](https://github.com/eduskit/eduskit-issues/issues/49)|
|P1|改进|[#50 HarmonyOS 官方课堂的 ContentCanvas 仅呈现白板占位信息](https://github.com/eduskit/eduskit-issues/issues/50)|
|P1|验证|[#37 复核 Flutter 和 React Native 桥接所需原生依赖是否能独立安装](https://github.com/eduskit/eduskit-issues/issues/37)|
|P1|验证|[#38 补齐跨端桥接成功入课、切课和资源释放的端到端验收](https://github.com/eduskit/eduskit-issues/issues/38)|
|P1|验证|[#39 Windows x64 需完成 Flutter 宿主与 Qt 课堂的原生安装和运行验证](https://github.com/eduskit/eduskit-issues/issues/39)|
|P1|验证|[#40 核对 React Native Android 示例的媒体授权与真机音视频](https://github.com/eduskit/eduskit-issues/issues/40)|
|P1|验证|[#41 四端同课验收需核对实际加载版本，避免用构建记录代替运行时证据](https://github.com/eduskit/eduskit-issues/issues/41)|
|P1|验证|[#42 补齐 Web、Qt、Android、iOS 之间 12 个方向的真机音画与设备恢复验收](https://github.com/eduskit/eduskit-issues/issues/42)|
|P1|验证|[#43 真实断网恢复需覆盖旧会话隔离、跨课切换和断网期间结课](https://github.com/eduskit/eduskit-issues/issues/43)|
|P1|验证|[#44 在 iPhone、iPad 和 Android 验收大字号、读屏及受限操作说明](https://github.com/eduskit/eduskit-issues/issues/44)|
|P1|验证|[#45 Qt 倒计时提示音测试曾在异步等待处中止，需分阶段确认原因](https://github.com/eduskit/eduskit-issues/issues/45)|
|P1|验证|[#46 Qt 原生窗口最大化与视频圆角覆盖测试偶发失败，需在真实窗口复核](https://github.com/eduskit/eduskit-issues/issues/46)|
|P1|验证|[#47 用相同课堂样本核验 Android 与 iOS 原生绑定的快照字段与回调顺序](https://github.com/eduskit/eduskit-issues/issues/47)|
|P1|验证|[#48 公共弹窗适配后，在 Android、iOS、HarmonyOS 真机验收移除和清空学生席确认](https://github.com/eduskit/eduskit-issues/issues/48)|

## 课堂服务 · 4

|优先级|类型|问题|
|---|---|---|
|P1|性能|[#51 教师成绩汇总逐份扫描资格名单，大班计算时间随人数快速增长](https://github.com/eduskit/eduskit-issues/issues/51)|
|P1|性能|[#52 成绩结果接口在分页前读取当前题及整套作答明细](https://github.com/eduskit/eduskit-issues/issues/52)|
|P1|性能|[#53 验证并减少教师刷新结果与学生集中交卷之间的锁等待](https://github.com/eduskit/eduskit-issues/issues/53)|
|P1|改进|[#54 纯视频课入课仍需等待课件清单，需按班型隔离故障](https://github.com/eduskit/eduskit-issues/issues/54)|

## 教学工具 · 13

|优先级|类型|问题|
|---|---|---|
|P1|验证|[#56 Web 教师端收卷后答题历史首读和重试曾失败，需对照当前版本复核](https://github.com/eduskit/eduskit-issues/issues/56)|
|P1|验证|[#57 不重复抽人只剩一人时曾保留上次结果，需复核余量提示和重置入口](https://github.com/eduskit/eduskit-issues/issues/57)|
|P1|验证|[#58 补齐一师三生全员交卷、重进续答、教师统计和导出同课核对](https://github.com/eduskit/eduskit-issues/issues/58)|
|P1|验证|[#59 录制失败恢复及回放跨页后的音画、讲解与笔迹同步需要端到端证据](https://github.com/eduskit/eduskit-issues/issues/59)|
|P2|改进|[#70 支持从错题和课堂活动定位到已有录制的讲解片段](https://github.com/eduskit/eduskit-issues/issues/70)|
|P1|文档|[#55 区分分组名单、独立讨论室和小黑板的实际支持范围](https://github.com/eduskit/eduskit-issues/issues/55)|
|P0|缺陷|[#5 全员分组仍包含已被教师移除的学生](https://github.com/eduskit/eduskit-issues/issues/5)|
|P0|缺陷|[#6 抽人开始后移除学生，原轮次抽取仍可能选中该生](https://github.com/eduskit/eduskit-issues/issues/6)|
|P1|改进|[#62 为简答题增加结课前待批提醒和课后批阅入口](https://github.com/eduskit/eduskit-issues/issues/62)|
|P1|改进|[#63 答题器切到下一题后，上一轮未公布的结果缺少补发路径](https://github.com/eduskit/eduskit-issues/issues/63)|
|P2|改进|[#71 为教务系统增加按版本回传的成绩公布和更正事件](https://github.com/eduskit/eduskit-issues/issues/71)|
|P1|验证|[#60 实测单人禁言、全员禁言叠加后的草稿保留和分角色发送恢复](https://github.com/eduskit/eduskit-issues/issues/60)|
|P1|验证|[#61 跨端协作中途撤销书写权，核验已确认笔迹、切页与重新授权](https://github.com/eduskit/eduskit-issues/issues/61)|

## 诊断与运营 · 4

|优先级|类型|问题|
|---|---|---|
|P1|验证|[#65 核对 Qt、iOS 已显示白板和控制台就绪状态之间的差异](https://github.com/eduskit/eduskit-issues/issues/65)|
|P1|缺陷|[#64 活动轨迹只读取前 5,000 条事件，概览可能漏掉离开原因并误计时长](https://github.com/eduskit/eduskit-issues/issues/64)|
|P1|验证|[#66 按角色和班型定义可上课率、首次可教学耗时与重连恢复指标](https://github.com/eduskit/eduskit-issues/issues/66)|
|P2|改进|[#72 为客服提供串联多次入课尝试的恢复结论和脱敏诊断摘要](https://github.com/eduskit/eduskit-issues/issues/72)|

## 产品场景 · 4

|优先级|类型|问题|
|---|---|---|
|P0|文档|[#7 官网课堂人数示例与默认授权值不一致，需区分课堂人数、上台数与可用额度](https://github.com/eduskit/eduskit-issues/issues/7)|
|P2|改进|[#73 明确 AI 备课与答疑的开放范围，提供可核对出处的教师审阅样例](https://github.com/eduskit/eduskit-issues/issues/73)|
|P2|改进|[#76 提供在官方课堂中接入机构自有教学活动的最小示例](https://github.com/eduskit/eduskit-issues/issues/76)|
|P1|文档|[#67 把接入形式、角色和班型写入可查询的平台支持表](https://github.com/eduskit/eduskit-issues/issues/67)|
