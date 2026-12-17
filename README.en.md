![Chenzhen Zou · Open to internships in AI agents, machine learning and networks](assets/orbit.png)

I'm **Chenzhen Zou** (邹晨振), a master's student in Electronic Information at the University of Chinese Academy of Sciences (UCAS), based at the Shanghai Advanced Research Institute. [LinkedIn](https://www.linkedin.com/in/chenzhen-zou) · [中文](README.md)

**I'm looking for an internship in AI agent or LLM application development.** I'm especially interested in how agents retrieve information, call tools and check their own output.

## AI agents and workflow automation

I built two open-source Agent Skills for thesis writing and defense preparation. Together they have **370+ GitHub stars**. The agent reads the paper and the template, then calls Python scripts to generate editable files and flag layout issues.

- **[Thesis defense slides](https://github.com/zouchenzhen/thesis-defense-pptx-skill)** · Turn a PDF or LaTeX project into editable PowerPoint slides using an existing template. Check each slide for text overflow and leftover template content. [See the slides](https://github.com/zouchenzhen/thesis-defense-pptx-skill#一分钟看效果)
- **[Word template conversion](https://github.com/zouchenzhen/docx-template-translator-skill)** · Map headings, equations and figures to template styles, update the table of contents and page numbers, and check numbering and citations. [Compare with Pandoc alone](https://github.com/zouchenzhen/docx-template-translator-skill#一分钟看效果)

## Machine learning and communication networks

**Cellular traffic forecasting** · I trained a random forest on data from about 13,000 base stations. I used time cycles and geographic features and excluded future user counts to prevent data leakage. On the same validation set, the random forest achieved an **R² of 0.74**, compared with 0.0006 for linear regression.

**Low Earth orbit satellite routing** · I built a simulation with 144 satellites and 100 ground stations and used Q-learning to select routes based on time and congestion feedback. I tested a controlled flow from Zhengzhou to Santiago with five random seeds. Compared with shortest-path routing, Q-learning cut mean latency by **19.5%**, from 136.09 ms to **109.57 ms**. Packet loss fell from 7.84% to **2.55%**.
