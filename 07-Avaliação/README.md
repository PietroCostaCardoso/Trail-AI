# Avaliação de sistemas de IA

Esta seção define como medir qualidade, detectar falhas e separar demonstrações de desempenho em produção.

## Conteúdos

- [Testes](Testes.md)
- [Alucinações](Alucinacoes.md)

## Objetivo da avaliação

Uma avaliação deve responder:

- o sistema resolve a tarefa;
- em quais condições;
- com quais tipos de erro;
- em qual custo;
- com qual risco;
- para quais grupos;
- em quais situações o sistema deve pedir ajuda.

## Métricas técnicas e de produto

Métricas técnicas incluem precisão, recall, F1, similaridade, latência e taxa de erro.

Métricas de produto incluem:

- tarefa concluída;
- tempo necessário;
- retrabalho;
- satisfação;
- interrupções humanas;
- incidentes;
- custo por resultado.

A métrica principal deve representar o objetivo real.

## Conjunto de testes

O conjunto de testes deve incluir exemplos representativos e casos extremos. Quando possível, mantenha-o separado dos dados usados para ajustar prompts, modelos ou regras.

## Avaliação contínua

Depois da implantação:

- monitore entradas;
- registre feedback;
- identifique deriva;
- compare versões;
- revise casos de erro;
- atualize testes;
- execute auditorias.

## Próxima seção

Depois de avaliar o comportamento, avance para [Segurança](../08-Segurança/README.md).