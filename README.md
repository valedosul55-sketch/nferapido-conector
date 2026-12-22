# Conector da NFeRápido

A [NFeRápido](https://nferapido.com.br) é um emissor brasileiro de documentos fiscais eletrônicos. Este conector liga um
assistente de IA à sua empresa na NFeRápido: você pergunta pelas notas emitidas e recebidas, pelo status de uma nota ou da
SEFAZ, e pede a emissão de NF-e e NFS-e numa conversa. **Nada é emitido sem prévia:** o assistente mostra a nota como ela
vai sair e só emite depois que você confirma. Cancelar nota e carta de correção também pedem a sua confirmação.

Este repositório traz só os arquivos de instalação e as instruções de uso. O servidor roda na NFeRápido, em
`https://api.nferapido.com.br/mcp` (MCP por HTTP, com login OAuth).

## Antes de conectar

- Uma conta na NFeRápido, com acesso à empresa que o assistente vai usar.
- Para emitir de verdade, a empresa liberada para produção. Ao conectar você pode marcar **Só homologação** para testar
  sem emitir nota real.

No primeiro uso, o assistente abre a página da NFeRápido: você entra com o seu login, escolhe a empresa, decide se autoriza
a emissão e confirma.

## Instalar

**Claude:** em Configurações → Conectores → Explorar, procure "NFeRápido" e clique em Conectar
(ou abra <https://claude.ai/directory/connectors/nferapido>).

**Claude Code:**

```bash
claude mcp add --transport http nferapido https://api.nferapido.com.br/mcp
```

**Outros assistentes com MCP remoto:** adicione um conector com o endereço `https://api.nferapido.com.br/mcp` e entre com a
sua conta quando ele pedir.

## Ferramentas

| Ferramenta | O que faz |
|---|---|
| `minha_empresa` | mostra a empresa da conexão, o ambiente e se o acesso é de teste |
| `listar_notas` | lista as notas emitidas, por modelo (NF-e, NFC-e, NFS-e, CT-e, MDF-e), período e status |
| `consultar_nota` | mostra uma nota pela chave de acesso ou pelo id, com os endereços do XML e do DANFE ou PDF |
| `status_sefaz` | mostra a situação da SEFAZ por estado e da plataforma |
| `consultar_cnpj` | traz os dados cadastrais de um CNPJ na Receita Federal |
| `consultar_ie` | traz a inscrição estadual de um CNPJ na SEFAZ |
| `notas_recebidas` | lista NF-e e CT-e emitidos por terceiros contra o seu CNPJ |
| `simular_ibs_cbs` | simula o IBS e a CBS da reforma tributária para um valor |
| `credito_presumido_rural` | percentual do crédito presumido de IBS e CBS na compra de produtor rural, por produto ou NCM, e o valor do crédito |
| `ibs_cbs_por_ncm` | tratamento de IBS e CBS de um produto (NCM ou nome) pela LC 214/2025: a regra geral e cada alíquota zero ou redução, com anexo e item da lei, CST, cClassTrib, a alíquota do ano e a situação no validador da Receita Federal |
| `preparar_nfe` | monta a prévia de uma NF-e, sem emitir |
| `preparar_nfse` | monta a prévia de uma NFS-e, sem emitir |
| `emitir_previa` | emite a prévia que você viu e confirmou |
| `cancelar_nota` | cancela uma NF-e ou uma NFS-e, com o motivo |
| `carta_de_correcao` | registra uma carta de correção numa NF-e autorizada |

As cinco últimas só aparecem se você autorizar a emissão ao conectar.

## Exemplos

- "Liste as minhas NFS-e de dezembro."
- "A SEFAZ de São Paulo está no ar?"
- "Qual é a inscrição estadual deste CNPJ em Minas Gerais?"
- "Qual é o crédito presumido na compra de arroz em casca de um produtor rural?"
- "Prepare uma NFS-e de R$ 1.500,00 para este tomador, com esta descrição." (o assistente mostra a prévia e espera o seu sim)

## O que o conector não faz

Não emite NFC-e, CT-e nem MDF-e (só consulta), não gera boleto nem movimenta dinheiro, não faz consultas pagas e não mexe
em usuários, certificados ou configurações. Ele não devolve o XML inteiro na conversa: devolve os endereços.

## Privacidade, desconexão e suporte

O assistente recebe os dados que você pedir das notas e do cadastro da empresa, e cada chamada usa o seu login. A
[Política de Privacidade](https://nferapido.com.br/privacidade) e os [Termos de Uso](https://nferapido.com.br/termos)
descrevem o tratamento. Para desconectar, abra Configurações → Conectores no painel da NFeRápido e clique em Revogar, ou
remova o conector no assistente.

Documentação: <https://nferapido-docs.netlify.app/guide/conector-claude>. Suporte: <suporte@nferapido.com.br>.

## In English

NFeRápido is a Brazilian electronic invoicing platform (NF-e, NFS-e, NFC-e and CT-e in production; MDF-e in the test
environment). This repository holds the install files for its remote MCP server (`https://api.nferapido.com.br/mcp`,
Streamable HTTP with OAuth). The assistant can read your company's issued and received invoices, check SEFAZ status and
tax registrations, estimate the IBS/CBS reform taxes, and issue NF-e and NFS-e in two steps: it shows a preview and only
issues after you confirm. Cancelling an invoice and sending a correction letter also ask for your confirmation. The
product and the tools are in Brazilian Portuguese.

## Licença

MIT. A licença cobre os arquivos deste repositório, não o serviço da NFeRápido, e não dá direito ao nome nem à marca
NFeRápido.
