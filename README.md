# Bingo de profes

Frases comunes para estas cenas y cómo rebatirlas.

Un cartón de bingo interactivo con las frases que más se repiten sobre la huelga educativa en Madrid. Al tocar una casilla se abre la respuesta y, al cerrarla, la casilla queda marcada en rojo.

CNT · Sección Sindical Educación Pública CAM

## Cómo usarlo

Descarga `index.html` y ábrelo en el navegador, en el móvil o en el ordenador. No hay que instalar nada y funciona sin conexión.

También puede acceder desde [https://cnt-edu-cam.github.io/bingohuelga/](https://cnt-edu-cam.github.io/bingohuelga/)

- **Marcar:** toca una casilla, lee la respuesta y cierra la ventana.
- **Guardado automático:** las casillas marcadas se guardan solo en tu navegador (`localStorage`). La página no envía datos a ningún sitio.
- **Reiniciar:** el botón del pie deja el cartón a cero.

## Añadir respuestas

De momento tienen respuesta 6 de las 16 frases. Las demás muestran «Todavía no hay respuesta para esta frase».

Cuando haya que añadirr una, busca la frase en la lista `CASILLAS` de `index.html` y ponle un campo `respuesta` con el texto en HTML:

```js
{
  frase: "La huelga no sirve para nada",
  respuesta: `<p>Aquí va la respuesta.</p>`
},
```

¡No cambiar el orden de las casillas!: las marcas guardadas dependen de su posición.
