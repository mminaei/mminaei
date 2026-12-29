# Mohsen Minaei

Senior Software Engineer focused on AI backend and ML platform work.

I build generative AI systems for subsurface geological modeling in Python, working with asyncio, multiprocessing, pandas, NumPy and SciPy, and multi-agent LLM systems built with LangChain and LangGraph. Before that, I was an exploration manager and chief geo-data scientist in oil and gas, which is where the older geoscience code in this account comes from.

Most of my professional work is confidential, so the public projects here are where I show how I build.

## ML platform projects

Each one is a small, measured rebuild of a real platform question, with pinned environments, frozen evaluation and the results checked into the repo.

- **[pavedpath-serving](https://github.com/mminaei/pavedpath-serving)**: an LLM serving platform on vLLM behind an OpenAI-compatible API, with NVIDIA Triton evaluated as a hosting layer, version-pinned container builds, automated canary rollback and QLoRA adapters. Benchmarked against plain Hugging Face Transformers on identical Llama 3.1 8B AWQ weights: about 3.3x faster single-stream and 4.5x faster batched generation, plus embeddings, scoring and structured output.
- **[reco-foundation](https://github.com/mminaei/reco-foundation)**: a 20.8M-parameter Transformer recommendation foundation model trained on MovieLens 25M and evaluated on the full 59K-item catalog. Compares three ways to put a foundation model into production (frozen embeddings, frozen model in the serving graph, fine-tuned model served directly) on accuracy and latency, with a scaling study on catalog and training-data size.
- **[swarm-bench](https://github.com/mminaei/swarm-bench)**: a matched-budget benchmark of single-agent versus multi-agent LLM systems on coupled engineering diagnosis and optimization tasks, with strict token and dollar accounting, pre-registered seeds and honest verdicts, including when the single agent wins.

## Tools

- **[My1040NR](https://github.com/mminaei/my1040nr)**: free, open source tax preparation for international students (Forms 8843 and 1040-NR, plus California, New York, Massachusetts and Illinois returns). Everything runs in the browser on the user's device: documents are never sent to a server and never stored. No accounts, always free.
- **[congress-stock-tracker](https://github.com/mminaei/congress-stock-tracker)**: tracks the stock and options trades that members of Congress disclose under the STOCK Act, from the terminal or a Telegram bot. Pure Python standard library, no API key.

## Small builds by AI agents

Experiments in what a coding agent can ship end to end on a tight brief:

- [Emberfall](https://github.com/mminaei/makefun-survival-game), a survival game; [Sunpatch Garden](https://github.com/mminaei/makefun-gardening-game), a gardening game; [Tidebound](https://github.com/mminaei/makefun-arcade-game), an arcade game.
- [A checkers engine in 3,800 bytes of Python](https://github.com/mminaei/makefun-tiny-checkers) and [a spreadsheet formula evaluator under 8 KB of TypeScript](https://github.com/mminaei/makefun-tiny-spreadsheet).

## Private work

A few of the 21 private repositories in this account, under code names:

- **Project Bedrock:** a research engine for modeling what happens below ground.
- **Project Relay:** a setup for coordinating several AI coding assistants on one job.
- **Project Playbook:** a story-driven game prototype.
- **Project Atlas:** a library of generated data for testing and comparing methods.
- **Project Blueprint:** a tool that turns technical drawings into quick, reliable estimates.
- **Project Ledger:** a pipeline that turns messy documents into organized, searchable information.
- **Project Study Hall:** a flexible practice and study tool.
- **Project Groundwork:** a full-stack platform that ties data, pricing and delivery together.
- **Project Receipt:** an early concept for making AI work easier to trust and verify, with a small landing page.
- **Project Lens:** an automated way to produce and publish in-depth reviews.
- **Project Gavel:** an early plan for a simpler kind of online marketplace.
- **Project Forecast:** a sandbox for testing data-driven strategies.
- **Project Studio:** an early design for turning long recordings into shorter content.
- **Project Narrator:** an offline tool that turns documents into audio.
- **Project Paperwork:** a small helper for routine business documents.

Some of these also have archived early versions.
## Earlier work

- **[Geoscience](https://github.com/mminaei/Geoscience)**: oil and gas software I developed in industry, including SEG-Y and LAS readers, seismic plotting and processing, rock mechanics and petrophysical evaluation. Mostly Delphi, some C#.
- **[Data-Science](https://github.com/mminaei/Data-Science)**: machine learning and decline curve analysis for well data, including Niobrara formation depth prediction from very limited data at NeuDax.

Older learning projects (Udacity Android coursework from 2018 and university work from 2010) are archived, still readable if you want them.
