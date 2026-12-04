# Briefing para colar no Claude do Chrome da agência

Cole o bloco abaixo inteiro na primeira mensagem. Ele foi escrito para um Claude que
não conhece nada desta conversa e só tem acesso ao navegador da agência.

Antes de colar, deixe abertas duas abas: o RD Station Marketing da CCONet, logado, e
esta pasta de arquivos acessível na máquina (ou tenha o CSV e os quatro HTML à mão).

---

Preciso que você faça duas coisas no RD Station Marketing da CCONet, que já está
logado em uma aba deste Chrome. Não dispare nada: tudo fica como rascunho, porque eu
ainda vou conferir e agendar.

## Tarefa 1 · Importar a base de contatos

Arquivo: `base-contatos-rd-station.csv`, 38 contatos, UTF-8, colunas `Nome,Email,Empresa`.

1. Vá na área de contatos e abra a importação.
2. Suba o CSV.
3. Mapeie: `Email` para E-mail, `Nome` para Nome, `Empresa` para Empresa.
4. Marque toda a importação com a tag `hub4-cities-lancamento`.
5. Se pedir declaração de origem da base, use: base de relacionamento comercial B2B da
   CCONet, parceiros e integradores.
6. Me diga ao final quantos entraram como novos e quantos já existiam.

Depois, crie uma segmentação chamada `HUB4 Cities lançamento`, com o critério
"contatos com a tag `hub4-cities-lancamento`".

**Não inclua na segmentação** estes dois endereços, que estão na base mas foram vetados:
`tst.contratos@outlook.com` e `nfe@dgt.com.br`.

## Tarefa 0 · Antes de tudo, o domínio

Tem um aviso no topo da conta: "Existem domínios não propagados na sua conta".
Clique em **Verificar domínios** e me diga o estado do `cconet.com.br`: SPF, DKIM e
DMARC, cada um válido ou não.

Isso vem primeiro porque sem autenticação o disparo cai em spam. Se não estiver
propagado, pare e me avise. Os rascunhos podem ser criados do mesmo jeito, mas o
agendamento fica travado até resolver.

## Tarefa 2 · Criar quatro e-mails como rascunho

A tela de criação do RD tem quatro etapas numa lista: **Destinatários**, **Assunto**,
**Remetente** e **Conteúdo**, cada uma com um botão Editar. Para cada um dos quatro
e-mails:

1. Crie um e-mail novo, do tipo e-mail único.
2. **Destinatários:** selecione a segmentação `HUB4 Cities lançamento`, criada na
   tarefa 1.
3. **Assunto:** preencha conforme a tabela abaixo. O campo de preheader (às vezes
   chamado de prévia ou preview) costuma estar nessa mesma etapa, logo abaixo do
   assunto. Se estiver, preencha também. Se não encontrar, me avise: o preheader já
   está embutido no HTML, então não é fatal, mas o campo do RD é melhor.
4. **Remetente:** confirme que está CCONet, `comercial@cconet.com.br`. No print que
   tenho, essa etapa já aparece configurada.
5. **Conteúdo:** aqui vai o HTML. Procure a opção de código ou importar HTML, não o
   editor de arrastar. Cole o conteúdo inteiro do arquivo, da primeira à última linha.
   Não reescreva nada, não "melhore" o código, não troque fontes nem cores.
6. Salve como rascunho. **Não agende e não envie.**

| Arquivo | Assunto | Preheader |
|---|---|---|
| `01-a-cconet-evoluiu.html` | A CCONet mudou. E não foi apenas o nome. | Conheça o HUB4 Cities, o novo ecossistema de tecnologia para cidades inteligentes. |
| `02-o-que-muda.html` | O que muda com o HUB4 Cities? | As soluções que você já conhece agora fazem parte de um ecossistema muito maior. |
| `03-security-mobility.html` | Segurança e mobilidade agora falam a mesma língua | Conheça duas frentes do HUB4 Cities que transformam dados urbanos em capacidade de resposta. |
| `04-campus-defense.html` | Uma cidade inteligente também protege antes do problema acontecer | Segurança escolar e defesa civil também fazem parte do novo ecossistema da CCONet. |

Nomeie os rascunhos como `HUB4 Cities 1 de 4`, `HUB4 Cities 2 de 4`, e assim por diante,
para ficarem na ordem na lista.

Remetente: `comercial@cconet.com.br`, nome de exibição CCONet.

## O que conferir e me reportar

1. **Link de descadastro.** Abra o preview do e-mail 1 e confirme que o link de opt-out
   aparece no rodapé. Em e-mail colado como HTML isso varia. Se não aparecer, me avise
   antes de criar os outros três: existe um comentário dentro do HTML marcando o ponto
   exato onde inserir o campo do RD, logo abaixo da frase "Você recebeu este e-mail
   porque mantém relacionamento comercial com a CCONet".
2. **Autenticação de domínio.** Veja se `cconet.com.br` está autenticado no RD Station,
   com SPF, DKIM e DMARC válidos. Se não estiver, me diga, porque não dá para disparar
   antes disso.
3. **Preview no mobile.** Confirme que o layout não quebra.
4. **Os botões.** Os CTAs dos e-mails 1, 2 e 3 apontam para
   `https://www.cconet.com.br/hub4-cities/` e o do e-mail 4 para
   `https://www.cconet.com.br/contato/`. Clique e confirme que as duas páginas abrem.

Se qualquer tela estiver com nome diferente do que descrevi, procure o equivalente e
siga. O essencial é: importar com a tag, colar o HTML inteiro sem reescrever, salvar
como rascunho sem agendar.

---

## Nota para você, não para colar

Se o Claude do Chrome não conseguir anexar arquivo local, abra cada HTML no bloco de
notas, copie tudo e cole no chat dele pedindo para usar aquele conteúdo. São arquivos
de 8 a 10 KB, cabem numa mensagem.
