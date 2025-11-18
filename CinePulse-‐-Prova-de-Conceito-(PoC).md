# Introdução

Esta Prova de Conceito tem como objetivo demonstrar a viabilidade do uso de técnicas de Inteligência Artificial para realizar análise de sentimento em reviews de filmes. A proposta consiste em avaliar se um modelo de _Machine Learning_ é capaz de classificar adequadamente o sentimento expresso — positivo ou negativo.

A motivação principal é validar se a aplicação de IA pode automatizar a classificação de grandes volumes de avaliações, reduzindo esforço manual e proporcionando insights que apoiem decisões, como recomendações personalizadas, monitoramento de recepção do público e entendimento geral da percepção sobre obras cinematográficas.

Neste estudo, são analisados apenas os elementos essenciais para comprovar a viabilidade técnica, servindo como base para futuras expansões do projeto.

# Objetivo

O objetivo desta Prova de Conceito é avaliar a viabilidade técnica de utilizar um modelo de aprendizado supervisionado para realizar análise de sentimento em _reviews_ de filmes, classificando cada comentário como positivo ou negativo. A intenção é demonstrar que técnicas de _machine learning_ podem identificar automaticamente a percepção do público a partir de textos reais, reduzindo a necessidade de análise manual e permitindo uma interpretação mais ágil e escalável das avaliações.

Esta PoC busca validar se um modelo supervisionado, treinado com um conjunto representativo de reviews rotulados, é capaz de alcançar um nível de desempenho satisfatório para diferenciar sentimentos opostos. A previsão desse nível seria de, pelo menos, 80% de acurácia por parte do modelo.

## Determinação do Nível de Acurária

A classificação das _reviews_ somente possui como resultado apenas dois rótulos: positivo e negativo. Levando em conta essas duas possibilidades, temos que o problema é binário. Entretanto, a complexidade da linguagem humana limita o modelo de ter resultados mais precisos.

Mesmo classficando apenas como positivo e negativo, _reviews_ de filmes são altamente subjetivas. Exemplos:

* "O filme é ruim, mas a fotografia é impecável."
* "Gostei, mas esperava mais."
* "O filme foi tão bom que me fez chorar." (sarcasmo)

Levando em conta os exemplos, mesmo com duas classes, a ambiguidade continua alta, então uma acurária de 80% está dentro do esperado.

Além disso, o dataset pode apresentar ruídos que também limitam uma acurácia máxima, como:

* Gírias
* Diferenças culturais
* Contexto incompleto
* Escrita informal

# Escopo

Esta Prova de Conceito abrange exclusivamente a construção, treinamento e avaliação de um modelo de aprendizado supervisionado voltado para a classificação binária de sentimento em _reviews_ de filmes. O escopo inclui todas as etapas essenciais para demonstrar a viabilidade técnica da solução, porém restringe-se ao conjunto mínimo necessário para validar o conceito, sem buscar otimizações avançadas ou cobertura total do problema.

No contexto desta PoC, estão incluídas as seguintes atividades:

* **Coleta e preparação dos dados:** utilização do _IMDb Dataset_ contendo _reviews_ de filmes rotulados como positivos ou negativos, incluindo pré-processamento textual básico, como limpeza, normalização e divisão de dados em treino e teste.
* **Treinamento do modelo supervisionado:** aplicação de vetorização e do algoritmo _Naive Bayes_ que são adequados à tarefa de classificação binária focada em avaliação de sentimentos.
* **Avaliação do desempenho:** medição de acurácia e outras métricas relevantes para verificar se o modelo é capaz de distinguir sentimentos positivos e negativos de forma consistente.
* **Análise dos resultados:** interpretação dos indicadores obtidos, identificação de limitações e verificação da solução para uso futuro.

Estão fora do escopo desta PoC:

* Classificação de multiclasse (pois o dataset não contempla mais classes e introduzí-las poderia demandar tempo para avaliar e rotular).
* Uso de modelos de _deep learning_ avançados, como redes neurais recorrentes ou tranformers (o que exigiria mais acurária por conta do pensamento mais profundo).
* Construção de interface, API completa, pipeline de produção ou integração com sistemas externos.
* Melhoria de performance por _tuning_ avançado, _ensembles_ ou técnicas de aumento de dados.

