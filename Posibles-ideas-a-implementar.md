*Las siguientes ideas pueden estar sujetas a cambios*

# Ejecución

## Ejecución por consola

Para ejecutar un script se podrá realizar de la siguiente forma:

```bash
>>> numlab my_script.nlb
```

El lenguaje ofrecerá una serie de comandos para la ejecución. Por ejemplo, se podría limitar la ejecución de un archivo con respecto a varios párametros:

### Cantidad de variables

```bash
>>> numlab my_script.nlb --var-limit 8
```

Dada la configuaración anterior y el siguiente código:

```python
x = 42
y = 37
z = x+y
print(z)
w = 3*z+y
```

La ejecución se hará correctamente hasta la cuarta línea, después se deberá lanzar un error al tratar de crear una nueva variable.

### Cantidad de memoria que puede utilizar con su respectiva unidad

```bash
>>> numlab my_script.nlb --mem-limit 256 --mem-unit kb
...
>>> numlab my_script.nlb --mem-limit 2 --mem-unit mb
```

### Cantidad de operaciones por unidad de tiempo

``` bash
>>> numlab my_script.nlb --ops 3
```

Dada la configuaración anterior y el siguiente código:

``` python
prime_list = [2,3,5,7,11,13,17]
for i in prime_list:
    print(i)
```

En la primera *"unidad de tiempo"* deberá imprimir:

``` bash
>>> 2
>>> 3
>>> 5
```

En la segunda:

``` bash
>>> 7
>>> 11
>>> 13
```

Y por último:

``` bash
>>> 15
```

## Ejecución con archivos secundarios

Para la ejecución de un script podríamos tener un archivo `config.JSON` en el cual se encuentren los parámetros a definidos para la ejecución. Por ejemplo, dado el siguiente archivo:

```JSON
{
    "var_limit": 8,
    "mem_limit": 8,
    "ops": 8
}
```

Correr el script sería de la siguiente forma:

```bash
>>> numlab my_script.nlb --config config.json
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

## Matrices

Se adicionará un tipo nuevo `matrix` build-in. Muchos de los problemas numéricos requieren un trabajo con matrices, por lo que tener una estructura build-in que las represente será de gran ayuda para la solución de los mismos.