<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/wave-dark.svg">
  <img width="100%" src="./assets/wave-light.svg" alt="马本昊 · BenHao Ma">
</picture>

你好，我是马本昊，南京邮电大学计算机科学与技术专业 2025 级本科生，预计 2029 年毕业。

我正在找 **AI Agent 开发或大模型应用开发** 方向的实习。2027 年 1 月 14 日起可全职实习 1–3 个月。

### 我怎么用 Coding Agent

我常用 Codex 和 Claude Code 拆解需求、规划改动。跨仓库开发时，我会在 `AGENTS.md` 里写清项目约定和修改范围，换会话前记下进度和待办事项。改完代码，我会检查 `git diff`，再跑测试。

最近我把 Obsidian 笔记库接入了 Codex，试着让 Agent 在动手前先查阅相关的项目笔记。

### FedVLR · 隐私攻防实验平台

这是我和四位队友参加网络技术挑战赛的作品。我们基于 [FedVLR 的原始研究代码](https://github.com/mtics/FedVLR)搭建了联邦多模态推荐实验平台。我主导了三个仓库的架构设计，负责模型适配、攻防模块集成和前后端开发。

- [**FedVLR-Frontend**](https://github.com/mubaihe25/FedVLR-Frontend) · 在 React 工作台上配置实验、跟踪进度，[对比投毒前、投毒后和启用防御后的商品排名](https://github.com/mubaihe25/FedVLR-Frontend/blob/0fd2686d631d1bb62afda94672768f9874e58283/src/lib/workbenchCompare.ts#L421-L459)。
- [**FedVLR-API**](https://github.com/mubaihe25/FedVLR-API) · FastAPI 服务先[用少量样本试跑模型](https://github.com/mubaihe25/FedVLR-API/blob/2dbbb3b3c542b187b4738477ca9299e82094bb6b/app/services/workbench_service.py#L497-L535)，再通过子进程依次运行基线、攻击和防御实验。
- [**FedVLR-Alg**](https://github.com/mubaihe25/FedVLR-Alg) · 通过 [Hook 和注册表](https://github.com/mubaihe25/FedVLR-Alg/blob/a71d52bb75a5daf95cd4cd49771f14187cbce4e8/utils/experiment_hooks.py#L180-L211)在单机模拟训练中接入投毒攻击、成员推断评估和 Krum、Median 等鲁棒聚合算法。

我用动态投影层适配了 128 维和 512 维特征，跑通了 7 种模型的训练测试。为缩短训练时间，我把图文特征缓存在 GPU 上，复用客户端模型，并将聚合计算向量化。在一组对照实验中，Loss、Recall@50 和 NDCG@50 保持一致，总耗时缩短了 **13.41%**。

### 巡检仿真与路径规划

我在大创项目「空天地协同巡检仿真验证平台」中负责路径规划。无人机能飞越的障碍，地面机器人可能需要绕行。我把通行规则从搜索算法中分离出来，在同一张地图上对比 A* 和贪心最佳优先搜索（GBFS）规划的路线。

两种算法在同一批地图上共运行 **480 次**。我用 BFS 作参照，验证 A* 在等权地图上的最短路径和 GBFS 的可达性。自动化测试覆盖了 128 种小地图布局和 80 组随机场景。

### 技术与兴趣

**常用技术**　Python · C/C++ · PyTorch · CUDA · FastAPI · TypeScript · React · Vite · Streamlit · Linux · Git<br>
**关注方向**　上下文工程、工具调用、智能体记忆、MCP、检索增强生成（RAG）、计算机视觉和具身智能

### 竞赛与认证

- **华东赛区三等奖**　2026 年中国高校计算机大赛网络技术挑战赛（FedVLR）
- **江苏省二等奖**　2026 年蓝桥杯 C/C++ 大学 B 组
- **三等奖**　2025 年南邮科技节计算机基础知识竞赛
- **认证**　华为云人工智能初级开发者认证（HCCDA-AI） · 大学英语四级（CET-4）
