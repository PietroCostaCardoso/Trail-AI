# Self-Attention

Self-Attention é um mecanismo que permite relacionar elementos de uma sequência ao calcular quanto cada elemento deve considerar os demais.

Em linguagem, pode relacionar uma palavra com outras palavras da frase ou da janela de contexto.

## Consulta, chave e valor

O mecanismo cria três projeções para cada elemento:

- **Query:** o que o elemento está procurando;
- **Key:** o que ele oferece como correspondência;
- **Value:** qual informação pode ser utilizada.

A compatibilidade entre query e key gera pesos de atenção. Os pesos são usados para combinar os valores.

```text
tokens -> Q, K, V -> pesos de atenção -> combinação de contexto
```

## Exemplo simplificado

Na frase “O sistema ficou lento porque a memória estava cheia”, o termo “memória” pode receber mais atenção ao resolver o significado de “estava cheia”.

O cálculo não usa regras linguísticas explícitas. Ele aprende relações a partir dos dados e dos parâmetros.

## Escore de atenção

Em geral, os escoros são normalizados por uma função softmax. Assim, a soma dos pesos de atenção para as posições consideradas é 1.

Posições com peso alto influenciam mais a representação atual. Peso alto não prova causalidade ou explicação completa.

## Attention head

Uma cabeça de atenção aprende um modo de relacionar elementos. Múltiplas cabeças podem observar padrões diferentes em paralelo, como sintaxe, correspondência local ou contexto distante.

## Custo computacional

A atenção completa compara posições da sequência entre si. Quando o tamanho da sequência aumenta, o custo tende a crescer quadraticamente em memória e processamento.

Por isso, sistemas precisam considerar:

- limites de contexto;
- memória disponível;
- técnicas esparsas;
- cache;
- técnicas eficientes de atenção;
- resumo ou recuperação.

## Limitações

A atenção pode:

- distribuir peso de forma inadequada;
- perder texto relevante fora da janela;
- reproduzir padrões enviesados;
- parecer explicável apenas em nível superficial.

Mapas de atenção não devem ser apresentados como explicação definitiva da decisão de um modelo.