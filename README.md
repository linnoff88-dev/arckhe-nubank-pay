ï»¿# nubank-pay

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Guia de referêÂªncia sobre como **receber PIX numa conta Nubank pessoa fêÂ­sica** e ligar
isso a um sistema (liberar acesso, marcar pedido como pago, etc.) ê¢â¬â junto com uma
anêÂ¡lise honesta do que existe **oficialmente** vs. o que êÂ© **workaround de comunidade**.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## ê¢Å¡Â ê¯Â¸Â Leia isto antes de tudo: o Nubank NêÆO tem API/webhook de pagamento

Pesquisei a documentaêÂ§êÂ£o e os fêÂ³runs oficiais antes de escrever qualquer cêÂ³digo. A
conclusêÂ£o êÂ© direta:

- O Nubank **nêÂ£o publica** uma API de recebimento PIX com webhook, nem para conta
  pessoa fêÂ­sica nem PJ, pro pêÂºblico geral. êâ° um banco, nêÂ£o um gateway de pagamento.
- Isso êÂ© um pedido **recorrente da prêÂ³pria comunidade** ê¢â¬â hêÂ¡ têÂ³picos abertos no
  fêÂ³rum oficial (NuCommunity) pedindo exatamente "webhook de pagamentos recebidos
  por PIX" e "API PIX", sem uma soluêÂ§êÂ£o oficial disponibilizada.
- O que existe de "Open Finance" no Nubank êÂ© o padrêÂ£o regulatêÂ³rio do Banco Central
  (consentimento do cliente para agregaêÂ§êÂ£o/leitura de dados em apps terceiros) ê¢â¬â
  **nêÂ£o êÂ©** um mecanismo para um vendedor coletar pagamentos e ser notificado.
- Toda soluêÂ§êÂ£o que "integra com Nubank" que vocêÂª encontrar por aêÂ­ (incluindo a que
  este repo documenta) êÂ© **engenharia reversa de e-mail de notificaêÂ§êÂ£o**, feita por
  terceiros, nêÂ£o suportada nem endossada pelo Nubank. Pode quebrar a qualquer
  atualizaêÂ§êÂ£o do template de email deles, sem aviso.

