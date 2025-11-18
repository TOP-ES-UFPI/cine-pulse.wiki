# 🎬 Cine Pulse

## 1. Objetivo Geral

Este documento detalha os requisitos para o projeto **CinePulse**. O projeto consiste em um sistema principal (MVP), que é uma API de análise de sentimento com um modelo local, e uma visão de produto estendida (Stretch Goal), que adiciona uma interface web e resumos gerados por LLM.

O **Cine Pulse** é uma aplicação que analisa críticas de filmes e apresenta uma critica final gerada por IA, atribuindo uma nota ao filme baseada nas analises disponíveis (modelo local), e destacando pontos positivos e negativos com base nas opiniões do público (LLM via API).

O escopo do projeto é dividido em duas partes principais:

Sistema Principal (MVP): Corresponde ao núcleo da aplicação. É o desenvolvimento de uma API RESTful para análise de sentimento, usando um modelo de ML treinado localmente.

Visão do Produto: Interface web para interação do usuário e a integração com um LLM externo (Gemini) para gerar resumos.

---

## 2. Requisitos do Sistema Principal

### 2.1. Requisitos Funcionais (Core)

RF-01: O sistema deve expor um endpoint de API (/predict) que aceite requisições HTTP POST.

RF-02: A requisição para /predict deve conter um JSON com um campo de texto. Ex: {"text": "This movie was fantastic!"}.

RF-03: O sistema deve usar um modelo de ML treinado localmente para classificar o texto em "positivo" ou "negativo".

RF-04: O sistema deve retornar a classificação em um JSON. Ex: {"sentiment": "positivo"}.

### 2.2. Requisitos Não-Funcionais (Core)

RNF-01 (Desempenho): O endpoint /predict deve ter um tempo de resposta médio inferior a 500ms.

RNF-02 (Manutenibilidade): O código-fonte deve seguir as boas práticas da PEP-8 e ser modular.

RNF-03 (Confiabilidade): O sistema deve ter cobertura de testes unitários de, no mínimo, 70% para os módulos críticos.

RNF-04 (Portabilidade): A aplicação da API deve ser totalmente containerizada com Docker.

RNF-05 (Documentação): A API deve ser autodocumentada via OpenAPI (gerado pelo FastAPI).

## 3. Requisitos da Visão do Produto (Stretch Goals)

### 3.1. Funcionalidades da Interface Web

RF-05: O sistema deve prover uma interface web local simples com um campo de busca para o nome do filme.

RF-06: O sistema deve conter um módulo de web scraping para buscar e coletar o texto de N críticas para um filme pesquisado.

RF-07: A interface deve calcular e exibir uma pontuação média (ex: "% de críticas positivas") com base nas respostas do endpoint /predict (RF-04).

### 3.2. Funcionalidade de Resumo com LLM

RF-08: A interface deve ter um botão ou link para "Gerar Resumo da IA".

RF-09: Ao ser ativado, o sistema deve agregar as N críticas coletadas e enviá-las para um serviço de LLM externo (ex: API do Gemini).

RF-10: O sistema deve exibir o resumo em linguagem natural (ex: "pontos fortes e fracos") retornado pelo LLM na interface web.

### 3.3. Requisitos Não-Funcionais (Stretch)

RNF-06 (Dependência Externa): A funcionalidade de resumo (RF-10) dependerá da disponibilidade da API do LLM externo.

RNF-07 (Custo): A funcionalidade de resumo terá um custo monetário por chamada de API externa.

RNF-08 (Latência): A resposta do resumo (RF-10) pode levar vários segundos, o que é considerado aceitável para um recurso secundário e sob demanda.

## 4. Métricas e Critérios de Sucesso

### 4.1. Métricas de Desempenho do Modelo (Core)

Critérios para avaliar a qualidade do modelo de ML treinado localmente.

Acurácia: A acurácia do modelo em um conjunto de teste reservado deve ser superior a 75%.

Tamanho do Modelo: O arquivo do modelo serializado (.joblib) deve ter menos de 100MB para facilitar o versionamento e a implantação.

### 4.2. Métricas de Desempenho do Sistema (Core)

Critérios para avaliar a qualidade da engenharia de software da API (MVP).

Latência da API: O tempo de resposta do endpoint /predict deve ser, em média, inferior a 500ms (conforme RNF-01).

Cobertura de Teste: A suíte de testes deve atingir pelo menos 70% de cobertura do código nos módulos de lógica (conforme RNF-03).

Sucesso de Build (CI): A pipeline de Integração Contínua no GitHub Actions deve ser executada com sucesso em todos os commits para o branch principal, garantindo que os testes passem.

### 4.3. Métricas de Sucesso do Produto (Stretch)

