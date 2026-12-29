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

## Private projects (anonymized)

A high-level index of the 21 private repositories in this account, listed under pseudonyms to keep confidential details private:

- **Project Subsurface Flow**: A differentiable physics-based subsurface simulation engine in Python with sparse automatic differentiation and adjoint gradients.
- **Project Synthetic Atlas**: An active synthetic earth-model and simulated geophysical dataset library designed for training, testing, and benchmarking subsurface methods.
- **Project Synthetic Atlas (Archive)**: An earlier specification and prototype snapshot for the synthetic geophysical dataset library.
- **Project Nested Cut**: An active local-first 2D CAD drawing analyzer and deterministic sheet-nesting quoting engine.
- **Project Nested Cut (Archive)**: An earlier prototype snapshot for the 2D CAD quoting and sheet-nesting tool.
- **Project Record Engine**: An active automated document-processing pipeline and web stack for structured public-records research.
- **Project Record Engine (Archive)**: An earlier specification and backend test-suite snapshot for the structured public-records research pipeline.
- **Project Exam Lab**: An active single-engine practice exam simulator supporting modular, blueprint-driven study packs.
- **Project Exam Lab (Archive)**: An earlier specification and generator snapshot for the modular practice exam simulator.
- **Project Tract Desk**: A full-stack TypeScript and Python operating platform combining data-matching pipelines, pricing feeds, and automated fulfillment.
- **Project Pipeline Exchange**: A product architecture and validation plan for a marketplace of auditable AI pipelines with verifiable compute-cost receipts.
- **Project Exchange Landing**: A lightweight static landing page for exploring interest in the auditable AI pipeline marketplace concept.
- **Project Audit Library**: A structured protocol and generated library of evidence-based commercial website audit reports produced via an automated workflow.
- **Project Audit Storefront**: A zero-dependency static storefront generator serving the commercial audit report catalog.
- **Project Flat Auction**: A concept specification and founder build plan for a streamlined, flat-fee online auction platform.
- **Project Weather Paper**: A read-only Python paper-trading bot that tests weather-linked prediction market strategies without placing real orders.
- **Project Media Local**: A design-stage, self-hosted local pipeline for turning long-form recordings into captioned clips and written summaries.
- **Project Narrative Pitch**: A narrative-driven sports game project combining story documentation, art assets, and an interactive engine prototype.
- **Project Local Audio**: An offline Python tool that converts non-English rich-text documents into spoken audiobooks using local neural TTS models.
- **Project Agent Router**: A multi-agent coding orchestration setup that routes tasks to specialized sub-agents with reusable workflow skills across IDE assistants.
- **Project Billing Sheet**: A small internal Python utility for generating formatted client invoices and proposals from spreadsheet inputs.

## Earlier work

- **[Geoscience](https://github.com/mminaei/Geoscience)**: oil and gas software I developed in industry, including SEG-Y and LAS readers, seismic plotting and processing, rock mechanics and petrophysical evaluation. Mostly Delphi, some C#.
- **[Data-Science](https://github.com/mminaei/Data-Science)**: machine learning and decline curve analysis for well data, including Niobrara formation depth prediction from very limited data at NeuDax.

Older learning projects (Udacity Android coursework from 2018 and university work from 2010) are archived, still readable if you want them.
