# Segurança em sistemas de IA

Segurança envolve prevenir abuso, limitar acesso, proteger dados e garantir que ações automatizadas não excedam sua autorização.

## Conteúdos

- [Riscos](Riscos.md)

## Superfície de risco

Uma aplicação com IA pode ser exposta por:

- entradas públicas;
- documentos recuperados;
- histórico de conversa;
- ferramentas;
- APIs;
- agentes;
- plugins;
- dados de treinamento;
- logs;
- modelos ou inferência.

## Controles fundamentais

- autenticação;
- autorização;
- menor privilégio;
- validação de entrada;
- validação de saída;
- sandbox para ferramentas;
- limite de recursos;
- criptografia;
- retenção limitada;
- auditoria;
- plano de incidente.

## Segurança por camada

| Camada | Controle |
|---|---|
| Usuário | autenticação e permissões |
| Interface | validação e rate limit |
| Prompt | separação de dados e instruções |
| Modelo | filtros e avaliação |
| Recuperação | controle de documentos |
| Ferramentas | autorização e argumentos validados |
| Dados | criptografia e retenção |
| Operação | monitoramento e resposta |

## Falha segura

Quando ocorre erro ou dúvida, o sistema deve:

- interromper a ação;
- preservar o registro necessário;
- negar acesso indevido;
- informar o usuário;
- permitir revisão;
- evitar repetição automática.

## Próxima seção

Continue em [Ética](../09-Etica/README.md) para relacionar tecnologia, direitos e regulamentação.