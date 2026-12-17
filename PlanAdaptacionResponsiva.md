# Plan de adaptación responsiva

## Objetivo

Adaptar gradualmente [clinica-dolor-jalisco.html](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html) para:

- Celulares verticales.
- Celulares plegables cerrados y abiertos.
- Tabletas verticales y horizontales.
- Laptops.
- Computadoras de escritorio.

La adaptación debe aprovechar el ancho disponible de cada pantalla y conservar el *look-and-feel* existente:

- Colores azul acero, blanco, gris claro y dorado.
- Tipografías `Newsreader` y `Figtree`.
- Botones, bordes, tarjetas y espacios actuales.
- El carrusel horizontal de padecimientos en pantallas estrechas.
- La cuadrícula de padecimientos en pantallas suficientemente amplias.
- Las proporciones originales de las fotografías, sin estirarlas.
- El desplazamiento vertical normal en pantallas bajas.

El celular vertical normal es la referencia visual que debe conservarse.

## Filosofía general

La adaptación debe basarse en cinco decisiones:

1. **Aprovechar el ancho disponible.**
   - Una columna en móvil.
   - Dos columnas en tableta.
   - Tres columnas cuando exista suficiente espacio.
   - En tabletas, laptops y escritorio, evitar grandes márgenes exteriores que desperdicien ancho.
   - Usar el ancho adicional para distribuir las secciones y tarjetas, no para estirar indiscriminadamente cada imagen o línea de texto.

2. **La altura decide cuánto pueden crecer las imágenes.**
   - Una ventana baja no debe obligar a comprimir texto o botones.
   - Limitar la altura de las imágenes y otras áreas visuales; el contenido de texto puede continuar con desplazamiento vertical.

3. **Conservar las proporciones de las fotografías.**
   - No estirar ni deformar las imágenes al cambiar su tamaño.
   - El CSS actual usa `object-fit: cover`, que conserva la proporción pero puede recortar la fotografía.
   - Revisar cada recorte; cuando sea necesario mostrar la imagen completa, elegir una presentación que no la recorte, aceptando espacio libre dentro del contenedor si hiciera falta.

4. **Las imágenes se controlan por sección.**
   - Los retratos necesitan límites distintos a los padecimientos.
   - Los tratamientos necesitan límites distintos a la galería.
   - Una regla global sobre todos los `.slot` sería demasiado rígida.

5. **Cada cambio se prueba de forma aislada.**
   - Se modifica una sección.
   - Se revisa en varios tamaños.
   - Se corrige antes de continuar.
   - Se conserva una copia de respaldo antes de editar.

El objetivo no es que toda la página quepa en una sola pantalla. El desplazamiento vertical es correcto y necesario.

## Estado actual confirmado y conocido

### Confirmado por la inspección actual

- El archivo contiene un contenedor `.app` con máximo inicial de 480 px en [clinica-dolor-jalisco.html:82](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:82).
- Desde 540 px, `.app` puede crecer hasta 768 px en [clinica-dolor-jalisco.html:316](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:316).
- Desde 760 px, `.rail` se convierte en cuadrícula en [clinica-dolor-jalisco.html:322](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:322).
- Desde 760 px se oculta el mensaje «Desliza para ver más» en [clinica-dolor-jalisco.html:336](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:336).
- Las imágenes de padecimientos tienen una altura limitada desde 760 px en [clinica-dolor-jalisco.html:340](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:340).
- En ventanas de hasta 700 px de alto, esas imágenes se reducen a 110–160 px en [clinica-dolor-jalisco.html:346](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:346).
- Los `.slot` usan `aspect-ratio` y `object-fit: cover` en [clinica-dolor-jalisco.html:128](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:128) y [clinica-dolor-jalisco.html:129](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:129).
- Las imágenes actualmente pueden crecer hasta ocupar todo el ancho disponible.
- La galería ya usa una cuadrícula de dos columnas en [clinica-dolor-jalisco.html:226](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:226).
- El carrusel horizontal de padecimientos sigue funcionando en pantallas estrechas.

