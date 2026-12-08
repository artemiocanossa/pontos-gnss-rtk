# O que determina a precisão de um ponto RTK?

Análise de dados com Python sobre a precisão horizontal estimada (HRMS) de pontos GNSS RTK, coletados em levantamentos topográficos reais no noroeste paulista entre 2024 e 2026.

No RTK, um receptor fixo (a base) envia correções em tempo real para outro receptor (o rover), que mede os pontos no terreno com precisão de milímetros a centímetros. Para cada ponto, o próprio receptor estima a precisão alcançada, o HRMS. O notebook começa com uma seção de contexto que explica esses termos para quem não é da área.

## Pergunta

O que faz o HRMS de um ponto RTK subir ou descer? Os fatores analisados incluem o número de satélites, a geometria dos satélites (DOP), o uso do bastão inclinado com compensação (tilt), o número de épocas, a idade da correção, a distância até a base e as diferenças entre projetos.

## Etapas

Importação e inspeção, limpeza, exploração, modelos, avaliação e conclusões, no ciclo usado no curso de análise de dados com Python da IBM.

## Principais resultados

O uso do tilt é o fator que mais pesa: deixa o HRMS cerca de 3 vezes maior, inclusive entre pontos do mesmo trabalho. Cada satélite a mais melhora a precisão em cerca de 2,5%, e o HDOP tem efeito menor, enquanto a distância até a base praticamente não influencia o resultado. Cerca de 30% da variação restante está entre projetos, ligada a condições que o arquivo não registra. O modelo final explica 71% da variação do HRMS, e 61% quando aplicado a trabalhos novos.

## Ferramentas

Python, pandas, NumPy, Matplotlib, seaborn, SciPy, scikit-learn e statsmodels.

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook analise_hrms.ipynb
```

## Dados

O repositório inclui `dados/dados_gnss_anonimizado.csv`, a versão anonimizada usada pelo notebook: os projetos foram trocados por códigos, os pontos receberam nomes neutros e as longitudes foram deslocadas por uma constante, o que mantém as distâncias e os resultados. Os dados brutos, com informações de clientes, continuam privados.
