# Registro de sessão: e-mail marketing Araçá e Intersept

Período: 15 de setembro a 26 de novembro de 2026
Agência: MarkSeg
Clientes: Araçá Proteção Veicular, Intersept Segurança
Branch: `claude/serene-fermi-mrb25y`

Este documento registra o que foi pedido, o que foi entregue, as decisões tomadas e o que ficou pendente. O código HTML de cada peça não está transcrito aqui porque os arquivos vivem no próprio repositório, nos caminhos indicados em cada seção.

---

## 1. Dados de marca levantados

Nenhuma cor, fonte ou link deste documento foi suposto. Tudo foi extraído do site de cada cliente.

### Araçá Proteção Veicular

**Site:** https://aracaprotecaoveicular.com.br/
**Fonte:** Sarabun (a mesma configurada no Elementor do site)

Cores extraídas do CSS global do Elementor:

| Uso | Hex | Contraste com branco |
|---|---|---|
| Vermelho principal | `#BD141E` | 6,4 |
| Vermelho escuro | `#A11E26` | 7,69 |
| Quase preto | `#171212` | alto |
| Cinza claro | `#F5F5F5` | fundo |

Laranja amostrado pixel a pixel do PNG da logo (gradiente):

| Uso | Hex | Observação |
|---|---|---|
| Laranja principal | `#EA7212` | miolo do gradiente, 3,04 com branco |
| Laranja claro | `#F18A17` | texto sobre fundo escuro, 7,8 |
| Laranja escuro | `#C2540C` | texto pequeno sobre branco, 4,6 |
| Queimado | `#A04409` | fundos grandes, 6,31 com branco |

**Contatos e links:**

- Telefone: 4000-2207, atendimento 24h
- WhatsApp: `https://wa.me/5541992254684` (número configurado no plugin de WhatsApp do site)
- Instagram: https://www.instagram.com/aracaprotecaoveicular/
- Facebook: https://www.facebook.com/aracaprotecaoveicular
- Rastreamento: `/solucoes/rastreamento-veicular/`
- Proteção veicular: `/solucoes/protecao-veicular/`
- Assistência 24h: `/solucoes/assistencia-veicular-24h/`
- Contato: `/contato/`

**Imagens usadas** (originais, nunca versões redimensionadas):

- Logo branca: `/wp-content/uploads/2025/02/araca-protecao-veicular-Branco.png`
- Casal no carro, 1890x886: `/wp-content/uploads/2025/02/araca-protecao-veicular.jpg`
- Retrato de associada, 534x800: `/wp-content/uploads/2025/02/protecao-veicular-araca.jpg`
- Homem ligando ao lado do carro, 1920x1080: `/wp-content/uploads/2025/02/sobre-a-araca-protecao-veicular.jpg`
- App de rastreamento, 850x850: `/wp-content/uploads/2025/02/Aplicativo-de-Rastreamento-Veicular-min-1.png`
- Banner Black November, 1920x1080: `/wp-content/uploads/2026/11/BANNER-BLACK-NOVEMBER.jpg`

### Intersept Segurança

**Site:** https://intersept.com.br/
**Fonte:** Poppins (configurada no Elementor do site)

Cores amostradas pixel a pixel do PNG da logo:

| Uso | Hex | Contraste |
|---|---|---|
| Azul da marca | `#18428C` | 9,91 com branco |
| Amarelo | `#FFEB00` | 13,55 sobre navy |
| Navy dos blocos escuros | `#0B1E42` | 16,42 com branco |
| Navy do rodapé legal | `#061128` | |
| Azul claro de apoio | `#CEE3EC` | texto sobre navy |
| Cinza azulado | `#F2F5F9` | cards |

**Contatos e links:**

- Telefone: 4007-2640, 24h
- E-mail do monitoramento: monitoramento@intersept.com.br
- Instagram: https://www.instagram.com/grupointersept/
- Facebook: https://www.facebook.com/InterseptSeguranca
- Monitoramento de alarmes: `/monitoramento-de-alarmes/`
- Monitoramento inteligente: `/monitoramento-inteligente/`
- Ronda: `/ronda/`
- Projetos 360º: `/projetos-integrados-de-seguranca-360o/`
- Política de privacidade: `/politica-de-privacidade/`

**Imagens usadas:**