O foco desta PoC é exclusivamente demonstrar que a abordagem proposta é tecnicamente capaz de realizar análise de sentimento em reviews de filmes com resultados aceitáveis, servindo como base para etapas futuras de expansão e aperfeiçoamento do modelo.

# Coleta e Preparação dos Dados

A etapa de coleta e preparação dos dados é fundamental para garantir que o modelo superevisionado consiga aprender padrões textutais relevantes para distinguir sentimentos positivos e negativos. Nesta PoC, foram utilizados dados constituídos por _reviews_ de filmes rotulados, obtidos de um dataset estruturado do IMDb apropriado para tarefas de análise de sentimento. O objetivo é assegurar que o modelo seja treinado sobre informações confiáveis e representativas do comportamento linguístico presente em avalições reais.

## Coleta dos Dados

Os dados utilizados consistem em textos de _reviews_ acompanhados de um rótulo binário indicando o sentimento predominante:

* _positive_
* _negative_

## Preparação e Pré-processamento

Após a coleta, os textos passaram por um conjunto de etapas de preparação, com o objetivo de reduzir ruídos, padronizar informações e facilitar a extração de padrões pelo modelo. Entre as principais etapas realizadas, destacam-se:

* **Limpeza textual e normalização:** remoção de caracteres especiais, múltiplos espaços e elementos irrelevantes para a análise (como _tags_ HTML, caracteres especiais e números). Além da conversão de todo o texto para minúsculas, padronizando a análise de palavras equivalentes.
* **Remoção de stopwords e representação vetorial:** eliminação de palavras muito frequentes que não agregam significado relevante para à classificação. Como o dataset só contempla _reviews_ em inglês, palavras como _"the", "is", "of"_ e _"but"_ serão removidas. Além disso, a utilização da técnica TF-IDF para transformar o texto em vetores númericos interpretáveis pelo algoritmo de aprendizado supervisionado.
* **Divisão entre treino e teste:** separação do _dataset_ em subconjuntos, sendo 80% dos dados para treino (40.000 _rewiews_) e 20% para teste (10.000 _rewiews_), garantindo uma avaliação imparcial do modelo.

### Escolha do TF-IDF

A técnica TF-IDF (_Term Frequency - Inverse Document Frequency_) é amplamente utilizada na representação de textos para modelos supervisionados, especialmente em tarefas de classificação como análise de sentimento. Ela é apropriada para este tipo de modelo pelos seguintes motivos:

#### 1. Captura Relevante de Palavras

O TF-IDF não apenas contabiliza a frequência com que uma palavra aparece, mas também reduz o peso de termos muito comuns que aparecem em praticamente todos os documentos. Isso é ideal para análise de sentimento, pois palavras determinantes para diferenciar sentimentos como "excelente", "maravilhoso", "surpreendente", "horrível", "péssimo", "decepcionante", tendem a ser menos frequentes e mais distribuídas de forma característica. TF-IDF aumenta o peso dessas palavras importantes e diminui o impacto de termos que não agregam significado ao sentimento.

#### 2. Diminuição do Impacto de Palavras Irrelevantes (_Stopwords_)

TF-IDF naturalmente dá pesos muito baixos para palavras extremamente comuns, como "o", "de", "e", "mas", "a", etc. Esse comportamento funciona como uma espécie de função embutida de filtragem de _stopword_, pois essas palavras tem alta frequência global, portanto, recebem um IDF muito baixo. Consequentemente, seu peso final (TF x IDF) tende a ficar próximo de zero.

Mesmo quando a remoção explícita de _stopwords_ não é aplicada, o TF-IDF reduz consideravelmente sua influência no modelo.

#### 3. Otimização de Funcionamento nos Algoritmos _Naive Bayes_, _Logistic Regression_ e SVM

