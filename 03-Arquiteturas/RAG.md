# Retrieval-Augmented Generation (RAG)

RAG combina um modelo de linguagem com recuperação de informações externas. Em vez de depender apenas do conhecimento aprendido pelo modelo, o sistema busca documentos relevantes e usa o conteúdo recuperado para formular a resposta.

O objetivo não é apenas “dar mais contexto”: é reduzir lacunas de conhecimento, permitir dados atualizados e vincular respostas a fontes verificáveis.

## Quando usar RAG

Use RAG quando:

- a informação muda com frequência;
- existem documentos internos ou privados;
- o usuário precisa de fontes;
- o domínio exige precisão terminológica;
- dados de treinamento não podem ser alterados com facilidade;
- o modelo não deve memorizar dados sensíveis.

RAG pode não ser necessário quando a informação já cabe em um contexto curto, é pública e não muda, ou quando uma consulta estruturada resolve diretamente o problema.

## Fluxo básico

```text
usuário
  -> reformulação da pergunta
  -> busca por termos e/ou vetores
  -> filtros de acesso
  -> seleção de documentos
  -> montagem do contexto
  -> geração
  -> validação e citações
```

Cada etapa deve ser verificável. Recuperar documentos não garante que a resposta será correta.

## Indexação

A indexação prepara o conteúdo para consulta:

1. obtenha documentos e metadados;
2. aplique limpeza e normalização;
3. remova duplicatas;
4. divida o texto em partes com contexto suficiente;
5. preserve título, origem, data e seção;
6. gere embeddings;
7. mantenha índices por versão ou coleção.

### Estratégias de divisão

Blocos muito pequenos podem perder contexto. Blocos muito grandes podem aumentar custo e trazer ruído. Teste alternativas considerando títulos, parágrafos, tabelas e limites semânticos.

Sempre mantenha uma referência do bloco para o documento original.

## Recuperação

Existem diferentes tipos de busca:

- **Busca lexical:** corresponde a termos exatos ou variantes;
- **Busca vetorial:** encontra conteúdo semanticamente próximo;
- **Busca híbrida:** combina correspondência lexical e semântica;
- **Busca estruturada:** aplica filtros como empresa, tipo, data ou autorização;
- **Recuperação hierárquica:** encontra seções ou documentos e depois recupera trechos relacionados.

Filtros de autorização devem ser aplicados antes de entregar conteúdo ao modelo. Não use apenas o prompt para impedir que o modelo veja dados proibidos.

## Re-ranking

A recuperação inicial pode encontrar candidatos amplos. Um re-ranker avalia os candidatos em relação à pergunta e reorganiza os melhores resultados.

Use re-ranking quando o conjunto inicial é grande ou quando termos da pergunta não representam claramente a intenção.

## Geração fundamentada

A resposta deve indicar:

- quais fontes foram usadas;
- quais afirmações têm evidência;
- qual informação não foi encontrada;
- quando a evidência é insuficiente;
- quando o usuário precisa consultar uma fonte oficial.

O modelo pode receber instruções para não inventar fontes ou para responder que não sabe.

## Avaliação

Avalie recuperação e geração separadamente:

| Objetivo | Exemplos de métricas |
|---|---|
| Encontrar documentos relevantes | recall@k, precision@k, MRR |
| Escolher o contexto certo | cobertura, ruído, ranking |
| Responder corretamente | fidelidade, completude, precisão |
| Citar fontes | ausência de citações falsas, correspondência fonte-afirmação |
| Operar em produção | latência, custo, taxa de falha e atualidade |

Os testes devem incluir perguntas sem resposta, documentos contraditórios, sinônimos, abreviações, dados antigos e consultas sobre áreas protegidas.

## Atualização e consistência

O índice precisa acompanhar a origem:

- processar documentos novos;
- remover versões obsoletas;
- atualizar metadados;
- controlar acesso;
- registrar data de indexação;
- permitir rollback;
- evitar referências para conteúdo já removido.

Uma busca semântica não atualiza automaticamente o conhecimento.

## Falhas comuns

- indexar tudo sem avaliar a qualidade;
- separar texto importante em blocos desconexos;
- recuperar documentos ignorando permissões;
- usar a consulta original apesar de contexto insuficiente;
- exceder a janela de contexto;
- citar trecho irrelevante;
- responder como fato sem evidência;
- manter documentos que já não são válidos.

## Arquitetura mínima

```text
fontes -> pipeline de ingestão -> índice
                                      |
pergunta -> reformulação -> busca -> filtros -> contexto -> modelo -> resposta
                                      |
                              fontes e metadados
```

RAG é apenas uma parte do sistema. Deve incluir controle de acesso, avaliação, observabilidade e atualização contínua.
