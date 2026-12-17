# Professor Nerd with GPT4All

Chatbot about video games that runs locally on your machine. It answers greetings and simple questions with its own rules and uses a language model through GPT4All as fallback for everything else, with context from a plain text knowledge base.

This is the second version of Professor Nerd. The first one, built only with NLTK rules, is in [video-game-chatbot-nltk](https://github.com/Vinicius-gcr/video-game-chatbot-nltk).

## Features

- Conversation about game genres (FPS, RPG, MOBA, battle royale), recommendations and comparisons, using `base_professor_nerd.txt` as context.
- Local text generation with the Mistral 7B Instruct model, Q4_K_M quantized, through GPT4All. No paid API.
- Ready answers for greetings, requests for help and goodbyes.
- Detects English and Spanish by keyword and translates the question and the answer automatically.
- Translation mode: type `modo tradução` during the chat to enter it and `sair` to go back.

## Requirements

- Python 3.9 or newer
- Around 4 GB of RAM or more and about 4.4 GB of free disk space for the model

## Running it

Clone the repository:

```bash
git clone https://github.com/Vinicius-gcr/video-game-chatbot-gpt4all.git
cd video-game-chatbot-gpt4all
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Download the model and place it in the folder `models/` with this exact name:

```
models/mistral-7b-instruct-v0.1.Q4_K_M.gguf
```

The script does not download the model. If the file is not in that path it prints a warning and stops.

Then start the chat:

```bash
python professor_nerd_v2.py
```

## Usage

The terminal interface is in Portuguese, so the commands below are the ones the program actually reads.

```
Você: me recomenda um jogo para iniciante
Professor Nerd: ...
Você: modo tradução
Você: good morning
Para qual idioma você quer traduzir? Ex: english, es, fr, pt: english
```

Type `sair` to close the chat.

## Files

```
professor_nerd_v2.py         # chat loop, ready answers, translation and the GPT4All call
base_professor_nerd.txt      # knowledge base used as context
requirements.txt             # dependencies
models/                      # place the .gguf file here, out of version control
```
