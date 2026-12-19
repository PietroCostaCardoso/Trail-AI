# Modelos de inteligência artificial

Modelos são representações funcionais ajustadas para transformar entradas em saídas. Nesta seção, o foco está em compreender famílias de modelos, suas modalidades e suas relações.

## Conteúdos

- [LLMs](LLMs.md) modelos de linguagem capazes de produzir e analisar texto.
- [Multimodalidade](Multimodalidade.md) modelos que podem lidar com diferentes tipos de informação.

## Antes de escolher um modelo

Responda às seguintes perguntas:

- qual entrada o sistema recebe;
- qual saída é necessária;
- a tarefa exige criação, classificação ou recuperação;
- a resposta precisa ser determinística;
- quais dados podem ser enviados ao serviço;
- qual latência é aceitável;
- qual orçamento existe por requisição;
- existe evidência suficiente para avaliação.

## Famílias principais

| Família | Exemplo de entrada | Exemplo de saída |
|---|---|---|
| Modelo discriminativo | Texto, imagem ou tabela | Classe, score ou número |
| Modelo generativo | Prompt ou contexto | Texto, imagem, áudio ou código |
| Modelo de linguagem | Sequência de tokens | Próximo token ou resposta estruturada |
| Modelo multimodal | Texto e imagem | Texto, ação ou classificação |
| Modelo de embeddings | Texto ou sinal | Vetor representativo |

## Requisitos por tarefa

### Tarefa determinística

Prefira modelos ou componentes que produzam saída estruturada e validações explícitas. Para cálculos, consultas ou regras formais, um modelo pode não ser necessário.

### Tarefa probabilística

Classificação, recomendação e geração exigem calibração e análise de incerteza. A saída mais provável não é sempre a melhor opção.

### Tarefa híbrida

Muitas aplicações combinam recuperação, raciocínio e geração. Nesse caso, a qualidade depende da integração entre componentes e não apenas do modelo central.

## Critérios de seleção

- qualidade em dados representativos;
- custo de inferência;
- tamanho do contexto;
- suporte a ferramentas;
- capacidade de seguir formatos;
- latência;
- privacidade;
- disponibilidade;
- licenciamento;
- facilidade de avaliação e substituição.

## Próxima seção

Com os modelos compreendidos, avance para [Arquiteturas](../03-Arquiteturas/README.md) para ver como colocá-los em sistemas completos.