### Conocido por pruebas anteriores

- El usuario probó la página en celular normal, celular plegable, tableta y laptop.
- El carrusel volvió a funcionar después de restaurar el selector `.rail`.
- Las fotografías se consideran demasiado grandes en casi todos los tamaños, excepto el celular vertical.
- No se han ejecutado pruebas automatizadas, lint ni compilación.
- No existe una revisión visual reciente de todas las categorías de imágenes.

### Riesgos conocidos

- Aplicar una altura fija a todos los `.slot` puede recortar demasiado las fotografías.
- Aprovechar el ancho completo sin limitar por sección las imágenes puede hacer que estas dominen la pantalla.
- Transformar el carrusel demasiado pronto puede producir tarjetas estrechas o texto ilegible.
- Usar únicamente el ancho físico del dispositivo puede producir resultados inconsistentes en plegables.
- Las reglas existentes de `.rail` no deben borrarse al agregar nuevas reglas.
- La barra fija y el botón flotante pueden ocultar contenido si el espacio inferior no se considera.

## Contenedor y reglas responsive actuales

### Contenedor principal

La regla base de `.app` está en [clinica-dolor-jalisco.html:82](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:82):

- Máximo de 480 px.
- Margen horizontal automático.
- Fondo blanco.
- Altura mínima de una pantalla.
- Recorte horizontal con `overflow-x: clip`.

La regla interior `.in` está en [clinica-dolor-jalisco.html:83](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:83) y conserva márgenes laterales seguros.

### Criterio propuesto para tabletas y pantallas grandes

El comportamiento descrito arriba es el **estado actual**, no el resultado deseado. La adaptación propuesta debe aprovechar el ancho de la ventana en tabletas, laptops y computadoras, evitando que `.app` quede como una columna angosta centrada con grandes franjas vacías a los lados.

El ancho disponible se usaría para distribuir el contenido en columnas. Esto no significa que cada texto o fotografía deba estirarse a todo lo ancho: se pueden limitar las medidas internas de lectura y el tamaño de las imágenes, manteniendo el fondo y las secciones alineados con el ancho de pantalla.

Para hacerlo, la propuesta debe reemplazar explícitamente el límite de `.app` de 768 px que se aplica desde 540 px ([clinica-dolor-jalisco.html:316](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:316)) por un contenedor que use el ancho disponible. El límite base de 480 px ([clinica-dolor-jalisco.html:82](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:82)) puede seguir limitando la página cuando la ventana es móvil; en pantallas mayores el contenedor debe crecer con la ventana, no quedarse en 768 px.

También se deben revisar los límites independientes de 480 px de los elementos flotantes:

- Barra fija `.bar`: [clinica-dolor-jalisco.html:269](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:269).
- Contenedor del botón `.botwrap`: [clinica-dolor-jalisco.html:277](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:277).
- Panel `.botpanel`: [clinica-dolor-jalisco.html:280](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:280).

En tabletas, laptops y escritorio, esos elementos no deben quedar accidentalmente restringidos al ancho de móvil. Se adaptarán al ancho disponible y a las áreas seguras; su distribución debe seguir siendo cómoda y no cubrir el contenido. El fondo y las bandas pueden ocupar el ancho de pantalla, mientras los textos, tarjetas y fotografías se organizan por sección.

Esta es una decisión propuesta para el trabajo futuro; **no se han modificado esas reglas en el HTML**.

### Media queries actuales

