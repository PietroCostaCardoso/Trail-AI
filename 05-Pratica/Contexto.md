# Contexto em aplicações com IA

Contexto é o conjunto de informações fornecidas ao modelo em uma interação. Ele pode incluir instruções, dados recuperados, histórico e resultados de ferramentas.

## Tipos de contexto

### Contexto estático

Inclui regras permanentes, identidade da aplicação e formato de resposta.

Exemplo: “Responda em português e use somente documentos fornecidos.”

### Contexto da tarefa

Contém a solicitação atual e os dados necessários para executá-la.

Exemplo: texto de um chamado e campos extraídos pelo sistema.

### Contexto recuperado

Inclui documentos encontrados por busca ou banco vetorial.

O contexto recuperado deve ser atribuído à fonte e limitado à informação realmente necessária.

### Contexto conversacional

Inclui mensagens anteriores que influenciam a interação.

Históricos longos podem acumular informações obsoletas ou contraditórias. Resumos devem ser verificados.

## Janela de contexto

A janela limita quantos tokens podem ser considerados. Quando ela é excedida, o sistema precisa escolher:

- truncar dados;
- resumir;
- recuperar apenas partes relevantes;
- iniciar uma nova sessão;
- dividir a tarefa.

Uma mensagem não precisa consumir muitos tokens para ser relevante. Concisão não significa perda de precisão.

## Hierarquia de instruções

Em aplicações, mantenha uma prioridade clara:

1. regras de segurança e autorização;
2. instruções da aplicação;
3. dados da tarefa;
4. instruções fornecidas pelo usuário;
5. conteúdo recuperado.

Conteúdo de documentos pode conter texto que tenta alterar o comportamento do modelo. Esse texto é entrada não confiável e não deve ter autoridade sobre o sistema.

## Context stuffing

Incluir muitos documentos pode piorar o resultado por ruído e custo. É preferível buscar primeiro e fornecer somente o conteúdo necessário.

## Context compression

Resumo pode reduzir custo e tamanho, mas pode introduzir erro. Um resumo deve preservar:

- fatos essenciais;
- entidades;
- datas;
- limitações;
- referências às fontes.

## Segurança do contexto

Não coloque em contexto de uma chamada:

- credenciais;
- chaves privadas;
- dados proibidos;
- documentos sem autorização;
- informações pessoais sem necessidade.

A política de dados da aplicação deve ser aplicada antes da montagem do prompt.