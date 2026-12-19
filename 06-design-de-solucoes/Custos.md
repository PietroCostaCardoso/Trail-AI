# Custos de soluções com IA

O custo de uma solução não se limita ao preço por token. Inclui infraestrutura, recuperação, armazenamento, avaliação, operação e revisão humana.

## Componentes de custo

### Inferência

Pode ser cobrada por token de entrada e saída. Modelos maiores ou modos de raciocínio podem ter custos diferentes.

Considere também:

- chamadas de ferramentas;
- múltiplas tentativas;
- contexto longo;
- paralelismo;
- cache;
- latência.

### Dados e índice

Uma arquitetura RAG pode exigir:

- armazenamento de documentos;
- processamento e embeddings;
- índice vetorial;
- atualizações;
- remoção e retenção.

### Desenvolvimento

Inclui:

- engenharia de prompts;
- integração;
- datasets de teste;
- avaliação;
- documentação;
- treinamento da equipe.

### Operação

Inclui:

- monitoramento;
- suporte;
- incidentes;
- auditoria;
- atualizações de modelo;
- manutenção de APIs.

## Métrica de custo por tarefa

Uma métrica útil é:

```text
custo médio por tarefa concluída
= custo total da infraestrutura e do modelo
/ número de tarefas concluídas
```

Tarefas tentadas e não concluídas também precisam entrar no cálculo.

## Redução de custo

Opções comuns:

- cache de resultados;
- prompts menores;
- modelos menores para classificação;
- recuperação mais precisa;
- limite de saída;
- regras para casos simples;
- loteamento;
- retrabalho controlado;
- fallback para soluções tradicionais.

A economia não pode degradar segurança ou qualidade além do limite aceitável.

## Dimensionamento

Estime:

1. usuários ou chamadas por período;
2. tokens médios de entrada;
3. tokens médios de saída;
4. taxa de ferramentas;
5. taxa de erro e repetição;
6. pico esperado;
7. objetivo de latência.

Use um piloto para medir valores reais antes de escalar.

## Análise de retorno

Compare o custo da solução com:

- tempo economizado;
- redução de erro;
- receita ou produtividade;
- satisfação;
- custo de revisão humana;
- risco evitado.

Nem toda solução precisa gerar ganho direto. Ela pode ser justificada por qualidade, segurança ou disponibilidade.