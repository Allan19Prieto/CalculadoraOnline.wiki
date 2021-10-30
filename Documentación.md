**Documentación Proyecto 2 Algoritmo y Estructura de Datos I**


**Li Hao Allan Chen Liang-2019049482 / Allan Ruben Prieto Badilla-2021032988**

***

**Descripción del Problema**

Para el presente proyecto, se desarrolla una calculadora en una página web, con una conexión TCP (Servidor - Cliente) , en donde varios usuarios pueden ingresar expresiones matemática utilizando los siguientes operadores: + - * / %, ademas pueden ingresar paréntesis para la jerarquía de operaciones. El usuario podrá ver el resultado y también una tabla en donde aparecen todas las expresiones consultadas con su respectiva fecha. 

Se utiliza el modulo de Java Enterprise para construir el proyecto mediante Maven. En la parte del Servidor-Cliente y la pagina web se decide usar WebSockets y se intentó utilizar glassfish pero no funcionaba con varios SDK entonces preferimos utilizar la versión Tomcat 8.5.72. Al crear y editar la interfaz gráfica de la pagina web se implementan los lenguajes de JavaScript y HTML5.

Para el funcionamiento de la calculadora, primero el cliente envía la expresión al servidor, luego el servidor toma la expresión infija y la convierte en postfija(Notación Polaca Inversa). Se utiliza este tipo de notación, ya que nos facilita al ser una estructura LIFO(Last In First Out) y además es necesaria para la construcción del árbol de expresión binaria. Al convertir la expresión a notación postfija, el servidor crea el árbol de expresión binaria para poder evaluarlo y dar el resultado. Además se agregan la fecha de consulta, la expresión y el resultado en un archivo .csv.

***

**Diagrama de Clases**
![](https://github.com/Allan19Prieto/CalculadoraOnline/blob/master/Imagenes%20documentacion/eadc8481-abf6-42f3-8aeb-be8c91031818.JPG)

***

**Descripción de las estructuras de datos desarrolladas**


* Pila

Se utiliza Pila, porque es una lista ordenada que almacenada datos y es de tipo LIFO. Para pasar de infijo a postfijo con pila primero se inicia la pila vacía, después se verifica si es un operador o un numero, si es un numero entonces lo manda directamente a la salida y si es un operador, se compara la prioridad con el ultimo operador ingresado (Si no hay un operador anterior a ese entonces se apila en la pila). Luego, si recibe un operando entonces lo sigue agregando a la salida, ya que los operandos siempre van directos a la salida, pero si recibe un operador, verifica cual tiene mayor jerarquía con el operador ingresado anteriormente(Por el momento hay 2 operadores). Al tener 3 operador en la pila, se comparan los operadores para ver cual tiene mayor jerarquía, se desapila y se manda al de mayor jerarquía a la salida, luego se compara los 2 operadores restantes y el de mayor jerarquía igualmente se desapila y se manda a la salida(Si tienen la misma jerarquía entonces se desapila el primer operador), el ultimo operador con menor jerarquía se mantiene en la pila(Si tienen la misma jerarquía entonces. Si ya no hay mas elementos que ingresar y solo queda un operador entonces se manda a la salida. 

* Árbol de expresión Binaria

Para la evaluación se decide usar árboles de expresión binarias porque primero el hijo izquierdo(operando), después el hijo derecho(operando) y por ultimo la raíz(operador), esto permitiendo que se pueda evaluar el árbol de manera correcta y siguiendo las jerarquías. Además el árbol es más eficiente a la hora de evaluar una expresión comparándolo con una lista. Para la creación del árbol, primero se convierte la expresión a notación postfija, luego va creando el árbol de izquierda a derecha y de abajo hacia arriba. Esto para tener el orden de las jerarquías y a la hora de evaluarlas también se evalúa de de izquierda a derecha y de abajo hacia arriba, dejando como ultimo el operador(Raíz Padre) con mas jerarquía o el operador que conecta toda la expresión.

***

**Descripción detallada de los algoritmos desarrollados**

* Depurar

Este algoritmo funciona para eliminar, remplazar los espacios en blanco y agregar los paréntesis a la notación infija.

* Infijo a Postfijo

Este algoritmo funciona para ordenar los operadores en la pila y los operandos en la salida, es el que lleva el control del ordenamiento de valores para convertir la expresión a postfijo.

* isOperator

Verifica si es un operador o no, devuelve True si es operador

* inOrder 

Devuelve la expresión en notación infija

* ConstructTree

Algoritmo que crea el árbol, primero se crean los nodos hoja(Operandos) y luego se crea la raíz(Operador)

*toInt 

Verifica si la expresión tiene algún negativo, y si lo tiene, entonces evalúa el numero en positivo y luego agregando el signo al final

*evalTree

Evalúa el árbol de izquierda a derecha y de abajo hacia arriba
***


**Problemas encontrados en forma de bugs de
github**

Tuvimos varios errores al intentar hacer commit en el proyecto, ya que no hacíamos git add cuando creábamos una clase y eso causaba que hubieran conflictos al hacer un pull request. Para solucionar esos errores, eliminamos el Head, los html <> y los errores que venían == para quedarnos con los cambios actuales.

Al instalar glassfish tuvimos problemas, ya que no funcionaba con el SDK 16 y al instalar el SDK8 tampoco nos funcionó, luego al descargar e instalar Tomcat nos dió este error: “Error running 'Tomcat 8.5.72': com.sun.appserv.server.util.Version”  y fue porque el compañero Allan Chen tiene el sistema operativo de Mac y el Tomcat se instala desde la terminal, al crear la carpeta de Tomcat se le asignó el nombre de "Tomcat" y entonces no podía leer la versión, así que se cambió el nombre a "apache-tomcat-9.0.38" para que pudiera leer la versión.

Para la construcción del árbol, tuvimos problemas al leer la expresión ya que solo funcionaba para unidades y no leía decimales, así que se implementaron arrays para solucionar ese problema


***
