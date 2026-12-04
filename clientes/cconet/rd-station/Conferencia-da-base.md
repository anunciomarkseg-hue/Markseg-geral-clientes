# Conferência da base de contatos · CCONet

Arquivo de origem: `Emails_clientes_cconet.xlsx` (colunas Empresa | Contato | E-mail)
Arquivo gerado para importar: `base-contatos-rd-station.csv`
Data da conferência: 04/12/2026

## Estado do site, verificado em 04/12/2026

O site novo está no ar. `/`, `/hub4-cities/`, `/a-cconet/`, `/cases/`, `/integrador/` e
`/contato/` respondem 200, com o menu reconstruído e "Muralha Digital®" fora da navegação.
Não há mais nada bloqueando o disparo do lado da página de destino.

## Números

| | |
|---|---|
| Linhas na planilha | 38 |
| E-mails em formato válido | 38 |
| Duplicados | 0 |
| Contatos únicos prontos para importar | **38** |
| Empresas distintas | 25 |
| Contatos sem nome preenchido | 2 |

## O que foi feito no arquivo

1. E-mails em minúsculas e sem espaços sobrando.
2. Os dois campos de nome preenchidos com `—` viraram célula vazia, para não entrar um travessão dentro do campo Nome do RD Station.
3. Cabeçalho trocado para `Nome,Email,Empresa`, que é o que o assistente de importação do RD Station espera mapear.
4. Codificação UTF-8, separador vírgula.
5. Nada mais foi alterado. Nenhum nome de pessoa foi "corrigido" por mim: o que está diferente aparece na lista de alertas abaixo, para você decidir.

## Verificação técnica de entregabilidade

Consultei o registro MX de cada um dos 27 domínios da base em DNS público. **Todos os 27 publicam MX**, ou seja, nenhum domínio da lista é um bounce garantido por não existir.

Isso não garante que a caixa individual exista. É só a primeira camada. A segunda camada é o próprio RD Station, que marca os bounces no primeiro disparo.

## Alertas antes de disparar

### 1. Endereço de risco alto

| Empresa | E-mail | Problema |
|---|---|---|
| ATX | `tst.contratos@outlook.com` | Conta gratuita do Outlook, não corporativa, e o prefixo `tst.` tem cara de endereço de teste. Um hard bounce aqui ou uma marcação de spam custa caro no começo de um domínio novo no RD. Minha recomendação: tirar do primeiro disparo e confirmar com o comercial. |

### 2. Caixa que provavelmente não é de uma pessoa

| Empresa | E-mail | Problema |
|---|---|---|
| DGT | `nfe@dgt.com.br` | `nfe` é caixa de nota fiscal. Costuma ser automatizada ou ficar com o financeiro. Dificilmente vai ler uma comunicação de posicionamento de marca. |

### 3. Domínio do e-mail diferente do nome da empresa

Nenhum destes é erro por si só, empresa muda de razão social e grupo tem domínio único, mas vale conferir se a etiqueta de empresa que vai para o RD Station está certa, porque ela vira segmentação depois:

| Empresa na planilha | Domínio do e-mail |
|---|---|
| Softpark | `k2m.com.br` |
| Softpark | `spktecnologia.com.br` |
| Itapecerica (2 contatos) | `sentran.com.br` |
| Sigma Telecom | `soow.com.br` |
| Perkons | `mobilis.com.br` |
| Stya | `ctya.com.br` |

### 4. Contato do próprio grupo

`patricia.cavalcanti@cpntecnologia.com.br` é da CPN Tecnologia, que faz parte do grupo. Se for contato interno ou de teste, vale marcar com uma tag separada para não entrar na contagem de resultado da campanha.

### 5. O ponto mais importante: a base e a copy falam com públicos diferentes

A base é quase toda de empresas de tecnologia viária, telecom e segurança eletrônica: Perkons, Dataprom, Splice, Akiyama, Camerite, Mobit, Inteligate, L8, Fonesat, Headnet, Aiplates, XPTI. Isso é lista de **integrador e parceiro**, não de gestor público municipal.

Os quatro e-mails foram escritos para gestão pública. Falam "a gestão pública ganha uma visão mais completa", e o CTA final é "Fale com a CCONet".

Isso não invalida o disparo: um anúncio de reposicionamento de marca é relevante para o parceiro também, e a copy fala da gestão pública em terceira pessoa, então não soa errado. Mas duas decisões ficam com você:

- O CTA do e-mail 4 pode ser "Seja um integrador CCONet" em vez de "Fale com a CCONet", se o objetivo com essa base for canal. A página `/integrador/` já está publicada e se chama "Seja Integrador CCONet | Represente a Plataforma HUB4": o destino certo para esse público existe e está pronto.
- Se existir outra base, de prefeituras e secretarias, ela é a destinatária natural desta sequência, e esta aqui pediria uma versão com um parágrafo sobre o programa de integradores.

### 6. Calendário

O documento de copy diz "Isso acompanha a estratégia definida para agosto". Hoje é 04/12/2026. Confirme se a sequência ainda entra agora ou se foi remarcada, porque o e-mail 1 anuncia a mudança como novidade.

## Conformidade

A base é de relacionamento comercial B2B, o que sustenta o legítimo interesse previsto na LGPD para esse tipo de comunicação. Duas condições práticas:

1. Todo disparo precisa sair com link de descadastro funcionando. O RD Station cuida disso, mas confirme no preview antes de agendar (está anotado no `LEIA-ME`).
2. A primeira importação no RD Station precisa ser marcada com a origem correta, para que fique registrado de onde esses contatos vieram.
