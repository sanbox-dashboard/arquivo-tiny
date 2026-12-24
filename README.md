# Arquivo Tiny

Consulta de backups do Tiny ERP: notas fiscais (XML) e planilhas (CSV), de vários períodos e vários CNPJs.

É uma página só, `index.html`, sem instalação e sem servidor. Abra no Chrome ou no Edge.

## Como usar

1. Em **Backups**, escolha a pasta com os ZIPs do Tiny (ou pastas já extraídas).
2. O programa identifica o CNPJ pelas notas e guarda cada empresa em um banco separado.
3. No topo, escolha a empresa ou **Todas as empresas**.

Backup que só tem planilhas não traz o CNPJ: escolha a empresa em **Guardar em** antes de carregar.

## Onde ficam os dados

No navegador do computador que carregou os backups (IndexedDB), um banco por CNPJ. Nada é enviado pela internet, e outro computador começa vazio.

**Não coloque backups neste repositório.** Eles têm nome, CPF, endereço e telefone de clientes. O `.gitignore` só aceita os arquivos do programa.
