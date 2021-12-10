# Expresiones regulares

Para el matcheo de expresiones regulares se construye un autómata siguiendo el algoritmo constructivo de [Thompsom](https://en.wikipedia.org/wiki/Thompson%27s_construction). Por comididad a la hora de implementar y cosntruir el autómata se establecen dos lenguajes de expresiones regulares: el [Básico](https://github.com/jmorgadov/NumLab/wiki/Expresiones-Regulares#lenguaje-de-expresiones-regulares-b%C3%A1sico) y el [Avanzado](https://github.com/jmorgadov/NumLab/wiki/Expresiones-Regulares#lenguaje-de-expresiones-regulares-avanzado).

El lenguaje básico contiene todo lo necesario para construir cualquier expresión regular. El lenguaje avanzado es una extensión del básico donde ciertos comandos se podrán expresar de una forma más cómoda.

La función `match` realiza el matcheo desde el inicio de la cadena de texto y solo comprueba que la cadena compience con el patrón indicado. Por tanto, la cadena entera no tiene que matchear, solo el inicio. Si la cadena comienza acorde al patrón indicado entonces un objeto de tipo `RegexMatch` es devuelto. Este objeto contiene información sobre el patrón utilizado, el texto así como la posición donde terminó el match.

Se ofrece también la función `compile_patt` la cual, dado una expresión regular, devuelve un objeto de tipo `RegexPattern` el cual contiene al automata necesario para realizar los matcheos. Posteriormente se puede utilizar la función `match` de la clase `RegexPattern` cuantas veces sea necesario (sin necesidad de construir el autómata cada vez).

## Lenguaje de expresiones regulares básico

A continuación se muestran los operadores y caracteres especiales que componen el lenguaje de expresiones regulares básico.

### Matcheo simple

 - `abc`

    **Significa:** literalmente `abc`

    **Puede matchear la cadena:** `"abc", "abcfoo",` (cualquier cadena q empiece con `abc`)

### Operador `*`

 - `a*`

    **Significa:** `a` 0 o más veces

    **Puede matchear las cadenas:** `"", "a", "aa", ...`

 - `ab*`

     **Significa:** `a` seguido de `b` donde `b` puede estar cero o más veces.

     **Puede matchear las cadenas:** `"a", "ab", "abb", ...` (NO `"abab"`)

### Operador `|`

 - `a|b`

    **Significa:** `a` o `b`

    **Puede matchear las cadenas:** `"a", "b"` (NO `"ab"`)

 - `ab|c`

    **Significa:** `ab` o `b`

    **Puede matchear las cadenas:** `"ab", "c"` (NO `"ab", "ac`)

### Paréntesis `()`

> Se utilizan para establecer prioridad entre los comandos

 - `a(b|c)`

    **Significa:** `a` seguido de `b` o `c`

    **Puede matchear las cadenas:** `"ab", "ac"`

 - `a(b|c)*`

    **Significa:** `a` seguido de: `b` o `c` una o más veces (cualquiera de ellos)

    **Puede matchear las cadenas:** `"ab", "ac", "abb", "acc", "abbcbcbc"`

### Ignorar caracteres de expresiones regulares

 - `a\(b\)\*`

    **Significa:** la cadena de texto `a(b)*` literal

    **Puede matchear las cadenas:** `"a(b)*", "a(b)*foo..."` (cualquier cadena que empiece con `a(b)*`)

### Caracteres especiales

 - `.`

    **Significa:** cualquier caracter

    **Puede matchear las cadenas:** `"a", "b", "3", ...`

 - `\d`

    **Significa:** cualquier dígito

    **Puede matchear las cadenas:** `"1", "2", ..., "9", "0"`

 - `\a`

    **Significa:** cualquier caracter del alfabeto en minúscula

    **Puede matchear las cadenas:** `"a", "b", "c", ..., "z"`

 - `\A`

    **Significa:** cualquier caracter del alfabeto en mayúscula

    **Puede matchear las cadenas:** `"A", "B", "C", ..., "Z"`

 - `\n`

    **Significa:** salto de línea

### Ejemplos:

 - Nombre: `\A\a+`
 - Nombre y apellido: `\A\a+\s\A\a+` (o equivalente: `\A\a+ \A\a+`)
 - Correo electrónico: `(\a|\d|\.)+@(\a|\d)+\.(\a|\d)+`

## Lenguaje de expresiones regulares avanzado

> ⚠️ Implementación en curso ... ⚙️🔧 

A continuación se exponen las nuevas funcionalidades que se pueden utilizar:


### Operador `+`

 - `a+` equivale a `a|a*`

    **Significa:** `a` una o más veces

    **Puede matchear las cadenas:** `"a", "aa", ...` (NO `""`)

 - `ab+` equivale a `a(b|b*)`

    **Significa:** `a` una sola vez y luego `b` una o más veces

    **Puede matchear las cadenas:** `"ab", "ab", "abb", ...` (NO `"a"`)

### Operador `[]`

Este operador realizará un OR entre todos los caracteres que se agreguen en el mismo. Por ejemplo:

 - `[ab]` equivale a `(a|b)`
 - `[a-z]` equivale a `\a`
 - `[A-Z]` equivale a `\A`
 - `[0-9]` equivale a `\d`
 - `[a-z\-_5]` equivale a `(\a|-|_|5)`
