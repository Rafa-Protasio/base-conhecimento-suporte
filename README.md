# Base de Conhecimento — Suporte & QA (ERP e PDV)

Central interna de documentação para agilizar o atendimento ao cliente, padronizar diagnósticos técnicos e registrar regras de negócio do sistema.

> **Como navegar rápido:** Pressione a tecla **`T`** em qualquer tela deste repositório e digite o nome do problema ou módulo para abrir o artigo na hora.

---

## Como criar um novo artigo

1. Acesse o modelo padrão em **[docs/_template-novo-artigo.md](docs/_template-novo-artigo.md)** e copie todo o conteúdo (use o botão de copiar no canto superior direito do bloco ou clique em *Raw*).
2. Volte para a tela inicial do repositório, clique em **Add file > Create new file**.
3. Digite o caminho seguindo o padrão `docs/modulo/nome-do-problema.md` (ex: `docs/fiscal/erros-emissao-nfe-saida.md`).
4. Cole o modelo, preencha as duas partes e clique em **Commit changes**.

---

## Índice de Artigos por Módulo

### Fiscal & Tributação
* [Erros na emissão de NF-e de Saída (NCM, Cliente, IE e Unidade)](docs/fiscal/erros-emissao-nfe-saida.md)
* [Como emitir Nota Fiscal de Devolução (Operação Interna Suporte)](docs/fiscal/emissao-nfe-devolucao.md)
* [Rejeição 778 ou 204: NCM inválido ou inexistente na emissão de NFC-e](docs/fiscal/rejeicao-778-ncm-invalido.md)

---

## Regras de Ouro da Documentação

* **Parte 1 (Cliente):** Escrita em linguagem simples, sem termos técnicos (nunca usar *banco de dados, query, XML, log, cache*). Cite exatamente o nome dos botões e menus visíveis na tela.
* **Parte 2 (Interno):** Focada em diagnóstico rápido, checklist de validação antes de acionar Dev/QA, tabelas envolvidas e caminho dos logs.
* **Dados sensíveis:** Nunca inclua CNPJs reais, nomes de clientes, senhas ou tokens nos textos ou prints de tela.
