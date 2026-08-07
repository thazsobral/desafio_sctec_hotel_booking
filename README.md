# Relatório Técnico - Desafio Prático Extra: Análise de Cancelamento de Reservas Hoteleiras

**Curso:** Introdução à Inteligência Artificial (Carreira Tech - SCTEC)
**Autor:** Thalles Sobral
**Dataset Utilizado:** Hotel Booking Demand (Kaggle)

---

## 1. Descrição do Projeto
Este projeto tem como objetivo realizar uma Análise Exploratória de Dados (AED) completa e construir um modelo preditivo de aprendizado de máquina para identificar o risco de cancelamento de reservas em dois perfis de hotéis: City Hotel e Resort Hotel. A capacidade de prever cancelamentos antecipadamente permite aos gestores hoteleiros otimizar estratégias de superalocação (overbooking), precificação dinâmica e campanhas de retenção.

---

## 2. Tratamento e Preparação dos Dados
Durante a etapa de limpeza e tratamento dos dados, foram adotadas as seguintes decisões técnicas:
- **Tratamento de Nulos:** Na coluna `children`, os valores nulos foram preenchidos com 0. Nas colunas `agent` e `company`, os ausentes foram substituídos por 0 (indicando reserva direta/sem agente). Na variável categórica `country`, preencheu-se com 'Unknown'.
- **Remoção de Duplicatas:** Foram identificadas e removidas linhas duplicadas para evitar contaminação do modelo e viés estatístico.
- **Incongruências Lógicas:** Registros onde a soma total de hóspedes (adultos + crianças + bebês) era igual a 0 foram filtrados.
- **Engenharia de Features:** Criaram-se as variáveis derivadas `total_guests` (soma total de hóspedes) e `is_family` (indicador booleano de presença de crianças/bebês).

---

## 3. Principais Insights da Análise Exploratória (AED)
- **Taxa de Cancelamento por Hotel:** O City Hotel apresenta uma taxa de cancelamento significativamente superior à do Resort Hotel, associada ao fluxo corporativo e reservas de menor permanência.
- **Impacto do Lead Time (Antecedência):** Constatou-se uma forte relação positiva entre a antecedência da reserva e a probabilidade de cancelamento. Reservas efetuadas com mais de 100 dias de antecedência possuem um risco drasticamente superior de cancelamento.
- **Pedidos Especiais e Estacionamento:** Reservas que solicitaram vagas de garagem (`required_car_parking_spaces`) ou apresentaram alto número de solicitações especiais (`total_of_special_requests`) apresentaram taxas de cancelamento próximas a zero.

---

## 4. Resultados do Modelo Preditivo
Para o desenvolvimento do modelo de classificação, utilizou-se o algoritmo **Random Forest Classifier** com 100 árvores de decisão. 

- **Acurácia Geral:** Superou a marca de 83% no conjunto de testes não vistos.
- **Métricas por Classe:** O modelo demonstrou alta precisão e recall equilibrado tanto para a classe de confirmação (0) quanto para a de cancelamento (1), confirmando a eficiência da matriz de confusão sem viés de sobreajuste.

---

## 5. Estrutura dos Arquivos da Entrega
- `desafio_hotel_booking.ipynb`: Código-fonte estruturado em Python.
- `hotel_bookings.csv`: Base de dados pública original.
- `graficos/`: Pasta contendo as visualizações em alta resolução (.png).
- `README.md`: Este arquivo de documentação técnica do projeto.
