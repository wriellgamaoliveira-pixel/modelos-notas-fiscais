# Modelos de impressão fiscal

Catálogo público de protótipos HTML baseado no arquivo de referência **modelos_notas_fiscais_impressao.html**. Cada tipo de documento tem uma pasta e um `index.html` em preto e branco, além de uma variante colorida em `colorido/index.html`.

## Catálogo online

Acesse o site publicado pelo GitHub Pages (após a ativação nas configurações do repositório).

## Modelos

| Documento | Página |
|---|---|
| DANFE NF-e 55 — reforma tributária | [Abrir](./modelos/danfe55-reforma/) |
| DANFE NF-e 55 — clássico | [Abrir](./modelos/danfe55-classico/) |
| DANFE NF-e 55 — paisagem | [Abrir](./modelos/danfe55-paisagem/) |
| DANFE NFC-e 65 | [Abrir](./modelos/nfce65/) |
| DACTE CT-e 57 | [Abrir](./modelos/dacte57/) |
| DAMDFE MDF-e 58 | [Abrir](./modelos/damdfe58/) |
| DANFSe NFS-e nacional | [Abrir](./modelos/nfse/) |
| NF3e 66 | [Abrir](./modelos/nf3e66/) |
| NFCom 62 | [Abrir](./modelos/nfcom62/) |
| CF-e SAT 59 | [Abrir](./modelos/cfe59/) |

Acesse a versão colorida pelo botão na página de cada modelo ou pelo caminho `modelos/<id>/colorido/`.

## Mapeamentos XML oficiais

Cada documento agora tem `modelos/<id>/mapeamento.json`, com caminhos das tags XML usados pelo layout, raízes aceitas, links oficiais de leiaute, documento auxiliar e schemas. Veja [índice de mapeamentos](./mapeamentos/README.md). A NFCom 62 tem mapeamento próprio de DANFE-COM, separado do DANFE da NF-e.

## Integração

Este projeto contém **protótipos de impressão**, não um conversor fiscal de XML em PDF. O sistema consumidor deve validar e interpretar o XML, mapear os dados para as tags documentadas, preencher o HTML e gerar o PDF usando navegador/headless Chromium ou mecanismo equivalente.

- [Guia de integração e substituição de tags](./docs/INTEGRACAO.md)
- [Esquema ilustrativo de tags](./config/tags.json)
- [Exemplos JSON por modelo](./config/exemplos/)
- [Versões e atualização](./VERSOES.md)

### Uso rápido

Busque o HTML de um modelo e substitua os placeholders `{{...}}` com os dados já extraídos do XML. Em seguida, renderize a página e imprima somente o documento. Veja o guia antes de integrar: caminhos de tags são uma convenção deste projeto e **não** nomes oficiais de nós XML.

## Contribuições e atualização

Atualizações de leiaute devem ser rastreáveis no histórico Git. Proponha mudanças com referência ao manual técnico oficial e inclua data/fonte em `VERSOES.md`. Não use dados reais de clientes nos exemplos.

## Licença

Ainda sem licença de reutilização definida. Consulte o proprietário antes de redistribuir ou incorporar em software comercial.