- Logo escudo, 300x300: `/wp-content/uploads/2025/09/Intersept.png`
- Central de monitoramento: `/wp-content/uploads/2025/07/Central-Intersept-2.jpg`
- Perímetro noturno, 1200x675: `/wp-content/uploads/2026/09/Perimetro-de-industria-monitorado-por-cameras-durante-a-noite-com-docas-e-patio-de-caminhoes-1.jpg`

**Alerta permanente deste cliente:** o WordPress da Intersept serve tudo em webp por um plugin. O Outlook não renderiza webp e mostra quadrado vazio. Sempre puxar o `.jpg` ou `.png` original, nunca a URL com `/webp-express/`.

---

## 2. Padrão técnico adotado em todas as peças

Decisões que valem para as dez peças, tomadas uma vez e repetidas.

- Largura de 600px, tabelas aninhadas, `table-layout:fixed` na tabela principal.
- Fundo externo branco. A primeira peça saiu com fundo preto nas laterais e foi corrigida a pedido.
- CSS crítico inline. O bloco `<style>` carrega só o carrossel e as media queries.
- Media query em 620px, com classes prefixadas por cliente (`araca-`, `is-`, `bn-`).
- Botão com VML condicional para o Outlook renderizar cantos arredondados.
- Preheader oculto no topo, com caracteres invisíveis para empurrar o texto residual.
- Tag de descadastro no formato Liquid do Brevo: `{{ unsubscribe }}`, com espaços. Sem ela o Brevo recusa salvar a campanha.
- Zero travessões no texto, conforme padrão de escrita da agência.
- Cada peça foi renderizada em Chromium a 640px e 390px e verificada contra estouro horizontal antes da entrega.

### Contraste conferido, não estimado

Toda combinação de cor passou por cálculo de razão de contraste. Os casos que mudaram uma decisão:

- Branco sobre o laranja da logo dá 3,04. Reprova para texto corrido. Por isso o botão laranja ficou com texto escuro, 6,11.
- Vermelho da logo sobre fundo preto dá 2,9. Some. Nos blocos escuros foi usado `#F0434D`, que dá 5,29.
- Dourado sobre dourado não existe. No e-mail 4 do Black November o botão virou preto com texto dourado, 12,15.

---

## 3. Araçá: peças institucionais

### 3.1 Rastreamento veicular

Arquivo: `clientes/araca-protecao-veicular/email-rastreamento-veicular.html`

Título: Segurança que não dorme, conheça o rastreamento Araçá
Assunto sugerido: Segurança que não dorme (23 caracteres, sugerido em 17/11, não aprovado antes disso)
CTA: Conhecer o rastreamento completo, para `/solucoes/rastreamento-veicular/`

**Carrossel.** O pedido original era "carrossel dinâmico". Carrossel com JavaScript não existe em e-mail: Gmail, Outlook e Yahoo removem `<script>` antes de renderizar. A solução entregue é carrossel por CSS scroll-snap, que desliza de verdade no iPhone, Apple Mail, app do Gmail e webmails modernos, e empilha os cards no Outlook desktop, que ignora flexbox. Degradação limpa.

Problemas encontrados e corrigidos durante o desenvolvimento:
- Estouro horizontal de 217px no celular, causado por uma tabela interna sem `table-layout:fixed`.
- Badges circulares virando pílulas, porque a regra de altura igual pegava todas as tabelas dentro do slide.
- Card do app estourando 16px no celular, por falta de `box-sizing:border-box`.

**Paleta.** Entregue em vermelho, trocada para o laranja da logo a pedido, com rampa de tons recalculada para manter contraste.

**Pendências:** os ícones do carrossel P1 não foram fornecidos. Os cards usam badges numerados e têm a tag `<img>` comentada em cada um, pronta para receber a URL do ícone.

### 3.2 Semana do Cliente e guia da Assistência 24h

Arquivo: `clientes/araca-protecao-veicular/email-dia-do-cliente-assistencia-24h.html`

Título: Feliz Semana do Cliente, e um guia rápido da Assistência 24h
Assunto sugerido: Feliz Semana do Cliente. E um número para você guardar. (55 caracteres, corta no celular)
CTA: Salvar o número da Assistência 24h, para `/solucoes/assistencia-veicular-24h/`

**Decisões que divergiram do briefing:**

