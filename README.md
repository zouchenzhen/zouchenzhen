![Chenzhen Zou · Open to internships in AI agents, machine learning and networks](assets/orbit.png)

我是**邹晨振**，在中国科学院大学上海高等研究院攻读电子信息硕士，本科毕业于郑州大学通信工程专业。 [LinkedIn](https://www.linkedin.com/in/chenzhen-zou) · [English](README.en.md)

**正在寻找 AI Agent 和大模型应用开发实习。** 我关注 Agent 如何检索资料、调用工具，以及如何用程序检查生成结果。

## AI Agent 与自动化工作流

我独立开发并开源了两项用于论文排版和答辩的 Agent Skills，合计获得 **370+ GitHub Stars**。Agent 负责理解论文内容和模板要求，再调用 Python 脚本生成可编辑文件并检查排版。

- **[答辩 PPT 生成](https://github.com/zouchenzhen/thesis-defense-pptx-skill)** · 从 PDF 或 LaTeX 提取内容，沿用指定模板生成可编辑的 PPTX，逐页检查文字溢出和旧模板残留。[查看生成效果](https://github.com/zouchenzhen/thesis-defense-pptx-skill#一分钟看效果)
- **[Word 论文排版](https://github.com/zouchenzhen/docx-template-translator-skill)** · 将标题、公式和图表映射到指定模板，更新目录与页码，检查多级编号和引用。[与 Pandoc 直接转换对比](https://github.com/zouchenzhen/docx-template-translator-skill#一分钟看效果)

## 机器学习与通信网络

**基站流量预测**　用约 1.3 万个基站的数据训练随机森林，加入时间周期和地理位置特征，剔除预测时无法获取的未来用户数，避免数据泄漏。在同一验证集上，随机森林的 **R² 达到 0.74**，线性回归基线为 0.0006。

**低轨卫星路由优化**　搭建包含 144 颗卫星和 100 个地面站的动态仿真网络，用 Q-learning 结合时间和拥塞反馈做多路径选择。在郑州至圣地亚哥的受控流上用 5 个随机种子做了对比实验。相比最短路径基线，平均时延从 136.09 ms 降至 **109.57 ms**（降低 **19.5%**），丢包率从 7.84% 降至 **2.55%**。
