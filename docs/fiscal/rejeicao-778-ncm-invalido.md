# [PDV / Fiscal] Rejeição 778 ou 204: NCM inválido ou inexistente na emissão de NFC-e

**Módulo:** PDV / Retaguarda (Cadastro de Produtos)  
**Tags:** `nfce`, `rejeicao-778`, `rejeicao-204`, `ncm`, `fiscal`  
**Última atualização:** Dezembro/2026

---

## Orientação para o Cliente

A emissão da nota (NFC-e) foi bloqueada pela Receita Federal porque o **código fiscal (NCM)** cadastrado no produto está desatualizado ou incorreto.

**Como resolver:**

1. No **ERP (Retaguarda)**, acesse **Cadastros > Produtos** e localize o produto da venda.
2. Clique em **Editar** e abra a aba **Fiscal / Tributação**.
3. No campo **NCM**, informe os **8 dígitos corretos** do produto (disponíveis na nota fiscal de compra do fornecedor ou junto à contabilidade).
4. Clique em **Salvar**.

**No Caixa (PDV):**
* Clique em **Sincronizar Dados** (ou pressione `F5`) para atualizar o cadastro e tente finalizar a venda novamente.

---

## Procedimento Interno (Suporte & Desenvolvimento)

### 1. Diagnóstico Rápido
* **Sintoma:** Caixa exibe rejeição SEFAZ ao concluir o pagamento (`Rejeição 778: Informado NCM inexistente` ou `Rejeição 204: Duplicidade de NF-e` após tentativa anterior).
* **Causa Raiz:** Código NCM extinto na tabela TIPI vigente ou preenchido com padrão genérico (`00000000` / `99999999`).

### 2. Checklist de Validação (Antes de escalar para Dev/QA)
* [ ] Código NCM possui exatamente **8 dígitos numéricos** sem pontos ou espaços?
* [ ] Código consta como ativo na tabela vigente da SEFAZ / Portal Único Siscomex?
* [ ] PDV executou a sincronização de carga de produtos após a edição no ERP?
* [ ] Venda rejeitada ficou presa como **"Pendente de Envio"** no gerenciador fiscal? *(Utilizar **Reprocessar/Transmitir** em vez de lançar nova venda para não duplicar baixa de estoque).*

### 3. Dados Técnicos & Logs
* **Tabela(s) envolvida(s):** `dbo.Produtos_Fiscal` (`Codigo_NCM`)
* **Caminho do log:** `C:\SistemaPDV\Logs\Fiscal_YYYYMMDD.log` — buscar por `<cStat>778</cStat>`.
* **Critério para escalar:** NCM válido na tabela oficial da Receita Federal, carga do PDV atualizada, mas o XML gerado continua enviando o código antigo ou suprimindo zeros à esquerda.
