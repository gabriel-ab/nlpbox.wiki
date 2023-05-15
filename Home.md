# Biblioteca de PLN para Português (nlpbox)

# Objetivos

# Funcionalidades

# Componentes/Módulos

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
