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

## Pipeline utilizado
### Fase 1: Análise Exploratóorio (EDA)
### Fase 2: Limpeza e Tratamento de Dados
### Fase 3: Divisão do Dataset (Train/Test Split) e aplicação do algoritmo KNN
### Fase 4: Avaliação da Acurácia e veredito final.

### Algoritmo utilizado
Foi utilizado para a modelagem, o algoritmo KNN
A variável alvo é de classificação, e será 1 ou 0 a depender: 
1 - se o ambiente estiver ocupado / ativo
0 - se o ambiente estiver desocupado / inativo




