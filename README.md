![Chenzhen Zou · Open to internships in AI agents, machine learning and networks](assets/orbit.png)

我是**邹晨振**，在中国科学院上海高等研究院攻读电子信息硕士（中国科学院大学）。 [LinkedIn](https://www.linkedin.com/in/chenzhen-zou) · [English](README.en.md)

**正在找实习** · AI Agent 开发、AI 工作流自动化、机器学习模型训练与优化、通信资源分配优化

## AI Agent 与自动化工作流

我为论文排版和答辩做了两个 Agent Skill，合计获得 **350+ GitHub Stars**。我让 Agent 读懂论文和模板，把文件生成和格式检查交给 Python 脚本。

- **[答辩 PPT 生成](https://github.com/zouchenzhen/thesis-defense-pptx-skill)** · 从 PDF 或 LaTeX 提取内容，沿用指定模板生成可编辑的 PPTX，逐页检查文字溢出和旧模板残留。[查看生成效果](https://github.com/zouchenzhen/thesis-defense-pptx-skill#一分钟看效果)
- **[Word 论文排版](https://github.com/zouchenzhen/docx-template-translator-skill)** · 将标题、公式和图表映射到指定模板，更新目录与页码，检查多级编号和引用。[与 Pandoc 直接转换对比](https://github.com/zouchenzhen/docx-template-translator-skill#一分钟看效果)
- **[短剧分镜与提示词](https://github.com/zouchenzhen/short-drama-prompt-director)** · 把剧本拆成镜头卡和视频提示词，记录跨镜头的连续性要求，自动检查片段时长和素材绑定。[看一个 8 秒分镜示例](https://github.com/zouchenzhen/short-drama-prompt-director/blob/main/examples/rain_cinema_expected_outline.md)

## 机器学习与通信网络

**基站流量预测**　我用约 1.3 万个基站的数据训练随机森林，加入时间周期和地理位置特征，剔除预测时无法获取的未来用户数，避免数据泄漏。在同一验证集上，随机森林的 **R² 达到 0.74**，线性回归基线为 0.0006。

**低轨卫星路由优化**　我搭建了包含 144 颗卫星和 100 个地面站的动态仿真网络，用 Q-learning 结合时间和拥塞反馈做多路径选择。对郑州至圣地亚哥的受控流，我用 5 个随机种子做了对比实验。相比最短路径基线，平均时延从 136.09 ms 降至 **109.57 ms**（降低 **19.5%**），丢包率从 7.84% 降至 **2.55%**。
