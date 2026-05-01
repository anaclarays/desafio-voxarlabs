# Desafio de Classificação de Imagens

Este projeto tem como objetivo desenvolver e analisar um modelo de classificação de imagens utilizando PyTorch, explorando diferentes estratégias para melhorar o desempenho do modelo. O desafio foi proposto na segunda etapa do processo seletivo para Iniciação Científica do Voxar Labs.

---

## Tecnologias Utilizadas

- PyTorch  
- Torchvision  
- Python  

---

## Etapas do Projeto

1. **Entendimento do Problema**  
   Definição do objetivo de classificação de imagens.

2. **Preparação dos Dados**  
   Organização do dataset, aplicação de transformações e criação dos DataLoaders.

3. **Solução Baseline**  
   Utilização de uma rede pré-treinada (ResNet18) com ajustes para o problema.

4. **Experimentos**
   - **Experimento 1:** Data augmentation  
   - **Experimento 2:** Balanceamento de classes  

5. **Análise Crítica**  
   Avaliação dos resultados e impacto das estratégias aplicadas.

---

## Resultados

| Modelo        | Acurácia |
|--------------|--------|
| Baseline     | 0.77   |
| Experimento 1 (Augmentation) | 0.13   |
| Experimento 2 (Balanceamento) | 0.81   |

---

## Principais Insights

- O modelo baseline apresentou bom desempenho inicial.  
- O uso excessivo de data augmentation prejudicou o aprendizado.  
- O balanceamento de classes melhorou a acurácia, mas aumentou a instabilidade do treinamento.  

---

## Observações

Este projeto tem caráter experimental e busca explorar o impacto de diferentes abordagens no treinamento de modelos de classificação de imagens.