1. "Salvar o número" não funciona como link. Não existe forma confiável de um e-mail adicionar contato na agenda. O botão leva à página de Assistência 24h e o número aparece grande num card com link `tel:`, que abre o discador no celular.
2. O briefing pedia "texto corrido" e "fácil de guardar", que brigam entre si. Procedimento de emergência em bloco de texto ninguém lembra sob estresse. O corpo ficou em prosa, com uma faixa de três passos abaixo reforçando.
3. O número 4000-2207 aparece quatro vezes, não duas como pedido. É o único ativo que a peça precisa deixar na memória.

**Alterações posteriores:** "Dia do Cliente" virou "Semana do Cliente", a data fixa 15 de setembro foi removida e a imagem de abertura foi trocada, porque repetia a do e-mail de rastreamento.

**Ressalva não resolvida:** o retrato usado é da mesma modelo da foto do e-mail de rastreamento, em outra tomada da mesma sessão. Se as duas peças saírem com poucos dias de diferença, alguém atento nota.

### 3.3 Dúvidas frequentes e simulação

Arquivo: `clientes/araca-protecao-veicular/email-duvidas-frequentes-simulacao.html`

Título: Ainda com dúvidas? Vamos esclarecer.
Assunto sugerido: Ainda com dúvidas? Respondemos as três mais frequentes. (55 caracteres, corta no celular)
Peça sem imagens, 19 KB, a mais leve do conjunto.

**Decisões que divergiram do briefing:**

1. O briefing pedia "campo opcional de uso do veículo" no CTA. Formulário dentro de e-mail é removido pelo Gmail e pelo Outlook. A solução foram três links separados com parâmetro na URL: `?uso=particular`, `?uso=aplicativo`, `?uso=frota`. O Brevo rastreia cada link separadamente, então a segmentação sai do relatório de cliques sem mexer no site. Para o dado também entrar no formulário, é preciso um campo oculto no Elementor lendo o parâmetro `uso`.
2. A lista de quatro itens do briefing tinha dois itens iguais: "assistência rápida em caso de imprevisto" e "assistência 24h para nunca ficar parado". Foram unidos. A lista ficou com três.
3. O site não tem página de simulação. O formulário fica no meio da home, sem âncora. Os CTAs apontam para `/contato/`.

---

## 4. Araçá: campanha Black November 2026

### 4.1 Oferta

Confirmada no banner oficial publicado no site do cliente em 01/11/2026, não suposta:

**50% de desconto nas 3 primeiras mensalidades da proteção veicular**, para motos, carros, frotas e elétricos.

### 4.2 As quatro peças

| # | Arquivo | Cor do bloco de abertura | Assunto | Car. |
|---|---|---|---|---|
| 1 | `bn-01-anuncio-desconto.html` | Preto `#0A0A0A` | 50% de desconto. Só em novembro. | 32 |
| 2 | `bn-02-vantagens-desconto.html` | Vermelho `#BD141E` | Desconto é bom. Saber o que ele cobre é melhor. | 47 |
| 3 | `bn-03-cases-ainda-nao-aproveitou.html` | Vinho `#A11E26` | Ainda não aproveitou? Olha o que já aconteceu. | 46 |
| 4 | `bn-04-ultimos-dias.html` | Dourado `#FFC107` | Últimos dias. Depois disso, valor cheio. | 40 |

Todas abrem com o banner oficial da campanha. Todos os CTAs levam ao WhatsApp `wa.me/5541992254684`.

### 4.3 O problema dos cases

O briefing indicou três posts do Instagram como cases para o e-mail 3. Os três foram lidos. **Nenhum é depoimento.** Nenhum identifica cliente, cidade, modelo de veículo ou número de resultado.

- `p/Dd7PZwZjPOj/`, 30/09/2026: antes e depois de reparo após colisão, com hashtag #CasoReal. Sem nome, sem depoimento.
- `reel/DRR3tDkDiOJ/`, 20/11/2025: chegada de guincho. "Deu problema? Chamou, chegou." Sem nome.
- `p/DLr9BhKBqOt/`, 04/07/2025: antes e depois de reparo. Sem nome.

A peça foi montada com os três posts linkados e descritos pela linguagem das próprias legendas da Araçá. Nenhum depoimento foi criado. Fabricar depoimento com nome de cliente é inventar avaliação, e se um associado real vir o próprio depoimento que nunca deu, o problema é do cliente.

**Alerta adicional:** o reel do guincho tem um comentário público criticando a forma como o carro foi puxado. Mandar tráfego de campanha para lá expõe esse comentário.

