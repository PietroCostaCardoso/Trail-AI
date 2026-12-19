# Caso: controle operacional

Este caso aplica IA a uma operação que exige acompanhamento de processos, como logística, manutenção ou monitoramento de sistemas.

## Objetivo

Detectar desvios, priorizar atividades e fornecer contexto a operadores.

## Entradas

- registros de sensores;
- eventos;
- ordens de trabalho;
- histórico;
- documentos técnicos;
- limites operacionais.

## Saída

- alerta;
- diagnóstico sugerido;
- prioridade;
- ação recomendada;
- evidências;
- estado de incerteza.

## Arquitetura

```text
dados operacionais -> validação -> análise -> recomendação -> revisão
                                      |
                                  regra crítica
                                      |
                             bloqueio ou aprovação
```

## Separação de responsabilidades

O modelo pode:

- resumir eventos;
- relacionar sintomas;
- sugerir diagnósticos;
- explicar uma recomendação.

Regras determinísticas devem:

- verificar limites;
- calcular estados;
- bloquear ações inseguras;
- registrar eventos.

## Cenários

### Temperatura acima do limite

O sistema deve confirmar o sensor, validar o histórico e aplicar a regra de segurança antes de indicar a ação.

### Equipamento com falha ambígua

A saída deve listar evidências e incerteza, não afirmar uma causa sem confirmação.

### Evento fora da distribuição

O sistema deve sinalizar que não possui base suficiente.

## Segurança

- use permissão por função;
- proteja interfaces físicas;
- implemente fail-safe;
- exija confirmação para ação crítica;
- mantenha auditoria;
- previna comandos contraditórios.

## Métricas

- tempo até detecção;
- falso positivo;
- falso negativo;
- tempo de resolução;
- ações críticas bloqueadas;
- disponibilidade;
- conformidade com limites.

## Limites

O modelo não deve substituir sensores certificados, sistemas de segurança ou responsáveis técnicos.