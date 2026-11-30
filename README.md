# O que determina a precisão de um ponto RTK?

> Projeto em andamento.

Análise de dados com Python sobre a precisão horizontal (HRMS) de pontos GNSS RTK coletados em levantamentos topográficos reais no noroeste paulista (2024–2026).

O projeto segue o ciclo do curso **Análise de dados com Python: dos dados brutos às conclusões** (IBM / Coursera): obter → limpar → explorar → modelar → refinar.

## Pergunta

O que faz a precisão estimada de um ponto RTK (HRMS) melhorar ou piorar? Entre os fatores analisados estão o número de satélites, a geometria (DOP), o uso do bastão inclinado com compensação (tilt), o número de épocas, a idade da correção e a distância até a base.

## Ferramentas

Python, pandas, NumPy, Matplotlib, seaborn, SciPy e scikit-learn.

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook analise_hrms.ipynb
```

## Dados

Os dados brutos não estão no repositório porque contêm informações de clientes. Uma versão anonimizada será publicada em breve.
