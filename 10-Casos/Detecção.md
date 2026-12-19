# Caso: detecção

Este caso aborda sistemas que identificam padrões de risco, como fraude, conteúdo anômalo ou entrada suspeita.

## Objetivo

Priorizar casos para revisão e reduzir exposição a comportamento indesejado. A detecção não deve ser usada como julgamento automático sem processo adequado.

## Entradas

- evento ou transação;
- histórico da conta;
- contexto conhecido;
- regras do produto;
- sinais externos autorizados.

## Saída

- score;
- classificação;
- fatores associados;
- ação recomendada;
- nível de confiança;
- justificativa limitada.

## Arquitetura

```text
evento -> validação -> features -> modelo -> threshold -> ação
                                      |
                                  revisão humana
```

## Lógica de decisão

Limites podem ser configurados por custo e risco:

- alta confiança: bloquear ou revisar imediatamente;
- confiança média: enviar para revisão;
- baixa confiança: seguir fluxo normal;
- dados insuficientes: solicitar informação.

Os thresholds devem ser definidos com dados representativos.

## Dados

Evite vazamento. Informações que só ficam disponíveis após o resultado não podem ser usadas na detecção anterior.

Monitore:

- distribuição;
- recalibração;
- drift;
- duplicação;
- enviesamento;
- volume de exceções.

## Testes

- casos positivos conhecidos;
- falsos positivos;
- eventos raros;
- mudança de comportamento;
- dados incompletos;
- dados adversariais;
- grupos protegidos;
- escala e latência.

## Explicação

Uma explicação pode listar fatores associados ao score, mas não deve afirmar que fatores são causa.

Para decisões críticas, mantenha:

- base da análise;
- dados usados;
- responsável;
- possibilidade de contestação;
- revisão humana.

## Métricas

- recall;
- precision;
- taxa de falso positivo;
- custo por caso;
- tempo de revisão;
- impacto por grupo;
- fraude evitada;
- processos contestados.

## Limites

Um modelo de detecção é uma ferramenta de triagem. Não é justificativa suficiente para decisão automática sem direitos, regras e supervisão adequados.