# nubank-pay

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Guia de referÃªncia sobre como **receber PIX numa conta Nubank pessoa fÃ­sica** e ligar
isso a um sistema (liberar acesso, marcar pedido como pago, etc.) â€” junto com uma
anÃ¡lise honesta do que existe **oficialmente** vs. o que Ã© **workaround de comunidade**.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/nubank-pay/guia/**

## âš ï¸ Leia isto antes de tudo: o Nubank NÃƒO tem API/webhook de pagamento

Pesquisei a documentaÃ§Ã£o e os fÃ³runs oficiais antes de escrever qualquer cÃ³digo. A
conclusÃ£o Ã© direta:

- O Nubank **nÃ£o publica** uma API de recebimento PIX com webhook, nem para conta
  pessoa fÃ­sica nem PJ, pro pÃºblico geral. Ã‰ um banco, nÃ£o um gateway de pagamento.
- Isso Ã© um pedido **recorrente da prÃ³pria comunidade** â€” hÃ¡ tÃ³picos abertos no
  fÃ³rum oficial (NuCommunity) pedindo exatamente "webhook de pagamentos recebidos
  por PIX" e "API PIX", sem uma soluÃ§Ã£o oficial disponibilizada.
- O que existe de "Open Finance" no Nubank Ã© o padrÃ£o regulatÃ³rio do Banco Central
  (consentimento do cliente para agregaÃ§Ã£o/leitura de dados em apps terceiros) â€”
  **nÃ£o Ã©** um mecanismo para um vendedor coletar pagamentos e ser notificado.
- Toda soluÃ§Ã£o que "integra com Nubank" que vocÃª encontrar por aÃ­ (incluindo a que
  este repo documenta) Ã© **engenharia reversa de e-mail de notificaÃ§Ã£o**, feita por
  terceiros, nÃ£o suportada nem endossada pelo Nubank. Pode quebrar a qualquer
  atualizaÃ§Ã£o do template de email deles, sem aviso.

**Se vocÃª precisa de algo confiÃ¡vel para produÃ§Ã£o/negÃ³cio real, use um gateway de
verdade** (Asaas, Mercado Pago, PagSeguro, EfÃ­, Stripe...), que tÃªm webhook oficial,
suporte, e ToS que permite uso comercial. Ver o repo irmÃ£o
[**saas-pay**](https://github.com/inematds/saas-pay) para isso â€” inclusive com
cartÃ£o parcelado, o que PIX pessoa fÃ­sica nÃ£o faz.

## O que este repo documenta entÃ£o

Duas coisas **tecnicamente distintas**, que as pessoas costumam confundir:

### 1) Gerar uma cobranÃ§a PIX vÃ¡lida (isso Ã‰ pÃºblico e documentado)

O "cÃ³digo PIX" (copia-e-cola / QR Code) segue o padrÃ£o **BR Code**, especificaÃ§Ã£o
aberta do Banco Central (EMV/BR Code), a mesma usada por Nubank, Asaas, Mercado
Pago, etc. Qualquer um pode gerar um BR Code vÃ¡lido com a prÃ³pria chave PIX, sem
depender de nenhum banco â€” ver `examples/pix-brcode.ts`. Isso funciona com
qualquer banco (Nubank incluso), 100% oficial/documentado, zero engenharia reversa.

### 2) Saber que aquele PIX especÃ­fico foi pago (isso NÃƒO Ã© oficial)

Aqui mora o problema: o BR Code por si sÃ³ nÃ£o avisa ninguÃ©m quando Ã© pago â€” quem
recebe sÃ³ vÃª o dinheiro cair na conta. Pra automatizar "email de acesso quando
pagar", a Ãºnica forma sem gateway Ã© o workaround descrito abaixo.

## O workaround de comunidade: ler o e-mail de notificaÃ§Ã£o

Quando vocÃª recebe uma transferÃªncia PIX na conta Nubank, o Nubank manda um e-mail
de notificaÃ§Ã£o, remetente **`todomundo@nubank.com.br`**. A tÃ©cnica (documentada por
projetos de cÃ³digo aberto como referÃªncia, ex.: `XDukeHD/nubank-api-pix`) Ã©:

1. Autenticar na **Gmail API** (OAuth2, nÃ£o IMAP com senha) na caixa que recebe os
   avisos do Nubank.
2. Fazer polling periÃ³dico (ex.: a cada 20-60s) filtrando
   `from:todomundo@nubank.com.br subject:(Pix OR transferÃªncia OR pagamento) is:unread`.
3. Extrair o **valor** do corpo do email (HTML â†’ texto, regex tipo `R$\s*(\d+[,.]\d+)`).
4. Casar esse valor com uma "cobranÃ§a pendente" no seu banco, **por valor com
   tolerÃ¢ncia** (ex.: Â±R$0,03) â€” porque o BR Code estÃ¡tico de conta pessoa nÃ£o
   carrega nenhum identificador Ãºnico de quem pagou nem txid dinÃ¢mico.
5. Marcar como pago, disparar seu prÃ³prio webhook interno, marcar o email como lido.

Ver `examples/gmail-payment-watcher.ts` (o polling + Gmail API) e
`examples/parse-payment-email.ts` (extraÃ§Ã£o do valor do corpo do email).

## Fallback: pessoa manda o comprovante (quando o automÃ¡tico falha)

O watcher de email cobre o caso feliz. Mas Ã s vezes a pessoa paga e, por algum
motivo, o acesso automÃ¡tico nÃ£o libera (o parser nÃ£o casou, o valor nÃ£o bateu por
causa de arredondamento no app dela, o polling ainda nÃ£o rodou, etc.). Pra esse
caso, um canal alternativo funciona bem: **a prÃ³pria pessoa manda o comprovante**
(print/PDF do pagamento) e vocÃª valida.

O ponto crÃ­tico: **o comprovante sozinho nÃ£o prova nada** â€” Ã© uma imagem, e imagem
se edita. Ele sÃ³ vira prova de verdade quando cruzado com o que **vocÃª jÃ¡ recebeu
de fato** (o mesmo email do Nubank do fluxo principal). Ou seja, este canal nÃ£o
substitui o watcher â€” ele **consulta** o que o watcher jÃ¡ capturou.

Fluxo:

1. Pessoa envia o comprovante (imagem/PDF) â€” por email, upload, WhatsApp, o que for.
2. **OCR/visÃ£o computacional** extrai do comprovante: valor, data/hora, e o
   **ID da transaÃ§Ã£o** (`endToEndId`, comeÃ§a com `E` â€” todo comprovante PIX tem
   isso, Ã© o identificador Ãºnico do Banco Central pra aquela transferÃªncia).
3. Cruza esses dados com os **pagamentos jÃ¡ recebidos por email e ainda em
   aberto** (o mesmo conjunto que o `gmail-payment-watcher.ts` foi acumulando,
   mas que por algum motivo nÃ£o casou com nenhuma cobranÃ§a ainda) â€” por
   `endToEndId` se o OCR conseguiu ler (match exato, sem ambiguidade nenhuma) ou,
   na falta dele, por valor+data como no fluxo principal.
4. Se bater com um pagamento que estÃ¡ **de fato aberto/recebido** (nÃ£o Ã© sÃ³ "a
   pessoa disse que pagou"), libera o acesso. Se nÃ£o bater com nada recebido de
   verdade, **nÃ£o libera** â€” Ã© o sinal de comprovante forjado, PIX ainda nÃ£o
   caÃ­do, ou pago pra chave errada.

Ver `examples/comprovante-ocr-validator.ts`.

Por que isso Ã© mais seguro que sÃ³ "olhar o print e confiar": o cruzamento contra
o que jÃ¡ estÃ¡ registrado como recebido Ã© o que torna o comprovante enviado pela
pessoa inÃºtil como forjaria â€” ele sÃ³ libera acesso se casar com dinheiro que
**realmente entrou**, nÃ£o com o que a imagem alega.

## Por que isso Ã© frÃ¡gil â€” leia antes de usar em qualquer coisa sÃ©ria

- **Casamento por valor, nÃ£o por identidade.** Sem txid dinÃ¢mico, dois clientes
  pagando o mesmo valor no mesmo minuto colidem. MitigaÃ§Ã£o parcial: pedir um valor
  "quebrado" Ãºnico por cobranÃ§a (ex.: R$ 42,07 em vez de R$ 42,00) â€” ainda assim
  nÃ£o Ã© robusto.
- **Acopla ao template de email do Nubank.** Eles podem mudar o HTML/assunto a
  qualquer momento sem aviso, e sua regex para de casar â€” sem erro visÃ­vel, sÃ³
  silenciosamente para de funcionar.
- **Delay real.** NÃ£o Ã© webhook â€” Ã© polling. LatÃªncia mÃ­nima = intervalo de
  checagem (dezenas de segundos), nÃ£o instantÃ¢neo.
- **Risco de ToS / bloqueio de conta.** Conta pessoa fÃ­sica recebendo PIX de forma
  recorrente e "comercial" (muitos remetentes distintos, valores padronizados,
  automaÃ§Ã£o) Ã© o padrÃ£o que bancos (nÃ£o sÃ³ Nubank) monitoram para suspeita de
  atividade comercial nÃ£o declarada (que exigiria conta PJ) â€” pode gerar bloqueio
  preventivo da conta. **Isso nÃ£o Ã© hipotÃ©tico**: Ã© o motivo pelo qual gateways PJ
  existem.
- **Sem estorno/chargeback protegido, sem nota fiscal, sem parcelamento.** PIX
  pessoa fÃ­sica Ã© isso: PIX. CartÃ£o, parcelamento e emissÃ£o fiscal exigem um
  gateway/PJ de verdade.
- **OAuth do Gmail em produÃ§Ã£o precisa passar por verificaÃ§Ã£o do Google** se for
  usar fora do seu prÃ³prio uso pessoal (escopo sensÃ­vel de leitura de email).

**Uso legÃ­timo disto**: projeto pessoal, side project de baixÃ­ssimo volume, teste,
prova de conceito, "vendo pra 5 amigos". Uso ilegÃ­timo: qualquer coisa que pareÃ§a
"negÃ³cio" de verdade â€” aÃ­ Ã© PJ + gateway, sem atalho.

## Arquivos deste repo

```
examples/
  pix-brcode.ts               gera um BR Code (copia-e-cola/QR) PIX vÃ¡lido â€” padrÃ£o pÃºblico BACEN, funciona com qualquer banco
  gmail-payment-watcher.ts     polling na Gmail API filtrando o remetente do Nubank
  parse-payment-email.ts       extraÃ§Ã£o de valor/data do corpo do email (regex)
  match-and-notify.ts          casa o valor extraÃ­do com uma cobranÃ§a pendente (tolerÃ¢ncia) e dispara webhook interno
  comprovante-ocr-validator.ts fallback: OCR/visÃ£o no comprovante enviado pela pessoa + cruzamento contra o que jÃ¡ foi recebido de verdade
```

## Setup (se vocÃª decidir seguir mesmo assim)

1. **Chave PIX**: sua chave (CPF, telefone, email ou aleatÃ³ria) cadastrada no Nubank.
   NÃ£o precisa de nada especial pra gerar o BR Code â€” Ã© offline, sÃ³ precisa da chave.
2. **Gmail API**: criar um projeto no [Google Cloud Console](https://console.cloud.google.com/),
   habilitar a Gmail API, criar credenciais OAuth2 (client id/secret), gerar um
   `refresh_token` pra caixa que recebe os avisos do Nubank (escopo
   `https://www.googleapis.com/auth/gmail.modify`).
3. VariÃ¡veis de ambiente â€” ver seÃ§Ã£o abaixo.
4. Rodar o watcher (`gmail-payment-watcher.ts`) como processo de fundo (cron/daemon).

## VariÃ¡veis de ambiente

```bash
PIX_KEY=                    # sua chave PIX (cpf/telefone/email/aleatÃ³ria)
PIX_MERCHANT_NAME=          # nome do recebedor (mÃ¡x. 25 chars, sem acento, BR Code)
PIX_MERCHANT_CITY=          # cidade do recebedor (mÃ¡x. 15 chars, sem acento)

GMAIL_USER=                 # a caixa que recebe os avisos do Nubank
GMAIL_CLIENT_ID=
GMAIL_CLIENT_SECRET=
GMAIL_REFRESH_TOKEN=
NUBANK_EMAIL_SENDER=todomundo@nubank.com.br   # nÃ£o mude â€” Ã© o remetente real, confirmado

WEBHOOK_URL=                 # sua rota interna que recebe o "pagamento confirmado"
WEBHOOK_SECRET=
```

## CrÃ©ditos / fontes

- TÃ©cnica de leitura de email documentada como referÃªncia a partir do projeto de
  cÃ³digo aberto `XDukeHD/nubank-api-pix` (MIT) â€” nÃ£o Ã© afiliado ao Nubank, Ã©
  engenharia reversa de terceiro.
- DiscussÃµes da comunidade confirmando a ausÃªncia de webhook oficial: fÃ³rum
  NuCommunity, tÃ³picos "API, webhook de pagamentos recebidos por Pix" e "Webhook pix".
- PadrÃ£o BR Code (PIX copia-e-cola/QR): especificaÃ§Ã£o tÃ©cnica pÃºblica do Banco
  Central do Brasil (Manual de PadrÃµes para IniciaÃ§Ã£o do Pix / EMV QR Code).

Nenhum dado real de conta, chave ou credencial estÃ¡ neste repo.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>