| Condición | Línea | Comportamiento actual |
|---|---:|---|
| `prefers-reduced-motion: reduce` | [300](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:300) | Desactiva desplazamiento suave y algunas animaciones. |
| `min-width: 540px` | [316](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:316) | Amplía `.app` hasta 768 px. |
| `min-width: 760px` | [322](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:322) | Convierte `.rail` en cuadrícula. |
| `min-width: 760px` | [340](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:340) | Limita las imágenes de padecimientos con altura adaptable. |
| `min-width: 760px` y `max-height: 700px` | [346](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:346) | Reduce aún más las imágenes de padecimientos. |

### Interpretación

La adaptación actual trata principalmente el ancho del contenedor y el carrusel de padecimientos. Además, el máximo de 768 px puede dejar márgenes cuando la ventana es más ancha. La propuesta deberá usar mejor el ancho restante y controlar las dimensiones de cada sección y fotografía por separado, considerando tanto ancho como altura.

## Secciones HTML y estilos CSS relevantes

### Encabezado

- HTML: [clinica-dolor-jalisco.html:359](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:359).
- CSS: [clinica-dolor-jalisco.html:109](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:109).
- Es fijo mediante `position: sticky`.
- Mantiene el menú desplegable en una columna.
- Usa áreas seguras para dispositivos con bordes y cámaras.

### Inicio o hero

- HTML: [clinica-dolor-jalisco.html:383](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:383).
- CSS: [clinica-dolor-jalisco.html:149](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:149).
- Contiene logotipo, título, descripción, botones, retrato, distintivos y escala del dolor.
- El retrato principal está en [clinica-dolor-jalisco.html:394](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:394).

### Llamado a la acción

- HTML: [clinica-dolor-jalisco.html:408](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:408).
- CSS: [clinica-dolor-jalisco.html:169](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:169).
- Es una banda de contraste con contenido centrado.

### Doctor

- HTML: [clinica-dolor-jalisco.html:414](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:414).
- CSS: [clinica-dolor-jalisco.html:176](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:176).
- La foto está en [clinica-dolor-jalisco.html:420](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:420).
- El contenido usa `.about` y una lista `.ledger`.

### Padecimientos

- HTML: [clinica-dolor-jalisco.html:435](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:435).
- CSS: [clinica-dolor-jalisco.html:185](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:185).
- `.rail` usa carrusel horizontal en pantallas estrechas.
- `.card` ocupa 78% del ancho disponible.
- Desde 760 px cambia a cuadrícula.

### Tratamientos

- HTML: [clinica-dolor-jalisco.html:481](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:481).
- CSS: [clinica-dolor-jalisco.html:193](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:193).
- Cada tratamiento es un artículo `.treat`.
- Contiene una imagen, título, descripción, pasos y notas.

### Primera consulta

- HTML: [clinica-dolor-jalisco.html:514](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:514).
- Imagen: [clinica-dolor-jalisco.html:521](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:521).
- Formulario: [clinica-dolor-jalisco.html:522](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:522).
- CSS del formulario: [clinica-dolor-jalisco.html:206](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:206).

### Opiniones

- HTML: [clinica-dolor-jalisco.html:542](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:542).
- Está oculta inicialmente.
- Se muestra si existe contenido en `CONFIG.opiniones`.
- Usa el mismo carrusel `.rail` cuando se activa.

### Galería

- HTML: [clinica-dolor-jalisco.html:547](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:547).
- CSS: [clinica-dolor-jalisco.html:226](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:226).
- Usa dos columnas.
- La primera imagen ocupa ambas columnas.

### Ubicaciones

- HTML: [clinica-dolor-jalisco.html:562](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:562).
- CSS: [clinica-dolor-jalisco.html:231](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:231).
- Contiene dos hospitales en bloques independientes.

### Preguntas frecuentes

- HTML: [clinica-dolor-jalisco.html:582](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:582).
- CSS: [clinica-dolor-jalisco.html:236](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:236).
- Usa elementos `<details>` y `<summary>`.

### Pie de página

- HTML: [clinica-dolor-jalisco.html:594](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:594).
- CSS: [clinica-dolor-jalisco.html:247](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:247).
- Conserva espacio inferior para la barra fija.

