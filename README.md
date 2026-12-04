# Assistente inteligente de artigos científicos

Projeto prático da disciplina **Processamento de Linguagem Natural** (UFABC, 2026.Q3), do Prof. Alexandre Donizeti Alves.

O projeto é uma assistente, em um notebook do Google Colab, que ajuda a pesquisar e a entender artigos científicos. Ela busca artigos na API do arXiv e lê o texto completo do artigo escolhido. Depois, usa o Gemini, por meio do LangChain, para resumir o artigo em português, responder a perguntas sobre ele e sugerir artigos relacionados. No fim do notebook, essas etapas viram ferramentas de um agente do LangChain: a pessoa conversa com a assistente em linguagem natural, e ela escolhe a ferramenta de cada pedido.

**Equipe:** Paulo Henrique Machado Bezerra e Stephania Rodrigues dos Santos Ferreira.

## Por que este projeto

Pesquisar um tema exige ler muitos artigos científicos, quase sempre em inglês, longos e cheios de termos técnicos. É preciso encontrar os artigos certos, entender cada um e voltar ao texto para tirar dúvidas. O resumo escrito pelos autores (o *abstract*) ajuda a decidir o que ler, mas é curto e não substitui a leitura do texto completo.

A assistente acompanha esse caminho em quatro passos:

1. **Encontrar:** busca artigos sobre um tema na API do arXiv e lista os mais relevantes.
2. **Entender:** lê o texto completo do artigo escolhido e gera um resumo de leitura em português, organizado em tópicos.
3. **Tirar dúvidas:** responde a perguntas sobre o artigo com base no próprio texto e indica as páginas consultadas.
4. **Continuar a pesquisa:** sugere, entre os resultados da busca, os artigos mais parecidos com o que foi lido.

