---
title: "Part 1: Introducció a Python"
parent: Introducció a Python
grand_parent: Sistemes de Gestió Empresarial
has_children: false
layout: default
nav_order: 20
has_toc: true
---

# Introducció a Python

En aquest document realitzarem un resum dels principals elements del llenguatge Python 3, basant-nos en la documentació de [https://learnxinyminutes.com/docs/es-es/python-es/](https://learnxinyminutes.com/docs/es-es/python-es/), comentant cada element i, en alguns casos, afegint exemples addicionals.

**<u>Unitat MOLT IMPORTANT. S'ha de treballar en ella durant tota l'avaluació.</u>**

## 1. CONEIXEMENTS PREVIS REQUERITS

- Ús bàsic de sistemes operatius.
- Coneixement de comandaments de Linux.
- Coneixements avançats de programació.

## 2. OBJECTIUS

- Aprendre a programar en Python 3 fent activitats.
- Aprendre a programar en Python 3 realitzant l'activitat avaluable que t'ajuda a crear un *portfolio*.

## 3. CONTINGUTS

Teoria i activitats no avaluables, a compartir al fòrum. A més, aquesta unitat té associada una activitat avaluable.

## 4. ACTIVITATS

És molt important llegir els apunts i dur a terme les tasques no avaluables.

## 5. RECOMANACIONS

És recomanable acudir a les tutories col·lectives amb els conceptes de la unitat treballats. És necessari haver cursat i aprovat Programació de primer (o tindre coneixements avançats de programació autodidacta). Si no es tenen, serà molt difícil superar aquesta part i el mòdul complet de Sistemes de Gestió Empresarial.

## 6. RESUM DE CARACTERÍSTIQUES DE PYTHON 3

Pel que respecta a Python 3, es tracta d'una opció molt atractiva tant per a començar a programar com per a aprendre ràpidament en el cas de programadors experts. Algunes característiques destacables són:

- **Sintaxi senzilla**: els programes escrits en Python 3 són autoexpressius, molt propers a un algoritme escrit en pseudocodi o llenguatge natural.
- **Molt potent**: en poques línies de codi, Python pot executar moltes accions (habitualment implementades d'una forma òptima) que en altres llenguatges de programació requeririen moltes més línies per a aconseguir el mateix efecte.
- **Llenguatge interpretat**: el codi s'executa mitjançant l'intèrpret de Python sense necessitat d'un pas manual de compilació prèvia (internament CPython genera *bytecode* `.pyc` de manera transparent per a optimitzar l'execució).
- **Tipatge dinàmic (sense obligació de declarar tipus de dades)**: no cal declarar explícitament el tipus de les variables en crear-les (tot i que Python 3 admet anotacions de tipus opcionals o *type hints*). Aquest aspecte pot considerar-se un avantatge o un inconvenient depenent del desenvolupador i del projecte.
- **Corba d'aprenentatge suau**: per a començar a programar des de zero, Python és una de les millors opcions, i per a programadors experts resulta molt ràpid d'assimilar.

## 7. ELEMENTS DEL LLENGUATGE PYTHON 3

### 7.1 Comentaris

Els comentaris es realitzen amb el caràcter `#` per a una línia. Per a documentar mòduls, funcions o classes (i també per a definir cadenes de text multilínia), s'utilitzen tres cometes (`"""` o `'''`).

```python
# Los comentarios de una línea comienzan con una almohadilla (o signo gato)

"""Los strings multilínea pueden escribirse
usando tres comillas, y comúnmente son usados
como docstrings o comentarios de bloque.
"""
```

### 7.2 Tipus de dades i operadors

La nomenclatura per a aquesta secció és `operació  # => resultat esperat`, on la part a la dreta del caràcter `#` és un comentari i només ens dona informació de com funcionarà l'operació.

Si en Python 3 escrius un número, obtens simplement eixe número:

```python
####################################################
## 1. Tipos de datos primitivos y operadores
####################################################

# Tienes números
3  # => 3
```

Si realitzes operacions aritmètiques amb enters, obtens el resultat com un nombre enter. Els parèntesis modifiquen la precedència entre operadors:

```python
# Matemática
1 + 1   # => 2
8 - 1   # => 7
10 * 2  # => 20

# Refuerza la precedencia con paréntesis
(1 + 3) * 2  # => 8
```

La divisió, encara que siga entre enters, retorna un tipus de dada `float` (decimal) si es fa amb `/`. Si es desitja una divisió entera (arredonida cap avall o *floor division*), pots utilitzar `//`:

```python
# Excepto la división normal, que por defecto retorna un número 'float' (coma flotante)
35 / 5  # => 7.0

# Sin embargo, también tienes disponible la división entera (redondeo hacia -infinito)
34 // 5   # => 6
-34 // 5  # => -7
```

Si en una operació aritmètica algun dels dos operands és un `float`, el resultat sempre és un `float` (es converteix al tipus de dades més ampli):

```python
# Cuando usas un float, los resultados son floats
3 * 2.0  # => 6.0
```

Ací veiem el tipus de dades `bool` (booleà) i els operadors lògics i de comparació que retornen un valor booleà:

```python
# Los valores 'boolean' (booleanos) son tipos primitivos
True
False

# Niega con 'not'
not True   # => False
not False  # => True

# Igualdad es ==
1 == 1  # => True
2 == 1  # => False

# Desigualdad es !=
1 != 1  # => False
2 != 1  # => True

# Más comparaciones
1 < 10  # => True
1 > 10  # => False
2 <= 2  # => True
2 >= 2  # => True

# ¡Las comparaciones pueden ser encadenadas!
1 < 2 < 3  # => True
2 < 3 < 2  # => False
```

Ací observem com definir `str` (cadenes de caràcters) i com operar amb elles (format, concatenació, accés a un element, interpolació amb *f-strings*, etc.):

```python
# Los strings se crean con " o '
"Esto es un string."
'Esto también es un string.'

# ¡Los strings también pueden ser concatenados con +!
"Hola " + "mundo!"  # => "Hola mundo!"

# Un string puede ser tratado como una secuencia de caracteres
"Esto es un string"[0]  # => 'E'

# .format puede ser usado para darle formato a los strings, así:
"{} pueden ser {}".format("strings", "interpolados")  # => "strings pueden ser interpolados"

# Puedes reutilizar los argumentos de formato si estos se repiten
"{0} sé ligero, {0} sé rápido, {0} brinca sobre la {1}".format("Jack", "vela")
# => "Jack sé ligero, Jack sé rápido, Jack brinca sobre la vela"

# Puedes usar palabras clave si no quieres contar
"{nombre} quiere comer {comida}".format(nombre="Bob", comida="lasaña")
# => "Bob quiere comer lasaña"

# También puedes interpolar cadenas usando f-strings con variables del contexto (Python 3.6+)
nombre = "Bob"
comida = "lasaña"
f"{nombre} quiere comer {comida}"  # => "Bob quiere comer lasaña"
```

`None` és un objecte predefinit en Python utilitzat per a representar l'absència de valor («res»):

```python
# None es un objeto
None  # => None

# No uses el símbolo de igualdad '==' para comparar objetos con None.
# Usa 'is' (o 'is not') en su lugar.
texto = "etc"
texto is None  # => False
None is None   # => True

# None, 0, y strings/listas/diccionarios/conjuntos vacíos se evalúan como False.
# Todos los demás valores se evalúan como True.
bool(0)      # => False
bool("")     # => False
bool([])     # => False
bool({})     # => False
bool(set())  # => False
```

### 7.3 Variables i col·leccions

La funció `print()` ens permet imprimir cadenes de caràcters i qualsevol valor per pantalla:

```python
####################################################
## 2. Variables y Colecciones
####################################################

# Python tiene una función para imprimir
print("Soy Python. Encantado de conocerte")
```

En Python no és necessari declarar variables abans d'utilitzar-les. La convenció oficial (PEP 8) és usar guions baixos en minúscula (`snake_case`) per a separar les paraules, tot i que en altres contextos també existeixen estils com *Camel Case* ([https://es.wikipedia.org/wiki/Camel_case](https://es.wikipedia.org/wiki/Camel_case)):

```python
# No hay necesidad de declarar las variables antes de asignarlas
una_variable = 5  # La convención PEP 8 es usar guiones_bajos_con_minúsculas
una_variable      # => 5

otraVariable = 3  # Aquí en formato Camel Case (no recomendado en PEP 8 para variables)
otraVariable      # => 3

# Acceder a variables no asignadas previamente lanza una excepción (NameError).
# Ve Control de Flujo para aprender más sobre el manejo de excepciones.
# otra_variable  # => Lanza NameError: name 'otra_variable' is not defined
```

La principal col·lecció d'elements en Python són les **llistes**. Ací veiem exemples d'ús:

```python
# Las listas almacenan secuencias mutables
lista = []
# Puedes empezar con una lista prellenada
otra_lista = [4, 5, 6]

# Añadir elementos al final de una lista con 'append'
lista.append(1)  # lista ahora es [1]
lista.append(2)  # lista ahora es [1, 2]
lista.append(4)  # lista ahora es [1, 2, 4]
lista.append(3)  # lista ahora es [1, 2, 4, 3]

# Elimina y devuelve el último elemento de la lista con 'pop'
lista.pop()      # => 3, y lista ahora es [1, 2, 4]

# Pongámoslo de vuelta
lista.append(3)  # Nuevamente lista ahora es [1, 2, 4, 3]
```

Per a accedir a elements d'una llista, ho fem com accediríem en altres llenguatges a un *array*: si té $N$ elements, els índexs van de `0` a `N-1`. A més, Python permet referències negatives: per exemple, `-1` en una llista de $N$ elements equival a accedir a l'últim element (`N-1`):

```python
# Accede a una lista como lo harías con cualquier array
lista[0]   # => 1
# Mira el último elemento
lista[-1]  # => 3

# Acceder fuera de los límites lanza un error 'IndexError'
# lista[4]  # => Lanza la excepción IndexError
```

Les llistes permeten obtenir una nova subllista formada per un rang d'elements usant `:` (*slicing*). La part esquerra indica on comença (inclòs) i la part dreta on acaba (exclòs). Si s'afegeix un segon `:`, indica el pas del recorregut, seguint la sintaxi `llista[inici:final:pas]`.

A continuació, alguns exemples de rangs i altres operacions (concatenació, comprovació de pertinença, longitud, esborrat, etc.) amb llistes:

```python
# Puedes obtener subsecuencias con la sintaxis de trozo (slicing).
# Es un intervalo cerrado por la izquierda y abierto por la derecha: [inicio, final).
lista[1:3]   # => [2, 4]
# Omite el inicio
lista[2:]    # => [4, 3]
# Omite el final
lista[:3]    # => [1, 2, 4]
# Selecciona cada dos elementos
lista[::2]   # => [1, 4]
# Invierte la lista
lista[::-1]  # => [3, 4, 2, 1]

# Usa cualquier combinación para crear trozos avanzados: lista[inicio:final:paso]

# Elimina elementos arbitrarios de una lista con 'del'
del lista[2]  # lista ahora es [1, 2, 3]

# Puedes sumar listas (crea una lista nueva; lista y otra_lista no se modifican)
lista + otra_lista  # => [1, 2, 3, 4, 5, 6]

# Concatenar listas modificando la original con 'extend'
lista.extend(otra_lista)  # lista ahora es [1, 2, 3, 4, 5, 6]

# Verifica la existencia en una lista con 'in'
1 in lista  # => True

# Examina la longitud de una lista con 'len'
len(lista)  # => 6
```

Un altre tipus de seqüència en Python són les **tuples**. Les tuples són semblants a les llistes, però són **immutables** (no podem modificar valors, afegir ni esborrar elements un cop creades):

```python
# Las tuplas son como las listas, pero son inmutables
tupla = (1, 2, 3)
tupla[0]  # => 1
# tupla[0] = 3  # => Lanza un error TypeError

# También puedes hacer las mismas operaciones de consulta que con listas
len(tupla)         # => 3
tupla + (4, 5, 6)  # => (1, 2, 3, 4, 5, 6)
tupla[:2]          # => (1, 2)
2 in tupla         # => True

# Puedes desempaquetar tuplas (o listas) en variables
a, b, c = (1, 2, 3)  # a ahora es 1, b ahora es 2 y c ahora es 3

# Las tuplas se crean por defecto si omites los paréntesis
d, e, f = 4, 5, 6

# Mira qué fácil es intercambiar dos valores sin variable auxiliar
e, d = d, e  # d ahora es 5 y e ahora es 4
```

Una altra estructura de dades fonamental i molt eficient són els **diccionaris** (associació clau/valor), definits mitjançant `{ }`. A continuació veiem alguns exemples:

```python
# Los diccionarios relacionan claves y valores
dicc_vacio = {}
# Aquí tienes un diccionario prellenado
dicc_lleno = {"uno": 1, "dos": 2, "tres": 3}

# Busca valores con []
dicc_lleno["uno"]  # => 1

# Obtén todas las claves como una lista con 'keys()'. Necesitamos envolver la llamada
# en 'list()' porque obtenemos una vista iterable (hablaremos de iterables luego).
list(dicc_lleno.keys())    # => ["uno", "dos", "tres"]
# Nota: desde Python 3.7+, los diccionarios garantizan el orden de inserción.

# Obtén todos los valores como una lista
list(dicc_lleno.values())  # => [1, 2, 3]

# Verifica la existencia de una clave en el diccionario con 'in'
"uno" in dicc_lleno  # => True
1 in dicc_lleno      # => False (busca en claves, no en valores)

# Buscar una clave inexistente con [] deriva en KeyError
# dicc_lleno["cuatro"]  # => KeyError

# Usa el método 'get' para evitar la excepción KeyError
dicc_lleno.get("uno")     # => 1
dicc_lleno.get("cuatro")  # => None

# El método 'get' soporta un valor por defecto cuando la clave no existe
dicc_lleno.get("uno", 4)     # => 1
dicc_lleno.get("cuatro", 4)  # => 4

# El método 'setdefault' inserta en un diccionario solo si la clave no está presente
dicc_lleno.setdefault("cinco", 5)  # dicc_lleno["cinco"] pasa a valer 5
dicc_lleno.setdefault("cinco", 6)  # dicc_lleno["cinco"] sigue siendo 5

# Elimina claves de un diccionario con 'del'
del dicc_lleno["uno"]  # Elimina la clave 'uno' de dicc_lleno
```

Una altra estructura de dades molt eficient són els **conjunts** (`set`), que emmagatzemen elements únics sense duplicats i permeten realitzar operacions de teoria de conjunts (intersecció, unió, diferència, etc.):

```python
# Los sets (conjuntos) almacenan elementos únicos sin duplicados
conjunto_vacio = set()

# Inicializar un conjunto con valores (la sintaxis usa llaves, como los diccionarios)
conjunto_lleno = {1, 2, 2, 3, 4}  # conjunto_lleno ahora es {1, 2, 3, 4}

# Añade más valores a un conjunto
conjunto_lleno.add(5)  # conjunto_lleno ahora es {1, 2, 3, 4, 5}

# Haz intersección de conjuntos con &
otro_conjunto = {3, 4, 5, 6}
conjunto_lleno & otro_conjunto  # => {3, 4, 5}

# Haz unión de conjuntos con |
conjunto_lleno | otro_conjunto  # => {1, 2, 3, 4, 5, 6}

# Haz diferencia de conjuntos con -
{1, 2, 3, 4} - {2, 3, 5}  # => {1, 4}

# Verifica la existencia en un conjunto con 'in'
2 in conjunto_lleno   # => True
10 in conjunto_lleno  # => False
```

### 7.4 Control de flux

Ací veiem exemples de com utilitzar l'estructura condicional `if` / `elif` / `else`:

```python
####################################################
## 3. Control de Flujo
####################################################

# Creemos una variable para experimentar
una_variable = 5

# Aquí está una declaración 'if'. ¡La indentación es significativa en Python!
# Imprime "una_variable es menor que 10."
if una_variable > 10:
    print("una_variable es mayor que 10.")
elif una_variable < 10:  # Esta condición 'elif' es opcional
    print("una_variable es menor que 10.")
else:                    # Esto también es opcional
    print("una_variable es exactamente 10.")
```

Ací veiem com utilitzar el bucle `for` per a iterar sobre cada element dels tipus que Python considera *iterables* (llistes, cadenes, tuples, diccionaris, etc.):

```python
"""
'for' itera sobre iterables (listas, cadenas, diccionarios, tuplas, generadores...).
Imprime:
    perro es un mamifero
    gato es un mamifero
    raton es un mamifero
"""
for animal in ["perro", "gato", "raton"]:
    print("{} es un mamifero".format(animal))
```

La funció `range` produeix una seqüència perezosa de números que ens ajuda a realitzar iteracions numèriques amb `for`:

```python
"""
range(número) devuelve una secuencia iterable de números
desde cero hasta número - 1.
Imprime:
    0
    1
    2
    3
"""
for i in range(4):
    print(i)
```

L'estructura de control de flux `while` itera mentre una condició siga certa:

```python
"""
'while' itera mientras la condición sea verdadera.
Imprime:
    0
    1
    2
    3
"""
x = 0
while x < 4:
    print(x)
    x += 1  # Versión corta de x = x + 1
```

Python 3 permet el maneig d'excepcions mitjançant `try` i `except`, tal com s'observa ací:

```python
# Maneja excepciones con un bloque try/except
try:
    # Usa 'raise' para lanzar un error
    raise IndexError("Este es un error de índice")
except IndexError as e:
    pass  # 'pass' no hace nada. Habitualmente aquí harías alguna recuperación.
```

Ací veiem un exemple d'elements **iterables** i **iteradors**. En aquest cas, treballarem amb les claus (`keys`) d'un diccionari per a recórrer-les amb un `for` i manualment amb un iterador:

```python
# Python ofrece una abstracción fundamental llamada Iterable.
# Un iterable es un objeto que puede ser recorrido secuencialmente.
# El objeto retornado por la función 'range' también es un iterable.
dicc_lleno = {"uno": 1, "dos": 2, "tres": 3}

nuestro_iterable = dicc_lleno.keys()
print(nuestro_iterable)  # => dict_keys(['uno', 'dos', 'tres'])
# Este es un objeto que implementa la interfaz Iterable
```

Podem recórrer-lo amb un bucle o convertir-lo en un iterador:

```python
for i in nuestro_iterable:
    print(i)  # Imprime: uno, dos, tres

# Aunque no podemos seleccionar un elemento directamente por su índice:
# nuestro_iterable[1]  # => Genera un TypeError

# Un iterable es un objeto que sabe cómo crear un iterador
nuestro_iterador = iter(nuestro_iterable)
# Nuestro iterador es un objeto que recuerda el estado mientras lo recorremos

# Obtenemos el siguiente objeto llamando a next() (o al método __next__())
next(nuestro_iterador)  # => "uno"
# Mantiene el estado entre llamadas
next(nuestro_iterador)  # => "dos"
next(nuestro_iterador)  # => "tres"

# Después de que el iterador ha retornado todos sus datos, lanza StopIteration
# next(nuestro_iterador)  # => Genera StopIteration

# Puedes obtener todos los elementos de un iterable llamando a list() sobre él
list(dicc_lleno.keys())  # => ["uno", "dos", "tres"]
```

### 7.5 Funcions

Ací tenim alguns exemples de definició i crida de funcions en Python 3:

```python
####################################################
## 4. Funciones
####################################################

# Usa 'def' para crear nuevas funciones
def add(x, y):
    print("x es {} y y es {}".format(x, y))
    return x + y  # Retorna valores con la declaración 'return'


# Llamando a funciones con argumentos posicionales
add(5, 6)  # => imprime "x es 5 y y es 6" y retorna 11

# Otra forma de llamar funciones es con argumentos de palabra clave
add(y=6, x=5)  # Los argumentos de palabra clave pueden ir en cualquier orden


# Puedes definir funciones que tomen un número variable de argumentos posicionales
def varargs(*args):
    return args


varargs(1, 2, 3)  # => (1, 2, 3)


# Puedes definir funciones que tomen un número variable de argumentos de palabra clave
def keyword_args(**kwargs):
    return kwargs


# Llamémosla para ver qué sucede
keyword_args(pie="grande", lago="ness")  # => {"pie": "grande", "lago": "ness"}


# Puedes combinar ambas formas a la vez si lo necesitas
def todos_los_argumentos(*args, **kwargs):
    print(args)
    print(kwargs)


"""
todos_los_argumentos(1, 2, a=3, b=4) imprime:
(1, 2)
{'a': 3, 'b': 4}
"""

# ¡Cuando llames a funciones, puedes hacer lo opuesto a *args/**kwargs!
# Usa * para desempaquetar tuplas/listas y ** para desempaquetar diccionarios.
args = (1, 2, 3, 4)
kwargs = {"a": 3, "b": 4}
todos_los_argumentos(*args)            # Equivalente a todos_los_argumentos(1, 2, 3, 4)
todos_los_argumentos(**kwargs)         # Equivalente a todos_los_argumentos(a=3, b=4)
todos_los_argumentos(*args, **kwargs)  # Equivalente a todos_los_argumentos(1, 2, 3, 4, a=3, b=4)
```

Per a facilitar algunes operacions, Python permet tant funcions de primera classe com funcions anònimes (`lambda`). Aquestes funcions anònimes ens ajuden especialment en programació funcional amb eines com `map`, `filter` i `reduce` (dins de `functools`), així com en expressions per comprensió:

```python
# Python tiene funciones de primera clase
def crear_suma(x):
    def suma(y):
        return x + y
    return suma


sumar_10 = crear_suma(10)
sumar_10(3)  # => 13

# También hay funciones anónimas (lambda)
(lambda x: x > 2)(3)  # => True

# Hay funciones integradas de orden superior (en Python 3 devuelven iteradores,
# por lo que envolvemos el resultado en list() para materializar la lista)
list(map(sumar_10, [1, 2, 3]))               # => [11, 12, 13]
list(filter(lambda x: x > 5, [3, 4, 5, 6, 7]))  # => [6, 7]

# Podemos usar listas por comprensión para mapeos y filtros más legibles
[sumar_10(i) for i in [1, 2, 3]]            # => [11, 12, 13]
[x for x in [3, 4, 5, 6, 7] if x > 5]       # => [6, 7]

# También hay diccionarios por comprensión
{k: k**2 for k in range(3)}                 # => {0: 0, 1: 1, 2: 4}

# Y conjuntos por comprensión
{c for c in "la cadena"}                    # => {' ', 'a', 'c', 'd', 'e', 'l', 'n'}
```

### 7.6 Classes

Les classes en Python 3 hereten implícitament de l'objecte predefinit `object`. Ací tenim un exemple de definició de classe amb atributs de classe, constructor (`__init__`) i mètodes d'instància, de classe i estàtics:

```python
####################################################
## 5. Clases
####################################################

# En Python 3 todas las clases heredan automáticamente de 'object'
class Humano:

    # Un atributo de clase es compartido por todas las instancias de esta clase
    especie = "H. sapiens"

    # Constructor básico
    def __init__(self, nombre):
        # Asigna el argumento al atributo 'nombre' de la instancia
        self.nombre = nombre

    # Un método de instancia: todos los métodos de instancia reciben 'self' como primer argumento
    def decir(self, msg):
        return f"{self.nombre}: {msg}"

    # Un método de clase se comparte entre todas las instancias
    # y recibe la clase ('cls') como primer argumento
    @classmethod
    def get_especie(cls):
        return cls.especie

    # Un método estático se llama sin referencia a la instancia ni a la clase
    @staticmethod
    def roncar():
        return "*roncar*"


# Instancia una clase
i = Humano(nombre="Ian")
print(i.decir("hi"))     # imprime "Ian: hi"

j = Humano("Joel")
print(j.decir("hello"))  # imprime "Joel: hello"

# Llama a nuestro método de clase
i.get_especie()  # => "H. sapiens"

# Cambia el atributo compartido por toda la clase
Humano.especie = "H. neanderthalensis"
i.get_especie()  # => "H. neanderthalensis"
j.get_especie()  # => "H. neanderthalensis"

# Llama al método estático
Humano.roncar()  # => "*roncar*"
```

### 7.7 Mòduls

Python permet importar mòduls, tant creats per nosaltres com existents en la biblioteca estàndard o instal·lats al sistema. L'eina estàndard per a instal·lar paquets externs és `pip` ([https://pypi.org/project/pip/](https://pypi.org/project/pip/)):

```python
####################################################
## 6. Módulos
####################################################

# Puedes importar módulos
import math
print(math.sqrt(16))  # => 4.0

# Puedes importar funciones específicas desde un módulo
from math import ceil, floor
print(ceil(3.7))   # => 4 (en Python 3 devuelve int)
print(floor(3.7))  # => 3 (en Python 3 devuelve int)

# Puedes importar todas las funciones de un módulo
# Precaución: esto no es recomendable porque contamina el espacio de nombres
from math import *

# Puedes acortar los nombres de los módulos usando alias
import math as m
math.sqrt(16) == m.sqrt(16)  # => True

# Los módulos de Python son simplemente archivos ordinarios '.py'.
# Puedes escribir tus propios módulos e importarlos: el nombre del módulo
# coincide con el nombre del archivo (sin la extensión .py).

# Puedes inspeccionar qué funciones y atributos define un módulo con dir()
dir(math)
```

### 7.8 Avançat: generadors i decoradors

Exemple de creació i ús de **generadors** (*avaluació perezosa* amb `yield`):

```python
# Los generadores te ayudan a escribir código perezoso (lazy)
def duplicar_numeros(iterable):
    for i in iterable:
        yield i + i


# Un generador crea valores sobre la marcha en cada iteración, sin almacenarlos todos en memoria.
# Esto significa que los valores mayores que 15 nunca llegan a procesarse en 'duplicar_numeros'.
# Fíjate que 'range' también es perezoso en memoria (crear una lista de 900 millones ocuparía gigabytes).
_rango = range(1, 900_000_000)

# Duplicará los números hasta encontrar un resultado >= 30
for i in duplicar_numeros(_rango):
    print(i)
    if i >= 30:
        break
```

Exemple d'utilització de **decoradors** en Python:

```python
# Decoradores: en este ejemplo, 'pedir' envuelve a 'decir'.
# 'pedir' llamará a 'decir'. Si 'decir_por_favor' es True, añadirá un mensaje extra.
from functools import wraps


def pedir(funcion_objetivo):
    @wraps(funcion_objetivo)
    def wrapper(*args, **kwargs):
        mensaje, decir_por_favor = funcion_objetivo(*args, **kwargs)
        if decir_por_favor:
            return f"{mensaje} ¡Por favor! Soy pobre :("
        return mensaje
    return wrapper


@pedir
def decir(decir_por_favor=False):
    mensaje = "¿Puedes comprarme una cerveza?"
    return mensaje, decir_por_favor


print(decir())                      # => ¿Puedes comprarme una cerveza?
print(decir(decir_por_favor=True))  # => ¿Puedes comprarme una cerveza? ¡Por favor! Soy pobre :(
```

## 8. BIBLIOGRAFIA

- Learn X in Y Minutes (Python 3): [https://learnxinyminutes.com/docs/es-es/python-es/](https://learnxinyminutes.com/docs/es-es/python-es/)
- Aprende Python con Alf: [https://aprendeconalf.es/docencia/python/manual/](https://aprendeconalf.es/docencia/python/manual/)
- Python para todos (Python 3 — PY4E): [https://es.py4e.com/book](https://es.py4e.com/book) *(edició clàssica original: [http://do1.dr-chuck.com/pythonlearn/ES_es/pythonlearn.pdf](http://do1.dr-chuck.com/pythonlearn/ES_es/pythonlearn.pdf))*

## 9. AUTORS (EN ORDRE ALFABÈTIC)

A continuació oferim en ordre alfabètic el llistat d'autors que han fet aportacions a aquest document:

- Castillo Aliaga, José
- García Barea, Sergi

Gran part del contingut ha sigut obtingut del material amb llicència CC BY-SA disponible en [https://learnxinyminutes.com/docs/es-es/python-es/](https://learnxinyminutes.com/docs/es-es/python-es/).
