# Projetos_SCTEC_Dados_Com_IA
Repositório criado para a disciplina de Dados com IA do SCTEC


Você atuará como Cientista de Dados para estruturar um Pipeline Preditivo completo aplicado à Automação Predial e Eficiência Energética na Indústria 4.0.

## O Problema
Um complexo industrial e tecnológico equipado com sensores ambientais IoT necessita prever em tempo real se determinadas salas técnicas e escritórios operacionais estão ocupados ou vazios, visando automatizar o desligamento inteligente de sistemas de ar-condicionado (HVAC) e iluminação para reduzir custos energéticos. A variável alvo do projeto é binária: Occupancy = 1 (ambiente ocupado / ativo) e Occupancy = 0 (ambiente desocupado / inativo).
**Base de Dados:** Occupancy Detection Dataset (UCI Machine Learning Repository / Kaggle), composta pelas seguintes variáveis ambientais:
**Temperature:** Temperatura do ambiente em graus Celsius (°C).
**Humidity:** Umidade relativa do ar (%).
**Light:** Nível de luminosidade medido pelo sensor (Lux).
**CO2:** Concentração de dióxido de carbono no ar (ppm).
**HumidityRatio:** Taxa derivada de umidade específica e temperatura.
**Occupancy (Variável Alvo):** Indicador binário de presença (0 = Desocupado, 1 = Ocupado).

## Base de dados
Foi utilizado o Occupancy Detection Dataset, disponível na UCI Machine Learning Repository e Kaggle.

## Tecnologis e bibliotecas utilizadas
Visual Studio
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn

## Pipeline utilizado
### Fase 1: Análise Exploratóorio (EDA)
Foram realizadas:
- Análise da estrutura do dataset
- Estatísticas descritivas
- Distribuição das variáveis
- Distribuição das classes da variável alvo
- Mapa de calor de correlação

### Fase 2: Limpeza e Tratamento de Dados
Foram executas as seguintes etapas:
- Verificação e remoção de registros duplicados
- Verificação de valores nulos (não encontrado)

### Fase 3: Divisão do Dataset (Train/Test Split) e aplicação do algoritmo KNN
Feature Engineering - Foi criada uma nova variável derivada a partir das característias ambientais do ambiente.
O Dataset foi dividido em 70% (Treino) e 30% (Teste).

### Fase 4: Avaliação da Acurácia e veredito final.
O desempenho foi avaliado utilizando a métrica de acurácia nos dados.

### Algoritmo utilizado
Foi utilizado para a modelagem, o algoritmo KNN
A variável alvo é de classificação, e será 1 ou 0 a depender: 
1 - se o ambiente estiver ocupado / ativo
0 - se o ambiente estiver desocupado / inativo


### Melhorias futuras
- Aplicação de validação cruzada
- Comparação com outros modelos



