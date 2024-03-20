<!--Titulos-->

<!-- Tarea #3 Ameth Valdespino-->

# Tutorial de Markdown

<!--Saludo-->
¡Hola! Bienvenido al tutorial de Markdown, espero este te sea de ayuda y te permita aprender sobre este generador de texto.

<!--Intro-->
Pero primero que todo, **¿Que es Markdown?**

*Markdown es un lenguaje de marcado ligero, es decir, permite generar documentos a partir de una sintaxis especifica, la cual tiene relación con HTML y XML. Por este mismo motivo, markdown nos permite generar de forma rápida documentos de texto en HTML y XML, además de ser ampliamente utilizado en publicaciones web, blogs, presentaciones de proyectos en editores de código, entre otros*

<!--Basico de Texto-->

Ahora que sabemos que es ***Markdown*** podemos empezar con la sintaxis básica.

## Sintaxis básica

La escritura normal dentro de un texto se hace sin colocar ningún tipo de carácter especial ni función. Este párrafo está escrito de esta manera. De igual manera los saltos de línea o cambios de párrafo se realizan con espacios normales

Para colocar un **título** o Header se utiliza el símbolo "#". El titulo más grande estará definido con un solo "#" y se irá haciendo más pequeño mientras más "#" se agreguen, con un máximo de 6

# Título 1
## Título 2
### Título 3
#### Título 4
##### Título 5
###### Título 6

---

Puedes cambiar el tipo de texto utilizando diferentes signos, los cuales encierran las palabras a las que les queremos cambiar el formato, como por ejemplo: `**negrita**`, generaría; **negrita**

|  Formato | Signo  | Resultado  |
|  :---: |  :---: | :---:  |
|  Itálica | * *  |  *Itálica* |
|  Negrita | ** **  |  **Negrita** |
|  Itálica + negrita | *** ***  |  ***Itálica+ Negrita*** |
|  Código | \` `  |  `Código` |

---
También es posible colocar **comentarios** dentro del documento de Markdown con la siguiente sintaxis:

    <!-- Coloca tu comentario aquí! -->

---
Las **Quotes o citas** se generan colocando un signo de mayor que `<` antes del texto:

    >Mira esta Cita

Lo que genera el siguiente formato:

>Mira esta cita

---

Otra herramienta son los `separadores horizontales`, como los que ves encerrando este parrafo. Estos separadores se generan colocando 3 o más guiones `---`. Es importante mencionar que es necesario dejar un espacio entre el texto y el separador para que no se genere otro formato.

---
Si quieres generar los recuadros de texto, puedes darle `tab` al texto

    En estos recuadros puedes escribir cualquier comando o función sin que genere la acción respectivo.

---
<!--Tablas-->

## Tablas

De forma similar a una tabla de Excel, se pueden generar tablas utilizando 3 signos, los cuales son las barras `|`, guiones `-` y dos puntos `:`

Las barras `|` funcionan como separadores de columnas, mientras que los guiones `-` permiten distinguir los títulos de las columnas de las demás celdas.

    | Column1   | Column2 | Column3 |
    |  ------- |  ------- | -------- |
    |  celda 1 | Celda 2  | Celda 3  |

Este formato generaría la siguiente tabla:

| Column1   | Column2 | Column3 |
|  ------- |  ------- | -------- |
|  celda 1 | Celda 2  | Celda 3  |

 La línea entre las celdas y el titulo de la columna también determina como se orientan los datos de la columna 

| izquierda  | Centrado| Derecha |
|  :------- |  :-------: | --------: |
|  :------- |  :-------: | --------: |
|  Izquierda | centrado  | Derecha  |

<!--Listas-->
## Listas

Esta la opción de realizar listas con los simbolos `*` y `.`

Para realizar una lista sin orden tienes que iniciar cada elemento de la lista con un `*`, de la siguiente manera:

    * item 1
    * item 2
    * item 3

Generando lo siguiente:

* item 1 
* item 2  
* item 3

De forma muy parecida puedes generar listas ordenadas colocando el número del item y un `.`
la siguiente manera:

    1. item 1
    2. item 2
    3. item 3

Generando lo siguiente:

1. item 1 
2. item 2  
3. item 3
<!--Links e Hipervinculos-->

## Links e Hipervinculos
Para asociar un link online a un texto, se utiliza la siguiente sintaxis

`[Aquí se coloca el texto]( Aqui se coloca el link)`

Un ejemplo se ve de esta manera:

[**Github**](https://github.com/)

De igual manera, si se escribe el link directamente como un texto normal, se podrá hacer click sobre el e ir a la página del link.

https://github.com/

## Imagenes

De forma parecida a un link, es posible colocar una imagen online utilizando el mismo formato pero agregando un " ! " al inicio, y el link de la imagen. 

    ![Aquí se coloca el texto]( Aquí se coloca el link)

![Github_logo](https://i.pinimg.com/736x/b5/1b/78/b51b78ecc9e5711274931774e433b5e6.jpg)

Es posible colocar un link más una imagen. Es necesario colocar Corchetes y paréntesis de la siguiente manera:

    [![Aquí se coloca el texto](link de la imagen)](link de la página)

[![logo+link](https://1000logos.net/wp-content/uploads/2021/05/GitHub-logo.png)](https://github.com/)

## Sección expandible

En caso de que quieras agregar una sección expandible en tu documento de Markdown, puedes utilizar la función details de esta manera:

    <details>
    <summary> Nombre de pestaña </summary>

    *En esta sección puedes escribir lo que quieres dentro de la pestaña*

    </details>

Un ejemplo de esto es lo siguiente:

<details>
<summary> Pestaña de nota </summary>

**Mira esta notita**

</details>

---

También puedes mantener la nota abierta de forma automática colocando un **open** despues del **details**

    <details open>
    <summary> Nombre de la pestaña </summary>

    En esta sección puedes escribir lo que quieres dentro de la pestaña

    </details>

Un ejemplo de esto es lo siguiente:

<details open>
<summary> Pestaña abierta </summary>

**Puedes cerrar esta pestaña si quieres!**
</details>


## Datos utiles

Existen mas funciones y opciones al momento de escribir en markdowm, aqui te dejo algunos links para que puedas apoyarte.


[Tutorial de Markdown](https://github.com/luong-komorebi/Markdown-Tutorial/blob/master/Translation:Spanish.md)

[Mas funciones y detalles en las tablas](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables)

[Funciones adicionales en general](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github)


---

Con este tutorial puedes aprender lo básico de Markdown para tus proyectos y comentarios. Suerte!!

