# Subir a base e os 4 rascunhos no RD Station da CCONet

Tudo que depende de preparação já está pronto nesta pasta. O que falta é colar no
RD Station, que é uma conta do cliente, com login da agência, e à qual esta sessão
não tem acesso (não há conector de RD Station nem ponte com o Chrome da agência).

Passo a passo abaixo. Tempo estimado: 20 minutos.

## Arquivos desta pasta

| Arquivo | Para que serve |
|---|---|
| `base-contatos-rd-station.csv` | É o arquivo que entra na importação. 38 contatos, UTF-8, colunas `Nome,Email,Empresa`. **Entregue no chat e deixado fora do versionamento de propósito:** são nomes e e-mails de terceiros, que não devem ficar no histórico do git. Guarde no Drive do cliente. |
| `Conferencia-da-base.md` | O que achei de errado ou duvidoso na base. **Leia antes de importar.** |
| `Copy-dos-4-emails.md` | Assunto, preheader, headline, corpo e CTA dos quatro e-mails, em texto. |
| `emails/01-a-cconet-evoluiu.html` | Código do e-mail 1. |
| `emails/02-o-que-muda.html` | Código do e-mail 2. |
| `emails/03-security-mobility.html` | Código do e-mail 3. |
| `emails/04-campus-defense.html` | Código do e-mail 4. |
| `CCONet-4-Emails-Revisao.pdf` | Os quatro e-mails renderizados, para conferir antes de colar. |

---

## Parte 1 · Importar a base

1. No RD Station Marketing, vá em **Contatos** e escolha **Importar contatos**
   (dependendo do plano, aparece como "Gestão de contatos" no menu lateral).
2. Suba `base-contatos-rd-station.csv`.
3. No mapeamento de colunas, ligue:
   - `Email` → **E-mail**
   - `Nome` → **Nome**
   - `Empresa` → **Empresa**
4. Marque a base com a tag **`hub4-cities-lancamento`**. É essa tag que vai virar a
   segmentação do disparo. Sem ela você vai ter que selecionar 38 contatos na mão.
5. Se o RD pedir declaração de origem da base, use: *base de relacionamento comercial
   B2B da CCONet, parceiros e integradores*.
6. Confirme. Ao final o RD mostra quantos entraram como novos e quantos já existiam.
   **Anote esse número**: se já existiam muitos, a base não é nova e vale conferir se
   eles já estão em outra automação.

### Depois de importar

Crie a segmentação que o disparo vai usar:
**Segmentações → Criar segmentação → Contatos com a tag `hub4-cities-lancamento`.**

Antes de agendar o primeiro envio, remova dessa segmentação os contatos apontados
na `Conferencia-da-base.md` que você decidir não disparar (hoje são dois candidatos:
`tst.contratos@outlook.com` e `nfe@dgt.com.br`).

---

## Parte 2 · Criar os quatro rascunhos

Repita para cada um dos quatro arquivos de `emails/`.

1. **Relacionamento → E-mails → Criar e-mail.**
2. Tipo: **E-mail único** (não automação; a automação só faz sentido se você quiser
   que os quatro saiam em cadeia por comportamento, e não em datas fixas).
3. No editor, escolha a opção de **HTML** / **Importar HTML**, não o editor de arrastar.
   Cole o conteúdo inteiro do arquivo `.html`, da primeira à última linha.
4. Preencha os campos de cabeçalho com o que está na tabela abaixo.
5. **Salve e não agende.** O e-mail fica como **Rascunho**, que é o que você pediu.

### Campos de cada e-mail

| # | Arquivo | Assunto | Preheader |
|---|---|---|---|
| 1 | `01-a-cconet-evoluiu.html` | A CCONet mudou. E não foi apenas o nome. | Conheça o HUB4 Cities, o novo ecossistema de tecnologia para cidades inteligentes. |
| 2 | `02-o-que-muda.html` | O que muda com o HUB4 Cities? | As soluções que você já conhece agora fazem parte de um ecossistema muito maior. |
| 3 | `03-security-mobility.html` | Segurança e mobilidade agora falam a mesma língua | Conheça duas frentes do HUB4 Cities que transformam dados urbanos em capacidade de resposta. |
| 4 | `04-campus-defense.html` | Uma cidade inteligente também protege antes do problema acontecer | Segurança escolar e defesa civil também fazem parte do novo ecossistema da CCONet. |

