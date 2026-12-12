# Base de Conhecimento — Suporte (ERP e PDV)

Documentação interna destinada à padronização do atendimento, diagnóstico técnico e registro de regras de negócio dos sistemas ERP e PDV.

> **Atalho de busca:** Pressione a tecla **`T`** em qualquer página deste repositório e digite o nome do problema ou módulo para localizar o arquivo.

---

## Índice de Artigos

### Fiscal & Tributação
* [Erros na emissão de NF-e de Saída (NCM, Cliente, IE e Unidade)](docs/fiscal/erros-emissao-nfe-saida.md)
* [Emissão de Nota Fiscal de Devolução](docs/fiscal/emissao-nfe-devolucao.md)
* [Rejeição 778 ou 204: NCM inválido ou inexistente na emissão de NFC-e](docs/fiscal/rejeicao-778-ncm-invalido.md)

---

## Guias e Modelos Padrão

* **[Template de Novo Artigo](docs/_template-novo-artigo.md):** Estrutura padrão para documentar problemas e soluções.
* **[Dicionário das Seções](docs/_dicionario-secoes.md):** Explicação de como preencher cada campo do template.
* **[Checklist de Escalonamento de Bug](docs/_checklist-escalonamento-bug.md):** Roteiro obrigatório de evidências para abertura de chamados técnicos para QA e Desenvolvimento.

---

## Procedimento para Criação de Novos Artigos

1. Copiar a estrutura do **[Template de Novo Artigo](docs/_template-novo-artigo.md)**.
2. Na tela inicial do repositório, selecionar **Add file > Create new file**.
3. Definir o caminho no formato `docs/modulo/nome-do-problema.md` (ex: `docs/pdv/erro-abertura-caixa.md`).
4. Preencher as seções (consultando o [Dicionário das Seções](docs/_dicionario-secoes.md) em caso de dúvida) e salvar via **Commit changes**.

---

## Segurança da Informação

* **Dados sensíveis:** É proibido registrar CNPJs reais, razões sociais de clientes, senhas, certificados digitais ou tokens nos textos e capturas de tela.
