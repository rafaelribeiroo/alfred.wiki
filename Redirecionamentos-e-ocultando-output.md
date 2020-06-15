O operador: "**_>_**" normalmente redireciona o _output_ (saída do comando) para um arquivo qualquer mas, pode ser redirecionado para um dispositivo. Além disso, você pode utilizar o operador: "**_>>_**" para acrescentar.

Se você não especificar um número, então o comportamento padrão do _output_ será o usual, entretanto você pode redirecionar os erros.

**_>_** arquivo

**_1>_** arquivo

**_2>_** arquivo

**_&>_** arquivo


**_2&1>_** arquivo

**/dev/null** é um dispositivo nulo que pega qualquer _output_ que você quiser e joga fora, pode ser útil para reter qualquer _output_.

Nota: **_2&1>_** é uma síntaxe mais antiga que ainda funciona, em contrapartida o **_&>_** é mais atual e não funciona em sistemas mais antigos.
