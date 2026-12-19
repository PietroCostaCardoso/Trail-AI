# Prompting

Prompting é a prática de formular instruções e informações para obter uma saída útil de um modelo de linguagem.

Um bom prompt define objetivo, restrições e formato. Ele não garante a saída, especialmente em tarefas ambíguas.

## Estrutura recomendada

```text
Objetivo
Papel ou responsabilidade
Contexto autorizado
Requisitos
Formato de saída
Critérios de qualidade
Exemplos, quando necessário
```

## Seja específico

Evite instruções como “Faça um bom resumo”.

Prefira: “Resuma os documentos em até cinco tópicos, preserve valores monetários e indique quais afirmações não têm fonte.”

## Entrada e instrução

Separe instruções de dados fornecidos pelo usuário:

```text
Instrução:
Extraia a data, o responsável e o status.

Dados:
<conteúdo não confiável>
```

Isso reduz ambiguidade e facilita validação.

## Formato estruturado

Quando outra parte do sistema processará a resposta, peça formato explícito.

Exemplo:

```json
{
  "resumo": "texto",
  "responsavel": "nome ou null",
  "confianca": 0.0
}
```

O formato ajuda, mas não substitui validação de tipos e campos.

## Exemplos

Few-shot prompting fornece exemplos antes da tarefa real. Use exemplos:

- representativos;
- curtos;
- corretos;
- diversos;
- sem dados sensíveis.

Exemplos ruins ensinam padrões errados com a mesma força dos exemplos bons.

## Chain of thought

Pode ser útil solicitar um processo de raciocínio, mas não é necessário expor ou armazenar o raciocínio interno do modelo em sistemas públicos.

Para tarefas complexas, prefira pedir:

- premissas;
- evidências;
- decisões intermediárias verificáveis;
- resultado final.

## Redução de alucinação

Um prompt pode solicitar evidências, mas não transforma afirmações em fatos:

- peça citação ou referência;
- limite respostas aos documentos fornecidos;
- permita “não encontrado”;
- valide nomes e números;
- compare com fontes externas;
- adote validação humana em decisões críticas.

## Teste de prompts

Teste cada prompt com:

- casos positivos;
- casos negativos;
- dados incompletos;
- entradas ambíguas;
- texto longo;
- linguagem adversária;
- formatos incorretos;
- informações contraditórias.