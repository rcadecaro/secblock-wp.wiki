## Ação 0 - Acredito que você tenha em mãos um backup do seu código
Use algum repositório git para ter um backup do seu tema ou plugin ou ainda da versão bruta do wordpress utilizado.

## Ação 1 - Como posso verificar se os arquivos do wordpress estão integros de forma rápida

Ferramentas 
* wp-cli


## Ação 2 - COMANDOS ÚTEIS 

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

## Ação 3 - Busque por funções suspeitas nos arquivos php dos temas ou plugins

file_put_contents

`> grep -irl "file_put_contents" *`

file_get_contents

`> grep -irl "file_get_contents" *`

filectime

`> grep -irl "filectime" *`

touch

`> grep -irl "touch" *`

unlink

`> grep -irl "unlink" *`

ini_set('display_errors', 0)

`> grep -irl "ini_set" *`

error_reporting(0)

`> grep -irl "error_reporting" *`
