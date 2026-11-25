# Parte A

## A1

### 1
``` css
--paso-0: clamp(1rem, 0.9583rem + 0.185vw, 1.125rem);
```

El tamaño mínimo y máximo de este fragmento de código viene determinado por el tamaño en de la fuente de la página, la razón por la que es obligatorio usar rem con clamp es para que el tamaño de la fuente varie segun la fuente base de la página, es decir que variara si esta cambiase

### 2

```css
color: var(--color-acento)
```

Esta línea de código se utiliza para establecer el color de texto en base a una variable que ya hemos establecido, en este caso --color-acento

## A2

Yo utilizaría Figma, ya que te permite hacer un prototipo de forma relativamente sencilla de como quedarian las diversas páginas de la web y como se relacionan entre ellas, sin embargo esto es solo visual por lo que habría que hacer la parte de dinamismo/movimiento entre páginas (JavaScript)

## A3

### 1

``` css
--color-acento: light-dark(#206f3d, #75d799);
```

Empieza en los archivos abstractos como _tokens.scss y despues se llama a _index.scss, despues a estilos.css y por ultimo al html donde se encuentra el componente que lo utiliza

### 2

Con import abria que poner y cargar cada uno de los modulos que queremos importa, mientras que si se agrupan con use o forward solo los carga una vez

### 3

Falso, el scss es procesado y convertido en un css adecuado para el navegador

## A4

### 1

Te debería llevar el menú principal, ya que es una página en la que el usuario va a interactuar y conviene tenerla junto al resto de enlaces de interes

### 2

Tras enviar una incidencia el usuario vuelve al menú principal

### 3

Menú Principal -> Incidencias · Formulario

### 4

Si debe ir en el menú principal ya que es una parte en la que el usuario interactua y es de interes para los usuarios

# Parte B

## B1, B2 y B4

![Incidencias](Incidencias.png)

## B3

![Privacidad](PrivacidadCoherente.png)

## B5

``` scss
input,
select,
textarea {
  font: inherit;
}
```

## B6

![ConfirmaIncidencias](ConfirmaIncidencias.png)
![ConfirmaPrivacidad](ConfirmaPrivacidad.png)

# Parte C

## C1

## C2

## C3

