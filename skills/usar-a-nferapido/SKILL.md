---
name: usar-a-nferapido
description: Consulta as notas fiscais de uma empresa na NFeRápido (NF-e, NFC-e, NFS-e, CT-e, MDF-e), o status da SEFAZ, CNPJ e inscrição estadual, simula IBS/CBS e o crédito presumido do produtor rural, e emite NF-e e NFS-e em dois passos, com prévia e confirmação. Use quando a pessoa pedir as notas emitidas ou recebidas, o status de uma nota ou da SEFAZ, uma simulação de IBS/CBS ou de crédito presumido, ou para emitir, cancelar ou corrigir uma nota pela NFeRápido.
---

# Usar a NFeRápido

A NFeRápido é um emissor brasileiro de documentos fiscais eletrônicos. As ferramentas vêm do servidor MCP `nferapido`, com
o login da própria pessoa, e valem para UMA empresa: a que ela escolheu ao conectar.

## Antes de tudo

- Comece por `minha_empresa`. Ela diz de quem são os dados (razão social e CNPJ), o `ambiente` (produção ou homologação) e
  se o acesso é de teste (`token_de_teste`). Diga isso à pessoa antes de emitir qualquer coisa.
- Nunca peça token, senha, certificado digital nem código de autenticador na conversa. A conexão já cuida do acesso.

## Consultas (não alteram nada)

- `listar_notas` pede o `modelo`: `nfe`, `nfce`, `nfse`, `cte` ou `mdfe`. NF-e, NFS-e e MDF-e filtram por período (`de` e
  `ate`, em AAAA-MM-DD). NFC-e e CT-e devolvem só as mais recentes: diga isso quando a pessoa pedir um período.
- `consultar_nota` acha uma nota pela chave de acesso de 44 dígitos (NF-e) ou pelo id. Ela devolve os endereços do XML e do
  DANFE ou PDF, não o XML inteiro. Nota rejeitada vem com o motivo: repasse como veio.
- `status_sefaz` mostra a situação da SEFAZ por estado e da plataforma, pelo último retrato, feito de 10 em 10 minutos. Use
  quando uma emissão falhar ou a pessoa perguntar se a SEFAZ está fora.
- `consultar_cnpj` e `consultar_ie` trazem o cadastro de um CNPJ na Receita e a inscrição estadual na SEFAZ. Em
  `consultar_ie`, informe a `uf` sempre que souber: sem ela a consulta varre todos os estados e demora.
- `notas_recebidas` lista NF-e (modelo 55) e CT-e (modelo 57) emitidos por terceiros contra o CNPJ da empresa.
- `simular_ibs_cbs` é estimativa pelo cronograma da reforma tributária. Não é o cálculo de uma nota: diga isso junto do número.
- `credito_presumido_rural` dá o percentual do crédito presumido de IBS e CBS na compra de produtor rural não contribuinte
  (LC 214/2025, art. 168), pela tabela do ano (Portaria 17/2026): busca por nome do produto ou por NCM e, com o `valor_pago`, devolve o
  valor do crédito. Os percentuais mudam a cada ano: informe `data_da_compra` quando não for hoje. É informação da tabela,
  não apuração: quem decide o aproveitamento é a empresa com o contador dela.
- `ibs_cbs_por_ncm` dá o tratamento de IBS e CBS de um produto pela LC 214/2025: para um NCM (inteiro ou o começo, ex.:
  1006.30) ou nome de produto, a regra geral e cada alíquota zero ou redução ligada a ele (anexo e item da lei, CST,
  cClassTrib e a alíquota do ano), com a situação de cada uma no validador da Receita Federal. O resultado é uma lista: o
  mesmo NCM pode ter mais de um tratamento, e o texto do item da lei é a condição de cada um, então mostre-o junto. A tabela
  vale para um ano: informe `data` quando a operação não for deste ano. É informação geral, que não substitui a análise da
  operação; medicamentos e os anexos marcados como pendentes ainda não estão na tabela.

## Emitir NF-e ou NFS-e: sempre em dois passos

1. Junte os dados com a pessoa. Não invente nem deduza campo fiscal que ela não informou (CFOP, NCM, tributação, código
   de serviço, alíquota): pergunte. Enquadramento é decisão da empresa e do contador dela.
2. Chame `preparar_nfe` ou `preparar_nfse`. Nada é transmitido. A resposta traz o `previa_id`, o `resumo` e o `aviso`.
3. Mostre a prévia inteira: o que o `aviso` diz sobre o ambiente (PRODUÇÃO ou homologação), número e série previstos,
   destinatário ou tomador, itens ou descrição do serviço, valores e impostos, e os outros campos que têm efeito (e-mails,
   pagamento, cobrança). Em produção, diga com todas as letras que a nota será real.
4. Espere a pessoa confirmar. Só então chame `emitir_previa` com o `previa_id`. A prévia vale 15 minutos.
5. Se a pessoa mudar qualquer coisa, prepare outra prévia e mostre de novo. Não emita uma prévia que ela não viu.

Se `emitir_previa` responder que a nota ainda está sendo processada, **não prepare outra prévia**: isso pode emitir a nota
em dobro. Consulte com `consultar_nota` em instantes, ou repita `emitir_previa` com o MESMO `previa_id`, que devolve a
mesma nota.

Depois de autorizada, passe o número, a chave e os links que a ferramenta devolveu.

## Cancelar e corrigir (não têm volta)

- `cancelar_nota` cancela NF-e (pela chave ou id, com `justificativa` de 15 a 255 caracteres, dentro do prazo da SEFAZ) ou
  NFS-e (pelo id, com `codigo_cancelamento`: 1 erro na emissão, 2 serviço não prestado, 3 erro de assinatura, 4
  duplicidade). Antes de chamar, confirme com a pessoa QUAL nota (número, valor e destinatário) e o texto do motivo.
- `carta_de_correcao` vale só para NF-e autorizada e não corrige valores, CFOP, destinatário nem datas. Mostre o texto da
  `correcao` e espere a pessoa concordar.

## O que o conector não faz

- Não emite NFC-e, CT-e nem MDF-e: esses são só consulta.
- Não gera boleto, não cobra e não movimenta dinheiro.
- Não faz consultas pagas, não mexe em usuários, certificados nem configurações. Isso continua no painel da NFeRápido.

## Quando a ferramenta recusa

- Repasse a mensagem como veio: ela é a da própria NFeRápido e costuma dizer o campo que falta.
- Se as ferramentas de emissão não aparecem, a conexão foi autorizada só para consulta. A pessoa conecta de novo e
  autoriza a emissão.
- Se a recusa falar em ambiente, a empresa não está liberada para produção, ou o acesso é de teste e emite só em homologação.
