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
