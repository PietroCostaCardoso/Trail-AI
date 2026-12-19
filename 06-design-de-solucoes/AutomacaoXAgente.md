# Automação tradicional versus agente

Automação tradicional executa passos definidos. Agentes de IA podem interpretar objetivos e escolher ações, mas sua autonomia exige mais controles.

## Automação tradicional

Uma automação tradicional usa regras explícitas, APIs e fluxos conhecidos.

Exemplo:

```text
receber pedido -> validar campos -> consultar estoque -> gerar nota
```

Vantagens:

- comportamento previsível;
- fácil auditoria;
- baixo custo;
- erros mais fáceis de isolar.

Limitações:

- difícil lidar com linguagem ambígua;
- exige regras para muitas exceções;
- manutenção cresce com o número de cenários.

## Fluxo assistido por modelo

O modelo pode interpretar entrada ou produzir conteúdo dentro de uma sequência definida.

Exemplo:

```text
classificar chamado -> preencher campos -> sugerir resposta -> enviar
```

O modelo auxilia uma etapa, enquanto o fluxo continua determinístico.

## Agente

Um agente pode:

- interpretar uma meta;
- planejar passos;
- selecionar ferramentas;
- observar resultados;
- repetir ou corrigir ações.

Vantagens:

- adaptação a entradas variadas;
- integração entre várias fontes;
- capacidade de decompor tarefas.

Limitações:

- comportamento menos previsível;
- mais chamadas ao modelo;
- maior custo;
- loops;
- uso indevido de ferramentas;
- dificuldade de auditoria.

## Quando escolher cada opção

Use automação tradicional quando:

- as regras são conhecidas;
- o custo de erro é alto;
- a entrada é estruturada;
- uma solução determinística existe.

Use modelo assistido quando:

- é necessário interpretar linguagem;
- o formato de saída pode ser validado;
- uma pessoa revisa ou uma regra verifica o resultado.

Use agente quando:

- há ferramentas necessárias;
- o objetivo permite variações;
- o ambiente fornece feedback;
- controles de autorização e custo são robustos;
- a avaliação mede conclusão da tarefa.

## Padrão seguro

Mesmo em uma arquitetura agêntica, mantenha componentes determinísticos para:

- autenticação;
- autorização;
- limites de gasto;
- validação de parâmetros;
- confirmação humana;
- auditoria;
- rollback.