# Arquitetura agêntica

Uma arquitetura agêntica organiza um sistema de IA em ciclos de ação: receber um objetivo, decidir o próximo passo, usar ferramentas ou consultar fontes, observar o resultado e repetir até concluir ou pedir ajuda.

## Componentes principais
* **Núcleo de decisão:** o modelo que interpreta o objetivo e escolhe qual ação tomar em seguida.
* **Memória ou estado:** registro do que já foi feito, encontrado ou decidido durante a execução.
* **Ferramentas:** ações externas que o sistema pode acionar (como buscar documentos, consultar um sistema ou executar uma operação).
* **Regras e limites:** critérios que definem o que pode ser feito, quantos passos tentar e quando parar.

## Como o ciclo funciona na prática
1. O sistema recebe um pedido ou tarefa.
2. Avalia o que já sabe e o que falta descobrir.
3. Aciona uma ferramenta ou busca informação, se necessário.
4. Lê o retorno e ajusta o próximo passo.
5. Entrega a resposta ou encerra quando atinge o objetivo ou o limite definido.

## Diferença para uma resposta única
Em uma interação simples de pergunta e resposta, o modelo gera uma saída direta a partir do que recebeu. Em uma arquitetura agêntica, o fluxo pode passar por várias etapas intermediárias e interações com sistemas externos antes da resposta final.

Questões sobre escolher entre fluxo fixo e agente, custos por etapa ou riscos de segurança têm pastas próprias na trilha.

Um agente pode consultar fontes por RAG e chamar ferramentas externas por integrações. Para padrões de integração, veja [MCP](MCP.md) e [RAG](RAG.md). Para acompanhar decisões e falhas em cada etapa, veja [Observabilidade](Observabilidade.md).