Para os algoritmos _Naive Bayes_, _Logistic Regression_ e SVM  (será explicado mais na frente suas escolhas) que operam diretamente vetores numéricos, o TF-IDF fornece uma representação interpretável e linearmente separável, que tende a produzir modelos estáveis e com boa performance em classificação binária.

#### 4. Boa Representação sem Necessidade de Modelos Complexos

Palavras carregadas de emoção aparecem com frequência suficiente para que o TF-IDF capture seu impacto. Assim, mesmo sem _embaddings_ ou _transformers_, ele consegue fornecer ao modelo vetores que distinguem padrões de sentimento.

## Considerações

O propósito dessa etapa é fornecer dados limpos, estruturados e consistentes para o modelo, assegurando que o desempenho avaliado reflita sua capacidade real de identificar sentimentos em reviews. A preparação é propositalmente simples, pois esta PoC busca validar o conceito e não otimizar ao máximo a acurácia do modelo.

# Desenvolvimento da Solução

Para esta PoC, foi adotado um algoritmo de classificação: o _Naive Bayes_. Esse modelo apresenta boa capacidade de generalização quando combinado com representações vetoriais baseadas em TF-IDF, além de serem eficientes e interpretáveis.

## Modelos

### 1. _Logistic Regression_

A Regressão Logísitica é adequada porque:

* Funciona muito bem com dados vetorizados por TF-IDF;
* É um modelo linear simples e eficiente para classificação binária;
* Tem boa capacidade de generalização e tende a evitar overfitting;
* É interpretável, permitindo identificar quais palavras mais contribuem para cada classe.

Essas características tornam o modelo ideal para uma PoC que busca simplicidade e resultados consistentes.

### 2. _Naive Bayes_

O _Naive Bayes_ é especialmente eficaz em classificação de textos porque:

* Assume independência entre palavras, o que se ajusta bem a vetores TF-IDF;
* Aprende rapidamente, mesmo com poucos dados;
* É robusto a ruídos e funciona bem em ambientes com alta dimensionalidade.

Ele serve como um excelente baseline e geralmente atinge resultados competitivos em análise de sentimento.

### 3. SVM (_Support Vector Machine_)

O SVM é apropriado porque:

* Lida muito bem com vetores esparsos e de alta dimensão, como os produzidos por TF-IDF;
* É eficaz em separar classes mesmo em problemas onde os limites são complexos;
* Costuma atingir uma das melhores acurácias entre modelos clássicos para NLP;
* É resistente a _overfitting_, especialmente com o uso do _kernel_ linear.

Por isso, SVM é um dos algoritmos mais utilizados em classificações binárias baseadas em texto.

## Treinamento do Modelo

O modelo foi treinado utilizando o conjunto de dados vetorizado, com validação sobre o conjunto de teste para avaliar sua capacidade preditiva. Foram utilizados hiperparâmetros padrões, uma vez que o objetivo é não é otimizar desempenho máximo, mas validar a viabilidade da abordagem.

## Avaliação e Métricas de desempenho

A avaliação do modelo foi realizada com base na métrica de acurácia, que é apropriada para tarefas de classificação binária com distribuição relativamente equilibrada entre positiva e negativa.
Uma acurácia em torno de 80% foi considerada satisfatória, pois demonstra que o modelo é capaz de idenficar padrões de sentimentos de forma consistente.

Também foram analisadas métricas complementares, como:

* precisão
* _recall_
* matriz de confusão

Essas métricas ajudaram a entender quais tipos de erro o modelo tende a cometer e sua distribuição entre as classes.

## Consolidação dos resultados

Por fim, os resultados obtidos foram comparados com _benchmarks_ comumente observados em modelos tradicionais de análise de sentimento. Os valores alcançados confirmam que a solução é tecnicamente viável e pode servir como base para versões futuras mais robustas, incluindo modelos _deep learning_ ou _embeddings_ modernos.

## Arquitetura
<img width="1112" height="339" alt="poc_cinepulse drawio" src="https://github.com/user-attachments/assets/a71e50f3-77a7-4452-8a20-59ada98ff3e3" />
 
