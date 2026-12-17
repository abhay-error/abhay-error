# Abhay Varun S

M.Sc., University of Liverpool. B.E. in AI & ML, University of Mysore. I build things I wanted to exist: a video clipper that runs fully offline, a coding tutor that won't hand over answers, and datasets for languages that don't have many. I've published three papers on grading coffee beans with computer vision.

[LinkedIn](https://www.linkedin.com/in/abhayvaruns/) · [ORCID](https://orcid.org/0009-0003-1299-724X) · [Papers](https://github.com/abhay-error/publications)

## What I've built

**[hookcut](https://github.com/abhay-error/hookcut)** finds the best moments in a long video and cuts them into vertical Shorts with captions. A local LLM scores each clip, so footage never leaves your machine. Works with 29 open models (Qwen, Gemma, Llama, DeepSeek and others), has no subscription or watermark, and runs on Mac, Windows and Linux.

**[LogicBuilder](https://github.com/abhay-error/LogicBuilder)** teaches programming logic by letting you watch code run step by step and predict the next value before it happens. It has 12 lessons, six exercise types, practice problems in 7 languages and a tutor that gives hints instead of solutions. No install, no account, no dependencies: `python3 server.py` and it opens in the browser.

**[KAHS](https://github.com/abhay-error/KAHS-Kannada-Audio-Hate-Speech)** is a Kannada audio dataset for hate speech detection: 118 clips (1.82 hours) from public reels, cut into 300 labelled segments, with classical-ML and transformer baselines. Hate segments turned out to be much shorter than neutral ones (median 2.3 s vs 20.5 s), so the repo documents that shortcut instead of hiding it.

**[Kannada multimodal hate speech](https://github.com/abhay-error/Multimodal-Hate-Speech-Detection-for-Kannada-Content-Moderation)** fuses XLS-R audio features with Whisper transcripts read by MuRIL, using bidirectional cross-modal attention.

**[Automatic_Cofee_Grade_analyzer](https://github.com/abhay-error/Automatic_Cofee_Grade_analyzer)** is a local website that grades green coffee beans A to D from a photo, one bean or a whole tray. It uses a fine-tuned BEiT transformer that scores 98.5% on 582 held-out beans. I compared five open-weight transformers first, and the README covers a lighting shortcut in the dataset that I had to remove. It runs with one command or on a free Hugging Face Space.

**[sales_forecast](https://github.com/abhay-error/sales_forecast)** runs the full ARIMA workflow on order data (ADF tests, AIC search, holdout evaluation) with a Streamlit dashboard. **[Hospital-AI-Agent](https://github.com/abhay-error/Hospital-AI-Agent)** is a multi-agent Streamlit app for hospital search and appointment booking. **[Weather-Predictor](https://github.com/abhay-error/Weather-Predictor)** is linear regression and gradient descent in plain NumPy.

## Research

All three papers are about grading green coffee beans from Coorg, India.

- **CoffeeBeanSeg**, ICCIDS 2026 (IEEE). A dataset of 3,877 images, 2,284 of them with polygon masks, plus a YOLOv11 baseline. [Paper](https://ieeexplore.ieee.org/document/11407544/authors#authors)
- **Chromato-Textural Profiling for Unroasted Robusta Coffee Bean Grading**, ComSIA 2026 (Springer). A 48-feature colour and texture vector, Chaos Game Optimization to pick 30 of them, and XGBoost on top: 93.61% test accuracy. [Paper](https://doi.org/10.1007/978-3-032-30960-0_6)
- **Low-Shot and Few-Shot Learning for Automated Coffee Bean Grading**, ComSIA 2026 (Springer). Seven CNNs and transformers compared with 10 to 200 examples per class. [Paper](https://doi.org/10.1007/978-3-032-31170-2_32)

## Tools I use

Python, NumPy, pandas, scikit-learn, XGBoost, statsmodels, OpenCV, YOLOv11, Hugging Face transformers, Whisper, ChromaDB, Ollama, Streamlit, FastAPI, Plotly, Label Studio, Git. I also use Claude and Claude Code day to day, mostly for building and debugging.

Open an issue on any repo if something breaks. I read them.
