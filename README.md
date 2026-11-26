# Relatórios de Análise de Dados

Três notebooks Jupyter que fazem uma análise exploratória simples de bases de dados diferentes, usando **pandas** e **seaborn**.

## Conteúdo do projeto

| Notebook | Base de dados | O que analisa |
|---|---|---|
| `relatorio__maquinas.ipynb` | `monitoramento_maquinas.csv` | Monitoramento de máquinas de uma fábrica |
| `relatorio_eletronicos.ipynb` | `vendas_eletronicos.csv` | Vendas de produtos eletrônicos |
| `relatorio_estudantes.ipynb` | `student_habits_performance.csv` | Hábitos e desempenho de estudantes |

## Bases de dados

### `monitoramento_maquinas.csv` (250 registros)
| Coluna | Descrição |
|---|---|
| `id_registro` | Identificador do registro |
| `data` | Data da medição |
| `maquina` | Nome da máquina (ex.: Pintura, Prensa, Injetora) |
| `turno` | Turno de trabalho (ex.: Manhã, Tarde, Noite) |
| `temperatura_c` | Temperatura em °C |
| `consumo_kwh` | Consumo de energia em kWh |
| `pecas_produzidas` | Quantidade de peças produzidas |
| `pecas_defeituosas` | Quantidade de peças com defeito |
| `tempo_parada_min` | Tempo de parada em minutos |

### `vendas_eletronicos.csv` (300 registros)
| Coluna | Descrição |
|---|---|
| `id_venda` | Identificador da venda |
| `data` | Data da venda |
| `categoria` | Categoria do produto (ex.: Notebooks, Áudio) |
| `preco_unitario` | Preço de uma unidade |
| `quantidade` | Quantidade vendida |
| `regiao` | Região da venda |
| `canal_venda` | Canal usado (ex.: Site, Marketplace) |
| `avaliacao` | Nota de avaliação do produto |
| `valor_total` | Valor total da venda |

### `student_habits_performance.csv` (1000 registros)
| Coluna | Descrição |
|---|---|
| `student_id` | Identificador do estudante |
| `age` | Idade |
| `gender` | Gênero |
| `study_hours_per_day` | Horas de estudo por dia |
| `social_media_hours` | Horas em redes sociais por dia |
| `netflix_hours` | Horas de Netflix por dia |
| `part_time_job` | Tem trabalho de meio período (Yes/No) |
| `attendance_percentage` | Percentual de presença |
| `sleep_hours` | Horas de sono por dia |
| `diet_quality` | Qualidade da alimentação |
| `exercise_frequency` | Frequência de exercícios |
| `parental_education_level` | Nível de escolaridade dos pais |
| `internet_quality` | Qualidade da internet |
| `mental_health_rating` | Nota de saúde mental |
| `extracurricular_participation` | Participa de atividades extracurriculares (Yes/No) |
| `exam_score` | Nota na prova |

## O que cada notebook faz

**Máquinas**
- Mostra as primeiras e últimas linhas, o resumo estatístico e as informações gerais da tabela.
- Gera um histograma com a distribuição da temperatura registrada.

**Eletrônicos**
- Mostra as primeiras e últimas linhas, o resumo estatístico e as informações gerais da tabela.
- Gera um gráfico com a quantidade de vendas por categoria.
- Gera um boxplot com a variação do preço unitário em cada categoria.

**Estudantes**
- Mostra as informações gerais da tabela.
- Gera um mapa de calor com a correlação entre as variáveis numéricas (idade, horas de estudo, redes sociais, Netflix, presença, sono, exercícios, saúde mental e nota da prova).

## Como executar

1. Instale o Python 3 e as bibliotecas necessárias:
   ```bash
   pip install pandas seaborn matplotlib jupyter
   ```
2. Coloque os notebooks e os arquivos `.csv` **na mesma pasta**, pois os notebooks leem os arquivos pelo nome, sem caminho.
3. Abra o Jupyter:
   ```bash
   jupyter notebook
   ```
4. Abra o notebook desejado e execute as células em ordem (**Run All**).

## Tecnologias

- Python
- pandas
- seaborn
- Jupyter 
