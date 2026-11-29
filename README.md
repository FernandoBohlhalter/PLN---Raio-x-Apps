# Raio-X de Apps — inteligência de reviews da Play Store com LLM

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SEU-USUARIO/raio-x-apps/blob/main/notebooks/raio_x_apps.ipynb)

Ferramenta que, dado **qualquer app da Google Play Store**, coleta as reviews públicas e usa um LLM (**Gemini**, via **LangChain**) para identificar **falhas** e **pontos fortes**, sempre com **evidências** (trechos de reviews, contagem, versão do app e período).

Projeto da disciplina de Processamento de Linguagem Natural (UFABC). Autor: Fernando Bohlhalter Canos.

> **Aviso:** projeto acadêmico, **sem qualquer afiliação** com as empresas analisadas. Usa apenas dados públicos; os autores das reviews são anonimizados na coleta e o dataset bruto não é publicado.

## Três modos de uso

| Modo | Como usar | O que devolve |
|---|---|---|
| **1. Consulta pontual** | `relatorio_app("keeta")` ou `relatorio_app("Nubank")` | relatório em markdown: resumo executivo, principais falhas, pontos fortes, bugs por versão, pedidos de funcionalidade, gráficos e evidências |
| **2. Perguntas livres** | `perguntar("...", app="rappi", aspecto="atendimento")` ou `perguntar_agente("...")` | resposta com citação das reviews (RAG) ou investigação feita por um agente com ferramentas |
| **3. Comparação** | seção 7 do notebook | heatmap e ranking por aspecto, perfil e resposta da empresa, e texto comparativo |

Para analisar outros apps, basta editar a lista `APPS` (seção 1) e rodar o notebook de cima para baixo.

## Arquitetura

```mermaid
flowchart LR
  A[Play Store<br/>google-play-scraper] --> B[Coleta + anonimização<br/>cache Parquet]
  B --> C[Amostra estratificada<br/>por nota]
  C --> D[Análise em lote com LLM<br/>Pydantic, 20 reviews/chamada]
  D --> E[Modo 1: relatório do app<br/>falhas e pontos fortes]
  D --> F[(Chroma + embeddings e5)]
  F --> G[Modo 2: perguntas livres<br/>RAG + agente]
  E --> G
  D --> H[Modo 3: comparação<br/>Keeta × iFood × Rappi]
```

## Técnicas de PLN e recursos do LangChain

| Seção do notebook | Técnica de PLN | Recurso do LangChain |
|---|---|---|
| 4. Análise estruturada em lotes | **Análise de Sentimentos por aspecto**, **Classificação de Textos**, **Detecção de Emoções**, **Extração de Palavras-chave**, **Reconhecimento de Entidades Nomeadas** | `ChatPromptTemplate`, LCEL, `with_structured_output` (Pydantic), `.batch(max_concurrency)` |
| 5. Relatório do app (Modo 1) | **Sumarização de Textos** | `RunnableParallel`, `.with_fallbacks()` |
| 6. RAG + agente (Modo 2) | **Similaridade de Textos**, **Sistema de Perguntas e Respostas** | `HuggingFaceEmbeddings`, `CacheBackedEmbeddings`, `Chroma`, retriever com filtros, `create_agent`, `@tool` |
| 7. Comparação (Modo 3) | Sumarização, Sentimento | chain sobre tabelas agregadas |
| 8. Avaliação | **Geração de Dados Sintéticos** (extra) | `with_structured_output` |
| 1. Setup | — | `InMemoryRateLimiter`, callbacks para contar tokens e latência |

**Pontos extras:** RAG, agente e geração de dados sintéticos.

**Decisões de projeto**
- **Lotes de 20 reviews por chamada**, com saída estruturada indexada por id curto (`r01…r20`): cerca de 45 chamadas para 900 reviews, dentro da cota gratuita do Gemini Flash-Lite. Há cache por `reviewId`, então nenhuma review é classificada duas vezes.
- **A nota em estrelas não é enviada ao LLM**, para que a comparação entre o sentimento inferido e a nota seja uma verificação independente.
- **Os números são calculados em Python** e o LLM só redige os textos, citando evidências por id (`[E3]`). Isso reduz alucinação e deixa o relatório verificável.
- **Amostragem estratificada por nota com pesos de pós-estratificação**: garante exemplos de falhas e de pontos fortes, e os percentuais refletem a distribuição real de notas.
- **Modelos com reserva** (`.with_fallbacks()`): se o Gemini Flash estiver sobrecarregado (503), a chamada passa para outro modelo.

## Principais resultados: Keeta × iFood × Rappi (28/05 a 23/11/2026)

**Dados coletados**

| App | Reviews no período | Nota média | % 1★ | % 5★ | % respondidas pela empresa | Mediana até a resposta |
|---|---|---|---|---|---|---|
| Keeta | 3.307 | 1,92 | 71,2 | 18,4 | 79,7 | ~8 dias |
| iFood | 33.329 | 4,16 | 17,3 | 74,2 | 0,0 | — |
| Rappi | 515 | 2,03 | 68,7 | 22,1 | 99,4 | ~6 min |

