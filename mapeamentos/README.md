# Mapeamentos e tags fiscais

Cada modelo tem um arquivo `modelos/<id>/mapeamento.json` com a raiz XML, wrappers de autorização, grupos, caminhos de tags utilizados na impressão, diferenças de versão e links oficiais de leiaute, auxiliar e schemas.

`printFieldToXml` liga campos do contrato do projeto a caminhos no XML oficial. Os nomes à esquerda (por exemplo `emitente.nome`) são convenções de saída do projeto; os nomes nos caminhos (por exemplo `emit/xNome`) são tags XML. `[]` indica repetição, `|` alternativas, `*` uma escolha/grupo XSD, `@...` atributo.

## Modelos

| Tipo | XML raiz | Documento auxiliar |
|---|---|---|
| NF-e 55 | `NFe/infNFe` | DANFE 55 |
| NFC-e 65 | `NFe/infNFe` | DANFE NFC-e e QR Code |
| CT-e 57 | `CTe/infCte` | DACTE |
| MDF-e 58 | `MDFe/infMDFe` | DAMDFE |
| NFS-e Padrão Nacional | `NFSe/infNFSe`; DPS de entrada `DPS/infDPS` | DANFSe |
| NF3e 66 | `NF3e/infNF3e` | DANF3E |
| NFCom 62 | `NFCom/infNFCom` | DANFE-COM |
| CF-e-SAT 59 | `CFe/infCFe` | Extrato CF-e-SAT |

### NFCom 62: campos obrigatórios do DANFE-COM

O MOC Anexo II pede dados do emitente, destinatário/assinante, número/série/data/chave, protocolo ou indicação de contingência, endereço de consulta, QR Code, itens e tributos. Os principais caminhos são:

- Emitente: `emit/xNome`, `emit/CNPJ`, `emit/IE`, `emit/enderEmit/*`.
- Assinante/destinatário: `dest/xNome`, `dest/CNPJ|CPF|idOutros`, `dest/enderDest/*), `assinante/iCodAssinante`, `assinante/NroTermPrinc`.
- Fatura: `gFat/CompetFat`, `gFat/dVencFat`, total do documento `total/vNF`.
- Itens: `det[]/prod/xProd`, `uMed`, `qFaturada`, `vItem`, `vProd`; tributação por `det[]/imposto/*`.
- Tributos: ICMS/FCP, PIS, COFINS, FUST e FUNTTEL quando informados; grupos de IBS/CBS conforme CRT/CST e schema.
- Complementos: `infAdic/infAdFisco`, `infAdic/infCpl`, QR Code `infNFComSupl/qrCodNFCom`.

O MOC manda identificar itens com `prod/indDevolucao` como devolução e considerar natureza negativa de `cClass` no sinal impresso. Use o mapa NFCom do repositório e o DANFE-COM oficial; não reutilize o DANFE da NF-e.

## Versões e completude

Os portais governamentais publicam XSDs por pacote, nota técnica e ambiente. A NFS-e Nacional mantém v1.01 e v1.02 em operação paralela; a NFCom exige escolher versão e origem do schema; os demais documentos também podem ter pacotes por NT e ambiente. Sempre valide com todos os XSDs importados do pacote vigente na UF e no ambiente emissor.

Estes mapas cobrem os campos necessários às páginas de protótipo, não cada campo opcional de emissão, tipo, domínio, cardinalidade e regra de validação do XSD completo. Os links oficiais em cada JSON são a fonte normativa integral.
