# Integração por tags

## Fluxo recomendado

1. Seu sistema recebe o XML e valida assinatura, schema, autorização e regras fiscais segundo a legislação aplicável.
2. Converte os campos necessários em um objeto JSON próprio.
3. Busca o modelo HTML e a configuração deste repositório.
4. Substitui os placeholders `{{caminho.da.tag}}` com escape HTML.
5. Renderiza em ambiente controlado e gera PDF/imprime, preservando CSS de impressão.

O repositório não recebe XML, não executa validações e não oferece endpoint de geração. Como é estático e público, qualquer sistema pode baixar os arquivos via GitHub ou GitHub Pages.

## Placeholder

Exemplo: `{{emitente.razaoSocial}}`. Chaves ausentes devem virar texto vazio (ou causar erro configurável), nunca código executável. Faça escape de `& < > " '` ao inserir valores. Para listas, use o motor de template da aplicação ou gere as linhas antes de renderizar.

As rotas abaixo são **convenções de mapeamento deste projeto**, independentes do nome dos elementos XML oficiais. Seu parser deve traduzir os caminhos reais do XML para este contrato JSON.

## Contrato comum ilustrativo

```json
{
  "documento": {"numero": "000000001", "serie": "001", "dataEmissao": "2026-01-01T10:00:00-03:00", "chaveAcesso": "00000000000000000000000000000000000000000000"},
  "emitente": {"razaoSocial": "Empresa Exemplo", "cnpj": "00000000000000", "endereco": "Rua Exemplo, 100", "municipio": "Cidade/UF", "cep": "00000000"},
  "destinatario": {"nome": "Cliente Exemplo", "documento": "00000000000000", "endereco": "Rua Exemplo, 200"},
  "itens": [{"codigo": "001", "descricao": "Produto exemplo", "quantidade": "1,000", "unidade": "UN", "valorUnitario": "0,00", "valorTotal": "0,00"}],
  "totais": {"produtos": "0,00", "documento": "0,00", "tributos": "0,00"},
  "adicionais": {"informacoes": "Documento de demonstração"}
}
```

## Tags por documento

- NF-e / NFC-e: `documento.*`, `emitente.*`, `destinatario.*`, `itens[]`, `totais.*`, `tributos.*`, `transporte.*`, `pagamentos[]`, `adicionais.*`.
- CT-e: `documento.*`, `emitente.*`, `remetente.*`, `destinatario.*`, `expedidor.*`, `recebedor.*`, `tomador.*`, `prestacao.*`, `carga.*`, `tributos.*`.
- MDF-e: `documento.*`, `emitente.*`, `veiculo.*`, `condutor.*`, `percurso[]`, `documentosVinculados[]`, `totais.*`.
- NFS-e: `documento.*`, `prestador.*`, `tomador.*`, `servico.*`, `valores.*`, `tributos.*`.
- NF3e: `documento.*`, `emitente.*`, `destinatario.*`, `unidadeConsumidora.*`, `energia.*`, `valores.*`, `tributos.*`.
- NFCom: `documento.*`, `emitente.*`, `assinante.*`, `servicos[]`, `fatura.*`, `valores.*`.
- CF-e SAT: `documento.*`, `emitente.*`, `destinatario.*`, `itens[]`, `pagamentos[]`, `totais.*`.

Veja um exemplo completo em [tags.json](../config/tags.json) e um payload por tipo na pasta [config/exemplos](../config/exemplos/).

## Mapeamentos oficiais por modelo

Consulte `modelos/<id>/mapeamento.json` para os caminhos XML usados em cada impressão. O arquivo separa os nomes de saída do projeto dos nomes oficiais das tags XML. A lista abrange os campos de impressão dos protótipos; o XSD oficial da versão/ambiente continua sendo a referência para todos os elementos, tipos, ocorrências, domínios e regras de validação.

A NF-e 55 e a NFC-e 65 compartilham o XML base, mas têm documentos auxiliares e regras de impressão diferentes. CT-e, MDF-e, NFS-e, NF3e, NFCom e CF-e-SAT têm raízes e grupos próprios. Para NFCom modelo 62, use exclusivamente o mapa e o auxiliar DANFE-COM correspondentes, incluindo assinante e dados de fatura.

Veja o [índice dos mapeamentos](../mapeamentos/README.md) e os links oficiais em cada JSON.

## Consumo via URL

O modelo fica em `modelos/<id>/index.html`. Em uma aplicação, baixe o arquivo bruto do branch `main` ou do site Pages. Fixe uma referência de commit/tag em produção para evitar que atualizações de layout alterem sua impressão sem revisão.

## PDF

O HTML não cria PDF no servidor. No navegador, o botão **Imprimir** abre a impressão do modelo ativo; escolha “Salvar como PDF”. Para automação, use Chromium/headless no seu backend, respeitando tamanho de página, fontes e margens definidas em CSS.