Critérios para avaliar o sucesso das funcionalidades da visão de produto.

Taxa de Sucesso do Scraper: O script de web scraping (RF-06) deve conseguir coletar pelo menos 10 críticas em mais de 90% das tentativas.

Engajamento com Resumo (LLM): (Hipotético) O número de vezes que a funcionalidade "Gerar Resumo da IA" (RF-08) é utilizada, indicando o valor percebido pelo usuário.



## 2. Arquitetura

<img width="1112" height="339" alt="poc_cinepulse drawio" src="https://github.com/user-attachments/assets/66ef11f7-5f3d-4518-bf2c-e152d6f0640e" />

```mermaid
flowchart LR
    U[Usuário] -->|Busca Filme| FE[Front-end - Interface Web]
    FE -->|Visualização Final| U

    FE -->|Solicita Reviews| WS[Web Scraper]

    WS -->|Coleta de Dados| SC[Site de Críticas]
    SC -->|Reviews Coletadas| WS

    WS -->|Lista de Reviews| API[API Backend]

    API -->|Detecção de Sentimento| ML[Modelo Local]
    ML -->|Score por Review| API

    API -->|Gerar Resumo| GEM[Gemini]
    GEM -->|Resumo Gerado| API

    API -->|JSON - Score + Resumo| FE
```

### Visão Geral da Arquitetura

A arquitetura proposta integra coleta automática de reviews, análise de sentimento supervisionada e geração de resumo através de LLMs. O objetivo é disponibilizar ao usuário uma visão consolidada sobre a recepção de um filme, resultando em um score de sentimento e um resumo interpretativo.

A solução combina três camadas principais:

1. _Interface Web_ (_Front-end_)
2. Backend com API + _Web Scraper_
3. Serviços de Inteligência Artificial (Modelo local e Gemini)

#### 1. Front-end (_Interface Web_)

O front-end é responsável pela interação com o usuário, permitindo a busca de um filme e exibindo o resultado final. Ele desempenha as seguintes funções:

* Receber o nome do filme digitado pelo usuário
* Enviar requisições para o backend solicitando análise
* Exibir o score de sentimento e o resumo gerado
* Apresentar o resumo das _rewiews_

A interface atua como o ponto único de entrada do sistema.

#### 2. _Web Scraper_

O Web Scraper é responsável pela coleta automatizada dos reviews nos sites de críticas. Ele realiza:

* Acesso ao site fornecido
* Extração de textos de _reviews_
* Padronização dos dados coletados
* Entrega da lista de avaliações ao _backend_

Ele é acionado sempre que o usuário solicita a análise de um filme.

#### 3. Site de Críticas (Fonte de Dados)

É o repositório externo dos _reviews_. A arquitetura não realiza alterações nessa camada; apenas consome os textos disponíveis publicamente.
O _Web Scraper_ pode ser configurado para múltiplas fontes, ampliando a robustez da solução.

#### 4. _API Backend_

A API centraliza toda a lógica do sistema. Ela coordena o fluxo entre:

* _Web Scraper_
* Modelo de _Machine Learning_ local
* Serviço _Gemini_ para sumarização
* _Front-end_

Suas funções principais incluem:

* Receber a lista de _reviews_ coletados
* Enviar os textos para o modelo de sentimento e receber o score
* Agregar e processar os resultados
* Solicitar ao _Gemini_ a criação de um resumo coerente
* Retornar ao _front-end_ o resultado final em formato JSON

#### 5. Modelo Local de Análise de Sentimento

Esta camada representa o modelo supervisionado treinado previamente (por exemplo, _Logistic Regression_, SVM ou _Naive Bayes_ + TF-IDF).
Responsabilidades:

* Receber textos dos reviews
* Realizar classificação binária (positivo/negativo)
* Retornar o score de sentimento para a API
* O modelo se mantém local para garantir controle, baixo custo operacional e previsibilidade.

#### 6. Serviço _Gemini_ (Geração de Resumo)

Após a análise de sentimento, a API encaminha:

* _Reviews_
* _Score_ agregado
* Informações auxiliares

Para que o _Gemini_ produza um resumo textual consistente, explicando a percepção geral das críticas.

A API então retorna esse resumo ao _front-end_.

#### 7. Fluxo Final

O processo geral segue a seguinte sequência:

1. Usuário busca um filme
2. _Front-end_ solicita análise ao _backend_
3. _Web Scraper_ coleta os reviews
4. API envia os textos ao modelo local
5. Modelo classifica os sentimentos
6. API agrega os resultados e solicita um resumo ao _Gemini_
7. API retorna ao _front-end_ um JSON contendo:
      * _Score_ final de sentimento
      * Resumo gerado
      * _Reviews_ analisados
8. O usuário visualiza o resultado final