**Perfil das reviews analisadas pelo LLM** (300 por app, ponderado)

| App | Elogios | Reclamações | Falha/bug | Emoção predominante |
|---|---|---|---|---|
| Keeta | 10,2% | 75,2% | 7,3% | raiva (47,6%) |
| iFood | 52,5% | 32,2% | 7,5% | satisfação (43,1%) |
| Rappi | 6,6% | 69,3% | 20,4% | raiva (37,5%) / frustração (36,5%) |

**Saldo de sentimento por aspecto** (% de reviews positivas − % negativas)

![Heatmap comparativo](img/comparativo_heatmap.png)

O texto comparativo completo está em [`relatorios/comparativo.md`](relatorios/comparativo.md).

**Principais falhas da Keeta** (Modo 1, [relatório completo](relatorios/relatorio_keeta.md))

| Aspecto | % reviews com menção negativa | % de severidade alta |
|---|---|---|
| Atendimento/suporte | 44,3 | 93,8 |
| Pagamento e reembolso | 33,0 | 94,9 |
| Pedido errado/incompleto | 29,8 | 98,8 |
| Qualidade da comida | 16,8 | 95,0 |
| Entregador | 14,0 | 87,2 |

Único ponto forte recorrente: **cupons e promoções** (7,4% das reviews com menção positiva).

![Sentimento por aspecto — Keeta](img/rel_keeta_aspectos.png)

## Exemplo de consulta (Modo 2)

```python
perguntar("Quais problemas de pagamento ou reembolso os usuários da Keeta relatam?",
          app="keeta", aspecto="pagamento")

perguntar_agente("Analise a Keeta e me diga as 3 falhas mais graves desde a última atualização, citando reviews.")
# -> dados_do_app({"app": "keeta"})
# -> buscar_reviews({"pergunta": "...", "app": "keeta", "versao": "3.14", ...})
# -> resposta com citações [keeta#3f2a9c]
```

Para um app fora da lista, `relatorio_app("Nubank")` encontra o app, coleta e analisa as reviews e gera o relatório (~15 chamadas do Flash-Lite e 3 do modelo final).

## Avaliação

| Verificação | Resultado |
|---|---|
| Reviews 1–2★ classificadas como negativas (a nota não é enviada ao LLM) | **97,3%** (99,4% contando "misto") |
| Reviews 4–5★ classificadas como positivas | 65,0% (77,8% contando "misto"). As discordâncias são, na maioria, reviews de 4★ que criticam no texto |
| Rótulos manuais (60 reviews): acurácia e F1 do sentimento; F1 por aspecto | _preencher com a saída da seção 8 (rótulos manuais)_ |
| Dados sintéticos (30 reviews, incluindo irônicas e mistas) | _preencher com a saída da seção 8 (reviews sintéticas)_ |
| Custo para 1.000 reviews (Gemini Flash-Lite) | ~73 mil tokens de entrada, ~187 mil de saída, **~5 minutos** |

## Limitações
- Reviews de loja são enviesadas para os extremos e não representam todos os usuários.
- Amostra de 300 reviews por app: percentuais de aspectos raros têm incerteza alta, ainda mais no Rappi (515 reviews no período).
- O LLM erra em ironia e em reviews vagas; parte das reviews é escrita por entregadores no app de cliente (há um campo `autor` para identificá-las).
- A lista de aspectos é fixa por categoria: é comparável entre apps, mas temas novos caem em "outro".

## Como rodar
1. Abra o notebook no Colab (badge acima).
2. Crie uma chave gratuita no [Google AI Studio](https://aistudio.google.com/) e salve-a como segredo `GOOGLE_API_KEY` no Colab (ícone de chave → *Add new secret* → libere o acesso ao notebook).
3. Rode as células de cima para baixo. A coleta e a análise ficam em cache no Google Drive (`MyDrive/raio-x-apps/`); reexecuções não gastam cota.
4. Opcional: Ambiente de execução → GPU T4 acelera os embeddings da seção 6.

## Estrutura do repositório

```
raio-x-apps/
├── notebooks/raio_x_apps.ipynb   # notebook completo (seções 0–9)
├── img/                          # gráficos gerados (copiados de MyDrive/raio-x-apps/img)
├── relatorios/                   # relatórios gerados pelo LLM (Modo 1 e comparativo)
├── apresentacao/roteiro.md       # roteiro da apresentação
├── requirements.txt              # versões testadas no Colab
└── .gitignore                    # data/ (dataset bruto e caches) fora do repositório
```

## Próximos passos
- Segunda análise: comparação de 5 apps de categorias diferentes (iFood, 99Food, Rappi, Mercado Livre, Uber) nos aspectos comuns.
- Produção: coleta diária, classificação incremental e alertas de bug por versão.
- Descoberta de temas novos por agrupamento de trechos negativos (embeddings + clustering).
