# 🎬 Dashboard — Cine Pulse

## 🧭 Objetivo Geral
O **Cine Pulse** é um dashboard interativo que analisa críticas de filmes e apresenta um **“Veredito IA”**, destacando pontos positivos e negativos com base nas opiniões do público.  
O sistema busca oferecer uma **experiência fluida, inteligente e moderna**, inspirada em interfaces como Gemini e ChatGPT.

Escopo e Requisitos do Projeto – CinePulse

1. Introdução e Escopo

Este documento detalha o escopo e os requisitos para o projeto CinePulse.

O escopo do projeto é dividido em duas partes principais:

Sistema Principal (MVP): Corresponde ao núcleo da disciplina. É o desenvolvimento de uma API RESTful para análise de sentimento, usando um modelo de ML treinado localmente.

Visão do Produto (Stretch Goal): Funcionalidades adicionais que demonstram uma visão de produto completa. Isso inclui uma interface web para interação do usuário e a integração com um LLM externo (Gemini) para gerar resumos qualitativos.

---

## 📅 Cronograma de Entregas

### 🟢 **Fase 1 — MVP Funcional (até 15/11)**
> Foco: buscar, exibir e analisar filmes.

| Funcionalidade | Prioridade | Deadline | Descrição |
|----------------|-------------|-----------|------------|
| **Busca e autocomplete** | Alta | 09/11 | Implementar barra de busca com sugestões automáticas e resultados por título/gênero/palavras-chave. |
| **Homepage e SEO** | Alta | 10/11 | Página inicial com filmes em alta, otimizada para SEO e OpenGraph. |
| **Veredito IA e métricas** | Alta | 11/11 | Exibir o percentual de “Veredito IA” e contador de reviews analisadas por filme. |
| **Cards de análise** | Alta | 13/11 | Cards com pôster, título, informações básicas e pontos positivos/negativos. |
| **Descrição curta** | Média | 15/11 | Resumo de até 200 caracteres por filme, exibido nos cards. |

➡️ **Resultado esperado:** usuário consegue pesquisar, visualizar filmes e entender rapidamente o veredito da IA.

---

### 🟡 **Fase 2 — Experiência e Interatividade (16/11–21/11)**
> Foco: melhorar interface e usabilidade.

| Funcionalidade | Prioridade | Deadline | Descrição |
|----------------|-------------|-----------|------------|
| **UI conversacional (estilo ChatGPT)** | Média | 17/11 | Interface de análise interativa com respostas curtas e ajustáveis. |
| **Análise de conteúdo (gêneros + sumarização)** | Média | 18/11 | Exibir gêneros principais e pontos destacados pela IA. |
| **Compartilhamento e URL amigável** | Média | 19/11 | Botão de compartilhamento e URLs únicas (/filme/{slug}). |

➡️ **Resultado esperado:** experiência fluida e moderna, com páginas de filmes compartilháveis.

---

### 🔵 **Fase 3 — Personalização e Extras (22/11–27/11)**
> Foco: recomendações, preferências e finalização.

| Funcionalidade | Prioridade | Deadline | Descrição |
|----------------|-------------|-----------|------------|
| **Preferências do usuário + spoilers** | Baixa | 22/11 | Permitir marcar gêneros favoritos e controlar spoilers. |
| **Recomendações, favoritos e streamings** | Baixa | 25/11 | Mostrar onde assistir, permitir favoritar e recomendar filmes. |
| **Revisão geral e SEO final** | - | 27/11 | Testes, revisão visual e otimização final de metadados. |

➡️ **Resultado esperado:** sistema personalizado e completo, pronto para apresentação.

---

## ⚙️ Endpoints REST Propostos

| Endpoint | Método | Descrição |
|-----------|---------|------------|
| `/api/search?q=texto` | GET | Busca filmes com autocomplete. |
| `/api/featured?limit=20` | GET | Retorna filmes em alta para a homepage. |
| `/api/movie/{id}` | GET | Dados básicos de um filme. |
| `/api/movie/{id}/analysis` | GET | Pontos positivos, negativos, gêneros e resumo. |
| `/api/movie/{id}/verdict` | GET | Percentual do veredito IA e contador de reviews. |
| `/api/movie/{id}/summary` | GET | Retorna resumo curto do filme. |
| `/api/user/preferences` | GET / POST | Gerencia preferências do usuário. |
| `/api/user/favorites` | GET / POST | Adiciona ou remove filmes favoritos. |
| `/api/recommendations?userId=` | GET | Recomenda filmes baseados no histórico. |
| `/api/movie/{id}/streaming` | GET | Lista streamings disponíveis. |

💡 **Endpoint unificado sugerido:**
```
GET /api/movie/{id}/analysis?include=summary,genres,verdict
```

---

## 🧩 Componentes Principais do Frontend

| Componente | Função |
|-------------|---------|
| **SearchBar** | Campo de busca com autocomplete e debounce. |
| **MovieCard** | Card responsivo com pôster, título e veredito IA. |
| **AnalysisCard** | Exibe pontos positivos/negativos. |
| **VerdictMeter** | Mostra percentual e contagem de análises. |
| **ShareButton** | Copia ou compartilha o link do filme. |
| **UserPreferences** | Seleção de gêneros favoritos e controle de spoilers. |
| **RecommendationList** | Lista de filmes sugeridos. |

---

## 🤖 Fluxo de Dados — IA → API → UI

1. **IA Processa Críticas** → Gera veredito, pontos positivos e negativos.  
2. **Backend Armazena Resultados** → Banco com campos normalizados (score, sentiment, genres).  
3. **API Exponibiliza Dados** → Endpoints REST acessados pelo dashboard.  
4. **Frontend Renderiza** → Interface minimalista exibe resultados com animações leves.  
5. **Usuário Interage** → Busca, analisa, compartilha e personaliza.

---

## ✅ Critérios de Aceite

| Item | Critério |
|------|-----------|
| **Busca** | Retorna sugestões relevantes e rápidas (≤ 300ms debounce). |
| **Veredito IA** | Percentual correto e atualizado conforme novas reviews. |
| **Cards** | Layout responsivo, legível e com informações completas. |
| **SEO** | Cada página com metatags dinâmicas e título correto. |
| **Compartilhamento** | URLs curtas, válidas e compatíveis com OpenGraph. |
| **Recomendações** | Exibem filmes com base no histórico ou favoritos. |
| **Spoilers** | Ocultos por padrão, exibidos apenas sob escolha do usuário. |

---

### 📌 Observações Finais
- O cronograma pode ser ajustado conforme disponibilidade da equipe.  
- Priorizar o MVP até **15/11** para garantir entrega funcional e apresentável.  
- Versões futuras podem integrar IA de forma mais avançada (ex.: LLM para análise contextual de críticas).
