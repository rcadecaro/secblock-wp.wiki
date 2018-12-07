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


