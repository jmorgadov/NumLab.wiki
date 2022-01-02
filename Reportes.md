Para cada entrega se escribirá el reporte en esta página. Cada reporte contendrá información sobre los adelantos, cambios, ideas, futuras implementaciones, etc.

# Índice

1. [Primer reporte](https://github.com/jmorgadov/NumLab/wiki/Reportes#primer-reporte)
2. [Segundo reporte](https://github.com/jmorgadov/NumLab/wiki/Reportes#segundo-reporte)

***

# Primer reporte

- Milestone: [https://github.com/jmorgadov/NumLab/milestone/1](https://github.com/jmorgadov/NumLab/milestone/1)

## Implementaciones

Se agregaron las estructuras necesaias para tokenizar un texto y para representar una gramática de forma general.

### Tokenización

Para la tokenización de un texto se implementaron las clases `Token` y `Tokenizer`.

Cada `Token` contiene información básica como: el tipo de token (`token_type`), el lexema o valor (`lexem`) y el lugar en el que se encuentra en un texto dado por la línea y columna (`line`, `col`).

El `Tokenizer` es la estructura encargada de, dado una lista de tipos de tokens y sus respectivos patrones (expresiones regulares), extraer los tokens de un texto determinado.

```python
from toknizer import Tokenizer

tknz = Tokenizer()
tknz.add_pattern("AB", r"[ab]+")
tknz.add_pattern("Int", r"[0-9]+", lambda lex: int(lex))

text = "aaaba23bba34"

tokens = tknz.tokenize(text)
print(tokens)
```

Resultado:
```
[Tok('aaaba'), Tok(23), Tok('bba'), Tok(34)]
```

### Gramáticas

Se agregaron las clases `Grammar`, `NonTerminal`, `Terminal` y `Production` las cuales son usadas para la representación de una gramática general. Se implementó además un parser de gramáticas con el cual es posible crear gramáticas dado un formato (esto permite definir la grammática del lenguaje en un archivo y poder cambiarla fácilmente).

El formato especificado es el siguiente:

```
expresion: production_1 | production_2 | ... | production_n
```

De forma equivalente, para mayor legibilidad:

```
expresion:
    | production_1 
    | production_2
    | ...
    | production_n
```

Ejemplo:
```
Expr_AB:
    | 'a' Expr_AB 'b'
    | EPS
```

> EPS es un elemento especial en las gramáticas para representar *epsilon*

Las gramáticas pueden ser cargadas desde archivos:
```python
from grammar im port Grammar
gm = Grammar.open("expr_ab.gm")
```

### Parser

Esta estructura no se ha implementado completamente. Por ahora solo puede calcular los `first` y `follow` de una gramática. En el futuro podrá parsear cualquier texto dados una gramática y un tokenizer para así obtener un árbol de derivación.

## Próximos pasos

Entre los próximos objetivos a lograr se encuentran:

- Terminar de implementar las funcionalidades básicas del parser y lograr que puede generar un árbol de derivación.
- Estructurar las bases de la gramática de **NumLab** (tomando como referencia la [gramática de python v3.7](https://docs.python.org/3.7/reference/grammar.html)).
- Seguir recopilando [nuevas ideas](https://github.com/jmorgadov/NumLab/wiki/Posibles-ideas-a-implementar) que vayan surgiendo.

***

# Segundo reporte

## Implementaciones

- Árbol de sintaxis abstracta
- Asignación de `builders` a cada producción de la gramática
- Parser LR1

> Para ilustrar las implementaciones realizadas se usará como ejemplo la gramática:
> ```text
> E: E '+' T | T
> T: T '*' F | F
> F: '(' E ')' | i
> ```

### Árbol de sintaxis abstracta

Se implementó una clase genérica `AST` bien sencilla que representa un nodo de árbol de sintaxis abstracta:

```python
class AST(metaclass=ABCMeta):
    @abstractmethod
    def eval(self) -> Any:
        pass
```

Cada nodo del AST del lenguaje a implementar debe derivar de esta clase abstracta.

> Ejemplo:
> ```python
> class Expr(AST):
>     def __init__(self, term: AST, expr: AST = None):
>         self.expr = expr
>         self.term = term
> 
>     def eval(self):
>         if self.expr is None:
>             return self.term.eval()
>         else:
>             return self.expr.eval() + self.term.eval()
> ```

### Asignación de `builders` a cada producción de la gramática

Cada nodo del AST se puede construir de diferentes formas (en dependencia de las producciones). Esto se puede definir en un diccionario donde cada llave representa una producción y cada valor es una función que devuelve un nodo del AST.

> Ejemplo:
> ```python
> builders = {
>     "F -> i": lambda x: Factor(value=int(x.value)),
>     "F -> ( E )": lambda p1, x, p2: Factor(expr=x),
>     "T -> F": lambda x: Term(factor=x),
>     "T -> T * F": lambda x, t, y: Term(term=x, factor=y),
>     "E -> T": lambda x: Expr(term=x),
>     "E -> E + T": lambda x, p, y: Expr(expr=x, term=y),
> }
> ```

#### ⚠️ Importante para la creación de builders

- Para que el `builder` sea asignado correctamente la llave debe coincidir con el valor que devuelve la función `__repr__` de la producción. De forma intuitiva es `[head] -> [symbol_1] [symbol_2] ... [symbol_n]` (los símbolos literales (ej. `'+'`) se escriben sin las comillas simples).
- Cada función constructora debe tener tantos parámetros como símbolos tiene la producción.
- En el caso especial de `-> EPS` la función constructora no tiene parámetros.
- Cada parámetro de la función es el nodo creado apartir del símbolo correspondiente.
- En caso de que el símbolo sea un terminal, entonces el parámetro de la función que lo representa es de tipo `Terminal` (no `AST`) y se puede acceder a su valor mediante el campo `value`.
- Cada función debe devolver un `AST`.

Para asignar los contructores se utiliza la función `assign_builders` en la instancia de la gramática.

> Ejemplo:
> ```python
> gm.assign_builders(builders)
> ```

### Parser LR1

Para implementar el parser LR1 se crearon las estructuras `LRItem` y `LRTable`. La primera de ellas representa un item del parser el caul contiene:

1. `prod`: La producción que representa el item.
2. `dot_pos`: La posición del punto en el item.
3. `lah`: El terminal que representa el *lookahead* en el item.

> Por ejemplo, sea `item` la instancia de `LRItem` que representa a `(E -> E . + T, $)` entonces:
> - `item.prod` es `-> E + T`
> - `item.dot_pos` es `1`
> - `item.lah` es `T($)`

La estructura `LRTable` se encarga de computar la tabla `LR1` de  una gramática dada. Esta estructura puede ser indexada en un tupla `(state, symbol)` donde `state` es el entero que representa un estado del autómata y `symbol` es un símbolo de la gramática. (Si no existe un valor en la tabla para esa tupla se devolverá `None`).

Cada posición de la tabla puede ser de 3 tipos diferentes: `str`, `int` o `Production`.

- **Si el tipo es `str`**: Esto representa la acción `ACCEPT` o `OK` que indica que se terminó de parsear correctamente.
- **Si el tipo es `int`**: El valor en la opsición indica el próximo estado al que semoverá el autómata (estos representan los `ACTION`s donde hay que hacer *shift* o los `GOTO`s luego de un `reduce`.
- **Si el tipo es `Production`**: Indica que la acción a realizar es *reduce* usando la producción que se encuentra en esa psoción de la tabla.

Luego de crear un parser (dado una gramática y un tokenizer) se usa la función alguna de las funciones `parse`, `parse_tokens`, `parse_file` en dependencia de lo necesitado. Estas funciones devuelve el `AST` resultante.

> Ejemplo:
> ```python
> parser = Parser(gm, tokenizer)
> ast = parser.parse("1+2")
> print(ast.eval())
> ```
> Salida:
> ```text
> 3
> ```

## Próximos pasos

- Traducir la gramática de Python 3.7
- Optimizar el proceso de *parsing*
- Implementar vericadores de tipos, contextos, etc. (todas las estructuras necesarias para la correcta ejecución de NumLab)

