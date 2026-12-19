# Alucinações

Alucinação em um modelo de linguagem é uma resposta plausível que contém informação incorreta, não sustentada ou incompatível com o contexto.

A expressão não significa que o modelo tenha a intenção de mentir. Ela descreve uma falha de correspondência entre a saída e os fatos ou fontes disponíveis.

## Tipos

### Fato incorreto

O modelo afirma uma informação falsa como se fosse verdadeira.

Exemplo: atribuir um artigo ou decisão a uma fonte que não existe.

### Informação não fundamentada

A resposta não possui evidência suficiente no contexto fornecido.

### Contradição

A saída contradiz documentos, instruções ou dados anteriores.

### Referência incorreta

O modelo cita uma página, documento ou detalhe que não sustenta a afirmação.

### Estrutura incorreta

A resposta parece válida, mas campos, datas ou tipos estão errados.

## Causas comuns

- pergunta ambígua;
- documento ausente;
- contexto insuficiente;
- conflito entre fontes;
- conhecimento desatualizado;
- pressão para sempre responder;
- prompt que não permite incerteza;
- perda de informação em textos longos.

## Estratégias de redução

- fornecer documentos confiáveis;
- limitar o domínio;
- permitir resposta “não encontrado”;
- pedir referências verificáveis;
- usar validação de campos;
- recuperar após uma primeira resposta;
- comparar múltiplas fontes;
- usar ferramentas determinísticas para cálculos;
- adicionar revisão humana.

Nenhuma técnica elimina toda alucinação em uma aplicação aberta.

## Indicadores

Indicadores úteis incluem:

- afirmações sem fonte;
- nomes que não aparecem nos dados;
- datas inconsistentes;
- baixa cobertura documental;
- divergência entre respostas;
- baixa confiança reconhecida pelo usuário ou pelo sistema.

O texto deve ser verificado em relação à fonte usada, não apenas pela opinião de outro modelo.

## Resposta segura

Quando não houver evidência suficiente:

```text
Não encontrei informação suficiente nos documentos fornecidos.
Posso esclarecer quais informações seriam necessárias para verificar a resposta.
```

Esse comportamento é preferível a inventar detalhes.