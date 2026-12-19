# Alinhamento

Alinhamento é o processo de adaptar um modelo para que seu comportamento siga instruções, preferências e restrições estabelecidas pelo projeto.

Ele não garante moralidade ou verdade. O objetivo depende do conjunto de dados, das políticas e dos critérios usados no treinamento.

## O que pode ser alinhado

- seguir instruções;
- evitar conteúdo perigoso;
- manter um formato;
- declarar incerteza;
- recusar pedidos indevidos;
- preferir respostas úteis;
- respeitar regras da organização;
- usar ferramentas de forma segura.

## Pré-treinamento

No pré-treinamento, o modelo aprende padrões gerais em uma grande coleção de dados. A previsão do próximo token é apenas um dos objetivos possíveis.

Esse estágio cria capacidades gerais, mas não define sozinho como o sistema deve se comportar em uma aplicação.

## Ajuste supervisionado

O ajuste supervisionado usa exemplos de instrução e resposta desejada. Eles podem ensinar estilo, formato e tarefa.

O resultado depende da qualidade dos exemplos. Respostas consideradas aceitáveis por um grupo podem não representar todas as necessidades dos usuários.

## RLHF

RLHF, ou reinforcement learning from human feedback, usa preferências humanas para treinar um modelo de recompensa. Essa recompensa orienta o ajuste do modelo principal.

Etapas gerais:

1. coletar respostas alternativas;
2. solicitar comparações humanas;
3. treinar um modelo de recompensa;
4. otimizar o modelo de linguagem;
5. avaliar efeitos colaterais.

O processo pode reforçar respostas que parecem melhores aos avaliadores, mesmo sem serem factualmente corretas.

## DPO e métodos semelhantes

Métodos como Direct Preference Optimization utilizam comparações de preferência sem o mesmo loop de um algoritmo tradicional de reforço. Os detalhes variam, mas o objetivo continua a ser ajustar o modelo a preferências escolhidas.

## Trade-offs

Alinhamento pode causar:

- recusa excessiva;
- reforço de vieses dos avaliadores;
- comportamento inconsistente;
- dependência de uma cultura específica;
- dificuldade de auditoria.

Por isso, o alinhamento deve ser acompanhado por testes de segurança, avaliação por domínio e feedback de usuários reais.

## Camadas de controle

Um modelo alinhado não substitui controles externos. Uma aplicação pode combinar:

- instruções de sistema;
- filtros;
- recuperação confiável;
- validação de ferramentas;
- políticas de acesso;
- monitoramento.