### 4.4 Calendário previsto

| E-mail | Data prevista |
|---|---|
| 1 | 10 de novembro |
| 2 | 16 de novembro |
| 3 | 23 de novembro, segmentado para quem abriu e não converteu |
| 4 | 27 ou 28 de novembro |

Em 17/11 foi registrado que as duas primeiras datas já haviam passado. Não ficou confirmado o que foi efetivamente disparado.

### 4.5 PDF de aprovação

Arquivo: `clientes/araca-protecao-veicular/Araca-Black-November-2026-preview.pdf`

Cinco páginas, 2,6 MB. Capa com a oferta, os pontos pendentes de confirmação e a ressalva sobre os cases. Depois, uma página por e-mail com assunto, texto de prévia, rótulo do botão, destino do link e data sugerida, acima da arte completa.

Cada página tem a altura da peça, não A4, para o e-mail ficar legível na tela. O encode das páginas é JPEG a 86, escolhido depois que a versão em PNG ficou com 8 MB e não caberia como anexo em alguns provedores.

---

## 5. Intersept

### 5.1 Armar o alarme sempre

Arquivo: `clientes/intersept/email-armar-alarme-sempre.html`

Título: O alarme só protege quando está armado
Assunto sugerido: A saída é rápida, o risco também. (33 caracteres)
CTAs: Ligar 4007 2640 (`tel:`) e Enviar e-mail (`mailto:`)

**Personalização.** O briefing trazia `[Nome do Cliente]`. Se trocado por uma tag simples e o contato não tiver o campo preenchido, o Brevo imprime "Olá, ," e o e-mail começa quebrado. Foi usado `{{ contact.NOME | default: "cliente Intersept" }}`. **É preciso confirmar o nome exato do atributo em Contatos, Atributos**, porque dependendo de como a conta foi criada pode ser `NOME`, `FIRSTNAME` ou outro. Se estiver errado, aparece o texto cru.

### 5.2 Preparação de fim de ano

Arquivo: `clientes/intersept/email-fim-de-ano-preparacao.html`

Título: Sua segurança está preparada para os dias de descanso?
Assunto sugerido: Antes de fechar as portas, avise a central. (43 caracteres)

**Decisões que divergiram do briefing:**

1. O título original, "O fim de ano está chegando. Sua segurança está preparada para os dias de descanso?", vira quatro linhas de título no celular. A primeira frase virou linha de apoio e a pergunta virou o título. Nenhuma palavra foi perdida.
2. Os três avisos (viagens, recessos, alteração de horários) estavam enterrados no meio de um parágrafo. Viraram três cartões com barra azul.
3. O alerta da decoração de Natal ganhou o bloco amarelo grande, por ser o único conteúdo da peça que gera economia real para a Intersept, já que disparo falso custa deslocamento de viatura.

**Validade:** o texto diz "a partir de outubro" e fala de decoração de Natal. A peça perde sentido se escorregar para dezembro ou janeiro.

---

## 6. Assuntos e contagem de caracteres

O iPhone mostra cerca de 41 caracteres na lista de e-mails. Quatro assuntos cortam.

| Peça | Assunto | Car. | Status |
|---|---|---|---|
| BN 1 | 50% de desconto. Só em novembro. | 32 | ok |
| BN 2 | Desconto é bom. Saber o que ele cobre é melhor. | 47 | corta |
| BN 3 | Ainda não aproveitou? Olha o que já aconteceu. | 46 | corta |
| BN 4 | Últimos dias. Depois disso, valor cheio. | 40 | ok |
| Araçá rastreamento | Segurança que não dorme | 23 | ok |
| Araçá Semana do Cliente | Feliz Semana do Cliente. E um número para você guardar. | 55 | corta |
| Araçá dúvidas | Ainda com dúvidas? Respondemos as três mais frequentes. | 55 | corta |
| Intersept alarme | A saída é rápida, o risco também. | 33 | ok |
| Intersept fim de ano | Antes de fechar as portas, avise a central. | 43 | ok |

Versões curtas propostas, com a informação que sai do assunto já presente na prévia:

