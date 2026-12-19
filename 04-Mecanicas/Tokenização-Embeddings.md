# Tokenização e embeddings

Tokenização e embeddings transformam dados brutos em uma representação adequada a um modelo.

## Tokenização

Tokenização divide uma entrada em unidades menores chamadas tokens. Em texto, um token pode representar uma palavra completa, parte de palavra, caractere ou símbolo.

Exemplos de unidades possíveis:

- palavra: `dados`;
- subpalavra: `dados`, `dado`;
- caractere: `d`, `a`, `d`, `o`, `s`;
- byte ou símbolo especial.

O mesmo vocabulário não é usado por todos os modelos. Portanto, o número de tokens de um texto pode variar.

## Por que a tokenização importa

Ela afeta:

- limite de contexto;
- custo;
- tratamento de palavras raras;
- divisão de idiomas;
- reconhecimento de código;
- geração de texto.

Palavras fora do vocabulário podem ser representadas por subpartes, mas essa decomposição nem sempre preserva o significado esperado.

## Embeddings

Um embedding é um vetor numérico que representa uma unidade ou conteúdo. Valores próximos em uma métrica podem indicar relação aprendida pelo modelo.

```text
"farinha" -> [0.12, -0.48, 0.31, ...]
"trigo"   -> [0.10, -0.45, 0.29, ...]
```

Os números em si não têm significado isolado; são interpretados pelas operações posteriores e pela geometria aprendida.

## Embeddings de tokens

Cada token pode estar associado a uma linha em uma tabela treinada. Quando o texto é processado, os embeddings passam por outras camadas e podem refletir o contexto.

## Embeddings de documentos

Textos completos podem ser transformados em vetores para busca semântica, classificação ou agrupamento.

Uma busca por embedding pode encontrar resultados relacionados sem repetir exatamente as palavras da consulta.

## Similaridade

Cosine similarity é uma medida comum. Ela compara direção e não a magnitude dos vetores.

Distância de embedding não garante:

- factualidade;
- autorização;
- ausência de viés;
- relevância para o usuário;
- proteção de dados.

## Pipeline típico

```text
documento -> limpeza -> divisão -> tokenização -> embedding -> índice
consulta -> tokenização -> embedding -> busca por similaridade -> resultados
```

A limpeza e a divisão de documentos devem preservar contexto suficiente. Um documento dividido em partes pequenas demais pode perder relações necessárias.