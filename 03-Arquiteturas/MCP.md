# Model Context Protocol (MCP)

Model Context Protocol, ou MCP, é um protocolo aberto para conectar modelos e aplicações a ferramentas e fontes de dados por meio de servidores padronizados.

Ele separa o cliente que usa o modelo do servidor que fornece capacidades, reduzindo integrações específicas e permitindo que ferramentas sejam descritas, descobertas e chamadas de forma consistente.

## Problema que resolve

Sem um protocolo comum, cada aplicação precisa implementar separadamente:

- descrição das ferramentas;
- formato dos argumentos;
- transporte;
- autorização;
- descoberta;
- tratamento de erros;
- contexto adicional.

MCP define uma forma comum de clientes e servidores cooperarem, mas não substitui regras de segurança ou validação.

## Principais conceitos

### Hosts

O host é a aplicação que oferece a experiência ao usuário, como um editor, um chat ou um sistema interno.

### Clientes

O cliente MCP se conecta a servidores e coordena as chamadas solicitadas pelo modelo ou pela aplicação.

### Servidores

O servidor MCP expõe recursos, ferramentas ou prompts predefinidos. Pode fornecer acesso a arquivos, bancos, APIs, repositórios ou serviços internos.

### Recursos

Recursos representam conteúdo que o cliente pode consultar, como documentos, registros ou arquivos.

### Ferramentas

Ferramentas são operações executáveis: buscar um chamado, criar uma issue, consultar estoque ou enviar uma mensagem.

### Prompts

Prompts reutilizáveis podem ser oferecidos pelo servidor para padronizar tarefas comuns.

## Fluxo típico

```text
usuário
  -> aplicação/host
  -> modelo decide que precisa de uma ferramenta
  -> cliente MCP descobre ou chama o servidor
  -> servidor valida autorização e executa
  -> cliente recebe o resultado
  -> modelo usa o resultado
  -> aplicação valida e responde
```

O modelo não recebe automaticamente acesso irrestrito ao servidor. A aplicação decide quais servidores, ferramentas e operações estão disponíveis.

## Escolha de ferramentas

Descreva ferramentas com nomes claros e esquemas explícitos:

- explique a ação;
- liste parâmetros obrigatórios;
- defina tipos e limites;
- indique efeitos colaterais;
- informe dados sensíveis;
- mantenha operações reversíveis separadas das irreversíveis.

Esquemas como JSON Schema ajudam a validar argumentos, mas não impedem uma ação de baixo nível mal construída.

## Segurança

MCP amplia a superfície de ataque porque ferramentas podem acessar sistemas reais.

Controles mínimos:

- autenticação forte;
- autorização por usuário e recurso;
- menor privilégio;
- aprovação humana para ações críticas;
- validação de entrada e saída;
- limites de quantidade e taxa;
- sandbox quando apropriado;
- logs sem dados secretos;
- isolamento de servidores;
- confirmação após ações com efeito externo.

O conteúdo retornado por uma ferramenta deve ser tratado como dado não confiável. Ele pode conter prompt injection.

## MCP e RAG

MCP e RAG resolvem problemas relacionados, mas diferentes:

| MCP | RAG |
|---|---|
| conecta ferramentas e dados por meio de servidores | prepara e recupera contexto para uma geração |
| pode realizar ações externas | normalmente responde a partir de fontes recuperadas |
| exige autorização e confirmação | exige indexação, busca e controle de documentos |

Uma aplicação pode usar os dois: RAG recupera documentos e MCP consulta sistemas ou executa operações autorizadas.

## Exemplos de uso

- servidor de repositório: buscar código e abrir issues;
- servidor de banco: consultar dados por um esquema limitado;
- servidor de documentos: recuperar documentos internos;
- servidor de tickets: listar chamados e atualizar status;
- servidor operacional: executar scripts aprovados.

Nem toda integração deve ser um servidor MCP. APIs simples e estáveis podem ser chamadas diretamente pela aplicação. Use MCP quando padronização, descoberta e interoperabilidade trazem benefícios.

## Riscos comuns

- fornecer uma ferramenta ampla como “executar SQL livre”;
- aceitar argumentos sem validação;
- misturar dados de ferramentas com instruções;
- reutilizar credenciais globais;
- logar conteúdo sensível;
- confiar cegamente no retorno do servidor;
- permitir que o modelo escolha ações irreversíveis;
- não versionar ferramentas e esquemas.

## Checklist antes da produção

- a ferramenta possui propósito único;
- cada chamada exige a menor autorização possível;
- argumentos são validados;
- erros não vazam dados;
- ações críticas exigem confirmação;
- o cliente controla quais servidores estão ativos;
- o sistema registra quem, o quê e quando;
- o comportamento é coberto por testes;
- existe fallback seguro;
- o servidor pode ser substituído ou desativado.