O preheader já está dentro do HTML, no bloco escondido do topo. Preencher o campo do RD
também é o certo: é ele que a maioria dos clientes de e-mail lê.

**Remetente:** combine com o cliente. O natural é `comercial@cconet.com.br` com nome
de exibição "CCONet". Se o domínio `cconet.com.br` ainda não estiver autenticado
(SPF, DKIM e DMARC) dentro do RD Station, **autentique antes do primeiro disparo**.
Sem isso, uma base nova de 38 contatos corporativos cai em spam com facilidade.

---

## Parte 3 · Conferir antes de agendar

Faça isso uma vez, no e-mail 1, antes de criar os outros três. Se algo estiver
errado no template, você corrige uma vez só.

1. **Preview.** Veja desktop e mobile dentro do próprio RD.
2. **Link de descadastro.** Confirme que ele aparece no rodapé do preview. O RD Station
   costuma inserir sozinho, mas em e-mail colado como HTML isso varia por conta.
   Se não aparecer, o HTML tem um comentário marcando o ponto exato onde inserir o
   campo de opt-out do RD (no rodapé, logo abaixo da frase "Você recebeu este e-mail
   porque mantém relacionamento comercial com a CCONet"). **Não agende sem esse link.**
3. **Teste real.** Dispare um teste para um e-mail seu no Gmail e um no Outlook.
   O Outlook renderiza diferente e é onde está a maior fatia desta base: 15 dos 27
   domínios da lista usam Microsoft 365, 7 usam Google Workspace e 5 usam provedores
   nacionais (Locaweb, Hostinger, UHServer, SecureServer, Cloudostec).
4. **Clique nos botões.** Os quatro CTAs apontam para:
   - E-mails 1, 2 e 3 → `https://www.cconet.com.br/hub4-cities/`
   - E-mail 4 → `https://www.cconet.com.br/contato/`

   Verificado em 04/12/2026: as duas páginas respondem 200 e já estão com o site novo
   no ar. O site inteiro da reestruturação foi publicado, com `/hub4-cities/`,
   `/a-cconet/`, `/cases/`, `/integrador/` e `/contato/`, o menu reconstruído e
   "Muralha Digital®" fora da navegação.

   Por isso os três primeiros CTAs apontam para `/hub4-cities/` e não para a home: a
   página do ecossistema agora existe e é exatamente o que a copy promete. Mandar para
   a home faria o leitor procurar sozinho.
5. **UTM.** Se quiser medir no GA4, acrescente nos links:
   `?utm_source=rdstation&utm_medium=email&utm_campaign=hub4-cities-lancamento&utm_content=email-1`
   trocando o `utm_content` em cada um dos quatro.

---

## Parte 4 · Cadência sugerida

A sequência tem arco: anúncio, explicação, Security + Mobility, Campus + Defense.
Funciona melhor espaçada, não em dias seguidos.

| E-mail | Quando |
|---|---|
| 1 | Dia 1, terça ou quarta, entre 9h e 10h |
| 2 | Dia 8 |
| 3 | Dia 15 |
| 4 | Dia 22 |

Evite segunda de manhã e sexta à tarde. Para base B2B de tecnologia, terça e quarta
pela manhã é o melhor horário.

---

## O que ficou pendente de decisão sua

1. Tirar ou manter `tst.contratos@outlook.com` e `nfe@dgt.com.br` no primeiro disparo.
2. Se o CTA do e-mail 4 vira **"Seja um integrador CCONet"** apontando para
   `https://www.cconet.com.br/integrador/`, já que a base é de parceiros e não de
   gestores públicos. Essa página existe e está no ar, com o título "Seja Integrador
   CCONet | Represente a Plataforma HUB4". Se você quiser essa troca, é uma linha no
   HTML do e-mail 4 e eu faço. Ver item 5 da `Conferencia-da-base.md`.
3. Data de início, já que a copy foi escrita para agosto. O site novo já está no ar,
   então não há mais nada bloqueando o disparo do lado da página de destino.
4. Remetente e autenticação de domínio no RD Station.

## Observação sobre os nomes das telas

Os nomes de menu do RD Station mudam entre planos e versões. Se "Importar contatos"
não estiver onde descrevi, procure por "Importar" dentro da área de contatos, e a
opção de HTML dentro do editor de e-mail aparece na tela de escolha de modelo. O
essencial é o que está em negrito: importar com a tag, colar o HTML inteiro, salvar
como rascunho sem agendar.
