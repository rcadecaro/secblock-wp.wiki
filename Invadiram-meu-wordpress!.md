## Ação 0 - Acredito que você tenha em mãos um backup do seu código
Use algum repositório git para ter um backup do seu tema ou plugin ou ainda da versão bruta do wordpress utilizado.

## Ação 1 - Como posso verificar se os arquivos do wordpress estão integros de forma rápida

### Instale o WP-CLI 
É uma ferramenta de linha de comando para administração da sua instalação WordPress.

`>curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar`

`>php wp-cli.phar --info`

Ajuda muito se você copiar essa ferramenta para a área de binários:

`>chmod +x wp-cli.phar`

`>sudo mv wp-cli.phar /usr/local/bin/wp`

`$ wp --info`

OS:	Darwin 16.7.0 Darwin Kernel Version 16.7.0: Thu Jan 11 22:59:40 PST 2018; 

Shell:	/bin/zsh

PHP binary:    /usr/local/bin/php

PHP version:    7.0.22

php.ini used:   /etc/local/etc/php/7.0/php.ini

WP-CLI root dir:        /home/wp-cli/.wp-cli/vendor/wp-cli/wp-cli

WP-CLI vendor dir:	    /home/wp-cli/.wp-cli/vendor

WP-CLI packages dir:    /home/wp-cli/.wp-cli/packages/

WP-CLI global config:   /home/wp-cli/.wp-cli/config.yml

WP-CLI project config:

WP-CLI version: 2.0.1

### Verify checksums
`$ wp core verify-checksums`
Success: WordPress installation verifies against checksums.

### Verify checksums for given WordPress version
`$ wp core verify-checksums --version=4.0`
Success: WordPress installation verifies against checksums.


## Ação 2 - Busque por funções suspeitas nos arquivos php dos temas ou plugins

`file_put_contents`

`file_get_contents`

`filectime`

`touch`

`ini_set('display_errors', 0);`

`error_reporting(0);`

`unlink`


## Ação 3 - COMANDOS ÚTEIS 

Se você tem acesso SSH ao servidor, podemos buscar arquivos alterados nos últimos 2 dias. 

`>find . -mtime -2 -ls`

`>find /home/yourdirectory/yoursite/ -mtime -2 -ls`

Ou nos últimos 10 dias
`>find /home/yourdirectory/yoursite/ -mtime -10 -ls`

### Abuse do grep

Use o ‘grep’para encontrar dados codificados em base64 (comum entre ações crackers) 

`> grep -ril base64 *`

Este comando listará apenas os nomes dos arquivos e omitindo o ‘l’ nas opções você verá os conteúdos onde houve incidência.

`> grep -ri base64 *`

Busca recursiva em arquivos .php pela função “base64_decode” e saida das linhas onde houve incidência
`> grep --include=*.php -rn . -e "base64_decode" `

Now that you know how to use ‘grep’, we recommend that you use grep in combination with ‘find’. What you should do is find files that were recently modified, see what was modified in the file and if you find a common string of text like “bad hacker was here” then you can just grep all your files for that text like so:

`> grep -irl "conteudo cracker" *`

Encontrar arquivos que não sejam de um determinado tipo

`> find public_html/wp-content/uploads/ -type f -not -name "*.jpg" -not -name "*.png" -not -name "*.gif" -not -name "*.jpeg" >uploads-non-binary.log`
