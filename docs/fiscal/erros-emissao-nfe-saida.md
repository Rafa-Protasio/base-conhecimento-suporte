# [Fiscal / ERP] Erros na emissão de NF-e de Saída (NCM, Cliente, IE e Unidade)

**Módulo:** Fiscal / Retaguarda (ERP)  
**Tags:** `nfe-saida`, `ncm`, `inscricao-estadual`, `cadastro-cliente`, `unidade-medida`  
**Última atualização:** Dezembro/2026

---

## Orientação para o Cliente

A Receita Federal bloqueou a emissão da **NF-e de Saída** devido a dados incompletos ou desatualizados no cadastro do **destinatário** ou dos **produtos** da nota.

**Como resolver:**

1. **Cadastro do Cliente (`Cadastros > Clientes`):**
   * Confira se **CNPJ/CPF**, **CEP**, **Município** e **Inscrição Estadual (IE)** estão preenchidos corretamente.
   * **Indicador da IE:** Se a empresa possuir IE ativa, selecione **Contribuinte ICMS**. Se for pessoa física ou empresa sem IE, selecione **Não Contribuinte** e deixe o campo IE vazio.
2. **Código NCM (`Cadastros > Produtos > aba Fiscal`):**
   * Verifique se o **NCM** possui **8 dígitos válidos** e vigentes na tabela da Receita Federal.
3. **Unidade de Medida (`Cadastros > Produtos`):**
   * Confirme se o campo **Unidade Comercial** está preenchido com uma sigla padrão (ex: `UN`, `CX`, `KG`, `PC`) e sem caracteres especiais.
     
Após ajustar e clicar em **Salvar**, reabra a nota fiscal e clique em **Transmitir / Reprocessar**.

> **Atenção — Fluxo sem salvar antes de autorizar/fechar:** Se a nota for preenchida sem salvar previamente e ocorrer o erro **"Objeto não referenciado"** ao tentar autorizar ou fechar, **feche o sistema e abra novamente**, refaça a nota do início e clique em **Salvar** antes de clicar em **Fechar nota fiscal** ou **Transmitir / Reprocessar**.

## Procedimento Interno (Suporte & Desenvolvimento)

### 1. Diagnóstico Rápido
* **Sintoma:** Rejeições da SEFAZ na transmissão da NF-e modelo 55 (`Rejeição 778` NCM inexistente, `Rejeição 232/233` IE do destinatário inválida/não informada, `Rejeição 207` CNPJ inválido, ou falha de schema na tag `<uCom>`).
* **Causa Raiz:** Cadastro salvo sem definição compatível de `indIEDest` ou com NCM/unidade inválidos antes da geração do XML.

### 2. Checklist de Validação (Antes de escalar para Dev/QA)
* [ ] **Consulta SINTEGRA / CCC:** Inscrição Estadual e situação cadastral do destinatário estão ativas na UF de destino?
* [ ] **Regra do `indIEDest`:**
  * Possui IE ativa → `1 - Contribuinte ICMS` (IE obrigatória).
  * Isento por lei → `2 - Contribuinte Isento` (apenas UFs que aceitam isenção).
  * Pessoa Física ou PJ sem IE → `9 - Não Contribuinte` (tag `<IE>` ausente no XML).
* [ ] **NCM e Unidade:** Todos os itens possuem NCM ativo (8 dígitos) e `uCom` / `uTrib` preenchidos sem espaços?
* [ ] **Cache da Nota:** Após editar o cadastro, o sistema atualizou os dados no rascunho da NF-e ou foi necessário reinserir o item?

### 3. Dados Técnicos & Logs
* **Tabela(s) envolvida(s):** `dbo.Clientes` (`CNPJ_CPF`, `IE`, `Indicador_IE`), `dbo.Produtos_Fiscal` (`Codigo_NCM`, `Unidade_Comercial`) e `dbo.NFe_Cabecalho`
* **Caminho do log / XML:** `C:\SistemaERP\Fiscal\XML\Rejeitados\` — conferir tags `<dest>` (`<IE>`, `<indIEDest>`) e `<prod>` (`<NCM>`, `<uCom>`).
* **Critério para escalar:** Dados cadastrais válidos no banco, porém o gerador de XML continua transmitindo valores antigos ou mapeando incorretamente o `indIEDest`.
