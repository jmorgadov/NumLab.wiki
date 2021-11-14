Para cada entrega se escribirá el reporte en esta página. Cada reporte contendrá información sobre los adelantos, cambios, ideas, futuras implementaciones, etc.

# Índice

1. [Primera entrega](https://github.com/jmorgadov/NumLab/wiki/_new#primera-entrega)

***

# Primera entrega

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
