# Backpropagation

Backpropagation é o mecanismo usado para calcular como cada parâmetro de uma rede contribuiu para o erro de uma previsão. Ele permite treinar redes por meio de derivadas encadeadas.

## O que acontece durante o treinamento

1. uma entrada percorre a rede;
2. a rede produz uma saída;
3. uma função de perda compara saída e resultado esperado;
4. o backpropagation calcula os gradientes;
5. um otimizador atualiza os parâmetros;
6. o processo se repete em muitos exemplos.

```text
dados -> forward pass -> perda -> backward pass -> gradientes -> atualização
```

## Forward pass

No forward pass, cada camada aplica operações aos dados e passa o resultado adiante. Os parâmetros, como pesos e bias, são mantidos fixos nessa etapa.

## Gradiente

Um gradiente indica a direção e a intensidade da alteração necessária em um parâmetro para modificar a perda. Um gradiente positivo ou negativo não significa que o parâmetro é bom ou ruim isoladamente.

## Atualização dos parâmetros

O otimizador usa os gradientes para modificar pesos. Métodos como SGD ou Adam diferem na forma de calcular a magnitude e a direção da atualização.

A taxa de aprendizado controla o tamanho de cada passo:

- valor muito baixo pode convergir lentamente;
- valor muito alto pode oscilar ou divergir;
- lote muito pequeno pode gerar ruído;
- lote muito grande exige mais memória.

## Função de perda

A função de perda transforma qualidade em um objetivo matemático.

Exemplos:

- erro quadrático para regressão;
- entropia cruzada para classificação;
- objetivos de preferência para alinhamento;
- perdas contrastivas para embeddings.

Uma perda conveniente ainda pode produzir um modelo inadequado para a métrica de negócio.

## Vanishing e exploding gradients

Em redes profundas, derivadas podem ficar pequenas ou grandes em sucessivas camadas.

Esses efeitos dificultam a aprendizagem ou tornam a atualização instável. Normalização, inicialização adequada, arquiteturas residuais e técnicas de otimização ajudam a controlá-los.

## Relação com escala

Modelos grandes podem exigir:

- paralelismo;
- precisão reduzida;
- checkpoints;
- acumulação de gradientes;
- infraestrutura distribuída.

O aprendizado em LLMs usa o mesmo princípio geral, porém em escala muito maior e com objetivos específicos de linguagem.