# Hey, I'm Chantada

*AI Engineer | LLMs | Agents | ML & Deep Learning*

## About Me

- **Now:** AIOps / AI at **Nordex**, the first pure-AI profile in Operations. I map operational processes, find where AI fits, and build the solutions with real data and real users, working closely with teams all over the world. I also bring AI insight to every level of the company.
- **Before:** LLM Engineer intern at **Diverger**, where I built an interview-preparation chatbot (Gemini, RAG, FastAPI, Redis).
- **BSc in Artificial Intelligence**, Universidade da Coruña (2026). Thesis: **autonomous agents in Minecraft**, comparing HTN planning, imitation learning and reinforcement learning in a complex 3D environment with restricted (human-like) information.
- I like building things end to end: from SOTA LLM architectures and DL models to the software engineering that turns them into useful, robust and interesting tools.

Always happy to talk about any AI or CS topic. Open to hybrid or remote positions.

[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pablochantadasaborido@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pablo-chantada/)

## Tech Stack

### AI / ML / LLMs

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FFC107?style=for-the-badge&logoColor=black)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logoColor=white)

### Backend / MLOps

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=for-the-badge&logo=render&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white)

### Other Languages

![Julia](https://img.shields.io/badge/Julia-9558B2?style=for-the-badge&logo=julia&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)

## Featured Projects

### [League of Legends Live Win Predictor](https://github.com/pabloChantada/LeaguePredictor) | *Full-stack ML*

> Win probability updated every minute of a live game, read from Riot's Live Client Data API. Gradient Boosting model trained on ~8,000 real ranked matches, served with FastAPI, with CI, test coverage and Sentry monitoring.
> **[Live dashboard](https://chantaclown-leaguepredictor.streamlit.app/)** | **[API](https://league-of-legends-win-predictor.onrender.com)**

### [VaultSearch](https://github.com/pabloChantada/vault-search) | *Developer tool*

> Local, RAG-style search for Obsidian vaults that I use every day. The index stays up to date as you edit notes, and you can search three ways: a TUI with live results and note preview (~6 ms per search, so results follow every keystroke), a CLI, and an MCP server so Claude or any MCP client can search and read your notes. Fully local, with CI.

### [Autonomous Agents in Minecraft](https://github.com/pabloChantada/MinecraftAgents) | *Bachelor's thesis*

> HTN planning vs imitation learning vs reinforcement learning on the same woodcutting task. DQN/PPO/SAC and ResNet/ViT/GRU/ConvLSTM models built from scratch in PyTorch. Result: HTN 100% ≫ best IL agent 52% ≫ best RL agent 12%. Learned agents were limited mostly by training time and task complexity.

### [Interview Generator](https://github.com/pabloChantada/InterviewGenerator) | *LLM + RAG*

> Technical-interview simulator: generates questions with an LLM over a RAG pipeline, scores each answer on four NLP metrics and adapts the difficulty in real time. FastAPI, LangChain, ChromaDB, Redis.

### [JobHunterAgent](https://github.com/pabloChantada/JobHunterAgent) | *LLM automation*

> Scrapes job offers, scores them against a CV with RAG and structured LLM outputs, and drafts a cover letter for the good matches. Also sends a daily email with the job offers. Dockerised, orchestrated with n8n, with CI and coverage.

## More Projects

| Project | What it is |
| --- | --- |
| [Clipper](https://github.com/pabloChantada/Clipper) | Long video → vertical short clips: Whisper transcription, LLM clip selection, word-by-word captions, speaker-following 9:16 crop. |
| [voicechange](https://github.com/pabloChantada/voicechange) | Real-time voice changer for Windows: DSP presets and RVC voice models on GPU. |
| [Kowloon Walled City ABM](https://github.com/pabloChantada/MBA) | Agent-based simulation in Unity/C# where specialisation, criminal groups and demographic cycles emerge from local rules. |
| [Symbolic Regression: Airfoil Noise](https://github.com/pabloChantada/SymbolicRegressionAirfoil) | PySR vs black-box models, trading accuracy for an explicit, readable equation. |

## Stats

[![GitHub Streak](https://github-readme-stats-fast.vercel.app/api/streak?username=pabloChantada&theme=radical)](https://github.com/pabloChantada/github-readme-stats-fast)
