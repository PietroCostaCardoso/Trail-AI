# Mecânicas dos modelos

Esta seção explica os mecanismos internos que permitem representar dados, ajustar parâmetros e gerar saídas. Ela complementa o estudo de modelos sem transformar implementação em pré-requisito para uso.

## Conteúdos

- [Backpropagation](Backpropagation.md)
- [Self-Attention](Self-Attention.md)
- [Tokenização e embeddings](Tokenização-Embeddings.md)
- [Alinhamento](Alinhamento.md)
- [Predição](Predição.md)

## Ideia geral

Um modelo recebe uma representação de entrada, realiza operações parametrizadas e produz uma saída. Durante o treinamento, os parâmetros são ajustados para reduzir um valor de erro ou outro objetivo definido.

```text
Entrada -> representação -> operações neurais -> saída
                         |
                     parâmetros
                         |
             atualização pelo treinamento
```

## Como as peças se relacionam

- a **tokenização** transforma texto em unidades processáveis;
- os **embeddings** representam essas unidades em vetores;
- a **Self-Attention** conecta elementos de uma sequência;
- o **backpropagation** calcula como ajustar parâmetros;
- o **alinhamento** orienta o modelo a seguir comportamentos desejados;
- a **predição** produz a saída final em inferência.

## Perguntas úteis

- qual representação a entrada precisa receber;
- quais sinais o mecanismo consegue relacionar;
- como o objetivo de treinamento influencia o comportamento;
- qual custo computacional cada etapa exige;
- como o mecanismo pode falhar fora dos dados observados.

## Próxima seção

Depois de compreender os mecanismos, avance para [Prática](../05-Pratica/README.md) para aprender a organizar contexto, instruções e fluxos de trabalho.