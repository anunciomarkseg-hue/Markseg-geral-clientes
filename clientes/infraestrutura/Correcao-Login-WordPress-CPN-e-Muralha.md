# Por que o login não entra na CPN e na muralha.digital

Diagnosticado em 07/12/2026, de fora, sem acesso ao servidor.

## O defeito

O WordPress guarda dois endereços separados. `home` é o endereço público do site.
`siteurl` é onde o WordPress acha que os arquivos dele e o painel moram. Quando os dois
divergem, o cookie de sessão é gravado numa origem e validado em outra, e o login entra
em loop: a senha está certa, mas a tela de login volta.

| Site | `siteurl` | `home` | Estado |
|---|---|---|---|
| cconet.com.br | `https://www.cconet.com.br` | `https://www.cconet.com.br` | correto |
| cpntecnologia.com.br | `https://www.cpninformatica.com.br` | `https://www.cpntecnologia.com.br` | **domínio errado** |
| muralha.digital | `http://muralha.digital` | `https://muralha.digital` | **protocolo errado** |

### CPN, cadeia verificada

```
GET https://www.cpntecnologia.com.br/wp-admin/
  302 -> https://www.cpninformatica.com.br/wp-login.php?redirect_to=...cpntecnologia.com.br/wp-admin/
```

O login é servido por `cpninformatica.com.br`, que é um domínio antigo e que, no nível do
servidor, redireciona para `cpntecnologia.com.br`. O cookie fica preso no domínio errado.

Esse mesmo `siteurl` é a causa dos permalinks quebrados já anotados na auditoria: páginas
internas respondendo em `/index.php/cpntecnologia/...` e `/empresa/` devolvendo 404.

### muralha.digital

`siteurl` em `http` e site em `https`. Além do loop de login, gera conteúdo misto.
Há ainda um segundo problema, independente deste: `www.muralha.digital` aponta para outro
IP (`134.65.24.167`) e falha no certificado, enquanto o endereço sem `www` funciona. Quem
digita com `www` leva aviso de segurança do navegador.

## A correção

Os três sites estão na mesma máquina, um Apache 2.4.58 em Ubuntu na Oracle Cloud, IP
`164.152.250.181`. O acesso liberado pelo cliente em 18/11 deve alcançar os três.

Prefira corrigir pelo `wp-config.php`, não pelo banco. As constantes têm precedência sobre
o banco e **são reversíveis**: basta apagar as linhas se algo sair errado. Mexer direto em
`wp_options` é definitivo e exige backup antes.

### CPN

Abra o `wp-config.php` da CPN e acrescente, **antes** da linha
`/* That's all, stop editing! Happy publishing. */`:

```php
define( 'WP_HOME',    'https://www.cpntecnologia.com.br' );
define( 'WP_SITEURL', 'https://www.cpntecnologia.com.br' );
```

### muralha.digital

Mesma coisa, no `wp-config.php` da muralha:

```php
define( 'WP_HOME',    'https://muralha.digital' );
define( 'WP_SITEURL', 'https://muralha.digital' );
```

### Depois, nos dois

1. Entre no painel. O login deve funcionar de primeira.
2. Vá em **Configurações → Links permanentes** e clique em **Salvar** sem mudar nada.
   Isso regrava as regras de reescrita e resolve os `/index.php/` e os 404 das páginas
   internas da CPN.
3. Confira uma página interna de cada site.

## Antes de mexer

1. **Backup do `wp-config.php`** de cada site, por cópia simples do arquivo. É o bastante,
   já que a mudança é só acrescentar duas linhas.
2. Faça **um site de cada vez**, começando pela muralha, que é a correção mais simples.
   Se der errado, você aprende no site de menor risco.
3. Não toque na CCONet. Ela está correta e acabou de receber a home nova.

## Se mesmo assim não entrar

Aí o problema é outro, e os suspeitos são, em ordem:

- **Plugin de segurança bloqueando o IP da agência** depois de tentativas de login
  malsucedidas. Wordfence e similares fazem isso. Sintoma típico: a tela de login nem
  carrega, ou aparece mensagem de bloqueio. Testei de fora agora e o `wp-login.php` dos
  três responde 200 e serve o formulário normal, então não há bloqueio geral, mas pode
  haver bloqueio específico do IP de vocês.
- **Senha realmente incorreta.** Dá para redefinir pelo banco ou por WP-CLI com acesso
  ao servidor.
- **Cookies antigos no navegador.** Limpe os cookies dos domínios envolvidos, incluindo
  `cpninformatica.com.br`, e tente numa janela anônima.

Se cair em algum desses, me manda o que aparece na tela que eu sigo o diagnóstico.