### Elementos flotantes

- Barra fija: [clinica-dolor-jalisco.html:612](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:612).
- CSS y máximo actual de 480 px: [clinica-dolor-jalisco.html:269](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:269).
- Botón Preguntas: [clinica-dolor-jalisco.html:618](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:618).
- Panel del asistente: [clinica-dolor-jalisco.html:620](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:620).
- CSS de `.botwrap` y `.botpanel`, ambos con máximo actual de 480 px: [clinica-dolor-jalisco.html:277](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:277) y [clinica-dolor-jalisco.html:280](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:280).
- En la propuesta se revisarán estos topes para pantallas grandes, incluyendo el ancho de la barra y el panel, sus posiciones y el espacio que reservan; no deben conservar accidentalmente dimensiones de móvil.

## Imágenes existentes

| Categoría | Ubicación | Proporción actual |
|---|---:|---|
| Retrato principal | [394](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:394) | 4/5 |
| Foto del doctor | [420](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:420) | 4/5 |
| Lumbar y ciática | [446](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:446) | 4/3 |
| Dolor neuropático | [452](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:452) | 4/3 |
| Espalda fallida | [458](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:458) | 4/3 |
| Cuello y cefalea | [464](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:464) | 4/3 |
| Rodilla y articulaciones | [470](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:470) | 4/3 |
| Estimulación medular | [489](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:489) | 16/10 |
| Radiofrecuencia | [502](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:502) | 16/10 |
| Bloqueos guiados | [508](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:508) | 16/10 |
| Consultorio | [521](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:521) | 16/10 |
| Galería 1 | [553](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:553) | 16/9 |
| Galería 2–5 | [554–557](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:554) | 1/1 |
| Hospital San Javier | [569](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:569) | 16/10 |
| Hospital Valle Real | [575](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:575) | 16/10 |

## Control de imágenes por sección

### Retratos

- Mantener proporción 4/5.
- Limitar el ancho del contenedor en pantallas grandes.
- Limitar la altura en ventanas bajas.
- Evitar que el retrato principal compita con el texto.
- No aplicar la misma altura de las tarjetas de padecimientos.

### Padecimientos

- Mantener proporción 4/3.
- Carrusel en pantallas estrechas.
- Cuadrícula desde aproximadamente 760 px.
- Limitar altura de las imágenes, no la altura del texto.
- En ventanas bajas, reducir solamente el área visual.

### Tratamientos

- Mantener proporción 16/10.
- Conservar una columna en móvil.
- Usar dos columnas en tableta si el contenido sigue legible.
- Usar tres columnas en laptop cuando exista suficiente ancho.
- Limitar la altura de cada imagen sin comprimir el texto.

### Consultorio

- Mantener proporción 16/10.
- Mostrar arriba del formulario en móvil.
- Mostrar junto al formulario en tableta y laptop.
- Limitar la altura para que el formulario siga visible.

### Galería

- Mantener 16/9 para la imagen principal.
- Mantener 1/1 para las imágenes secundarias.
- Conservar dos columnas en móvil.
- Considerar tres columnas solo si las imágenes siguen siendo legibles.
- No aumentar desproporcionadamente la primera fotografía.

### Ubicaciones

- Mantener proporción 16/10.
- Una ubicación por fila en móvil.
- Dos ubicaciones lado a lado en pantallas amplias.
- Limitar el ancho y la altura de cada fotografía.

## Diagrama del orden actual de la página