**Se vocêÂª precisa de algo confiêÂ¡vel para produêÂ§êÂ£o/negêÂ³cio real, use um gateway de
verdade** (Asaas, Mercado Pago, PagSeguro, EfêÂ­, Stripe...), que têÂªm webhook oficial,
suporte, e ToS que permite uso comercial. Ver o repo irmêÂ£o
[**saas-pay**](https://github.com/linnoff88-dev/saas-pay) para isso ê¢â¬â inclusive com
cartêÂ£o parcelado, o que PIX pessoa fêÂ­sica nêÂ£o faz.

## O que este repo documenta entêÂ£o

Duas coisas **tecnicamente distintas**, que as pessoas costumam confundir:

### 1) Gerar uma cobranêÂ§a PIX vêÂ¡lida (isso êâ° pêÂºblico e documentado)

O "cêÂ³digo PIX" (copia-e-cola / QR Code) segue o padrêÂ£o **BR Code**, especificaêÂ§êÂ£o
aberta do Banco Central (EMV/BR Code), a mesma usada por Nubank, Asaas, Mercado
Pago, etc. Qualquer um pode gerar um BR Code vêÂ¡lido com a prêÂ³pria chave PIX, sem
depender de nenhum banco ê¢â¬â ver `examples/pix-brcode.ts`. Isso funciona com
qualquer banco (Nubank incluso), 100% oficial/documentado, zero engenharia reversa.

### 2) Saber que aquele PIX especêÂ­fico foi pago (isso NêÆO êÂ© oficial)

Aqui mora o problema: o BR Code por si sêÂ³ nêÂ£o avisa ninguêÂ©m quando êÂ© pago ê¢â¬â quem
recebe sêÂ³ vêÂª o dinheiro cair na conta. Pra automatizar "email de acesso quando
pagar", a êÂºnica forma sem gateway êÂ© o workaround descrito abaixo.

## O workaround de comunidade: ler o e-mail de notificaêÂ§êÂ£o

Quando vocêÂª recebe uma transferêÂªncia PIX na conta Nubank, o Nubank manda um e-mail
de notificaêÂ§êÂ£o, remetente **`todomundo@nubank.com.br`**. A têÂ©cnica (documentada por
projetos de cêÂ³digo aberto como referêÂªncia, ex.: `XDukeHD/nubank-api-pix`) êÂ©:

1. Autenticar na **Gmail API** (OAuth2, nêÂ£o IMAP com senha) na caixa que recebe os
   avisos do Nubank.
2. Fazer polling periêÂ³dico (ex.: a cada 20-60s) filtrando
   `from:todomundo@nubank.com.br subject:(Pix OR transferêÂªncia OR pagamento) is:unread`.
3. Extrair o **valor** do corpo do email (HTML ê¢â â texto, regex tipo `R$\s*(\d+[,.]\d+)`).
4. Casar esse valor com uma "cobranêÂ§a pendente" no seu banco, **por valor com
   tolerêÂ¢ncia** (ex.: êÂ±R$0,03) ê¢â¬â porque o BR Code estêÂ¡tico de conta pessoa nêÂ£o
   carrega nenhum identificador êÂºnico de quem pagou nem txid dinêÂ¢mico.
5. Marcar como pago, disparar seu prêÂ³prio webhook interno, marcar o email como lido.

Ver `examples/gmail-payment-watcher.ts` (o polling + Gmail API) e
`examples/parse-payment-email.ts` (extraêÂ§êÂ£o do valor do corpo do email).

## Fallback: pessoa manda o comprovante (quando o automêÂ¡tico falha)

O watcher de email cobre o caso feliz. Mas êÂ s vezes a pessoa paga e, por algum
motivo, o acesso automêÂ¡tico nêÂ£o libera (o parser nêÂ£o casou, o valor nêÂ£o bateu por
causa de arredondamento no app dela, o polling ainda nêÂ£o rodou, etc.). Pra esse
caso, um canal alternativo funciona bem: **a prêÂ³pria pessoa manda o comprovante**
(print/PDF do pagamento) e vocêÂª valida.

O ponto crêÂ­tico: **o comprovante sozinho nêÂ£o prova nada** ê¢â¬â êÂ© uma imagem, e imagem
se edita. Ele sêÂ³ vira prova de verdade quando cruzado com o que **vocêÂª jêÂ¡ recebeu
de fato** (o mesmo email do Nubank do fluxo principal). Ou seja, este canal nêÂ£o
substitui o watcher ê¢â¬â ele **consulta** o que o watcher jêÂ¡ capturou.

Fluxo:

1. Pessoa envia o comprovante (imagem/PDF) ê¢â¬â por email, upload, WhatsApp, o que for.
2. **OCR/visêÂ£o computacional** extrai do comprovante: valor, data/hora, e o
   **ID da transaêÂ§êÂ£o** (`endToEndId`, comeêÂ§a com `E` ê¢â¬â todo comprovante PIX tem
   isso, êÂ© o identificador êÂºnico do Banco Central pra aquela transferêÂªncia).
3. Cruza esses dados com os **pagamentos jêÂ¡ recebidos por email e ainda em
   aberto** (o mesmo conjunto que o `gmail-payment-watcher.ts` foi acumulando,
   mas que por algum motivo nêÂ£o casou com nenhuma cobranêÂ§a ainda) ê¢â¬â por
   `endToEndId` se o OCR conseguiu ler (match exato, sem ambiguidade nenhuma) ou,
   na falta dele, por valor+data como no fluxo principal.
4. Se bater com um pagamento que estêÂ¡ **de fato aberto/recebido** (nêÂ£o êÂ© sêÂ³ "a
   pessoa disse que pagou"), libera o acesso. Se nêÂ£o bater com nada recebido de
   verdade, **nêÂ£o libera** ê¢â¬â êÂ© o sinal de comprovante forjado, PIX ainda nêÂ£o
   caêÂ­do, ou pago pra chave errada.

Ver `examples/comprovante-ocr-validator.ts`.

Por que isso êÂ© mais seguro que sêÂ³ "olhar o print e confiar": o cruzamento contra
o que jêÂ¡ estêÂ¡ registrado como recebido êÂ© o que torna o comprovante enviado pela
pessoa inêÂºtil como forjaria ê¢â¬â ele sêÂ³ libera acesso se casar com dinheiro que
**realmente entrou**, nêÂ£o com o que a imagem alega.

## Por que isso êÂ© frêÂ¡gil ê¢â¬â leia antes de usar em qualquer coisa sêÂ©ria

- **Casamento por valor, nêÂ£o por identidade.** Sem txid dinêÂ¢mico, dois clientes
  pagando o mesmo valor no mesmo minuto colidem. MitigaêÂ§êÂ£o parcial: pedir um valor
  "quebrado" êÂºnico por cobranêÂ§a (ex.: R$ 42,07 em vez de R$ 42,00) ê¢â¬â ainda assim
  nêÂ£o êÂ© robusto.
- **Acopla ao template de email do Nubank.** Eles podem mudar o HTML/assunto a
  qualquer momento sem aviso, e sua regex para de casar ê¢â¬â sem erro visêÂ­vel, sêÂ³
  silenciosamente para de funcionar.
- **Delay real.** NêÂ£o êÂ© webhook ê¢â¬â êÂ© polling. LatêÂªncia mêÂ­nima = intervalo de
  checagem (dezenas de segundos), nêÂ£o instantêÂ¢neo.
- **Risco de ToS / bloqueio de conta.** Conta pessoa fêÂ­sica recebendo PIX de forma
  recorrente e "comercial" (muitos remetentes distintos, valores padronizados,
  automaêÂ§êÂ£o) êÂ© o padrêÂ£o que bancos (nêÂ£o sêÂ³ Nubank) monitoram para suspeita de
  atividade comercial nêÂ£o declarada (que exigiria conta PJ) ê¢â¬â pode gerar bloqueio
  preventivo da conta. **Isso nêÂ£o êÂ© hipotêÂ©tico**: êÂ© o motivo pelo qual gateways PJ
  existem.
- **Sem estorno/chargeback protegido, sem nota fiscal, sem parcelamento.** PIX
  pessoa fêÂ­sica êÂ© isso: PIX. CartêÂ£o, parcelamento e emissêÂ£o fiscal exigem um
  gateway/PJ de verdade.
- **OAuth do Gmail em produêÂ§êÂ£o precisa passar por verificaêÂ§êÂ£o do Google** se for
  usar fora do seu prêÂ³prio uso pessoal (escopo sensêÂ­vel de leitura de email).

**Uso legêÂ­timo disto**: projeto pessoal, side project de baixêÂ­ssimo volume, teste,
prova de conceito, "vendo pra 5 amigos". Uso ilegêÂ­timo: qualquer coisa que pareêÂ§a
"negêÂ³cio" de verdade ê¢â¬â aêÂ­ êÂ© PJ + gateway, sem atalho.

## Arquivos deste repo

```
examples/
  pix-brcode.ts               gera um BR Code (copia-e-cola/QR) PIX vêÂ¡lido ê¢â¬â padrêÂ£o pêÂºblico BACEN, funciona com qualquer banco
  gmail-payment-watcher.ts     polling na Gmail API filtrando o remetente do Nubank
  parse-payment-email.ts       extraêÂ§êÂ£o de valor/data do corpo do email (regex)
  match-and-notify.ts          casa o valor extraêÂ­do com uma cobranêÂ§a pendente (tolerêÂ¢ncia) e dispara webhook interno
  comprovante-ocr-validator.ts fallback: OCR/visêÂ£o no comprovante enviado pela pessoa + cruzamento contra o que jêÂ¡ foi recebido de verdade
```

## Setup (se vocêÂª decidir seguir mesmo assim)

1. **Chave PIX**: sua chave (CPF, telefone, email ou aleatêÂ³ria) cadastrada no Nubank.
   NêÂ£o precisa de nada especial pra gerar o BR Code ê¢â¬â êÂ© offline, sêÂ³ precisa da chave.
2. **Gmail API**: criar um projeto no [Google Cloud Console](https://console.cloud.google.com/),
   habilitar a Gmail API, criar credenciais OAuth2 (client id/secret), gerar um
   `refresh_token` pra caixa que recebe os avisos do Nubank (escopo
   `https://www.googleapis.com/auth/gmail.modify`).
3. VariêÂ¡veis de ambiente ê¢â¬â ver seêÂ§êÂ£o abaixo.
4. Rodar o watcher (`gmail-payment-watcher.ts`) como processo de fundo (cron/daemon).

## VariêÂ¡veis de ambiente

```bash
PIX_KEY=                    # sua chave PIX (cpf/telefone/email/aleatêÂ³ria)
PIX_MERCHANT_NAME=          # nome do recebedor (mêÂ¡x. 25 chars, sem acento, BR Code)
PIX_MERCHANT_CITY=          # cidade do recebedor (mêÂ¡x. 15 chars, sem acento)

GMAIL_USER=                 # a caixa que recebe os avisos do Nubank
GMAIL_CLIENT_ID=
GMAIL_CLIENT_SECRET=
GMAIL_REFRESH_TOKEN=
NUBANK_EMAIL_SENDER=todomundo@nubank.com.br   # nêÂ£o mude ê¢â¬â êÂ© o remetente real, confirmado

WEBHOOK_URL=                 # sua rota interna que recebe o "pagamento confirmado"
WEBHOOK_SECRET=
```

## CrêÂ©ditos / fontes

- TêÂ©cnica de leitura de email documentada como referêÂªncia a partir do projeto de
  cêÂ³digo aberto `XDukeHD/nubank-api-pix` (MIT) ê¢â¬â nêÂ£o êÂ© afiliado ao Nubank, êÂ©
  engenharia reversa de terceiro.
- DiscussêÂµes da comunidade confirmando a ausêÂªncia de webhook oficial: fêÂ³rum
  NuCommunity, têÂ³picos "API, webhook de pagamentos recebidos por Pix" e "Webhook pix".
- PadrêÂ£o BR Code (PIX copia-e-cola/QR): especificaêÂ§êÂ£o têÂ©cnica pêÂºblica do Banco
  Central do Brasil (Manual de PadrêÂµes para IniciaêÂ§êÂ£o do Pix / EMV QR Code).

Nenhum dado real de conta, chave ou credencial estêÂ¡ neste repo.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>