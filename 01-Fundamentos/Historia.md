# História da Inteligência Artificial
A história da IA combina matemática, dados, capacidade computacional e engenharia de software. Mudanças rápidas em uma dessas áreas costumam compensar limitações temporárias em outras.

## 1950: Alan Turing, "máquinas podem pensar?" e o Jogo da Imitação

Em 1950, o matemático britânico **Alan Turing** publicou o artigo *"Computing Machinery and Intelligence"*, abrindo com a pergunta direta: **"As máquinas podem pensar?"**. Como "pensar" pode gerar debates longos sobre consciência ou mente humana, Turing propôs um teste prático de comportamento: o **Jogo da Imitação**.

### Como o Jogo da Imitação funciona
* **A dinâmica:** um avaliador humano conversa por texto (sem ver nem ouvir os outros lados) com dois participantes: uma pessoa e um computador.
* **O objetivo:** o avaliador tenta descobrir quem é a pessoa e quem é a máquina apenas pelas respostas.
* **A ideia por trás:** em vez de tentar definir o que é "pensar", Turing sugeriu observar se a máquina consegue sustentar uma conversa convincente a ponto de confundir o avaliador.

Na mesma época, os primeiros sistemas simbólicos e jogos tentavam representar o raciocínio por meio de regras formais. Isso funciona bem em cenários bem delimitados, mas fica difícil de manter quando o problema é amplo, flexível ou cheio de exceções.

## 1990–2000: a força do Machine Learning clássico

Entre os anos 1990 e 2000, o foco ganhou muita força com o **Machine Learning clássico**. Em vez de escrever milhares de regras manuais para cada caso, os sistemas passaram a aprender padrões diretamente de dados estruturados e estatísticas.

* **Exemplos comuns:** filtros de spam, sistemas de recomendação, detecção de fraude, análise de crédito e previsões baseadas em tabelas.
* **O avanço:** modelos estatísticos passaram a ser ajustados a exemplos históricos, tornando-se mais adaptáveis do que regras rígidas, embora ainda dependessem bastante de preparação manual dos dados e de variáveis bem definidas por especialistas.

## 2012:Deep Learning

Por décadas, redes neurais artificiais alternaram fases de avanço e períodos de menor investimento (os chamados "invernos da IA"). Em **2012**, o **Deep Learning** (aprendizado profundo, baseado em redes neurais com várias camadas) ganhou destaque global, especialmente em **visão computacional** e reconhecimento de padrões complexos.

O que destravou essa virada foi a combinação de três fatores:
* **Mais capacidade computacional** (uso mais intenso de GPUs, acelerando cálculos em paralelo);
* **Mais dados disponíveis** para treinar redes maiores;
* **Melhorias técnicas no treinamento** de redes com mais camadas.

A partir daí, sistemas passaram a aprender representações diretamente de imagens, áudio e grandes volumes de dados sem depender tanto de extração manual de características.

## 2018–2022: a era das LLMs e modelos fundacionais

Entre **2018 e 2022**, avanços na arquitetura *Transformer* e o aumento da escala de treinamento impulsionaram os **LLMs** (*Large Language Models*, ou grandes modelos de linguagem) e os **modelos fundacionais**.

* **Como mudou o uso:** em vez de treinar um modelo do zero para cada tarefa isolada, tornou-se comum treinar modelos grandes em bases amplas e adaptá-los para resumir textos, responder perguntas, traduzir, apoiar na escrita ou gerar código.
* **Oportunidade e risco:** a versatilidade aumentou muito o leque de aplicações, mas também ampliou desafios como respostas incorretas apresentadas com segurança, custos de execução e necessidade de validação.

## IA em produção

Levar IA para o uso real exige mais do que ir bem em testes controlados. Na prática, uma solução precisa lidar com:

* **Latência e custo:** tempo de resposta e gasto financeiro por uso;
* **Privacidade e retenção de dados:** onde os dados passam, ficam salvos ou são usados;
* **Monitoramento:** acompanhar qualidade, erros e mudanças no uso ao longo do tempo;
* **Atualizações:** manter o sistema alinhado sem quebrar o que já funciona;
* **Auditoria:** rastrear comportamentos, fontes e decisões críticas;
* **Disponibilidade:** estabilidade quando o sistema é acessado continuamente;
* **Comportamento fora da distribuição normal:** como o modelo reage a pedidos incomuns, ambíguos ou nunca vistos nos exemplos principais.

## Ciclos de expectativa

A história da IA é marcada por ondas de grande entusiasmo seguidas por períodos de frustração ou menor investimento. Esses ciclos mostram que uma demonstração impressionante em laboratório não garante resultado confiável no dia a dia.

Por isso, faz sentido separar **demonstrações controladas** (quando tudo corre no cenário ideal) de **desempenho real** (quando o sistema enfrenta usuários variados, dados imperfeitos e exigências contínuas).