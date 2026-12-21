<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/wave-dark.svg">
  <img width="100%" src="./assets/wave-light.svg" alt="马本昊 · BenHao Ma">
</picture>

你好，我是马本昊，南京邮电大学计算机科学与技术专业 2025 级本科生，预计 2029 年毕业。

我对大模型应用和 AI Agent 很感兴趣，目前在找一份 **AI 应用开发方向的寒假实习**。

### FedVLR · 隐私攻防实验平台

这是我和四位队友参加网络技术挑战赛的作品。我们在 [FedVLR 原始研究代码](https://github.com/mtics/FedVLR)的基础上搭建了一套联邦多模态推荐实验平台。我主导了模型适配和攻防模块的开发，也负责后端训练服务和前端实验工作台的设计与实现。

- [**fedvlr-frontend**](https://github.com/mubaihe25/fedvlr-frontend) · 在工作台上[并排查看三组推荐列表](https://github.com/mubaihe25/fedvlr-frontend/blob/0fd2686d631d1bb62afda94672768f9874e58283/src/lib/workbenchCompare.ts#L421-L459)，对比同一件商品在投毒前、投毒后和启用防御后的排名。
- [**FedVLR-API**](https://github.com/mubaihe25/FedVLR-API) · 用 FastAPI 管理训练任务。正式训练前先[用少量样本试跑模型](https://github.com/mubaihe25/FedVLR-API/blob/2dbbb3b3c542b187b4738477ca9299e82094bb6b/app/services/workbench_service.py#L497-L535)，检查特征维度是否匹配。
- [**FedVLR-Alg**](https://github.com/mubaihe25/FedVLR-Alg) · 用 PyTorch 在单机上模拟多客户端训练，支持成员推断实验和[不同聚合算法的攻防对比](https://github.com/mubaihe25/FedVLR-Alg/blob/a71d52bb75a5daf95cd4cd49771f14187cbce4e8/scripts/workbench_result.py#L485-L533)。

为了让实验跑得更快，我把图像和文本特征缓存在 GPU 上，复用客户端模型，并将聚合计算向量化。在一组对照实验中，优化前后的推荐指标一致，总耗时缩短了 **13.41%**。

### 巡检仿真与路径规划

我在大创项目「空天地协同巡检仿真验证平台」中负责路径规划。为了比较 A* 和贪心最佳优先搜索（GBFS）的表现，我用 Streamlit 把两种算法规划的路线画在同一张地图上，并用 128 种小地图布局验证了寻路结果。

### 技术与兴趣

平时我会用 Codex 和 Claude Code 拆解需求、梳理跨仓库的调用关系，再通过测试验证改动。除了智能体的上下文工程，我也关注计算机视觉和具身智能。

**常用技术**　Python · C/C++ · PyTorch · CUDA · FastAPI · React · TypeScript · Vite · Linux · Git

### 竞赛与认证

- **华东赛区三等奖**　2026 年中国高校计算机大赛网络技术挑战赛（FedVLR）
- **江苏省二等奖**　2026 年蓝桥杯 C/C++ 大学 B 组
- **HCCDA-AI**　华为云开发者认证
