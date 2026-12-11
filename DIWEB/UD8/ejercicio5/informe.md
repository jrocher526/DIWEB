# Ejercicio 5. Auditoría y depuración de una hoja de estilos CSS

---

## Tarea 1. Inspección inicial

Tras abrir `index.html` en el navegador y analizar los elementos con las herramientas de desarrollo (`F12`), revisando los paneles **Styles** y **Computed**, se identifican los siguientes cuatro problemas visuales:

1. **Cabecera sin margen interior (`padding`):** El texto de `<header>` aparece pegado a los bordes superior e inferior. En el panel *Styles*, la propiedad `padding: var(espaciado);` aparece tachada con un icono de advertencia por sintaxis no válida.
2. **Tarjetas desalineadas en varias filas:** Las tres tarjetas de `.servicios` no caben en una sola línea (la tercera se desplaza hacia abajo) y presentan alturas distintas según la longitud de su texto.
3. **Color incorrecto en los precios:** El texto de `.precio` se muestra en verde (`green`) en lugar del color corporativo naranja (`#fca311`) definido en la paleta.
4. **Desbordamiento en el formulario:** Los campos `<input>` sobresalen por el margen derecho del contenedor `.contacto` al sumar su `width: 100%` con el `padding` y el borde por defecto.

---

## Tarea 2. Variables personalizadas

* **Revisión en `:root`:** Están declaradas correctamente las variables `--color-principal`, `--color-secundario`, `--color-fondo` y `--espaciado`.
* **Error localizado:** En el selector `header`, la variable se invoca sin los dos guiones iniciales (`padding: var(espaciado);`), por lo que el navegador ignora la regla.
* **Corrección aplicada:** Se corrige la sintaxis a `padding: var(--espaciado);` y se extiende el uso de `var(--espaciado)` y de los colores de `:root` a los contenedores `.servicios`, `.tarjeta` y `.contacto` para mantener una identidad visual uniforme.

---

## Tarea 3. Modelo de cajas

* **Diagnóstico de dimensiones:** En el panel *Computed* se observa que cada `.tarjeta` tiene `width: 30%`, pero al existir una regla duplicada al final del CSS con `box-sizing: content-box;`, el navegador suma `20px` de `padding` izquierdo/derecho (`40px`), `1px` de borde izquierdo/derecho (`2px`) y `10px` de margen lateral (`20px`) a cada tarjeta. La suma total supera el `100%` del contenedor `.servicios`, provocando el salto de línea.
* **Corrección aplicada:**
  * Se elimina la regla duplicada `.tarjeta { box-sizing: content-box; }`.
  * Se establece `* { box-sizing: border-box; }` para que el relleno y los bordes se incluyan dentro del ancho declarado (solucionando también el desbordamiento de los `<input>`).
  * Se aplica `display: flex;` y `gap: var(--espaciado);` en `.servicios` (junto con `width: 33.33%` en `.tarjeta`), logrando que las tres tarjetas quepan alineadas en una sola fila y con la misma altura.

---

## Tarea 4. Cascada y especificidad

* **Reglas que afectan a `.precio`:**
  1. Línea 50: `.precio { color: var(--color-secundario); }`
  2. Línea 85 (final del archivo): `.precio { color: green; }`
* **Análisis de prevalencia:** Ambas reglas utilizan exactamente el mismo selector de clase (`.precio`), por lo que tienen idéntica especificidad (`0, 1, 0`). Según las reglas de la **cascada CSS**, a igualdad de especificidad prevalece la última declaración leída por el navegador (`green`).
* **Corrección aplicada:** Se elimina la regla duplicada `.precio { color: green; }` del final de la hoja de estilos, permitiendo que se aplique `var(--color-secundario)` de forma limpia y sin necesidad de utilizar `!important`.

---

## Tarea 5. Validación

* **Comprobación inicial:** Al introducir el código original en el **W3C CSS Validation Service**, el validador reporta un error de análisis sintáctico en `header` (*Value Error : padding var(espaciado) is not a padding value*).
* **Resultado final:** Tras corregir la llamada a la variable (`var(--espaciado)`) y limpiar las reglas duplicadas, se vuelve a pasar el archivo `estilos.css` por el validador, obteniendo un resultado **sin errores ni advertencias**.

---

## Tarea 6. Entrega

Para completar la entrega de la práctica se adjuntan los siguientes elementos:

1. **`index.html`**: Documento HTML base enlazado a la hoja de estilos.
2. **`estilos.css`**: Hoja de estilos depurada, con el modelo de cajas ajustado, variables corregidas y validada por el W3C.
3. **Captura de pantalla**: Vista final de la página en el navegador mostrando la cabecera con su espaciado correcto, las tres tarjetas alineadas en horizontal, los precios en color corporativo (`#fca311`) y el formulario ajustado a su contenedor.
4. **Informe de auditoría (`auditoria_css.md`)**: Este documento con el desglose de errores detectados y las soluciones aplicadas.