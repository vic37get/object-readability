# Legibilidade de Objetos de Licitação

Pipeline para classificar a legibilidade da seção "objeto" de editais de licitação. O modelo atribui uma das categorias baixa, média ou alta, conforme a completude e a facilidade de entendimento do texto, e fornece uma justificativa para a classificação.

## Tecnologias

- Python
- Flask, para a API
- LangChain, para o processamento de linguagem natural
- Google Gemini API, para a geração das respostas
- Docker, para a conteinerização

## Como executar

Clone o repositório:

```bash
git clone https://github.com/vic37get/object-readability.git
cd object-readability
```

Crie um arquivo `.env` na raiz do projeto com a sua chave de API do Google:

```
GOOGLE_API_KEY=sua_chave_aqui
```

Construa e execute o container:

```bash
docker build -t object-readability .
docker run -d --env-file=.env --restart always -p 5002:5002 --name object-readability object-readability
```

A API fica disponível na porta 5002.

## Autor

Victor Ribeiro da Silva. Contato pelo [LinkedIn](https://www.linkedin.com/in/victor-ribeiro-silvaa) e pelo [Hugging Face](https://huggingface.co/vic35get).