Os quatro passos estão prontos. As seções 2 a 6 do notebook constroem os passos um de cada vez, e a seção 7 junta todos numa conversa com a assistente, que também funciona com outros artigos do arXiv. Os resultados da última execução estão em [Resultados](#resultados).

## Técnicas de PLN

| Técnica | Passo | O que faz no projeto |
|---|---|---|
| Sumarização de textos | Entender | Gera um resumo de leitura do artigo em português, organizado em tópicos, com os métodos *Stuff*, *Map-Reduce* e *Refine*, e avalia o resumo em relação ao resumo dos autores. |
| Sistemas de perguntas e respostas (RAG) | Tirar dúvidas | Recupera os trechos do artigo mais ligados à pergunta e responde com base neles, indicando as páginas. |
| Similaridade de textos | Continuar a pesquisa | Compara o artigo escolhido com os outros resultados da busca e sugere os mais parecidos. |

Na seção 7, as três técnicas viram ferramentas de um agente do LangChain, que escolhe qual delas usar em cada pedido da conversa.

## Tecnologias

- **LangChain** (obrigatório):
  - `langchain`, para o agente da seção 7: a função `create_agent`, as ferramentas (`@tool`) e o *middleware*;
  - `langgraph`, instalado junto com o `langchain`, para a memória da conversa (`InMemorySaver`);
  - `langchain-core`, para os prompts, as cadeias, a saída estruturada, o banco vetorial em memória e o contador de consumo;
  - `langchain-classic`, para o `load_summarize_chain` do *Refine*;
  - `langchain-text-splitters`, para a divisão do texto em trechos.
- **LLM:** Gemini 3.5 Flash-Lite (`gemini-3.5-flash-lite`), do Google, pelo pacote `langchain-google-genai`. Para os *embeddings*, usamos o `gemini-embedding-001`, do mesmo pacote.
- **API:** API do arXiv, para buscar os artigos (respostas em Atom XML) e baixar o PDF.
- **Leitura e dados:** `requests`, `BeautifulSoup`, `pypdf`, `pandas` e `numpy`.
- **Ambiente:** Google Colab, com Python 3.13.

## Arquitetura

A assistente é o próprio notebook. Cada módulo é uma seção, e os módulos passam dados uns aos outros dentro da sessão do Colab, sem servidor nem banco de dados próprio. O LangChain organiza todas as chamadas ao Gemini, e o arXiv é acessado diretamente. Na seção 7, um agente do LangChain recebe os pedidos da pessoa e usa as etapas das seções 4, 5 e 6 como ferramentas.

```mermaid
flowchart TB
    pessoa(["Pessoa usuária"])

    subgraph assistente["Assistente no Google Colab"]
        busca["Busca de artigos<br/>seção 2"]
        leitura["Leitura do artigo<br/>seção 3"]
        resumo["Resumo de leitura<br/>seção 4"]
        perguntas["Perguntas e respostas<br/>seção 5"]
        relacionados["Artigos relacionados<br/>seção 6"]
        agente["Agente com ferramentas<br/>seção 7<br/>memória da conversa"]
        langchain["LangChain<br/>prompts, cadeias e saída estruturada<br/>divisão em trechos e recuperação<br/>contador de consumo"]
        indice[("Banco vetorial<br/>trechos do artigo")]
    end

    subgraph servicos["Serviços externos"]
        arxiv["API do arXiv<br/>busca e PDF"]
        llm["API do Gemini<br/>gemini-3.5-flash-lite"]
        emb["API do Gemini<br/>modelo de embeddings"]
    end

    pessoa -->|tema| busca
    busca -->|artigo escolhido| leitura
    leitura -->|texto do artigo| resumo
    busca --> arxiv
    leitura --> arxiv
    resumo --> langchain
    langchain --> llm

    pessoa -->|pergunta| perguntas
    leitura -->|páginas| perguntas
    busca -->|resultados da busca| relacionados
    perguntas --> indice
    perguntas --> langchain
    relacionados --> langchain
    langchain --> emb

    pessoa -->|pedidos em linguagem natural| agente
    agente -->|sumarizar| resumo
    agente -->|responder_pergunta| perguntas
    agente -->|sugerir_artigos| relacionados
    agente -->|outros artigos| arxiv
    agente --> langchain
```

**Módulos da assistente**

| Módulo | Seção | Recebe | Entrega | Usa |
|---|---|---|---|---|
| Busca de artigos | 2 | Tema de interesse | Os artigos mais relevantes, com título, autores, resumo e link do PDF | API do arXiv, `requests`, `BeautifulSoup` e `pandas` |
| Leitura do artigo | 3 | Artigo escolhido | O texto completo do artigo, página por página | PDF do arXiv, `pypdf` e `Document` do LangChain |
| Resumo de leitura | 4 | Texto do artigo e resumo dos autores | Resumo de leitura em tópicos, feito só com o corpo do artigo, e a avaliação dele em relação ao resumo dos autores | LangChain e Gemini |
| Perguntas e respostas | 5 | Pergunta e páginas do artigo | Resposta com base nos trechos recuperados, com as páginas consultadas, e a avaliação das respostas com um gabarito de seis perguntas | LangChain, embeddings do Gemini, `InMemoryVectorStore` e Gemini |
| Artigos relacionados | 6 | Artigo escolhido e resultados da busca | As três sugestões de leitura mais parecidas com o artigo escolhido, com link, nota e justificativa | Embeddings do Gemini, similaridade de cosseno e Gemini, para a nota e a justificativa |
| Conversa com a assistente | 7 | Pedidos em linguagem natural sobre um artigo do arXiv, indicado pelo identificador | A resposta de cada pedido e a ferramenta usada, com os argumentos que a assistente preencheu | Agente do LangChain (`create_agent`), as etapas das seções 4, 5 e 6 como ferramentas, memória da conversa e Gemini |

**Recursos de apoio**

- **Chave da API:** fica nos *Secrets* do Colab e nunca aparece no código.
- **Contador de consumo:** mostra, no fim de cada seção, quantas chamadas ao modelo de linguagem ela fez e quantos *tokens* gastou. Os pedidos ao modelo de *embeddings* são informados à parte.
- **Novas tentativas:** quando a API do Gemini está sobrecarregada ou no limite de uso, a chamada ao modelo de linguagem é repetida automaticamente, com esperas cada vez maiores. Os pedidos de *embeddings* não são repetidos; se falharem, basta rodar a célula de novo. Na seção 7, um *middleware* também repete a chamada, até três vezes, quando o Gemini devolve uma resposta vazia.
- **Regras do arXiv:** o notebook espera 3 segundos antes de cada requisição ao arXiv.

## Fluxo do processo

```mermaid
flowchart TD
    subgraph encontrar["Passo 1: encontrar"]
        tema(["Tema de interesse"]) --> busca["Busca na API do arXiv"]
        busca --> lista["Artigos mais relevantes<br/>título, autores, resumo e PDF"]
        lista --> escolha["Escolha de um artigo"]
    end

    subgraph entender["Passo 2: entender"]
        leitura["Leitura do texto completo<br/>PDF extraído com pypdf"]
        resumo["Resumo de leitura em português<br/>Stuff, Map-Reduce e Refine"]
        avaliacao["Avaliação do resumo<br/>em relação ao resumo dos autores"]
        leitura --> resumo
        resumo --> avaliacao
    end

    subgraph duvidas["Passo 3: tirar dúvidas"]
        trechos["Trechos do artigo com o número da página<br/>embeddings e banco vetorial"]
        pergunta(["Pergunta sobre o artigo"]) --> trechos
        trechos --> resposta["Resposta com base no texto<br/>e as páginas consultadas"]
    end

    subgraph continuar["Passo 4: continuar a pesquisa"]
        similares["Artigos relacionados<br/>entre os resultados da busca"]
    end

    subgraph conversa["Seção 7: a assistente em conversa"]
        pedido(["Pedido em linguagem natural"]) --> agente["Agente escolhe a ferramenta<br/>e preenche os argumentos"]
        agente --> respostaAgente["Resposta para a pessoa<br/>com a ferramenta usada"]
    end

    escolha --> leitura
    leitura --> trechos
    escolha --> similares
    lista --> similares
    agente -.->|sumarizar| resumo
    agente -.->|responder_pergunta| trechos
    agente -.->|sugerir_artigos| similares
```

## Resultados

Resultados com o artigo *Automated Literature Review Using NLP Techniques and LLM-Based Retrieval-Augmented Generation* (arXiv 2411.18583), nas seções 4 a 6:

- **Resumo de leitura:** os três métodos receberam cobertura 5 de 5 em relação ao resumo dos autores, sem nenhuma afirmação sem apoio no artigo. Os três trazem informações que o *abstract* não traz, como o ROUGE-L do T5 (0,204).
- **Perguntas e respostas:** 6 respostas corretas em 6. Nas quatro perguntas com resposta no artigo, a página certa foi recuperada e citada; nas duas sem resposta, a assistente disse que não encontrou a informação.
- **Artigos relacionados:** a primeira sugestão foi a mesma pelas duas medidas, uma revisão sobre a arquitetura de sistemas RAG. Na ordenação dos nove candidatos, a concordância foi moderada (Spearman de 0,55): o Gemini deu nota 2 para quase todos, por tratarem do mesmo assunto, e as similaridades de cosseno ficaram próximas entre si.

**Conversa com a assistente (seção 7):** com um artigo que não passou pelas seções anteriores, o *Context Awareness Gate For Retrieval Augmented Generation* (arXiv 2411.16133), a assistente atendeu aos quatro pedidos de uma mesma conversa e escolheu a ferramenta esperada em cada um. Ela resumiu o artigo, respondeu a duas perguntas citando as páginas (o conjunto CRSB tem 17 tópicos e 5.100 pares de pergunta e resposta [p. 3]; a *answer relevancy* do CAG foi de 0,709, contra 0,613 do Adaptive-RAG [p. 4]) e sugeriu três leituras. Só o primeiro pedido informou o artigo; nos outros, ela usou a memória da conversa.

## Como executar

1. Abra o notebook em **Arquivo > Abrir notebook > GitHub**: inclua os repositórios privados e escolha `paulobezerra-uf/pln-assistente-artigos` e o arquivo `projeto_pln.ipynb`.
2. Guarde uma chave da API do Gemini, criada no Google AI Studio, nos *Secrets* do Colab (o ícone de chave na barra lateral), com o nome `GEMINI_API_KEY`, e libere o acesso do notebook a ela.
3. Rode **Ambiente de execução > Executar tudo**.
4. Para conversar com a assistente, chame `conversar` numa nova célula, no fim do notebook, com outro pedido sobre o mesmo artigo ou com o identificador de outro artigo do arXiv. Por exemplo:

   ```python
   conversar("Agora quero ler o artigo 2412.05838v1. Pode resumir com o método Map-Reduce?")
   ```

   A conversa continua na mesma memória, e as sugestões de leitura vêm sempre dos resultados da busca da seção 2.

## Uso das fontes

- A API do arXiv pede no máximo uma requisição a cada 3 segundos. O notebook espera 3 segundos antes de cada requisição e antes do download do PDF.
- Os termos de uso do arXiv permitem usar o conteúdo dos artigos em pesquisa: "Retrieve, store, and use the content of arXiv e-prints for your own personal use, or for research purposes." Os PDFs ficam só na sessão do Colab e não vão para este repositório; o `.gitignore` exclui os arquivos `*.pdf`.
- Agradecimento pedido pelo arXiv: *Thank you to arXiv for use of its open access interoperability.*

## Estrutura do repositório

```
.
├── projeto_pln.ipynb   notebook do projeto, executado e com as saídas
├── README.md           este arquivo
└── .gitignore          exclui checkpoints, chaves, PDFs e arquivos do sistema
```