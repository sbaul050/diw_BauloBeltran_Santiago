# Guía de estilos – Nuevo Horizonte

**Proyecto:** Página web de un partido político ficticio  
**Versión:** 1.0  
**Tecnologías:** HTML5 y CSS3  
**Enfoque de diseño:** Mobile First

---

## 1. Identidad visual

Nuevo Horizonte utiliza una identidad visual moderna, sencilla y cercana. El diseño pretende transmitir:

- Participación ciudadana.
- Unión y compromiso.
- Igualdad de oportunidades.
- Sostenibilidad.
- Transparencia y confianza.

La imagen gráfica combina tonos verdes, asociados a la naturaleza y la confianza, con detalles naranjas que aportan energía y dinamismo.

## 2. Paleta de colores

| Variables                | Color                    | Código hexadecimal           | Aplicación                                                                        |
| ------------------------ | ------------------------ | ---------------------------- | --------------------------------------------------------------------------------- |
| --color-principal        | Verde principal          | `#254C3B`                    | Títulos del main                                                                  |
| --color-oscuro           | Verde oscuro             | `#203B30`                    | Pie de página                                                                     |
| --color-secundario       | Naranja                  | `#D39B43`                    | Botones y elementos destacados                                                    |
| --color-secundario-hover | Naranja oscuro           | `#B77C28`                    | Estado hover icono de las card                                                    |
| --color-destacado        | Amarillo claro           | `#F0C477`                    | Etiquetas. Estado hover enlaces del pie y icono del pie                           |
| --color-texto            | Gris oscuro              | `#263238`                    | Texto general                                                                     |
| --color-fondo            | Gris claro               | `#F1F4F1`                    | Fondos de secciones impares del main                                              |
| --color-contraste        | Blanco                   | `#FFFFFF`                    | Fondos y textos sobre oscuro. fondo cards, texto pie, texto portada. Fondo página |
| -                        | Blanco con transparencia | `rgba(255, 255, 255, 0.644)` | Fondo de la cabecera                                                              |

## 3. Tipografía

Se utiliza Arial como tipografía principal por su buena legibilidad y disponibilidad en diferentes sistemas operativos.

```css
body {
  font-family: Arial, Helvetica, sans-serif;
}
```

### Jerarquía tipográfica

| Elemento                   |   Móvil | Escritorio |
| -------------------------- | ------: | ---------: |
| Título principal (h1)      | 2.5 rem |  3–4.5 rem |
| Títulos de sección (h2)    | 1.7 rem |      2 rem |
| Títulos de propuestas (h3) | 1.3 rem |    1.3 rem |
| Texto general              |   1 rem |    1.1 rem |
| Texto de portada           |   1 rem |    1.2 rem |
| Navegación                 | 0.9 rem |      1 rem |

Los títulos principales utilizan un grosor destacado y un interlineado reducido para mejorar su impacto visual.

## 4. Distribución y dimensiones

La página utiliza un contenedor común para mantener alineados los contenidos.

### Dimensiones principales

| Elemento                               | Dimensión              |
| -------------------------------------- | ---------------------- |
| Ancho del contenedor                   | 90%                    |
| Ancho máximo del contenedor            | 1200 px                |
| Ancho del logotipo                     | 190 px aproximadamente |
| Ancho máximo del contenido de portada  | 700 px                 |
| Ancho máximo de portada_texto          | 600px                  |
| Altura mínima de portada en móvil      | 500 px                 |
| Altura mínima de portada en escritorio | 650 px                 |

La imagen del logotipo debe conservar sus proporciones originales.

La fotografía de portada debe ocupar toda la superficie de la sección, manteniendo su proporción y adaptándose al espacio disponible.

## 5. Componentes principales

### 5.1. Cabecera

La cabecera tiene fondo blanco y contiene el logotipo y el menú de navegación.

- La cabecera tiene fondo blanco y contiene el logotipo y el menú de navegación.
- Logotipo gráfico de Nuevo Horizonte.
- El logotipo utiliza los colores corporativos verde y amarillo.
- Menú con enlaces en gris oscuro.
- Distribución vertical en móviles.
- Distribución horizontal en escritorio.
- Navegación mediante enlaces a las diferentes secciones de la página.
- Color de fondo: `rgba(255, 255, 255, 0.644)`
- Posicionado fijo con stiky.
  - El posicionamiento sticky se suele utilizar cuando queremos que un elemento se posicione en un lugar específico de forma fija.
  - La diferencia entre stiky y fixed cuando `top:0;` está en que fixed no ocupa espacio (si queremos que no se posicione encima del elemento que viene a continuación, tenemos que poner un margin) y stiky si.
  - En stiky el elemento funciona como estático hasta que llega a la posición indicada, en este caso como decimos `top: 0;`, desde el principio.

```css
.cabecera {
  position: sticky;
  top: 0;
}
```

#### 5.1.1 Menú

