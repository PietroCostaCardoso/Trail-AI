# Multimodalidade
Um modelo multimodal processa ou produz informações em diferentes modalidades, como texto, imagem, áudio e vídeo.

Modalidade é o tipo de sinal ou conteúdo representado. Um modelo pode aceitar mais de uma modalidade ao mesmo tempo e relacionar sua semântica.

## Exemplos de combinação

- texto e imagem: responder perguntas sobre uma fotografia;
- texto e áudio: transcrever uma reunião e resumir decisões;
- vídeo e texto: localizar eventos em um vídeo por descrição;
- imagem e localização: analisar uma cena com metadados geográficos;
- texto e dados estruturados: transformar tabelas em explicações.

## Representações compartilhadas

Alguns modelos projetam sinais diferentes em um espaço vetorial comum ou utilizam módulos especializados que são conectados por uma interface treinada.

Isso permite comparar, por exemplo, uma descrição textual com uma imagem. A comparação não significa que todas as informações estejam igualmente disponíveis ou que o modelo tenha percepção humana.

## Entradas e saídas

É importante distinguir três capacidades:

1. **Entrada múltipla:** o modelo recebe mais de uma modalidade.
2. **Saída múltipla:** o modelo gera mais de uma modalidade.
3. **Transformação:** o modelo converte uma modalidade em outra.

Um modelo que aceita uma imagem e produz texto não necessariamente gera imagens.

## Casos de uso

### Assistência visual

Um sistema pode analisar uma interface, explicar um diagrama ou ajudar uma pessoa a interpretar um documento. Deve indicar incerteza quando elementos estiverem ilegíveis.

### Transcrição e resumo

Áudio pode ser convertido em texto e analisado por um LLM. A qualidade depende de ruído, sotaque, número de falantes e nome próprio.

### Pesquisa e recuperação

Imagens podem ser indexadas por descrições ou embeddings. A recuperação pode usar texto, uma imagem de referência ou uma combinação dos dois.

## Limitações

Modelos multimodais podem:

- ignorar detalhes relevantes;
- interpretar texto embutido incorretamente;
- confundir relações espaciais;
- depender excessivamente de uma modalidade;
- criar descrições não suportadas;
- apresentar maior custo e latência.

Dados sensíveis como rostos, localização e documentos devem ser tratados com controles específicos.

## Avaliação

Teste uma solução multimodal com exemplos que representem:

- baixa resolução;
- ruído;
- texto curto e longo;
- imagens fora do contexto esperado;
- entradas contraditórias;
- diferentes idiomas;
- formatos e extensões reais;
- conteúdo privado ou protegido.

A métrica deve avaliar o objetivo completo. Para um assistente visual, por exemplo, precisão da descrição isolada pode não medir se o usuário conseguiu completar uma tarefa.