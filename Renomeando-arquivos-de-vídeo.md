Para iniciar a renomeação, eu gosto de parsear arquivo por arquivo através do `foreach`, com uma síntaxe semelhante a esta:

`for file in $(ls --file-type path/); do`

.

`done`

`rename -n -v 's|^(.{5})||' *`  para remover os 5 primeiros caracteres

`rename -n -v 's|(.{5})$||' *`  para remover os últimos 5

`rename -n -v 's|\.| |' *`  para remover todas as ocorrências do caractere `.`

`rename -n -v 's|$|.mkv|' *`  para incluir o tipo de arquivo

`rename -n -v 's|^0||' *` para remover os zeros (0) às esquerdas antecedendo até o numeral 9.

`rename -n -v 's| \(.*\)||' *` para remover tudo que estiver entre parêntesis (ao vivo).

`rename -v 's|(Chapter [a-zA-Z]+) ||' *.{mkv,srt}` para alterar os videos de ST.

_OBS:_ Enquanto o -n serve para visualizar o que será editado, o -v aplicará de fato as alterações.