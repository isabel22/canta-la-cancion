# 🎵 ¡Canta la Canción!

Un juego de palabras y canciones en español para disfrutar con amigos y familiares. El objetivo es cantar una canción que contenga la palabra generada aleatoriamente y que pertenezca a una de las categorías seleccionadas.

## Características

- **473 palabras únicas**.
- Selección de una o varias categorías musicales.
- Generación aleatoria sin repetir palabras durante una misma ronda.
- Indicador de las categorías asociadas a cada palabra.
- Contador de palabras jugadas y opción para reiniciar.
- Diseño adaptable a computadoras, tablets y teléfonos.
- Funciona sin conexión a Internet, en navegadores que permiten ejecutar JavaScript desde archivos locales.

## Categorías

- Años 60 (1960–1969)
- Años 70 (1970–1979)
- Años 80 (1980–1989)
- Años 90 (1990–1999)
- Años 2000 (2000–2009)
- Años 2010 (2010–2019)
- Años 2020 (2020–2029)
- Cancioneros infantiles

Pueden combinarse libremente varias categorías. Las palabras compartidas entre categorías solo aparecen una vez en cada ronda.

## Cómo jugar

1. Selecciona una o varias categorías.
2. Presiona **Generar palabra**.
3. Encuentra y canta una canción en español que contenga la palabra mostrada y corresponda a una de las categorías indicadas.
4. Presiona **Siguiente palabra** para continuar.
5. Utiliza **Reiniciar juego** para comenzar una nueva ronda.

### Reglas sugeridas

- Cada participante tiene 15 segundos para encontrar una canción.
- La primera persona que cante una canción válida gana un punto.
- No se puede repetir una canción que ya se haya utilizado durante la partida.
- Gana quien consiga más puntos al finalizar el juego.

El tiempo y los puntos se controlan manualmente.

## Instalación y ejecución

No requiere instalar dependencias, compilar código ni ejecutar un servidor.

1. Descarga o clona este repositorio.
2. Abre el archivo [`index.html`](./index.html) con tu navegador.

También puedes publicarlo en cualquier servicio de alojamiento de sitios estáticos.

## Tecnologías

- HTML5
- CSS3
- JavaScript (Vanilla JS)

Todo el código fuente y los datos del juego se encuentran en un único archivo HTML. No utiliza frameworks, bibliotecas externas, APIs ni bases de datos.

## Personalización

Dentro del archivo HTML, en la sección `<script>`, puedes modificar las siguientes variables:

- `common`: palabras compartidas por las categorías de décadas.
- `groups`: vocabulario específico de cada categoría, incluido el cancionero infantil (`kids`).
- `names`: nombres de las categorías que se muestran en pantalla.

El vocabulario es una selección orientativa de palabras habituales en canciones en español. No procede de un catálogo musical verificado y el juego no comprueba automáticamente las canciones ni sus fechas de publicación.
