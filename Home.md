# Biblioteca de PLN para Português (nlpbox)

A biblioteca também provê módulos adicionais que aumentam as funcionalidades básicas da biblioteca.

# Stack de Desenvolvimento

Define quais tecnologias vamos utilizar para a criação da biblioteca.

* Python 3.8+;
* spaCy (https://spacy.io/): implementação de características e modelos;
* PyTorch (https://pytorch.org/): algoritmos envolvendo ANNs;
* tqdm (https://github.com/tqdm/tqdm): logs de execução;
* apart: armazenamento de artefatos manipulados pela biblioteca;

> **OBS:.** nas versões de protótipo, podemos usar outras bibliotecas para facilitar a implementação.

# Objetivos

Essa seção resume os principais objetivos da biblioteca.

## Gerais

* Treinamento de modelos com interface simples (fit/train + predict);
* Criação de pipelines para o treinamento e avaliação de modelos;
* Pipelines pré-definidas/automáticas (AutoML) para determinadas tarefas de PLN;
* Permitir o cálculo de métricas de avaliação como parte da pipeline;
* Abrange problemas de classificação e regressão (teríamos NER?);

## Específicos 

Os objetivos abaixo especializam a biblioteca para o Português Brasileiro.

* Disponibilizar características para PLN considerando o Português Brasileiro;
* Disponibilizar modelos pré-treinados para PLN em Português;
* Disponibilizar corpus em Português para tarefas de PLN;

## Desejáveis

Os objetivos abaixam são desejáveis para a biblioteca, todavia são secundários.

* Paralelismo e distribuição para execução da biblioteca;
* Reutilização de etapas da pipeline;

# Funcionalidade

> **DEFINE O QUE É POSSÍVEL DE FAZER COM A BIBLIOTECA**

# Componentes/Módulos

> **QUAIS SEPARAÇÕES LÓGICAS?**

```mermaid
---
title: Diagrama de Pacotes
---
flowchart TD

Runners(<b>runners</b>\nResponsáveis pela execução de experimentos.) --> Algorithms(<b>algorithms</b>\nImplementações de algoritmos evolucionários.)
Runners --> Fitness(<b>fitness</b>\nFunções de fitness que permitem execução paralela.)
Fitness --> ABM[<b>abm</b>\nABM como função de fitness.]
Fitness --> Benchmark[<b>benchmark</b>\nFunções de benchmark clássicas.]
Runners --> Visualization[<b>visualization</b>\nTécnicas para visualização dos resultados.]
```
