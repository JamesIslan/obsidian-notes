# Introdução
A acurácia de um modelo é a porcentagem total de acertos do modelo em comparação com todos os registros. Ela pega os valores verdadeiros, situados na diagonal principal da matriz de confusão, e compara com a quantidade total de valores processados pelo modelo.
Desta forma, a fórmula da acurácia é a seguinte:
$$
\large \text{Acurácia} = \frac{TP + TN}{TP + FP + TN + FN}
$$
Onde:
- TP: True positive;
- FP: False positive;
- TN: True negative;
- FN: False negative.
> [!warning]
>Utilizar a acurácia em tarefas de regressão e geração não é recomendado, pelo fato de o erro ser contínuo.
