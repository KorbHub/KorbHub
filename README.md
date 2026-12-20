# Korbboon Sathirakul

Hi, I'm Korbboon, an engineer in Tokyo. I started in chemical engineering and data science, and I now build AI tools that drive real business impact in a global company.

At work I build various automation at a pharmaceutical company with various business stakeholders.

Before that I studied chemical system engineering at the University of Tokyo (M.Eng., 2026). My research combined kinetic models and machine learning to predict glycosylation in antibody drugs. Alongside my studies I did long machine learning internships at startups, and research work in consulting and investing:

- **Natural language processing:** a sentiment model for medical business meetings with BERT and RoBERTa. With team of three interns, and the work led to a patent filing.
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

## In development

Both repositories are private while I finish them, so there are no links yet.

### Hikitsugi (引継ぎ): handover dossiers for small-business succession, since Oct 2026

Half of Japan's small companies have no successor. When one is sold, the buyer gets a sales document they cannot check, and how the work is actually done walks out with the owner. Hikitsugi turns an owner's files — scans, spreadsheets, video of the work itself — into a dossier where every number and every step opens the page, photo or video moment it came from.

- A model may suggest a fact. Code checks the quote against the source, a reviewer approves it, and the deal stage decides who may see it
- Every model call goes through one gateway with budgets, per-user limits, retry and vendor fallback: 1,000 of 1,000 requests answered in a load test against a vendor failing a fifth of calls
- Twenty prompt-injection attacks hidden in the files: 0 succeed against this design, 20 of 20 against one that trusts the model
- Scored on a company written and held back until after the last round of fixes: 49 of 50 account figures, 13 of 13 contract terms, 9 of 11 steps named right from video

All the data is synthetic, and no language model is connected yet: the default "model" is a set of offline rules, which is why naming a step by its purpose is still the weakest part.

### Afterpage Scene Lab: a web novel to a storyboard, since Dec 2026

A writer pastes a chapter. Scene Lab picks out the strongest moments, drafts the facts that must not change, proposes a storyboard, and checks every shot against those facts. The writer approves each shot, in Thai, English or Japanese.

- Nothing is generated for a shot unless the writer approved that exact version. Change one fact and only the shots that depend on it reopen
- Every model call returns schema-validated output with one repair attempt, versioned prompts, recorded answers that replay without spending, and a cost ledger
- The server refuses any model call without a consent record; 197 backend tests, 56 page checks and 75 pipeline checks run in CI

The image and video pipeline has only been run dry so far.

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

Projects from my undergraduate years, on machine learning for chemistry and biology. Each one now has a README that says what the data was, what the method was, and where the limits are.

- [**Life cycle impact from molecular structure**](https://github.com/KorbHub/Lifecycle-Prediction-UsingMachine-learning-) — a full life cycle assessment takes weeks per compound, so a chemist choosing a solvent rarely has one. Molecular descriptors, PCA, and three model families compared.
- [**Bioisostere prediction with deep learning**](https://github.com/KorbHub/Bioisostere-prediction-using-deep-learning) — which chemical groups can stand in for each other in a drug molecule. RDKit descriptors and a multi-label network trained on known replacements from ChEMBL.
- [**Single-cell and spatial analysis**](https://github.com/KorbHub/Single-cell-analysis-) — finding cell populations and mapping them back onto the tissue they came from. Scanpy on a 10x Visium sample, and a PyTorch autoencoder on CITE-seq cells.

Say hello: superkorb2559@gmail.com
