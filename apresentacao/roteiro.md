# Roteiro da apresentação — Raio-X de Apps (10–15 min)

Tempo total previsto: **~14 min** + perguntas. Os gráficos estão em `img/` e os relatórios em `relatorios/`.

| # | Slide | Tempo | Conteúdo e fala | Material |
|---|---|---|---|---|
| 1 | **Título** | 0:30 | "Raio-X de Apps: inteligência de reviews da Play Store com LLM". Nome, disciplina. | — |
| 2 | **Problema** | 1:00 | Apps grandes recebem centenas de reviews por dia (o iFood, ~200), e ninguém lê tudo. Pergunta: *quais são as falhas e os pontos fortes de um app, com evidência, para qualquer app?* | número de reviews/dia (EDA) |
| 3 | **Fonte de dados e ética** | 1:00 | Google Play via `google-play-scraper`: período de 180 dias igual para todos, 37 mil reviews. Anonimização na coleta, sem dataset bruto no GitHub, sem afiliação com as empresas. Amostra estratificada por nota (300/app) com pesos. | `img/eda_distribuicao_notas.png` |
| 4 | **Arquitetura LangChain** | 1:30 | Diagrama: coleta → análise em lote → 3 modos. Destacar: Gemini com reservas (`.with_fallbacks()`), rate limiter e callbacks para contar tokens. | diagrama Mermaid (README) |
| 5 | **Técnicas de PLN** | 1:00 | Tabela "seção → técnica → recurso". Sentimento por aspecto, classificação, emoções, palavras-chave, NER, sumarização, similaridade e QA, mais os extras RAG, agente e dados sintéticos. | tabela do README |
| 6 | **Análise em lote com saída estruturada** | 1:30 | Mostrar o prompt e o esquema Pydantic (aspecto como *enum*). 20 reviews por chamada → 45 chamadas para 900 reviews, ~5 min e cota gratuita. A nota **não** vai ao LLM: 1–2★ → 97% negativo. | seção 4 (prompt, esquema e tabela nota × sentimento) |
| 7 | **Modo 1: relatório da Keeta** | 1:30 | Falhas: atendimento (44%), reembolso (33%), pedido errado (30%), com evidências citadas. Único ponto forte: cupons. Explicar "números em Python, texto pelo LLM". | `img/rel_keeta_aspectos.png`, `relatorios/relatorio_keeta.md` |
| 8 | **Demo ao vivo: Modo 2** | 2:30 | No Colab, já rodado até a seção 6: (1) `perguntar(...)` com filtro de aspecto, mostrando as citações; (2) a pergunta sem resposta → "não há evidência suficiente"; (3) `perguntar_agente("Compare o atendimento do iFood e do Rappi.")`, mostrando as chamadas de ferramenta. **Plano B:** print das saídas, caso o Gemini dê 503. | notebook, seção 6 |
| 9 | **Modo 3: Keeta × iFood × Rappi** | 2:00 | Heatmap de saldo por aspecto. iFood com 52% de elogios; Keeta e Rappi com ~70% de 1★. Rappi responde 99% das reviews em ~6 min (resposta automática?); Keeta, 80% em ~8 dias; iFood não responde. Ler 2–3 conclusões do relatório comparativo. | `img/comparativo_heatmap.png`, `relatorios/comparativo.md` |
| 10 | **Avaliação** | 1:00 | Concordância com a nota, rótulos manuais (acurácia/F1 e matriz de confusão) e dados sintéticos com ironia. Custo por 1.000 reviews. | seção 8 |
| 11 | **Limitações e próximos passos** | 1:00 | Viés das reviews de loja, amostra pequena do Rappi, ironia e aspectos fixos. Próximos passos: 5 apps de categorias diferentes, alertas de bug por versão e descoberta de temas novos. | seção 9 |
| 12 | **Encerramento** | 0:30 | Link do GitHub e badge do Colab. "Perguntas?" | — |

## Checklist antes da apresentação
- [ ] Rodar o notebook inteiro na véspera, para deixar o cache completo no Drive. A demo então só gasta as chamadas das perguntas ao vivo.
- [ ] Copiar `MyDrive/raio-x-apps/img/` e `relatorios/` para o repositório.
- [ ] Preencher no README as métricas da seção 8.
- [ ] Testar a demo ao vivo 1 hora antes; se os modelos Flash estiverem com 503, o teste da seção 1 tira esses modelos da lista e o Flash-Lite assume.
- [ ] Ter prints das saídas da seção 6 como plano B.
