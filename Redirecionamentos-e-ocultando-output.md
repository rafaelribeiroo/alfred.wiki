O operador: "`>`" normalmente redireciona o _output_ (saída do comando) para um arquivo qualquer mas, pode ser redirecionado para um dispositivo. Além disso, você pode utilizar o operador: "`>>`" para acrescentar.

Se você não especificar um número, então o comportamento padrão do _output_ será o usual, entretanto você pode redirecionar os erros.

`> arquivo` redireciona stdout para o arquivo

`1> arquivo` redireciona stdout para o arquivo

`2> arquivo` redireciona stderr para o arquivo

`&> arquivo` redireciona stdout e o stderr para o arquivo


`2&1> arquivo` redireciona stdout e o stderr para o arquivo

**/dev/null** é um dispositivo nulo que pega qualquer _output_ que você quiser e joga fora, pode ser útil para reter qualquer _output_.

Nota: `2&1>` é uma síntaxe mais antiga que ainda funciona, em contrapartida o `&>` é mais atual e não funciona em sistemas mais antigos.


2>&-