# NFeRápido

A [NFeRápido](https://nferapido.com.br) é um emissor brasileiro de documentos fiscais eletrônicos. Este plugin liga o Claude
à sua empresa na NFeRápido: você pergunta pelas notas emitidas e recebidas, pelo status de uma nota ou da SEFAZ, e pede a
emissão de NF-e e NFS-e numa conversa. **Nada é emitido sem prévia:** o Claude mostra a nota como ela vai sair e só emite
depois que você confirma. Cancelar nota e carta de correção também pedem a sua confirmação.

O servidor roda na NFeRápido; este plugin traz o conector e as instruções de uso.

## Antes de conectar

- Uma conta na NFeRápido, com acesso à empresa que o Claude vai usar.
- Para emitir de verdade, a empresa liberada para produção. Ao conectar você pode marcar **Só homologação** para testar
  sem emitir nota real.

No primeiro uso, o Claude abre a página da NFeRápido: você entra com o seu login, escolhe a empresa, decide se autoriza a
emissão e confirma.

## O que dá para fazer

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
| `preparar_nfe` | monta a prévia de uma NF-e, sem emitir |
| `preparar_nfse` | monta a prévia de uma NFS-e, sem emitir |
| `emitir_previa` | emite a prévia que você viu e confirmou |
| `cancelar_nota` | cancela uma NF-e ou uma NFS-e, com o motivo |
| `carta_de_correcao` | registra uma carta de correção numa NF-e autorizada |

As cinco últimas só aparecem se você autorizar a emissão ao conectar.

## Exemplos de pedidos

- "Liste as minhas NFS-e de dezembro."
- "A SEFAZ de São Paulo está no ar?"
- "Qual é a inscrição estadual deste CNPJ em Minas Gerais?"
- "Qual é o crédito presumido na compra de arroz em casca de um produtor rural?"
- "Prepare uma NFS-e de R$ 1.500,00 para este tomador, com esta descrição." (o Claude mostra a prévia e espera o seu sim)

## O que o plugin não faz

Não emite NFC-e, CT-e nem MDF-e (só consulta), não gera boleto nem movimenta dinheiro, não faz consultas pagas e não mexe
em usuários, certificados ou configurações. Ele não devolve o XML inteiro na conversa: devolve os endereços.

## Privacidade, desconexão e suporte

O Claude recebe os dados que você pedir das notas e do cadastro da empresa, e cada chamada usa o seu login. A
[Política de Privacidade](https://nferapido.com.br/privacidade) e os [Termos de Uso](https://nferapido.com.br/termos)
descrevem o tratamento. Para desconectar, abra Configurações → Conectores no painel da NFeRápido e clique em Revogar, ou
remova o conector no Claude.

Documentação: <https://nferapido-docs.netlify.app/guide/conector-claude>. Suporte: <suporte@nferapido.com.br>.

## In English

NFeRápido is a Brazilian electronic invoicing platform (NF-e, NFS-e, NFC-e and CT-e in production; MDF-e in the test
environment). With this plugin, Claude can read your company's issued and received invoices, check SEFAZ status and tax
registrations, estimate the IBS/CBS reform taxes, and issue NF-e and NFS-e in two steps: it shows a preview and only
issues after you confirm. Cancelling an invoice and sending a correction letter also ask for your confirmation. The
product and the tools are in Brazilian Portuguese.

## Licença

Arquivos deste plugin sob a licença MIT. O serviço segue os [Termos de Uso](https://nferapido.com.br/termos). A licença
não dá direito ao nome nem à marca NFeRápido. Empresa: REFEICARD ADMINISTRADORA DE CONVENIOS E TURISMO LTDA,
CNPJ 00.801.272/0001-90.
