# Fluxos de trabalho

Fluxos de trabalho com IA combinam modelo, dados, regras e ferramentas em uma sequência previsível.

## Fluxo básico

```text
entrada -> validação -> recuperação -> modelo -> validação -> ação
                                        |
                                     resposta
```

Cada etapa deve ter responsabilidade clara e entradas verificáveis.

## Fluxo com recuperação

1. receber uma pergunta;
2. validar autorização;
3. buscar documentos;
4. filtrar resultados;
5. montar contexto;
6. gerar resposta;
7. verificar citações;
8. registrar origem;
9. apresentar a resposta.

## Fluxo com ferramenta

1. o modelo identifica uma ação possível;
2. o sistema valida o nome e os argumentos;
3. uma política autoriza ou nega a ação;
4. a ferramenta executa;
5. o resultado volta ao modelo;
6. o modelo apresenta ou processa o resultado.

O modelo deve sugerir ações, mas o sistema deve validar parâmetros e autorização.

## Estrutura determinística

Use código para etapas que exigem precisão:

- analisar identificadores;
- aplicar regras;
- ordenar dados;
- autorizar acesso;
- executar pagamentos;
- validar formatos;
- registrar auditoria.

Use o modelo para interpretar linguagem ou produzir conteúdo não determinístico.

## Orquestração

Um orquestrador pode controlar:

- etapas sequenciais;
- chamadas paralelas;
- tentativas;
- timeout;
- fallback;
- aprovação humana;
- persistência de estado.

Toda tentativa deve ter limite para evitar loops e custos crescentes.

## Aprovação humana

Use aprovação antes de ações com:

- impacto financeiro;
- alteração irreversível;
- dados sensíveis;
- uso físico;
- comunicação externa;
- decisão sobre direitos.

A interface deve informar o que será executado e permitir rejeição.

## Observabilidade

Registre:

- identificador da execução;
- versão do prompt e do modelo;
- documentos recuperados;
- ferramentas chamadas;
- latência;
- custo;
- resultado;
- erros;
- revisão humana.

Evite registrar dados privados além do necessário.