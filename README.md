# BuyBot

Chatbot de vendas que combina **LangGraph**, **RAG** e **análise de sentimento** para entender o cliente, consultar uma base de conhecimento e sugerir produtos.

> **Status: planejamento.** A arquitetura e a estrutura de pastas estão definidas, mas os módulos ainda não foram implementados. Este documento descreve o que o projeto pretende ser, e ainda não há o que executar.

## Fluxo planejado

```mermaid
flowchart LR
    U[Mensagem do usuário] --> A[Router]
    A --> B[Sentimento]
    B --> C[RAG]
    C --> D[Vendas]
    D --> E[Resposta]
```

| Nó | Responsabilidade |
| --- | --- |
| Router | Classificar a intenção: compra, suporte, reclamação, saudação ou dúvida |
| Sentimento | Identificar se a mensagem é positiva, negativa ou neutra |
| RAG | Buscar informações relevantes no banco vetorial |
| Vendas | Definir a abordagem a partir da intenção, do sentimento e do contexto |
| Resposta | Montar o prompt final e chamar o modelo de linguagem |

Os nós compartilham um estado com a mensagem, o histórico, os documentos recuperados, o sentimento, a intenção e a resposta.

## Tecnologias previstas

| Camada | Tecnologia |
| --- | --- |
| Orquestração | LangGraph |
| Banco vetorial | Chroma |
| Embeddings | OpenAI Embeddings |
| Análise de sentimento | transformers |
| Banco relacional | PostgreSQL com SQLAlchemy |
| Validação | Pydantic |
| API (futura) | FastAPI |

## Estrutura

```text
app/
├── main.py       # ponto de entrada
├── config/       # variáveis de ambiente e logs
├── graph/        # estado, construção do grafo e nós
├── llm/          # modelos de linguagem e embeddings
├── rag/          # chunking, ingestão, busca e banco vetorial
├── sentiment/    # análise de sentimento e regras
├── database/     # conexão com o PostgreSQL e modelos ORM
└── services/     # regras de chat e de vendas
```

## Próximos passos

- [ ] Definir as dependências em `requirements.txt`
- [ ] Implementar o estado e o grafo principal
- [ ] Criar a ingestão de documentos e a busca semântica
- [ ] Implementar os nós de intenção, sentimento, vendas e resposta
- [ ] Persistir o histórico das conversas
- [ ] Escrever testes automatizados
- [ ] Expor o chatbot por uma API

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