| Original | Curto | Car. |
|---|---|---|
| Desconto é bom. Saber o que ele cobre é melhor. | Desconto é bom. E o que vem junto? | 34 |
| Ainda não aproveitou? Olha o que já aconteceu. | Ainda não aproveitou? | 21 |
| Feliz Semana do Cliente. E um número para você guardar. | Feliz Semana do Cliente | 23 |
| Ainda com dúvidas? Respondemos as três mais frequentes. | As 3 perguntas que mais recebemos | 33 |

Observação: BN 3 e o e-mail de dúvidas abrem os dois com "Ainda". Se forem para a mesma base com poucas semanas de diferença, vale variar um.

---

## 7. Como subir no Brevo

Caminho correto: Campanhas, E-mail, Criar uma campanha, preencher assunto e remetente, Começar a desenhar, Começar do zero, **Código HTML personalizado**, aba Codifique você mesmo, **Colar seu código**.

**Nunca abrir a peça no editor arrastar e soltar depois de colar.** O Brevo reescreve o código e se perdem o carrossel, os cantos arredondados e o botão do Outlook.

**Apagar o conteúdo antigo antes de colar.** Colando por cima, o editor mistura os dois.

**Risco não verificado:** a documentação do Brevo recomenda CSS inline e desaconselha CSS embutido em `<style>`. Não foi possível confirmar se o editor de código preserva ou remove esse bloco, porque as páginas de ajuda bloquearam o acesso. Isso importa porque o `<style>` carrega o carrossel e as media queries do celular. Todo o resto é inline e sobrevive de qualquer jeito.

**Teste de dois minutos:** salvar, mandar um teste para si mesmo, abrir no celular. Se os cards deslizam e o texto está em tamanho confortável, o `<style>` passou. Se aparecem empilhados e o e-mail vem reduzido, o Brevo removeu o bloco.

Em 15/09 foi observado que a URL do editor em uso era `editor/classic/rich-text`, ou seja, o editor de texto rico, não o de código personalizado. O editor de texto rico é o mais propenso a remover o `<style>`.

---

## 8. Pendências

### Araçá, Black November

- [ ] Confirmar a data limite da promoção. As peças estão com 30 de novembro, que é suposição. Há um comentário `CONFIRME A DATA LIMITE DA CAMPANHA ANTES DE DISPARAR` nos quatro arquivos.
- [ ] Confirmar se o desconto vale nas 3 primeiras mensalidades ou em 3 mensalidades quaisquer. O banner diz só "3 MENSALIDADES". O texto "primeiras" veio da redação que a própria Araçá usou na campanha idêntica de março.
- [ ] Confirmar se o WhatsApp de atendimento é mesmo o 41 99225-4684.
- [ ] Confirmar se a condição vale para associado que inclui veículo novo. O rodapé diz "novas adesões".
- [ ] Definir se os assuntos longos serão trocados pelas versões curtas.
- [ ] Decidir o calendário real, já que as datas 1 e 2 passaram.
- [ ] Se existir variação do banner com "últimos dias" aplicado, trocar no e-mail 4.

### Araçá, institucional

- [ ] Fornecer os ícones do carrossel P1 para substituir os badges numerados.
- [ ] Trocar o link do CTA secundário do e-mail de rastreamento, que hoje repete a página de rastreamento, pelo link da loja de apps ou da área do associado.
- [ ] Decidir se o retrato repetido entre duas peças incomoda.

### Intersept

- [ ] Confirmar o nome do atributo de nome no Brevo (`NOME`, `FIRSTNAME` ou outro).
- [ ] Decidir se o e-mail de fim de ano ainda está no prazo.
- [ ] Avaliar trocar o botão de e-mail por WhatsApp, já que para suporte técnico o WhatsApp costuma converter melhor. O número do site é o mesmo 4007-2640.

### Geral

- [ ] Subir cópias das imagens na galeria do Brevo em vez de apontar para os sites dos clientes. Se um WordPress cair ou alguém apagar o arquivo, o e-mail quebra na caixa de quem já recebeu e não tem conserto.
- [ ] Substituir `{{ unsubscribe }}` caso a ferramenta de disparo mude.

---

## 9. Pedido aberto: campo placa no formulário da Araçá

Pedido do cliente em 26/11: acrescentar o campo Placa ao formulário de simulação.

**Correção de cliente:** o pedido chegou como Intersept, mas o e-mail de origem é da Araçá. Remetente "Araçá Proteção Veicular", assunto "Solicitação de Simulação no Site", conta do Gmail da Araçá. Confirmado no site: o formulário tem exatamente os campos do e-mail, na mesma ordem. Intersept é segurança eletrônica, campo de placa não faria sentido.

