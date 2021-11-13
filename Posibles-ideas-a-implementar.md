*Las siguientes ideas pueden estar sujetas a cambios*

# Ejecución

Para ejecutar un script se podrá realizar de la siguiente forma:

```bash
>>> numlab my_script.nlb
```

El lenguaje ofrecerá una serie de comandos para la ejecución. Por ejemplo, se podría limitar la cantidad de variables en la ejecución de un archivo de la siguiente forma:

```bash
>>> numlab my_script.nlb --var-limit 8
```

# Código

## Simulación de funciones

El código será un subconjunto de python, por lo que una buena parte de la sintaxis será igual. Como se desea simular la ejecución de funciones se puede añadir una palabra clave `sim` que se podría usar de la siguiente forma:

```python
def foo(a, b):
    a10 = a * 10
    print(a10, b)

sim foo(123, 'bar')
```

Esta simulación se realizará bajo las condiciones en las que se haya ejecutado el script. *(Se pudiera analizar más adelante cómo cambiar estas condiciones dentro del propio script)*

## Generadores de parámetros

Al ejecutar una función en modo simulación se podrían pasar lo parámetros directamente o algun generador de parámetros (los cuales se podrán definir usando una palabra clave `gen`):

```python
def foo(a, b):
    a10 = a * 10
    print(a10, b)

gen integer_gen:
    return int(unif * 500)

sim foo(integer_gen, 'bar')
```

Dentro del scope de un `gen` se podrán usar palabras claves como `unif` (que pude representar un número random entre 0 y 1 bajo una distribución uniforme), `norm` (que respresenta un numero random bajo una distribución normal con media 0), etc.