# Observabilidade de sistemas com IA

Observabilidade permite entender o que aconteceu em uma execução, por que aconteceu e como melhorar o sistema.

Logs comuns de aplicação não são suficientes para agentes e sistemas de recuperação. É necessário registrar o fluxo entre entrada, decisão, contexto, ferramentas e resultado.

## O que observar

### Uso

- solicitações por usuário ou categoria;
- taxa de conclusão;
- tarefas iniciadas e abandonadas;
- volume de tokens;
- chamadas de ferramentas;
- custo por tarefa.

### Qualidade

- taxa de respostas corretas;
- resposta sem evidência;
- citações incorretas;
- ações erradas;
- pedidos de esclarecimento;
- feedback positivo e negativo.

### Operação

- latência por etapa;
- disponibilidade;
- erros;
- timeout;
- filas;
- uso de recursos;
- taxa de fallback.

### Segurança

- tentativas de desvio;
- bloqueios;
- dados recusados;
- ações críticas;
- violações de autorização;
- erros de validação.

## Registros úteis

Uma execução pode registrar:

- identificador da sessão;
- versão do modelo;
- versão do prompt ou fluxo;
- parâmetros relevantes;
- documentos recuperados;
- ferramentas chamadas;
- argumentos validados;
- resultado produzido;
- decisão de aprovação ou bloqueio;
- tempo e custo;
- avaliação automática ou humana.

Evite registrar dados desnecessários. Dados sensíveis devem ser mascarados, cifrados ou excluídos conforme a política.

## Tracing

Tracing representa uma tarefa como uma sequência de etapas com início e fim.

```text
requisição
  -> recuperação
     -> busca
     -> re-ranking
  -> geração
  -> validação
  -> ação
  -> resposta
```

Cada etapa deve incluir duração, status e metadados não sensíveis. Isso permite encontrar gargalos e localizar falhas sem reexecutar toda a interação.

## Métricas de produto

Avalie o resultado real da tarefa, não apenas a qualidade textual:

- tarefa concluída;
- tempo até conclusão;
- retrabalho;
- escalação humana;
- número de correções;
- custo por resultado;
- impacto de uma ação incorreta.

Uma resposta rápida pode não ser útil; uma resposta correta pode ser cara demais ou chegar tarde.

## Correlação

Use uma chave de correlação para relacionar:

- interface;
- API;
- recuperação;
- modelo;
- ferramenta;
- confirmação;
- auditoria;
- feedback do usuário.

Isso é importante para agentes, pois uma única solicitação pode gerar várias chamadas.

## Alertas

Configure alertas para mudanças relevantes:

- aumento de latência;
- aumento de custo;
- queda em conclusão;
- aumento de respostas sem evidência;
- falhas repetidas de ferramenta;
- bloqueios de segurança;
- divergência entre versões;
- deriva de dados.

Um alerta precisa indicar ação possível. Evite notificações sem responsável ou critério de resposta.

## Privacidade

Defina:

- quais dados podem ser registrados;
- por quanto tempo;
- quem pode acessá-los;
- como exportar ou apagar;
- como separar ambientes;
- como evitar logs em prompt, saída e ferramentas.

Observabilidade não deve criar uma cópia descontrolada dos dados que o sistema pretende proteger.

## Avaliação contínua

Combine amostragem com avaliação automática e revisão humana:

1. colecione casos representativos;
2. preserve a autorização necessária;
3. avalie as etapas e o resultado;
4. agrupe causas comuns;
5. registre regressões;
6. altere prompts, dados ou fluxos;
7. compare versões;
8. monitorar novamente.

Observabilidade responde a “o que aconteceu?”. Avaliação responde a “foi bom?”. Juntas, permitem melhorias controladas.
