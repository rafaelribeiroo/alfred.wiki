Para iniciar a renomeação, eu gosto de parsear arquivo por arquivo através do `foreach`, com uma síntaxe semelhante a esta:

`for file in $(ls --file-type path/); do`

.

`done`

`rename -n -v 's|^(.{5})||' *`  para remover os 5 primeiros caracteres

`rename -n -v 's|(.{5})$||' *`  para remover os últimos 5

`rename 's|\.| |g' *`  para remover todas as ocorrências do caractere `.`

`rename -n -v 's|$|.mkv|g' *`  para incluir o tipo de arquivo