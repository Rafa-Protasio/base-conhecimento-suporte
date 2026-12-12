# [Fiscal / ERP] Emissão de Nota Fiscal de Devolução

**Módulo:** Fiscal / Retaguarda (ERP)  
**Tags:** `devolucao`, `nfe-devolucao`, `chave-referenciada`, `cfop-devolucao`  
**Última atualização:** Dezembro/2026

---

## Dados Necessários do Cliente

Para a emissão da **Nota Fiscal de Devolução**, solicitar ao cliente:

1. **Número ou Chave de Acesso (44 dígitos)** da nota fiscal original (compra ou venda).
2. **Relação de produtos e quantidades** que serão devolvidos (devolução total ou parcial).
3. **Motivo da devolução** (ex: *mercadoria com defeito, desacordo com o pedido, desistência*).
4. **Orientação contábil (se houver):** CFOP ou destaque específico de imposto indicado pela contabilidade.

---

## Procedimento Interno (Suporte & Desenvolvimento)

### 1. Diagnóstico e Regra de Negócio
* **Contexto:** Operação executada diretamente pelo suporte devido à complexidade de CFOP inverso, tributação espelhada e vínculo da chave referenciada (`<refNFe>`).
* **Regra Fiscal:** A NF-e de devolução deve espelhar exatamente os valores unitários, alíquotas e impostos da nota de origem, alterando a finalidade para `4 - Devolução de Mercadoria`.

### 2. Passo a Passo Operacional no ERP
1. **Localizar a Nota Original:**
   * **Devolução de Compra (ao fornecedor):** Acessar **Compras > Notas de Entrada**, selecionar a nota original e clicar em **Gerar Devolução** (ou iniciar NF-e de Saída com finalidade `4 - Devolução de Mercadoria`).
   * **Devolução de Venda (de cliente):** Acessar **Fiscal > Notas de Devolução / Entrada** com finalidade `4 - Devolução de Mercadoria`.
2. **Referenciar Chave Original:**
   * Na aba **Notas Referenciadas**, inserir a **Chave de Acesso (44 dígitos)** da nota de origem.
3. **Conferir CFOP de Devolução:**
   * Operação estadual (mesma UF): iniciar com **`5`** (saída/devolução ao fornecedor, ex: `5.202` / `5.411`) ou **`1`** (entrada/devolução de cliente, ex: `1.202` / `1.411`).
   * Operação interestadual: iniciar com **`6`** (saída) ou **`2`** (entrada).
4. **Validar Itens e Impostos:**
   * Remover itens não devolvidos (em caso de devolução parcial) e ajustar quantidades.
   * Conferir se base de cálculo e valores de ICMS, IPI, ST e PIS/COFINS correspondem proporcionalmente à nota original.
5. **Transmitir:**
   * Clicar em **Salvar e Transmitir**, validar a movimentação de estoque e encaminhar PDF (DANFE) e XML ao cliente.

### 3. Checklist de Validação (Antes de escalar para Dev/QA)
* [ ] Finalidade da NF-e (`finNFe`) definida como **`4 - Devolução de Mercadoria`**?
* [ ] Chave de acesso referenciada possui **44 dígitos numéricos** de uma nota autorizada?
* [ ] CFOP compatível com a UF de destino e com o regime tributário dos itens?
* [ ] Valores dos produtos e impostos batem com a proporção devolvida da nota original?

### 4. Dados Técnicos & Logs
* **Tabela(s) envolvida(s):** `dbo.NFe_Cabecalho` (`Finalidade_NFe = 4`), `dbo.NFe_Referenciadas` (`Chave_Referenciada`) e `dbo.Estoque_Movimento`
* **Caminho do log:** `C:\SistemaERP\Logs\Fiscal_NFe_YYYYMMDD.log` — buscar por `finNFe=4` ou `<cStat>`.
* **Critério para escalar:** Função automática de *"Gerar Devolução"* não copia a chave referenciada, aplica CFOP incompatível ou gera divergência de cálculo nos impostos espelhados.