```text
┌──────────────────────────────────────────┐
│ Encabezado: marca + menú                 │
├──────────────────────────────────────────┤
│ Inicio / hero                            │
│ Logo + título + botones + retrato        │
│ Distintivos + escala del dolor           │
├──────────────────────────────────────────┤
│ Llamado a la acción                      │
├──────────────────────────────────────────┤
│ Conoce al doctor                         │
│ Foto + biografía + credenciales          │
├──────────────────────────────────────────┤
│ Padecimientos                            │
│ Carrusel móvil / cuadrícula amplia       │
├──────────────────────────────────────────┤
│ Tratamientos                             │
│ Tratamiento 1 / 2 / 3                    │
├──────────────────────────────────────────┤
│ Primera consulta                         │
│ Consultorio + formulario                 │
├──────────────────────────────────────────┤
│ Opiniones                                │
│ Oculta si no existen opiniones reales    │
├──────────────────────────────────────────┤
│ Galería                                  │
├──────────────────────────────────────────┤
│ Ubicaciones                              │
│ Hospital San Javier / Valle Real         │
├──────────────────────────────────────────┤
│ Preguntas frecuentes                     │
├──────────────────────────────────────────┤
│ Pie de página                            │
└──────────────────────────────────────────┘

Elementos externos al flujo:
[Barra fija de contacto]
[Botón Preguntas]
[Panel del asistente]
```

**Explicación:** el contenido principal sigue una secuencia vertical. Esta secuencia debe conservarse en todos los tamaños. El ancho solamente cambia cómo se distribuyen algunos bloques internos. La barra fija y el asistente permanecen fuera del flujo normal y deben evitar cubrir controles importantes.

## Diagrama conceptual por tamaño de pantalla

### Celular vertical normal

```text
┌──────────────────────┐
│ Marca          Menú  │
├──────────────────────┤
│ Logo                 │
│ Título               │
│ Descripción          │
│ [ WhatsApp ]         │
│ [ Tratamientos ]     │
│ Retrato 4/5          │
│ Distintivos          │
├──────────────────────┤
│ Llamado a la acción  │
├──────────────────────┤
│ Foto del doctor      │
│ Biografía            │
│ Credenciales         │
├──────────────────────┤
│ Padecimiento →       │
│ Carrusel horizontal  │
├──────────────────────┤
│ Tratamiento 1        │
│ Tratamiento 2        │
│ Tratamiento 3        │
├──────────────────────┤
│ Consultorio          │
│ Formulario           │
├──────────────────────┤
│ Galería 2 columnas   │
├──────────────────────┤
│ Ubicación 1          │
│ Ubicación 2          │
├──────────────────────┤
│ Preguntas frecuentes │
├──────────────────────┤
│ Pie de página        │
└──────────────────────┘
 [WhatsApp] [Preguntas]
```

**Explicación:** es la referencia visual. Debe conservarse una sola columna, el carrusel horizontal y las proporciones actuales. La altura puede aumentar mediante desplazamiento vertical.

### Celular plegable cerrado

```text
┌──────────────────────┐
│ Marca          Menú  │
├──────────────────────┤
│ Contenido en 1 col.  │
│ Retrato moderado     │
│ Carrusel →           │
│ Tarjetas apiladas    │
│ Galería 2 columnas   │
└──────────────────────┘
```

**Explicación:** se comporta como un celular vertical. La adaptación debe basarse en el ancho CSS disponible, no en la resolución física mostrada por el dispositivo.

### Celular plegable abierto

```text
┌──────────────────────────────────┐
│ Marca                    Menú    │
├──────────────────────────────────┤
│ Texto principal │ Retrato 4/5    │
├──────────────────────────────────┤
│ Llamado a la acción              │
├──────────────────────────────────┤
│ Foto doctor │ Biografía          │
│             │ Credenciales       │
├──────────────────────────────────┤
│ Padecimiento 1 │ Padecimiento 2  │
│ Padecimiento 3 │ Padecimiento 4  │
├──────────────────────────────────┤
│ Tratamiento 1 │ Tratamiento 2    │
│ Tratamiento 3                    │
├──────────────────────────────────┤
│ Consultorio │ Formulario         │
├──────────────────────────────────┤
│ Galería en cuadrícula            │
├──────────────────────────────────┤
│ Ubicación 1 │ Ubicación 2        │
├──────────────────────────────────┤
│ Preguntas frecuentes              │
└──────────────────────────────────┘
```

