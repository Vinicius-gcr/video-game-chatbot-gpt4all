# Professor Nerd v2 — Chatbot de jogos com GPT4All

Chatbot sobre jogos digitais que roda local no seu computador. Responde com regras próprias para cumprimentos e perguntas simples e usa um modelo de linguagem (GPT4All) como fallback para as demais perguntas, com o contexto de uma base de conhecimento em texto.

É a segunda versão do Professor Nerd. A primeira, feita só com regras do NLTK, está em [Professor-Nerd---Chatbot-de-Jogos](https://github.com/Vinicius-gcr/Professor-Nerd---Chatbot-de-Jogos).

## Funcionalidades

- Conversa sobre gêneros de jogos (FPS, RPG, MOBA, battle royale), recomendações e comparações, usando a base `base_professor_nerd.txt` como contexto.
- Geração de texto local com o modelo Mistral 7B Instruct (quantizado Q4_K_M) via GPT4All, sem API paga.
- Respostas prontas para saudações, pedidos de ajuda e despedidas.
- Detecta inglês e espanhol por palavras-chave e traduz pergunta e resposta automaticamente.
- Modo tradução: digite `modo tradução` durante o chat para entrar, e `sair` para voltar.

## Requisitos

- Python 3.9 ou superior
- Aproximadamente 4 GB de RAM (ou mais) e cerca de 4,4 GB de espaço em disco para o modelo

## Como executar

Clone o repositório:

```bash
git clone https://github.com/Vinicius-gcr/Professor-Nerd-AI-Gaming-Chatbot-GPT4All.git
cd Professor-Nerd-AI-Gaming-Chatbot-GPT4All
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Baixe o modelo e coloque-o na pasta `models/`:

```
models/mistral-7b-instruct-v0.1.Q4_K_M.gguf
```

O script não baixa o modelo sozinho: se o arquivo não estiver no caminho acima, ele avisa e encerra.

Depois é só rodar:

```bash
python professor_nerd_v2.py
```

Durante o chat, digite `sair` para encerrar.

## Uso

```
Você: me recomenda um jogo para iniciante
Professor Nerd: ...
Você: modo tradução
Você: good morning
Para qual idioma você quer traduzir? Ex: english, es, fr, pt: english
```

## Estrutura

```
professor_nerd_v2.py         # loop do chat, respostas prontas, tradução e chamada ao GPT4All
base_professor_nerd.txt      # base de conhecimento usada como contexto
requirements.txt             # dependências
models/                      # coloque o arquivo .gguf aqui (fora do controle de versão)
```
