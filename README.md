# Hi, I'm Stephan

Based in Madrid. I like to understand things by building them from scratch.

## Data Analysis

| Project | Description |
| --- | --- |
| [analisis_vivienda](https://github.com/Tvorog-228/analisis_vivienda) | Complete analysis of Spanish housing prices (2007-2026) with official INE and Ministry of Housing data: price cycles, regional comparison, affordability, rent, mortgages and an event study of how the market reacts to crises and laws. Prices are 35 % above their 2007 peak, but real prices are still below it, and since 2015 they have grown +42 % against +18 % for income. Volume reacts before and more than price |
| [accidentes_madrid_2024](https://github.com/Tvorog-228/accidentes_madrid_2024) | Road accident analysis for Madrid in 2024 with over 40,000 records from the city's open data. Computes a relative risk index against the DGT driver census: young drivers show 47 % more risk than average, and night-time risk per vehicle is 5 times higher than at rush hour |
| [emt-madrid](https://github.com/Tvorog-228/emt-madrid) | Bus route planner for Madrid. Builds a directed graph of about 3,000 EMT stops from the official open data API and finds routes with A* search, with a transfer penalty and walking links of up to 500 m. Address search with Nominatim, interactive Folium maps and a Flask web app with real-time arrivals |

## Deep Learning from Scratch

| Project | Description |
| --- | --- |
| [dl_framework](https://github.com/Tvorog-228/dl_framework) | Deep learning framework built with NumPy only. Autograd engine, Linear, Sequential, RNN and LSTM layers, activations and an SGD optimizer. Examples: a character-level RNN that generates text in the style of Shakespeare and a classifier for pneumonia in chest X-rays |
| [Deep_Learning_From_0](https://github.com/Tvorog-228/Deep_Learning_From_0) | Step-by-step guide to building neural networks with NumPy: backpropagation, word embeddings, RNNs with backpropagation through time and question answering on the bAbI dataset |

## Reinforcement Learning, Genetic Algorithms and Simulation

| Project | Description |
| --- | --- |
| [snake_with_q_learning](https://github.com/Tvorog-228/snake_with_q_learning) | Snake agent trained with tabular Q-Learning, with an 11-bit state and epsilon-greedy exploration, and a PyGame interface |
| [flappy_learning_lab](https://github.com/Tvorog-228/flappy_learning_lab) | Learning experiments with Flappy Bird |
| [Neuro-Genetic-BTC-Trader](https://github.com/Tvorog-228/Neuro-Genetic-BTC-Trader) | Population of trading agents whose neural networks (NumPy) evolve with a genetic algorithm on historical Bitcoin data. Progressive fees, a Sharpe-style fitness and randomized scenarios. Educational, not financial advice |
| [photo_generator_AG](https://github.com/Tvorog-228/photo_generator_AG) | Image reconstruction with semi-transparent triangles and a genetic algorithm. Progressive resolution, edge-weighted error and error-guided mutation. Tests the limits of GAs: good results need more than 50,000 generations |
| [worm](https://github.com/Tvorog-228/worm) | Worm survival simulation evolved with genetic programming and a context-free grammar. Behaviors are syntax trees with anti-bloating controls and a real-time visual interface |

## NLP and AI Assistants

| Project | Description |
| --- | --- |
| [mi_tutor](https://github.com/Tvorog-228/mi_tutor) | Free AI language coach for English and Spanish that runs entirely in the browser. Voice chat, flashcards with AI-generated definitions, a reading library and scenario modes such as job interview or travel. Groq with Llama 3.3 and the Web Speech API, no backend |
| [prospe_ia](https://github.com/Tvorog-228/prospe_ia) | Minimal AI assistant for a real business, with no GPU, no vector database and no RAG. A FastAPI backend lets a Groq model query the menu, availability and bookings through tools on SQLite and JSON |
| [tg_bot](https://github.com/Tvorog-228/tg_bot) | Telegram bot with an AI agent using Gemma-3-12b and conversation memory |
| [ai_vs_human_NLP](https://github.com/Tvorog-228/ai_vs_human_NLP) | Tells AI-generated text from human text with 97 % accuracy, using writing-style features and source domain, and three models that reach the same result |
| [IMD_NLP](https://github.com/Tvorog-228/IMD_NLP) | Sentiment analysis of 50,000 IMDb reviews with TF-IDF trigrams and grid search. The best model, a voting ensemble of LinearSVC and logistic regression, reaches 90.5 % accuracy |

## Books

| Project | Description |
| --- | --- |
| [books_rec](https://github.com/Tvorog-228/books_rec) | Non-fiction book recommender with TF-IDF and K-nearest neighbors on cosine similarity, designed for low RAM, over a dataset of 4,100+ books |
| [goodreads_bot](https://github.com/Tvorog-228/goodreads_bot) | Two-bot pipeline that builds non-fiction datasets: one scrapes title, author and URL from Goodreads and the other adds synopsis and genre from the Google Books API |
| [pdf_to_epub](https://github.com/Tvorog-228/pdf_to_epub) | AI-Reflow: converter from PDF to reflowable EPUB. Uses computer vision and LLMs to analyze columns, headers and tables and rebuild them for e-readers |
| [words_from_epub](https://github.com/Tvorog-228/words_from_epub) | Extracts the unique vocabulary of EPUB books into JSON; processes two large books in about a second |

## Tools

| Project | Description |
| --- | --- |
| [mi-dia](https://github.com/Tvorog-228/mi-dia) | Terminal task manager for Linux synced with iPhone. Everything is plain-text files, with views for today, tasks, projects, calendar and stats. Built in Go with Bubble Tea |
