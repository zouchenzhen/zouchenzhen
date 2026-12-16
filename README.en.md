![Chenzhen Zou · Open to internships in AI agents, machine learning and networks](assets/orbit.png)

I'm **Chenzhen Zou** (邹晨振), a master's student in Electronic Information at the University of Chinese Academy of Sciences (UCAS), based at the Shanghai Advanced Research Institute. [LinkedIn](https://www.linkedin.com/in/chenzhen-zou) · [中文](README.md)

**I'm looking for internships** in AI agent development, workflow automation, ML model training and optimization, or communication network resource allocation.

## AI agents and workflow automation

I built two Agent Skills to automate the formatting work that goes into submitting and defending a thesis. Together, they have **350+ GitHub stars**. The agent interprets the thesis and the template. Python scripts generate the files and check the layout.

- **[Thesis defense slides](https://github.com/zouchenzhen/thesis-defense-pptx-skill)** · Turn a PDF or LaTeX project into editable PowerPoint slides using an existing template. Check each slide for text overflow and leftover template content. [See the slides](https://github.com/zouchenzhen/thesis-defense-pptx-skill#一分钟看效果)
- **[Word template conversion](https://github.com/zouchenzhen/docx-template-translator-skill)** · Map headings, equations and figures to template styles, update the table of contents and page numbers, and check numbering and citations. [Compare with Pandoc alone](https://github.com/zouchenzhen/docx-template-translator-skill#一分钟看效果)
- **[Screenplay to shot list](https://github.com/zouchenzhen/short-drama-prompt-director)** · Break a script into shot cards and video prompts, record continuity notes and check clip durations and asset references. [See an eight-second example](https://github.com/zouchenzhen/short-drama-prompt-director/blob/main/examples/rain_cinema_expected_outline.md)

## Machine learning and communication networks

**Cellular traffic forecasting** · I trained a random forest on data from about 13,000 base stations. I used time cycles and geographic features and excluded future user counts to prevent data leakage. On the same validation set, the random forest achieved an **R² of 0.74**, compared with 0.0006 for linear regression.

**Low Earth orbit satellite routing** · I built a simulation with 144 satellites and 100 ground stations and used Q-learning to select routes based on time and congestion feedback. I tested a controlled flow from Zhengzhou to Santiago with five random seeds. Compared with shortest-path routing, Q-learning cut mean latency by **19.5%**, from 136.09 ms to **109.57 ms**. Packet loss fell from 7.84% to **2.55%**.