**Explicación:** existe suficiente ancho para dos columnas, pero el contenido debe seguir siendo cómodo. Los retratos se reducen ligeramente. Los padecimientos pueden pasar a cuadrícula si las tarjetas conservan texto legible. En una ventana baja, las fotografías deben reducirse sin comprimir texto.

### Tableta vertical

```text
┌──────────────────────────────┐
│ Contenido usa el ancho visible│
├──────────────────────────────┤
│ Marca                 Menú   │
├──────────────────────────────┤
│ Texto    │ Retrato           │
├──────────┼───────────────────┤
│ Foto     │ Biografía         │
│ doctor   │ Credenciales      │
├──────────┴───────────────────┤
│ Tarjeta    │ Tarjeta         │
│ Tarjeta    │ Tarjeta         │
├──────────────────────────────┤
│ Tratamiento 1 │ Tratamiento 2│
│ Tratamiento 3                │
├───────────────┬──────────────┤
│ Consultorio   │ Formulario   │
├───────────────┴──────────────┤
│ Galería / Ubicaciones        │
└──────────────────────────────┘
```

**Explicación:** actualmente `.app` alcanza 768 px, pero la propuesta es aprovechar más el ancho visible de la tableta, no conservar franjas exteriores grandes. Las secciones pueden pasar a dos columnas. Los límites de tamaño se aplican a las imágenes, manteniendo sus proporciones; el texto conserva un ancho cómodo y puede seguir verticalmente. En una ventana baja se reducen las áreas de imagen, no el tamaño del texto ni de los botones.

### Tableta horizontal

```text
┌─────────────────────────────────────────┐
│ Contenido usa el ancho disponible       │
├─────────────────────────────────────────┤
│ Marca                           Menú    │
├─────────────────────────────────────────┤
│ Texto de portada       │ Retrato        │
├────────────────────────┼────────────────┤
│ Foto doctor            │ Biografía      │
├──────────┬─────────────┴────────────────┤
│ Pad. 1   │ Pad. 2   │ Pad. 3             │
│ Pad. 4   │ Pad. 5   │                    │
├──────────┴───────────┴───────────────────┤
│ Tratamiento 1      │ 2       │ 3         │
├────────────────────┬─────────────────────┤
│ Consultorio        │ Formulario          │
├────────────────────┴─────────────────────┤
│ Galería                                  │
├──────────────────────────────────────────┤
│ Ubicación 1           │ Ubicación 2      │
└──────────────────────────────────────────┘
```

**Explicación:** el contenido aprovecha el ancho de la tableta horizontal y se distribuye en dos o tres columnas donde el texto siga siendo legible. No se agregan márgenes grandes a los lados. Las fotografías mantienen su proporción y reciben límites de tamaño por sección. Una ventana baja puede mostrar menos contenido por pantalla; se reducen las imágenes, no se comprimen textos o botones.

### Laptop

```text
┌──────────────────────────────────────────────┐
│ Contenido ocupa el ancho disponible              │
├──────────────────────────────────────────────────┤
│ Marca                                   Menú     │
├──────────────────────────────────────────────────┤
│ Texto de portada             │ Retrato           │
├──────────────────────────────┼───────────────────┤
│ Foto doctor                  │ Biografía         │
├───────────┬───────────┬──────┴───────────────────┤
│ Pad. 1    │ Pad. 2    │ Pad. 3                   │
│ Pad. 4    │ Pad. 5    │                          │
├───────────┴───────────┴──────────────────────────┤
│ Trat. 1             │ Trat. 2       │ Trat. 3    │
├─────────────────────┼────────────────────────────┤
│ Consultorio         │ Formulario                 │
├─────────────────────┴────────────────────────────┤
│ Galería / ubicaciones                             │
└──────────────────────────────────────────────────┘
 [WhatsApp]                    [Preguntas]
```

