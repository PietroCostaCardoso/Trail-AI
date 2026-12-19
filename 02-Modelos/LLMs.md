# Modelos de linguagem grandes
Large Language Models, ou LLMs é a IA voltada apenas para entender e criar textos ou codigos.

## Como funcionam em alto nível

Um LLM processa texto dividido em tokens. Durante a geração, o modelo prevê uma distribuição de possíveis próximos tokens e escolhe um deles por um método de amostragem ou por uma estratégia determinística.

```text
texto -> tokens -> contexto -> distribuição -> texto gerado
```
O significado não é armazenado da mesma forma que em um banco de dados. Ele emerge de padrões aprendidos por parâmetros ajustados durante o treinamento.

## Tokens e contexto

- **Token:** unidade usada pelo modelo para representar segmentos de texto.
- **Janela de contexto:** quantidade máxima de tokens considerada em uma interação.
- **Limite de contexto:** restrição física ou prática para entrada e saída.

Palavras diferentes podem ter custos de token diferentes. Textos longos podem exigir resumo ou recuperação de informações antes da chamada ao modelo.

## Tarefas possíveis

LLMs podem ser utilizados para:

- resumir documentos;
- extrair campos estruturados;
- responder perguntas com contexto;
- traduzir texto;
- criar rascunhos;
- explicar conteúdo;
- produzir código;
- classificar mensagens;
- planejar ações em sistemas externos.

Nem toda tarefa deve usar geração livre. Quando existe uma regra precisa, componentes determinísticos podem ser mais confiáveis.

## Alucinação

Uma alucinação ocorre quando o modelo apresenta uma afirmação incorreta ou não sustentada com aparência plausível.

Ela pode acontecer por:

- dados ausentes no contexto;
- ambiguidade da pergunta;
- conflito entre fontes;
- perda de informação em textos longos;
- pressão para responder;
- conhecimento desatualizado.

Recuperação de documentos e validação não eliminam completamente o problema, mas podem reduzir respostas sem base.

## Prompt, contexto e conhecimento

O comportamento pode depender de:

- instruções fornecidas no prompt;
- exemplos disponíveis;
- documentos recuperados;
- histórico da conversa;
- ferramentas habilitadas;
- políticas do serviço.

O modelo não deve ser tratado como a fonte final de fatos. Fontes externas devem ser registradas e verificadas quando há exigência de precisão.

## Parâmetros importantes

### Temperatura

Controla a aleatoriedade da seleção de tokens. Valores baixos tendem a respostas mais previsíveis; valores altos aumentam variedade.

### Limite de saída

Define a quantidade máxima de conteúdo gerado. É necessário prever esse limite em custos e UX.

### Sampling

Top-k e top-p são exemplos de técnicas que restringem quais tokens podem ser considerados. Nem todas as APIs oferecem os mesmos controles.

## Avaliação

Avalie LLMs com um conjunto representativo e uma métrica ligada ao resultado:

- extração: precisão dos campos e formato;
- classificação: precisão, recall e F1;
- geração: cobertura, fidelidade e utilidade;
- agente: conclusão correta da tarefa e segurança das ações.

Exemplos isolados não são suficientes para afirmar qualidade em produção.