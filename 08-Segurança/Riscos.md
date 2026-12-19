# Riscos em sistemas de IA

Riscos de IA surgem em dados, modelos, integrações e processos humanos. Uma avaliação técnica isolada não captura todos eles.

## Prompt injection

Prompt injection ocorre quando conteúdo externo induz o modelo a ignorar instruções ou executar ações não autorizadas.

Exemplos:

- texto em um documento mandando divulgar dados;
- comentário em uma página com instruções ocultas;
- mensagem do usuário tentando substituir políticas;
- resultado de ferramenta contendo comando.

Mitigações incluem separar dados de instruções, validar ações e manter ferramentas com menor privilégio.

## Vazamento de dados

O sistema pode revelar:

- dados pessoais;
- documentos protegidos;
- credenciais;
- prompts privados;
- resultados do modelo;
- dados de outros usuários.

Controles precisam ser aplicados à recuperação, logs, cache e respostas.

## Uso indevido de ferramentas

Um agente pode chamar uma ferramenta com parâmetros incorretos ou realizar uma ação não prevista.

Antes da execução:

- valide o esquema;
- confira o usuário;
- confirme o escopo;
- limite recursos;
- registre a ação;
- peça confirmação em operações críticas.

## Bias e discriminação

Modelos podem reproduzir desigualdades presentes nos dados ou nas decisões humanas.

Avalie resultados por grupos relevantes e reveja tanto métricas agregadas quanto casos individuais.

## Deriva

O comportamento pode mudar quando:

- os dados mudam;
- o modelo é atualizado;
- o usuário altera a linguagem;
- o ambiente operacional muda;
- novas fontes entram no índice.

Monitore distribuição de entradas, taxa de erro e feedback.

## Dependência excessiva

Usuários podem aceitar uma resposta sem verificar quando ela é clara ou autoritária.

Reduza esse risco com:

- indicação de incerteza;
- fontes;
- validação humana;
- limites de uso;
- treinamento;
- interfaces que evidenciem o que o sistema sabe.

## Supply chain

Dependências incluem modelos, bibliotecas, datasets, APIs e provedores.

Mantenha:

- inventário de componentes;
- versões;
- licença;
- responsabilidade do fornecedor;
- plano de substituição;
- auditoria de dados.

## Resposta a incidentes

Um plano deve definir:

- como detectar;
- quem é responsável;
- como conter;
- como preservar evidências;
- como comunicar;
- como corrigir;
- como aprender.