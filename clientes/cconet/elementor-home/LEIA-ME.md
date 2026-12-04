# CCONet · Home aprovada · pacote para montar no Elementor

Layout aprovado pelo cliente. Este pacote serve para reproduzir a home
dentro do WordPress + Elementor que já roda em `cconet.com.br`, na mesma URL.

---

## O que tem aqui

| Arquivo | Para que serve |
|---|---|
| `elementor-cconet-home.json` | Template pronto para importar no Elementor |
| `cconet-home.scoped.css` | **Use esta.** Folha de estilo isolada, não vaza para o tema |
| `cconet-home.css` | Versão sem isolamento, só para referência |
| `cconet-home.html` | O HTML do corpo, caso prefira montar à mão |
| `index.html` | A página completa, para abrir no navegador e comparar |
| `img/` | As 11 imagens usadas (logos CCONet, HUB4 Cities e os 8 módulos) |
| `teste-isolamento.html` | Prova de que o CSS não afeta o tema. Abra e confira |

---

## Decisão de abordagem, e o que ela custa

O template usa **widgets HTML do Elementor**, um por seção, mais a folha de estilo.

**Por quê:** importa limpo, renderiza exatamente igual ao aprovado, e fica pronto
em minutos em vez de dias.

**O que custa:** o cliente edita os textos dentro do widget HTML, não pelos campos
visuais do Elementor. Para trocar um parágrafo, abre a seção e edita o HTML.

**A alternativa** é remontar tudo com widgets nativos (heading, texto, botão,
ícone). Fica editável no modo visual, mas é remontar do zero: as oito seções
usam gradiente, SVG e grade customizada que os widgets nativos não fazem sem
CSS adicional de qualquer forma. Vários dias de trabalho.

**Sugestão:** sobe agora em HTML, que é o que o cliente pediu, e depois, se a
edição visual fizer falta, converte seção por seção sem pressa.

---

## Passo a passo

### 1. Backup antes de qualquer coisa
Backup completo do site, arquivos e banco. A home atual vai ser substituída.
Se a hospedagem não tiver backup automático, instale o UpdraftPlus e rode um
backup manual. **Não pule este passo.**

### 2. Suba as imagens
Por FTP, crie a pasta e jogue o conteúdo de `img/` dentro:

```
/wp-content/uploads/cconet-home/
```

Pelo FTP e não pela biblioteca de mídia, porque assim as URLs ficam previsíveis
e a substituição do passo 4 funciona de uma vez.

### 3. Importe o template
No WordPress: **Elementor → Modelos → Modelos salvos → Importar modelos**,
e envie `elementor-cconet-home.json`.

### 4. Aponte as imagens
O HTML usa o marcador `__IMGBASE__`. Abra a página no Elementor e, em cada um
dos widgets que tiverem imagem, troque:

```
__IMGBASE__   →   https://www.cconet.com.br/wp-content/uploads/cconet-home
```

São 12 ocorrências. Se preferir fazer de uma vez, use o plugin
**Better Search Replace** no banco, com as tabelas do Elementor marcadas.

### 5. Aplique na home
**Páginas → a home atual → Editar com Elementor → ícone de pasta (Modelos) →
Meus modelos → inserir "CCONet · Home (layout aprovado)"**.

Remova o conteúdo antigo da página antes de inserir.

Em **Configurações da página**, marque **Ocultar título** e use o layout
**Elementor em tela cheia** (Elementor Full Width) ou **Tela cheia**.

### 6. O envelope `.cco`
O CSS está isolado dentro da classe `.cco`. O template já traz o envelope.
Se montar à mão, embrulhe todo o conteúdo em:

```html
<div class="cco"> ... todo o layout aqui ... </div>
```

Sem esse envelope, nada da folha de estilo se aplica.

---

## Cabeçalho e rodapé

As seções `00 · Cabeçalho` e `10 · Rodapé` vêm no template, mas **o certo é
montar as duas como partes do Theme Builder** (Elementor → Construtor de temas),
não dentro da página. Assim elas valem para o site inteiro e você não fica com
dois cabeçalhos na tela.

**Se fizer na página:** desative o cabeçalho e o rodapé do tema nas
configurações da página, senão aparecem dois.

**O Theme Builder é recurso do Elementor Pro.** Sem Pro, mantenha o cabeçalho e
o rodapé do tema e **remova as seções 00 e 10** do template.

---

## Antes de publicar

**Instale o GA4 e o Tag Manager primeiro.** Leva quinze minutos e é a única
chance de ter linha de base: sem medição antes da troca, não há como mostrar
depois que a reestruturação funcionou. Era o item número um da lista de
"fazer agora, independente do redesenho".

**Confira em três larguras:** 1440px, 820px e 390px. O layout tem pontos de
quebra em 1000px, 900px, 860px, 820px, 800px, 760px, 700px, 620px e 470px.

**Teste o modo escuro.** A folha de estilo tem variante para
`prefers-color-scheme: dark`. Se o tema também mexe nisso, pode haver conflito.

---

## O que esta entrega não resolve

| Pendência | Situação |
|---|---|
| As outras 27 páginas | Seguem no design antigo. A home nova vai conviver com elas |
| Mapa de 41 redirecionamentos | Não executado. Obrigatório antes de mudar URLs |
| GA4 e Search Console | Não instalados |
| SSL do `www` no muralha.digital | Quebrado, é de servidor |
| Formulários, telefones e botões 404 | Correções pendentes nos dois sites |
| URL do Instagram no rodapé | `instagram.com/cconet_br` foi deduzido, não confirmado |
| Rótulo "Painel do gestor" no esquema | Suposição da agência, precisa de validação |

---

## Notas técnicas

**O `<style>` dentro do widget HTML** só sobrevive se quem salvar a página for
administrador. O WordPress remove `<style>` e `<svg>` de quem não tem a
permissão `unfiltered_html`. Salve logado como administrador.

**Em WordPress multisite**, nem o administrador tem essa permissão por padrão.
Nesse caso, ponha o CSS no tema filho ou em **Aparência → Personalizar → CSS
adicional**, e o SVG do hero continua precisando de ajuste.

**O isolamento foi testado.** Abra `teste-isolamento.html`: ele simula um
cabeçalho e um rodapé de tema em volta do layout, com `<section>`, `<p>`, `<a>`
e `<h1>` próprios. Nenhum é afetado.

**A fonte Inter** é carregada do Google Fonts. Se a hospedagem for na Europa ou
o cliente tiver política de LGPD sobre isso, baixe e sirva do próprio servidor.

---

*MarkSeg · layout aprovado pelo cliente · pacote gerado em 18/11/2026*
