---
title: "Hello Claude AI"
description: "Introdução desenvolvimento de IA com Python e Claude"
tags: [ia, claude, python]
draft: false
---

Iniciando meus estudos sobre Inteligência Artificial (IA para os íntimos), busquei começar do começo, mas com um viés de programador. Usar no chat ajuda bastante algumas dúvidas pontuais, mas queria aprofundar nas possibilidades da IA, como por exemplo, usar agentes, desenvolver skills etc.

Nesse post inicial, vou trazer o básico para conseguir uma resposta da API da IA, que nesse caso será a fornecida pela Anthropic, o Claude.

## Antes de tudo

Vamos garantir que todas as ferramentas essenciais para executar o código esteja instalado. 

### Python e libs

Estarei utilizando o [uv](https://docs.astral.sh/uv/) para facilitar o processo, pois ele já criar o ambiente virtual e instalar as dependências e versão do Python adequada  (esses comandos servem para Linux e macOS). Crie um diretório para servir como base para os códigos (no exemplo estou usando o diretório `estudos-ia`).

```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
cd ~/estudos-ia
uv init --python 3.12
uv add anthropic claude-agent-sdk "mcp[cli]" chromadb rank-bm25 pypdf pydantic python-dotenv pytest
```

### Anthropic API Key

Precisamos de uma API key para poder fazer as requisições à API da Anthropic. Vá até a [plataforma](https://platform.claude.com), vá em `Chaves -> Chaves de API`. Crie a chave, coloque o prazo de expiração que desejar. Guarde a chave e coloque em um arquivo chamado `.env` dentro da raiz do diretório criado para conter os códigos (o mesmo utilizado para rodar o `uv`). Lembrando que precisa ter crédito na API para poder utilizá-la.

> [!WARNING] 
> Nunca faça commit do `.env`!

```{file=".env"}
ANTHROPIC_API_KEY=sk-ant-...
```

## Sigamos

O código a seguir vai servir para dois propósitos, inclusive o principal deste post. Primeiro, ele serve para testar se Python, libs e chave de API foram instalados e armazenados devidamente. Segundo, ele é justamente o `Hello World!` da nossa saga.

Não se preocupe que passarei linha a linha explicando o que cada uma faz.

```python{linenos=table,file="hello.py"}
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic() 

resp = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=200,
    messages=[{"role": "user", "content": "Explique o que é uma ISR em uma frase."}],
)

print(resp.content[0].text)
print(resp.usage)
```

Para esse simples código, estamos utilizando a lib `dotenv` e a lib `anthropic`. A primeira vai fazer a devida leitura do arquivo `.env` da raiz, fornecendo ao restante do código todo o seu conteúdo sem deixar nada explícito. A segunda vai autenticar com a API da Anthropic, devolvendo o client.

Na linha `7`, estamos fazendo a requisição a API da IA. Nela, definimos o modelo que queremos utilizar (nesse caso, `claude-sonnet-5-5`). É importante escolher bem o modelo para não gastar tokens desnecessariamente. 

> [!INFO] Mas o que são **Tokens**?
> Os **Tokens** são nada mais que pedaços de palavras. Uma LLM (Large Language Model) recebe um texto como entrada, e a partir dele infere o próximo token em um ciclo, até decidir parar.
>
> Outros aspectos importantes para se ter em mente:
> - **Janela de Contexto**: Limite de tokens que a LLM processa em uma requisição, que inclui prompt de sistema, definições de ferramentas, histórico e a resposta a ser gerada. Passando do limite, a requisição é rejeitada. Aplicações como o Claude Code buscam gerenciar isso, com compactação ou descarte dos dados, por exemplo.
> - **Sem estado**: A API não guarda nada entre chamadas. O contexto é mantido pelo fato de sempre ser enviado a cada requisição, aumentando cada vez mais o consumo de tokens.
> - **Não determinismo**: O modelo sorteia os tokens mais prováveis, e por isso, respostas podem ser diferentes para uma mesma pergunta. Por isso, o ideal é validar as respostas geradas.

Voltando ao código de exemplo, o `max_tokens` define o máximo de tokens da resposta. Se passar do valor informado, a resposta é cortada. O `messages` é o histórico das mensagens, e cada elemento dele representa uma estrutura que contém `role` e `content`.

O `role` pode ser `user` ou `assistant`, começando sempre pelo `user`. O primeiro representa o usuário, e o segundo a IA. Para que consiga alimentar o seu histórico de mensagens, as respostas fornecidas pela IA devem ser armazenadas com role `assistant`. O `content` é o prompt ou a resposta.

Por fim, nas linhas `13` e `14` mostramos na tela a resposta fornecida e o uso de tokens para realizar a requisição. Existem outros cenários que podemos verificar na resposta, como o motivo da parada, servindo também para depurar possíveis problemas.

Se conseguir executar o código e obter a resposta e o consumo, sinal que tudo foi feito corretamente.

## Considerações finais

A IA trouxe um mundo de coisas para se explorar, então vale começar do começo para ter uma base mais sólida no futuro. Poder usar a IA para auxiliar nos seus sistemas, obter uma maior eficiência. Continuarei os estudos e atualizando aqui a saga.

Xau!
