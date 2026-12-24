# Arquivo Tiny

Consulta de backups do Tiny ERP: notas fiscais (XML) e planilhas (CSV), de vários períodos e vários CNPJs.

É uma página só, `index.html`, sem instalação e sem servidor. Abra no Chrome ou no Edge.

## Como usar

1. Em **Backups**, escolha a pasta com os ZIPs do Tiny (ou pastas já extraídas).
2. O programa identifica o CNPJ pelas notas e guarda cada empresa em um banco separado.
3. No topo, escolha a empresa ou **Todas as empresas**.

O relatório de pedidos em Excel (com `numero_pedido_erp` e `numero_nota_fiscal`) liga cada pedido à nota, nos dois sentidos. Como o número da nota se repete entre séries, a ligação também confere data, cliente, valor ou código do pedido.

Se a empresa não for identificada, escolha em **Guardar em** antes de carregar.

## Onde ficam os dados

No navegador (IndexedDB), um banco por CNPJ. Com uma chave de acesso do GitHub, o programa também envia os arquivos para o repositório **privado** `backups-tiny` e busca de lá em outros computadores. A chave fica só no navegador; nunca coloque uma chave neste código.

**Não coloque backups neste repositório, que é público.** Eles têm nome, CPF, endereço e telefone de clientes.
