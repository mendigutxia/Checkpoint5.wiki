# Checkpoint nº 5: teoría


**1. ¿Qué es un condicional?**  
Un **condicional** en Python (y en general, en cualquier lenguaje de programación, ya que es una estructura universal en todos ellos) es una expresión sintáctica que permite ejecutar porciones (bloques) de código de Python dependiendo del cumplimiento de una o varias **condiciones**.  Este tipo de estructuras es fundamental para el desarrollo de aplicaciones, ya que nos permiten controlar el flujo del programa: le damos 'inteligencia' a una aplicación, al hacer que tome diferentes caminos dependiendo de las condiciones. Esto hace que la aplicación que hayamos desarrollado se comporte diferente dependiendo de la entrada que le suministremos. Podemos decir que este tipo de estructuras son el primer paso de **inteligencia artificial** que se dió en programación.
Representándolo con un diagrama de flujo:  

<div align="center">
    <img src="https://github.com/mendigutxia/Checkpoint5/tree/main/imagenes/condicional.jpg" alt="Condicionales" width=550>
</div>

La sintaxis de las estructuras condicionales existentes en Python son 3

**Sintaxis 1**  
```python
    if condición :  
        bloque a ejecutar si 'condición' es True
```

Esta es la estructura más sencilla de condicional: en ella, si *condición* se cumple (es decir es verdadera) se ejecuta el bloque de código. Si no se cumple, el flujo del programa salta a la siguiente línea después del bloque condicional.

Ejemplo  
*Jon  es el usuario de tipo 'Superusuario' en una aplicación. Cuando un usuario introduce su nombre , este código comprueba que es 'Jon': en caso de que sea él cambia el valor de la variabla 'autorizado' a True  y muestra un mensaje de saludo. Si no es 'Jon', salta a la siguiente línea después del bloque condicional.*
```python
name = 'Jon'
autorizado = False
if name == 'Jon' :
    autorizado = True
    saludo = f'Hola, {name}, puedes acceder como Superusuario'
    print(saludo)

# Salida: Hola, Jon, puedes acceder como Superusuario'

```
**Sintaxis 2**  
```python
    if condición :
        bloque1 (a ejecutar si 'condición' es True)
    else :
        bloque2 (a ejecutar si 'condición' es False)
```
En esta sintaxis, si se cumple la *condición*, se ejecuta el *bloque1* de código. Si no se cumple dicha condición, se ejecuta el *bloque2* de código. 

Ejemplo  
*Jon  es el usuario de tipo 'Superusuario' en una aplicación. Cuando un usuario introduce su nombre, este código comprueba que es 'Jon': en caso de que sea él, cambia el valor de la variabla 'autorizado' a True  y muestra un mensaje de saludo. Si no es 'Jon', muestra un mensaje en pantalla señalando que no está autorizado.*
```python
autorizado = False
name = 'Jone'
if name == 'Jon' :
    autorizado = True
    saludo = f'Hola, {name}, puedes acceder como Superusuario'
    print(saludo)
else :
    print('Hola, no estás autorizado para acceder')

# Salida: Hola, no estás autorizado para acceder

```
**Sintaxis 3**  
```python
    if condición1 :
        bloque a ejecutar si 'condición1'es True
    elif condición2 :
        bloque a ejecutar si 'condición2'es True
    elif condición3 :
        bloque a ejecutar si 'condición3'es True
    .
    .
    .

    elif condición_N :
        bloque a ejecutar si 'condición_N'es True 
    else :
        bloque a ejecutar si 'condición1', 'condición2', ... 'condición_N' son False
```

En este caso, podemos usar tantos bloques **elif** como queramos, cada uno con su condición: esto nos permite definir tantas condiciones y bloques de código como queramos. Esto es útil en el caso de tener múltiples estados o situaciones en las que debamos aplicar diferentes bloques de código dependiendo de esas condiciones.

Ejemplo  
*Jon, Nerea y Txomin son los usuarios de tipo 'Superusuario' en una aplicación. Cuando un usuario introduce su nombre, este código comprueba que es alguno de los superusuarios: en caso de que lo sea, cambia el valor de la variable 'autorizado' a True  y muestra un mensaje de saludo. Si no es ninguno de estos, muestra un mensaje en pantalla señalando que no está autorizado.*
```python
autorizado = False
name = 'Nerea'
if name == 'Jon' :
    autorizado = True
    saludo = f'Hola, {name}, puedes acceder como Superusuario'
    print(saludo)
elif name == 'Nerea' :
    autorizado = True
    saludo = f'Hola, {name}, puedes acceder como Superusuario'
    print(saludo)
elif name == 'Txomin' :
    autorizado = True
    saludo = f'Hola, {name}, puedes acceder como Superusuario'
    print(saludo)
else :
    print('Hola, no estás autorizado para acceder')

# Salida: Hola, Nerea, puedes acceder como Superusuario
```

En los 3 tipos de condicionales mencionados, si alguna de las condiciones es verdadera, no se evalúan el resto de las condiciones posteriores que pueda haber, saltando el flujo del programa a la primera línea después del bloque condicional: esto hace que la ejecución del programa sea más ágil que si tuviéramos que evaluarlas todas, ya que al encontrar la primera que es 'True', se salta el resto de las líneas del bloque condicional. En nuestro último ejemplo, si el usuario fuera *Jon*, el flujo del pograma saltaría a la siguiente línea después de este bloque, no evaluándose los **elif** ni el **else**.

Resumiendo, las estructuras condicionales son estructuras fundamentales en Python (y en cualquier lenguaje de programación) ya que nos permiten ejecutar diferentes bloques de código dependiendo de que se den unas determinadas condiciones. Además, tenemos 3 tipos de estructuras condicionales en Python, lo que nos da mucha flexiblidad a la hora de elegir la más adecuada a la situación que queramos resolver.  