- Menú con enlaces `color-texto`. Fuente 1.2rem.
- Efecto hover línea `--color-secundario` que aparece con los bordes redondeados. Vamos a realizar este borde añadiendo un div debajo del a, dentro del li.
- Transición: `0.3s` curva `ease-in-out`.
- Distribución vertical en móviles.
- Distribución horizontal en escritorio.
- Al pasar sobre la opción del menú aparece una línea de izquierda a derecha de color naranja.

### 5.2. Portada

Es el elemento visual más importante de la página.

Características:

- Imagen incorporada mediante CSS con `background-img`.
- Vamos a convinar el empleo de un degradado con la imagen, consiguiendo un efecto en el que se oscurece la imagen en el fondo. Para conseguir este efecto vamos a convinar dos cosas: linear-gradient con transparencia y la imagen:
  - `linear-gradient(180deg, transparent, var(--color-oscuro))` con esto estamos definiendo un degradado que va desde arriba a abajo (180deg o top bottom) donde el color de partida (del 0%) es transparente y termina abajo (180deg) con el color de la variable `--color-oscuro`.
  - Posteriormente empleamos la imagen de forma que se verá la imagen totalmente desde el principio hasta que empiece a verse el color de abajo `--color-oscuro`
- Texto blanco superpuesto a la fotografía.
- Etiqueta destacada en amarillo.
- Botón naranja para acceder al proyecto.

La imagen se incorpora mediante:

```css
.portada {
  background-image:
    linear-gradient(180deg, transparent, var(--color-oscuro)),
    url("../img/portada.png");

  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
```

Puedes definir una variable con todo el linear-grafient a nivel de root.

### 5.3. Botones

Los botones utilizan la clase .btn y presentan un fondo naranja con texto blanco.
Los botones utilizan el color naranja como fondo y texto blanco.

Características:

- Fondo naranja.
- Texto blanco y en negrita.
- Borde redondeado de 4px.
- Texto en mayúsculas.

Efectos hover:

- Borde exterior de 4px de color --color-secundario con una separación de 5px.

### 5.4. Sección de propuestas

Las propuestas se presentan en tarjetas blancas sobre un fondo verde muy claro.

- Tres tarjetas en escritorio.
- Una tarjeta por fila en móviles.
- Bordes redondeados.
- Títulos en verde principal.
- Separación entre tarjetas mediante Grid.
- Iconos de Font Awesome relacionados con cada propuesta.

Las tarjetas utilizan la clase .cards\_\_card y se agrupan dentro de una lista con la clase .cards.

### 5.5. Pie de página

El pie utiliza verde oscuro como fondo y texto blanco.

Se organiza en tres zonas:

- Zona izquierda: nombre del partido y eslogan.
- Zona central: enlaces de navegación.
- Zona derecha: iconos de redes sociales e información de derechos de autor.

Incluye los enlaces a Facebook, Instagram, X, YouTube, Telegram y WhatsApp, representados mediante iconos de Font Awesome.

Efectos hover:

- Los enlaces de navegación cambian su color a amarillo claro.
- Los iconos de las redes sociales deben presentar un cambio visual al pasar el ratón por encima, manteniendo la coherencia con los colores corporativos.

## 6. Diseño adaptable: Mobile First

El desarrollo comienza con los estilos para móviles y posteriormente se adapta a pantallas mayores.

### Puntos de ruptura

| Dispositivo       | Ancho         |
| ----------------- | ------------- |
| Móviles           | Hasta 767 px  |
| Escritorio grande | Desde 1200 px |

## 7. Accesibilidad

El diseño debe respetar los principios básicos de accesibilidad:

- Utilizar HTML5 semántico.
- Mantener una jerarquía correcta de encabezados.
- Incluir etiquetas descriptivas en los enlaces.
- Utilizar textos con contraste suficiente respecto al fondo.
- Permitir la navegación mediante teclado.
- Mantener indicadores visibles de foco.
- No utilizar únicamente el color para transmitir información.
- Utilizar imágenes de fondo solamente cuando tengan una finalidad decorativa.

Ejemplo de indicador de foco:

```css
a:focus-visible {
  outline: 3px solid var(--color-secundario);
  outline-offset: 4px;
}
```

## 8. Organización de archivos

```text
nuevo-horizonte/
│
├── index.html
│
├── css/
│   └── estilos.css
│
└── img/
    ├── logo.png
    └── portada.jpg
```

## 9. Criterios generales de diseño

Para mantener la coherencia visual de la página se deben respetar las siguientes reglas:

1. Utilizar siempre la paleta de colores definida.
2. Mantener Arial como tipografía principal.
3. Aplicar el diseño Mobile First.
4. Utilizar el verde para títulos y elementos institucionales.
5. Reservar el naranja para botones y elementos destacados.
6. Mantener una separación visual adecuada entre secciones.
7. Utilizar fotografías de buena calidad.
8. Mantener la coherencia entre cabecera, contenido y pie de página.

---

**Fin de la guía de estilos – Nuevo Horizonte**

_Documento de referencia para el desarrollo y mantenimiento del proyecto web._
