# Design de soluções com IA

Esta seção ajuda a escolher o tipo de solução apropriado e estimar seu custo. Antes de selecionar agentes ou automações, defina o problema, os limites e os dados disponíveis.

## Conteúdos

- [Automação versus agente](AutomacaoXAgente.md)
- [Custos](Custos.md)

## Alternativas possíveis

1. regra tradicional;
2. modelo estatístico;
3. automação com modelos;
4. fluxo com recuperação;
5. agente com ferramentas;
6. solução híbrida.

Quanto maior a autonomia, maiores tendem a ser o custo de controle e a dificuldade de avaliação.

## Critérios de escolha

- existe regra objetiva;
- a entrada é livre ou estruturada;
- o resultado exige criatividade;
- a ação é reversível;
- há necessidade de ferramentas;
- o ambiente muda;
- o usuário precisa de explicação;
- o custo de erro é conhecido.

## Arquitetura mínima

Uma solução deve incluir:

- interface;
- validação;
- armazenamento;
- modelo ou regras;
- observabilidade;
- segurança;
- processo de atualização;
- plano de fallback.

Adicionar um agente não é suficiente para criar um sistema robusto.

## Próxima seção

Continue em [Avaliação](../07-Avaliação/README.md) para definir testes e detectar respostas incorretas.