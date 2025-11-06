# 🎬 Dashboard — Cine Pulse

## 1. Objetivo Geral

Este documento detalha os requisitos para o projeto **CinePulse**. O projeto consiste em um sistema principal (MVP), que é uma API de análise de sentimento com um modelo local, e uma visão de produto estendida (Stretch Goal), que adiciona uma interface web e resumos gerados por LLM.

O **Cine Pulse** é um dashboard interativo que analisa críticas de filmes e apresenta uma ritica final gerada por IA, dando uma nota ao filme baseada nas analises disponíveis (modelo local), e destacando pontos positivos e negativos com base nas opiniões do público (LLM via API).

O escopo do projeto é dividido em duas partes principais:

Sistema Principal (MVP): Corresponde ao núcleo da disciplina. É o desenvolvimento de uma API RESTful para análise de sentimento, usando um modelo de ML treinado localmente.

Visão do Produto: Interface web para interação do usuário e a integração com um LLM externo (Gemini) para gerar resumos qualitativos.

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