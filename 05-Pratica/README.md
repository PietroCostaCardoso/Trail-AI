# Prática com modelos de linguagem

Esta seção reúne técnicas para organizar informações e instruções em aplicações com LLMs. O foco é a interação aplicada, não o treinamento interno do modelo.

## Conteúdos

- [Contexto](Contexto.md)
- [Prompting](Prompting.md)
- [Fluxos de trabalho](Fluxos-de-Trabalho.md)

## Princípio central

Uma aplicação confiável separa:

- instruções permanentes;
- dados da tarefa;
- informações recuperadas;
- estado da conversa;
- ferramentas disponíveis;
- critérios de validação.

Misturar todas essas partes em uma única mensagem textual dificulta manutenção e segurança.

## Estrutura mínima de uma chamada

```text
sistema -> objetivo e regras
contexto -> documentos ou dados da tarefa
entrada -> solicitação do usuário
formato -> saída esperada
validação -> regras antes de aceitar ou executar
```

## Boas práticas

- informar o objetivo de forma explícita;
- limitar informações ao necessário;
- usar formatos estruturados;
- fornecer exemplos representativos;
- separar dados de instruções;
- validar resultados antes de uma ação;
- registrar entradas sensíveis;
- testar casos negativos.

## Quando não usar prompt

Regras determinísticas devem preferencialmente ser implementadas em código. Exemplos:

- validação de CPF;
- cálculo de impostos;
- verificação de permissões;
- operações matemáticas exatas;
- aplicação de uma política conhecida.

O modelo pode participar da interface ou da interpretação, mas não precisa recalcular a regra.

## Próxima seção

Depois de estruturar a prática, avance para [Design de soluções](../06-design-de-solucoes/README.md) para decidir entre automação tradicional e agentes.