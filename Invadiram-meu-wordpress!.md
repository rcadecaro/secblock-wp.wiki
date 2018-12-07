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

