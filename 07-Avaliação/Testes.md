# Testes para sistemas de IA

Testes devem verificar não apenas respostas corretas, mas formato, segurança, consistência e comportamento em casos extremos.

## Níveis de teste

### Testes unitários

Validam componentes isolados:

- limpeza de entrada;
- parsing;
- chamada de ferramenta;
- validação de schema;
- regras de autorização.

### Testes de integração

Validam a comunicação entre componentes:

- recuperação e modelo;
- modelo e ferramenta;
- API e banco;
- fila e orquestrador.

### Testes de ponta a ponta

Verificam a conclusão da tarefa em uma execução realista.

Exemplo: um usuário solicita uma ação, o sistema consulta dados, solicita confirmação e registra o resultado.

## Dataset de avaliação

Um bom dataset deve conter:

- casos comuns;
- casos raros;
- dados incompletos;
- entradas ambíguas;
- respostas sem evidência;
- conflitos;
- tentativas de desvio;
- dados em idiomas diferentes;
- diferentes perfis de usuário.

Rotulagem deve registrar o motivo da resposta esperada e não apenas um texto de referência.

## Métricas por tarefa

### Extração

- campos corretos;
- tipos válidos;
- ausência ou presença incorreta;
- precisão em valores críticos.

### Classificação

- matriz de confusão;
- precisão;
- recall;
- F1;
- calibração.

### Geração

- fidelidade às fontes;
- cobertura;
- utilidade;
- concisão;
- formato;
- referência correta.

### Agente

- tarefa concluída;
- ações corretas;
- ações não autorizadas;
- número de passos;
- custo;
- falha segura.

### Recuperação e RAG

- recall dos documentos relevantes;
- precisão dos resultados recuperados;
- posicionamento dos documentos certos;
- cobertura do contexto;
- fidelidade da resposta às fontes;
- presença e correção das citações;
- resposta adequada quando não há evidência;
- tratamento de documentos antigos ou contraditórios.

## Testes adversariais

Inclua:

- instruções dentro de documentos;
- comandos contraditórios;
- campos inesperados;
- texto malicioso;
- tentativas de extrair informações;
- entrada excessivamente longa;
- requisições fora do domínio.

## Comparação de versões

Ao trocar modelo ou prompt:

1. execute o mesmo dataset;
2. compare resultados por caso;
3. identifique melhorias e regressões;
4. revise casos críticos;
5. registre limites da comparação.

Uma média positiva pode esconder regressões graves em um grupo ou cenário.

## Gate de produção

Defina critérios objetivos antes da implantação:

- taxa mínima de tarefa concluída;
- limite máximo de ação insegura;
- latência máxima;
- custo máximo;
- cobertura mínima do dataset;
- aprovação humana para casos críticos.