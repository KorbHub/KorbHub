# Korbboon Sathirakul

Hi, I'm Korbboon, an engineer in Tokyo. I started in chemical engineering and data science, and I now build AI tools that people use in their daily work.

At work I build finance automation at a pharmaceutical company with the accountants who use it: AI classification, invoice OCR, API integration and RPA, from the first requirement to rollout and training.

Before that I studied chemical system engineering at the University of Tokyo (M.Eng., 2026). My research combined kinetic models and machine learning to predict glycosylation in antibody drugs. Alongside my studies I did long machine learning internships at startups, and research work in consulting and investing:

- **Natural language processing:** a sentiment model for medical business meetings with BERT and RoBERTa. I led a team of three interns, and the work led to a patent filing.
- **Materials informatics:** generative models that design new molecules, and a solubility prediction model.
- **Knowledge graphs:** a pipeline that turns documents into a knowledge graph, and graph neural networks for property prediction.
- **Strategy and investing:** research work at a strategy consulting firm and a venture capital firm.

I'm also studying for an M.S. in Data Science at The University of Texas at Austin, part-time online. On my own time I build AI tools that show where an answer came from, leave the important decision to a person, and report what failed next to what worked.

Languages: Japanese (JLPT N1), English (TOEFL iBT 104), Thai (native)

## Start here: [Smart Menu](https://github.com/KorbHub/Smart-Menu-APP)

[![ci](https://github.com/KorbHub/Smart-Menu-APP/actions/workflows/ci.yml/badge.svg)](https://github.com/KorbHub/Smart-Menu-APP/actions/workflows/ci.yml)

Show it a Japanese menu. It tells you what to avoid, writes a card in Japanese to ask the staff, and never says "safe".

The first version won the Best Data Application Award at the University of Tokyo and SoftBank data hackathon in 2023. In December 2026 I went back and tested it against the two people we had interviewed. It would not have helped either of them, so I rebuilt it. Rules decide; a model may only read dish names.

<a href="https://github.com/KorbHub/Smart-Menu-APP"><img src="https://raw.githubusercontent.com/KorbHub/Smart-Menu-APP/main/docs/img/demo.png" width="480" alt="Smart Menu: a menu photo on the left, dishes sorted into avoid, ask the staff and no known conflict on the right"></a>

| What I can show you | Where |
|---|---|
| Going from interviews to a smaller product, with a plan for one restaurant | [Case study](https://github.com/KorbHub/Smart-Menu-APP/blob/main/docs/case-study.md) |
| Evals that can block a release: on menus held back from building, 0 of 494 checks wrongly cleared a dish (105 if "unknown" counted as fine), but only 8% of the dishes it could have cleared were | [Eval log](https://github.com/KorbHub/Smart-Menu-APP/blob/main/docs/eval-log.md) |
| Safety: attacks printed on a menu, and a model that lies on purpose | [Safety notes](https://github.com/KorbHub/Smart-Menu-APP/blob/main/docs/safety.md), [tests](https://github.com/KorbHub/Smart-Menu-APP/blob/main/tests/test_red_team.py) |
| Trade-offs, and what each one costs | [Decisions](https://github.com/KorbHub/Smart-Menu-APP/blob/main/docs/decisions.md) |

It runs offline today. No live model has been scored on it yet, and the food data still needs an expert's check.

## In development (private for now)

**Hikitsugi (引継ぎ)**, since October 2026. Turns a small-business owner's files into a handover dossier where every number and every step opens the page, photo or video moment it came from. On a blind fictional company it got 49 of 50 account figures, 13 of 13 contract terms and 9 of 11 video steps right, and 0 of 20 hidden prompt-injection attacks succeeded. All data is synthetic, and no language model is connected yet.

**Afterpage Scene Lab**, since December 2026. Turns a web-novel chapter into a storyboard the writer approves shot by shot. Schema-validated Claude outputs, consent enforced on the server, 197 backend tests.

## Skills

- **AI engineering:** Claude API, typed outputs, prompt versioning, LLM gateway, LLM-as-judge, MCP, evals, red-teaming
- **Backend and integration:** Python, FastAPI, PostgreSQL, Docker, REST APIs, GitHub Actions
- **Automation:** UiPath, Power Automate, Microsoft Copilot Studio, agentic automation, SAP
- **Machine learning:** NLP, LLMs, OCR, graph neural networks, generative models, classical ML and predictive modeling, cheminformatics
- **Programming:** Python, SQL, TypeScript, R, VBA, C++
- **Delivery:** requirements with business users, rollout, user training, working with IT and vendors

## Awards

- Best Data Application Award, University of Tokyo × SoftBank Data Hackathon (2023), for the first Smart Menu
- Excellent Student Award, 91st Annual Meeting of the Society of Chemical Engineers, Japan (March 2026)
- 4th place, AI Entrepreneurship Program, Matsuo Lab × PwC Japan (2025)

## Earlier work

Notebooks from my student years, when I worked on machine learning for chemistry and biology.

- [Life cycle impact from molecular structure](https://github.com/KorbHub/Lifecycle-Prediction-UsingMachine-learning-)
- [Bioisostere prediction with deep learning](https://github.com/KorbHub/Bioisostere-prediction-using-deep-learning)
- [Single-cell and spatial biology analysis](https://github.com/KorbHub/Single-cell-analysis-)

Say hello: superkorb2559@gmail.com
