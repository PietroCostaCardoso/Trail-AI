# Dados em sistemas de IA

Dados são exemplos usados para definir ou ajustar um sistema de aprendizado. A qualidade dos dados pode limitar um modelo mesmo quando o algoritmo é adequado. É como um estudante, os **dados** são tudo o que esse estudante leu, ouviu ou observou antes de fazer a prova. Sem dados, um modelo não tem base para reconhecer padrões, responder perguntas ou fazer previsões.

## O que são dados na prática?
Dados podem ser qualquer informação registrada que um sistema consiga processar, como:
* **Textos:** livros, artigos ou conversas
* **Imagens e vídeos:** fotos, ilustrações ou cenas em movimento.
* **Áudio:** falas, músicas, sons ambientes e gravações.
* **Tabelas e números:** registros de vendas, horários ou medições.

## Qualidade importa mais que quantidade
Quando você manda algo ruim não pode esperar que saia algo bom, "Lixo entra, Lixo sai". Então nem sempre quantidade ganha de qualidade, na maioria dos casos qualidade sempre ganha.

* **Dados incompletos ou desatualizados:** levam a respostas limitadas ou fora da realidade atual.
* **Dados enviesados:** se os exemplos históricos contêm preconceitos ou desigualdades, o modelo tende a reproduzir esses padrões.
* **Dados duplicados ou bagunçados:** atrapalham o aprendizado e podem fazer o sistema repetir erros comuns.

## Como os dados viram aprendizado?
Em vez de programar regras fixas para cada situação (como *"se acontecer X, faça Y"*), muitos sistemas de IA analisam milhares ou milhões de exemplos para encontrar **padrões**.

* **Exemplo simples:** para reconhecer um algo em uma foto, o sistema vê muitos exemplos antes de reconhecer e ajusta seus parâmetros internos até acertar com frequência.
* **Atenção:** o modelo não "entende" o mundo como uma pessoa; ele aprende relações estatísticas entre os exemplos que recebeu.

## Dados de treinamento

Dados de treinamento são usados para ajustar os parâmetros do modelo. Eles determinam quais padrões podem ser aprendidos.

Riscos comuns incluem:

- representatividade insuficiente;
- rótulos incorretos;
- viés histórico;
- vazamento de informação;
- duplicação;
- mudança de distribuição ao longo do tempo.

## Dados de validação

Dados de validação ajudam a comparar decisões de projeto, como arquitetura ou hiperparâmetros. O modelo não deve ser considerado plenamente independente desses dados, pois eles orientam escolhas durante o desenvolvimento.

## Dados de teste

Dados de teste fornecem uma estimativa final de desempenho em exemplos não usados para ajustar o modelo. O conjunto de teste deve permanecer isolado até que as principais decisões estejam encerradas.

## Divisão dos dados

Uma divisão simples pode ser:

```text
70% treinamento
15% validação
15% teste
```

## Resumo
* Dados são a base de aprendizado da maioria dos sistemas de IA.
* Padrões aprendidos dependem diretamente do que foi mostrado ao modelo.
* Cuidar da qualidade, da diversidade e da origem dos dados é um dos passos mais importantes em qualquer projeto de IA.