# Predição

Predição é o resultado produzido por um modelo a partir de uma entrada. Em modelos estatísticos, essa saída pode ser uma classe, número, vetor ou sequência.

## Tipos de saída

### Classificação

O modelo atribui uma entrada a uma categoria ou estimativa de probabilidade por categoria.

Exemplo: classificar uma mensagem como fraude ou não fraude.

### Regressão

O modelo prevê um valor contínuo.

Exemplo: estimar o tempo de espera de uma solicitação.

### Geração

O modelo produz uma sequência de tokens.

Exemplo: gerar uma resposta de atendimento baseada em documentos.

### Recuperação

O modelo ordena itens relevantes a partir de uma consulta.

Exemplo: recuperar artigos que podem responder uma pergunta.

## Probabilidade e confiança

Uma probabilidade produzida pelo modelo não garante que a resposta esteja correta. Ela deve ser calibrada e interpretada dentro do contexto da avaliação.

Sinais úteis incluem:

- margem entre alternativas;
- calibração em dados históricos;
- consistência entre execuções;
- fontes disponíveis;
- confirmação externa.

## Decisão

A predição é uma etapa antes da decisão. Uma organização precisa definir o que fazer com ela.

Exemplo: um modelo identifica 70% de risco de fraude:

- bloquear automaticamente acima de 95%;
- enviar para revisão entre 70% e 95%;
- seguir o fluxo normal abaixo de 70%.

Os limites devem considerar custo de erro e impacto sobre pessoas.

## Erro preditivo

Erros podem acontecer por:

- dados insuficientes;
- ruído;
- mudança de distribuição;
- vieses;
- vazamento;
- ambiguidade;
- ataques;
- defeitos de implementação.

A análise deve separar tipos de erro e seus efeitos, não apenas calcular uma média.

## Teste em produção

Após a implantação, acompanhe:

- taxa de previsões;
- distribuição de entradas;
- latência;
- custo;
- erros observados;
- mudança de comportamento;
- feedback humano;
- incidentes.

Uma predição estática pode deixar de ser adequada quando o ambiente muda.