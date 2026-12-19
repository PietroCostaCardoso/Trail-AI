# Caso: atendimento inteligente

Este caso apresenta uma assistência para responder dúvidas e encaminhar solicitações de clientes ou usuários internos.

## Objetivo

Reduzir tempo de resposta e garantir que a equipe receba informações essenciais. O sistema não deve prometer ações que não pode executar.

## Entradas

- mensagem do usuário;
- histórico autorizado;
- artigos ou documentos;
- dados da conta;
- status de solicitações;
- identidade do atendente.

## Saída

O sistema pode produzir:

- resposta;
- resumo do chamado;
- categoria;
- campos extraídos;
- documentos consultados;
- sugestão de encaminhamento.

## Arquitetura

```text
mensagem -> validação -> busca de documentos -> modelo -> validação
                                                     |
                         resposta ou ação aguardando autorização
```

## Componentes

### Recuperação

Procura documentos relevantes e registra fonte.

### Modelo

Redige uma resposta baseada no contexto recuperado.

### Validação

Confere formato, referências, dados pessoais e afirmações críticas.

### Encaminhamento

Aplica regras de categoria e prioridade.

## Testes

- pergunta com documento encontrado;
- pergunta sem resposta;
- documento contraditório;
- pedido de alteração de conta;
- dados sensíveis;
- linguagem ambígua;
- alta carga;
- documento externo tentando alterar instruções.

## Segurança

- restrinja dados da conta por autorização;
- não permita que o usuário altere regras;
- registre documentos recuperados;
- confirme ações de alteração;
- limite informações em logs.

## Métricas

- resolução no primeiro atendimento;
- precisão das citações;
- encaminhamento correto;
- tempo de resposta;
- retrabalho;
- taxa de alucinação;
- aprovação humana.

## Limites

O sistema pode sugerir uma resposta, mas decisões financeiras, jurídicas ou médicas devem seguir controles específicos e revisão competente.