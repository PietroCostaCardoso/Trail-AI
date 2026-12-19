# Arquitetura de dados

A arquitetura de dados define como as informações entram, são organizadas, armazenadas e entregues para que os sistemas de IA funcionem de forma consistente.

## Etapas principais do fluxo
* **Coleta e origem:** de onde vêm os dados (documentos internos, bases estruturadas, registros de sistemas, arquivos de texto ou mídia).
* **Preparação e limpeza:** organização, padronização, remoção de duplicatas e separação do que é útil do que gera ruído.
* **Armazenamento:** onde os dados ficam guardados conforme o formato e a frequência de acesso.
* **Recuperação e entrega:** como a informação certa é encontrada e enviada para o modelo ou aplicação no momento do uso.

## Dados estruturados e não estruturados
* **Dados estruturados:** informações organizadas em formatos fixos, como tabelas, planilhas e registros com campos definidos.
* **Dados não estruturados:** materiais sem formato rígido, como textos livres, PDFs, conversas, imagens e áudios.

Sistemas modernos de IA lidam bastante com dados não estruturados, o que exige etapas de organização e busca para evitar que informações relevantes se percam.

A qualidade original dos dados e as regras de privacidade ou acesso são tratadas em módulos próprios deste guia.

Para aplicações que recuperam documentos e os enviam ao modelo, veja [RAG](RAG.md). Para aplicações que acessam dados por ferramentas padronizadas, veja [MCP](MCP.md).