**Explicación:** la laptop aprovecha el ancho de ventana y distribuye las secciones en columnas, sin dejar grandes franjas vacías a los lados. Las imágenes no se estiran para llenar cada columna: se mantienen proporcionales y se limita su tamaño visual. Si la ventana es baja, disminuye la altura de las imágenes; textos y botones conservan su tamaño, y la página sigue desplazándose verticalmente.

### Computadora de escritorio

```text
┌────────────────────────────────────────────────┐
│ Contenido distribuido a lo ancho de la pantalla│
├────────────────────────────────────────────────┤
│ Encabezado                                     │
├────────────────────────────────────────────────┤
│ Hero: texto y botones       │ Retrato          │
├─────────────────────────────┴──────────────────┤
│ Doctor: foto       │ Biografía y credenciales  │
├────────────────────────────────────────────────┤
│ Padecimientos en cuadrícula                    │
├────────────────────────────────────────────────┤
│ Tratamientos en 2–3 columnas                   │
├─────────────────────────────┬──────────────────┤
│ Consultorio                 │ Formulario       │
├─────────────────────────────┴──────────────────┤
│ Galería y ubicaciones en cuadrícula            │
├────────────────────────────────────────────────┤
│ Preguntas frecuentes y pie                    │
└────────────────────────────────────────────────┘
```

**Explicación:** la página aprovecha el ancho de escritorio mediante bandas y cuadrículas. No se propone dejar una columna estrecha centrada con grandes márgenes vacíos. Las imágenes conservan su proporción y tienen límites para no dominar la pantalla. Las áreas de texto pueden organizarse en columnas de lectura cómodas. En pantallas bajas solo se reducen imágenes y áreas visuales; no se comprimen textos ni botones.

## Problemas pendientes

1. Los retratos pueden crecer demasiado fuera del celular vertical.
2. Las tarjetas de padecimientos tienen límites de altura solo en una parte de sus reglas.
3. Los tratamientos todavía usan el ancho completo en pantallas amplias.
4. El consultorio puede ocupar demasiada altura antes del formulario.
5. La galería puede crecer más de lo necesario en pantallas grandes.
6. Las ubicaciones pueden ocupar una superficie excesiva.
7. El máximo actual de 768 px para `.app` deja márgenes en ventanas más anchas y debe reemplazarse en la adaptación para aprovechar el ancho disponible.
8. La barra fija, `.botwrap` y `.botpanel` tienen máximos propios de 480 px; deben adaptarse también en tabletas, laptops y escritorio.
9. Las reglas de altura no están separadas por categoría.
10. No existe una matriz final de pruebas para todas las combinaciones de ancho y alto.
11. Los valores temporales de configuración deben reemplazarse antes de publicar.
12. `object-fit: cover` puede recortar fotografías: hay que comprobar que el recorte sea aceptable o elegir una presentación que muestre la imagen completa.

## Estrategia en 20 horas

### Horas 1–2: preparación y respaldo

- Crear una copia de seguridad del HTML.
- Confirmar el estado de Git.
- Registrar los tamaños de prueba.
- Identificar los elementos que se modificarán.
- Evitar cambios simultáneos en varias secciones.

**Entrega:** archivo respaldado y lista de pruebas.

### Horas 3–4: medición inicial

- Abrir la página en celular vertical.
- Abrirla en plegable cerrado y abierto.
- Abrirla en tableta vertical y horizontal.
- Abrirla en laptop y escritorio.
- Registrar altura y ancho real del área visible.
- Tomar capturas de las imágenes excesivas.

**Entrega:** matriz inicial de problemas.

### Horas 5–7: retratos