**O formulário:** "Receba uma simulação personalizada", na home da Araçá. Widget Formulário do Elementor Pro, `form_id: ed5073b`, página de ID 12.

Campos atuais, nesta ordem:

| Tipo | ID | Rótulo | Obrigatório |
|---|---|---|---|
| text | name | Nome | sim |
| tel | field_83cb36a | Celular | sim |
| email | email | Email | sim |
| text | field_3f2c343 | Modelo do Veículo | não |
| text | message | Ano/Modelo | não |
| text | cep | CEP | sim |
| text | rua | Endereço | sim |
| text | field_7c53ef5 | Nº | sim |
| text | bairro | Bairro | sim |
| text | cidade | Cidade | sim |
| text | uf | Estado | sim |

**Passos para adicionar:**

1. WordPress, Páginas, abrir a home, Editar com Elementor.
2. Clicar no formulário para abrir o painel do widget.
3. Em Itens do formulário, clicar no `+`.
4. Configurar: Tipo Texto, Rótulo `Placa`, Marcador de posição `ABC1D23`, ID avançado `placa`.
5. Posicionar logo depois de Ano/Modelo, antes do CEP.
6. Ajustar a largura da coluna para alinhar com os campos vizinhos.
7. Atualizar.

**A armadilha:** adicionar o campo não garante que ele apareça no e-mail que chega para a Araçá. Em Ações após envio, abrir Email e ler a caixa Mensagem. Se estiver `[all-fields]`, resolvido. Se os campos estiverem listados um a um, é preciso acrescentar a linha da Placa ali também, senão o dado é gravado e ninguém vê no e-mail. Pelo formato do e-mail recebido, com `---` e linha `Data:` no fim, provavelmente é `[all-fields]` com rodapé escrito à mão, mas precisa conferir.

**Recomendação:** não deixar a placa obrigatória. O formulário é de topo de funil. Boa parte de quem simula ainda não comprou o veículo, ou não quer entregar a placa antes de confiar na empresa. Campo obrigatório ali derruba conversão para resolver um problema que o comercial resolve na primeira ligação. Meio-termo, se o cliente insistir: opcional no formulário público, obrigatória na proposta.

**Status:** não executado. Esta sessão roda num contêiner na nuvem e não tem ferramenta de navegador, então não alcança o Chrome da agência nem o WordPress do cliente. Isso foi verificado três vezes, inclusive buscando os nomes exatos das ferramentas da extensão. A extensão do Chrome liga o navegador ao Claude que roda dentro daquele Chrome, no claude.ai, que é outro lugar. Foi entregue um prompt pronto para colar naquele Claude, que enxerga a aba.

---

## 10. Arquivos no repositório

```
clientes/araca-protecao-veicular/
  email-rastreamento-veicular.html
  email-dia-do-cliente-assistencia-24h.html
  email-duvidas-frequentes-simulacao.html
  bn-01-anuncio-desconto.html
  bn-02-vantagens-desconto.html
  bn-03-cases-ainda-nao-aproveitou.html
  bn-04-ultimos-dias.html
  Araca-Black-November-2026-preview.pdf

clientes/intersept/
  email-armar-alarme-sempre.html
  email-fim-de-ano-preparacao.html
```

Commits da sessão, do mais antigo ao mais recente:

```
ef20981  Adiciona e-mail marketing de rastreamento veicular da Araca
f9b65b5  Troca a paleta vermelha pelo laranja da logo no e-mail da Araca
d806428  Ajusta a tag de descadastro para o formato Liquid do Brevo
74655d3  Troca o fundo externo do e-mail de preto para branco
31ed437  Adiciona e-mail de Dia do Cliente com guia da Assistencia 24h
707047f  Ajusta o e-mail comemorativo para Semana do Cliente
0ff71ef  Adiciona e-mail de duvidas frequentes com CTA segmentado
2dd7247  Adiciona e-mail de armar o alarme para a Intersept
f6c7fb6  Adiciona e-mail de preparacao de fim de ano da Intersept
4dfab90  Adiciona a sequencia de 4 e-mails do Black November da Araca
3c71df2  Adiciona PDF de preview do Black November para aprovacao do cliente
1ac107f  Coloca o banner da campanha nas 4 pecas e diferencia a cor de cada uma
```