- Ajustar únicamente el retrato principal.
- Ajustar únicamente el retrato del doctor.
- Aprovechar el ancho disponible sin dejar márgenes exteriores grandes.
- Limitar la altura visual en ventanas bajas.
- Mantener proporción 4/5.
- Confirmar que no haya deformación ni recortes importantes.
- Probar en todas las dimensiones.

**Entrega:** retratos controlados sin alterar el resto.

### Horas 8–10: padecimientos

- Confirmar el carrusel en móvil.
- Mantener la cuadrícula desde 760 px.
- Revisar alturas de `.rail .slot`.
- Ajustar la regla para ventanas bajas.
- Verificar que el texto siga legible.

**Entrega:** carrusel y cuadrícula estabilizados.

### Horas 11–12: tratamientos

- Controlar las tres imágenes 16/10.
- Mantener una columna en móvil.
- Aplicar dos columnas en tableta si corresponde.
- Aplicar tres columnas en laptop.
- Verificar que los pasos y notas no se compriman.

**Entrega:** tratamientos adaptados por ancho.

### Horas 13–14: consultorio y formulario

- Limitar la fotografía del consultorio.
- Mantenerla arriba del formulario en móvil.
- Colocarla junto al formulario en pantallas amplias.
- Comprobar que los campos sean cómodos.
- Revisar el botón de WhatsApp y el texto de estado.

**Entrega:** consulta usable en todos los tamaños.

### Horas 15–16: galería

- Mantener la imagen principal 16/9.
- Mantener las imágenes secundarias 1/1.
- Conservar dos columnas en móvil.
- Revisar una posible tercera columna en escritorio.
- Limitar la altura total de la galería.

**Entrega:** galería compacta y consistente.

### Horas 17–18: ubicaciones y elementos flotantes

- Limitar las fotos 16/10 de los hospitales.
- Mantener una columna en móvil.
- Usar dos columnas en pantallas amplias.
- Revisar el máximo de 480 px de `.bar`, `.botwrap` y `.botpanel`.
- Adaptar la barra fija, el botón flotante y el panel al ancho disponible en tabletas, laptops y escritorio.
- Comprobar sus posiciones, áreas seguras y que no cubran contenido en ventanas bajas.

**Entrega:** ubicaciones y controles flotantes estabilizados.

### Horas 19–20: validación final

- Repetir todas las pruebas.
- Revisar accesibilidad básica.
- Confirmar que no haya desplazamiento horizontal accidental.
- Confirmar que las imágenes no estén deformadas.
- Confirmar que tabletas, laptops y escritorio aprovechen el ancho disponible.
- Confirmar que las ventanas bajas reduzcan imágenes, no textos ni botones.
- Confirmar que los botones sean fáciles de usar.
- Verificar el estado final de Git.
- Documentar los cambios realizados.

**Entrega:** página validada y lista para publicación.

## Próximo paso recomendado

Antes de editar:

1. Crear una copia de seguridad del HTML.
2. Confirmar el estado actual de Git.
3. Registrar el ancho y alto de las ventanas de prueba.
4. Tomar capturas del estado actual.

Después:

1. Ajustar únicamente los retratos.
2. Mantener proporción 4/5.
3. Aprovechar el ancho de pantalla sin márgenes exteriores grandes en dispositivos amplios.
4. Limitar la altura visual de los retratos en ventanas bajas sin reducir textos o botones.
5. Comprobar que la imagen no se estire ni se recorte de forma importante.
6. Confirmar que `.app` no se limite a 768 px en pantallas amplias y que use el ancho disponible.
7. En esa etapa inicial solo se prueban retratos; adaptar los máximos de `.bar`, `.botwrap` y `.botpanel` en la etapa específica de elementos flotantes.
8. Probar el celular vertical primero.
9. Probar plegable abierto.
10. Probar tableta vertical y horizontal.
11. Probar laptop.
12. Probar una ventana baja.
13. No continuar con otras secciones hasta confirmar que los retratos conservan el diseño.
