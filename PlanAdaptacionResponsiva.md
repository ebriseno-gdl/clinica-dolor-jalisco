# Plan de adaptación responsiva

## Índice

- [Objetivo](#objetivo)
- [Filosofía general](#filosofía-general)
- [Estado actual confirmado y conocido](#estado-actual-confirmado-y-conocido)
- [Contenedor y reglas responsive actuales](#contenedor-y-reglas-responsive-actuales)
- [Secciones HTML y estilos CSS relevantes](#secciones-html-y-estilos-css-relevantes)
- [Imágenes existentes](#imágenes-existentes)
- [Control de imágenes por sección](#control-de-imágenes-por-sección)
- [Diagrama del orden actual de la página](#diagrama-del-orden-actual-de-la-página)
- [Diagrama conceptual por tamaño de pantalla](#diagrama-conceptual-por-tamaño-de-pantalla)
- [Problemas pendientes](#problemas-pendientes)
- [Registro de implementación realizada](#registro-de-implementación-realizada)
- [Cómo quedó el HTML y sus reglas CSS](#cómo-quedó-el-html-y-sus-reglas-css)
- [Próximo paso recomendado](#próximo-paso-recomendado)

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

Esta decisión ya fue aplicada: `.app` y los elementos flotantes dejaron de usar los límites estrechos en pantallas amplias. Las reglas se mantienen sujetas a pruebas finales en dispositivos reales.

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

## Registro de implementación realizada

### Registro de medición inicial

- Live Server respondió con estado HTTP 200 en `http://127.0.0.1:5501/clinica-dolor-jalisco.html`.
- También respondió con estado HTTP 200 mediante `http://192.168.1.81:5501/clinica-dolor-jalisco.html`.
- Se creó el respaldo [clinica-dolor-jalisco.respaldo-responsive.html](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.respaldo-responsive.html).
- Se confirmó que el archivo principal no tuvo cambios al terminar la preparación.
- Los límites confirmados antes del primer ajuste fueron:
  - `.app`: máximo de 480 px y máximo de 768 px desde 540 px.
  - `.rail`: carrusel móvil y cuadrícula desde 760 px.
  - `.hero__photo .slot` y `#doctor .slot`: proporción 4/5 sin ancho máximo específico.
  - `.bar`, `.botwrap` y `.botpanel`: máximo de 480 px.
- La prueba del navegador integrado confirmó que la página abre correctamente, pero aplica una escala distinta al viewport solicitado. Por eso esas dimensiones no se usarán como mediciones finales hasta probar con las herramientas de tamaño del navegador o el dispositivo real.
- El primer ajuste se limitará a los retratos y no alterará `.app`, `.rail`, tratamientos, consultorio, galería, ubicaciones ni elementos flotantes.

### Primer ajuste aplicado: retratos

- Se añadió una media query desde 540 px en [clinica-dolor-jalisco.html:321](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:321).
- El retrato principal y el retrato del doctor usan ahora:
  - Ancho máximo de 420 px.
  - Ancho adicional limitado por 44% de la altura de la ventana.
  - Margen horizontal automático.
- Se mantiene la proporción 4/5 definida en las imágenes.
- El ajuste no modifica `.app`, `.rail`, tratamientos, consultorio, galería, ubicaciones ni elementos flotantes.
- En la prueba integrada, los retratos quedaron limitados sin cambiar los tamaños de los `.slot` de padecimientos o tratamientos.
- El contenedor `.app` se amplió posteriormente en el ajuste siguiente.

### Segundo ajuste aplicado: ancho completo del contenedor

- Desde 540 px, `.app` ahora usa `width: 100%` y `max-width: none`.
- Se elimina el límite anterior de 768 px en tabletas, laptops y escritorio.
- El ancho móvil sigue siendo el comportamiento base.
- Los retratos, las cuadrículas y las secciones deben aprovechar el ancho disponible sin volver a centrar todo el contenido dentro de `.app`.
- El límite de `.bar`, `.botwrap` y `.botpanel` continúa sin modificarse en esta etapa.

### Tercer ajuste aplicado: portada, doctor y tratamientos

- Desde 760 px, la portada usa dos áreas principales: texto a la izquierda y retrato a la derecha.
- Los botones de la portada pueden distribuirse en dos columnas.
- Los distintivos se mantienen debajo de la composición principal.
- Desde 760 px, el doctor usa una composición de dos columnas:
  - Encabezado completo.
  - Fotografía en la columna izquierda.
  - Texto del doctor en la columna derecha.
  - Credenciales debajo de las dos columnas.
- Desde 760 px, los tratamientos forman dos columnas.
- El tercer tratamiento continúa en una fila completa hasta que exista un ancho efectivo de 1100 px.
- Desde 1100 px, los tres tratamientos pueden ocupar una fila de tres columnas.
- Las proporciones de las imágenes no han cambiado.
- Las pruebas actuales no muestran desbordamiento horizontal en móvil, plegable, tableta, laptop ni escritorio.

### Cuarto ajuste aplicado: consultorio y formulario

- Desde 760 px, la sección de primera consulta usa dos columnas:
  - Encabezado completo arriba.
  - Consultorio a la izquierda.
  - Formulario a la derecha.
- La fotografía conserva proporción 16/10.
- Su altura utiliza `clamp(220px, 32vh, 380px)` y se limita a 180–220 px en ventanas con altura máxima de 700 px.
- El ancho se deriva de la altura mediante la proporción 16/10, evitando estirarla o deformarla.
- El formulario conserva campos completos, radios y botón sin comprimirlos.

### Ajuste aplicado: galería y ubicaciones

- Desde 760 px, la sección de ubicaciones utiliza dos columnas.
- Los encabezados y botones conservan su ancho completo dentro de cada ubicación.
- Desde 760 px, la galería conserva dos columnas de composición y permite que el encabezado y el botón Instagram ocupen toda la sección.
- Desde 1100 px, el grupo interno de imágenes puede usar tres columnas.
- La primera fotografía conserva dos columnas dentro de la cuadrícula ampliada.
- Las imágenes conservan sus proporciones 16/9 y 1/1.

### Medición del ajuste de galería y ubicaciones

- En celular y plegable cerrado/apilado no aparecen cambios en la cuadrícula interna ni desbordamiento.
- En laptop, las ubicaciones quedan en dos columnas y no se detecta desbordamiento horizontal.
- En escritorio, las ubicaciones quedan en dos columnas y la galería usa tres columnas internas.
- La primera fotografía de la galería conserva proporción 16/9.
- Las fotografías secundarias conservan proporción 1/1.
- Esta medición se realizó antes de adaptar los máximos propios de la barra fija, el botón Preguntas y el panel del asistente.

### Ajuste aplicado: barra fija y asistente

- Desde 540 px, la barra fija `.bar` deja de usar el máximo de 480 px y ocupa el ancho disponible.
- Desde 540 px, el contenedor `.botwrap` deja de usar el máximo de 480 px y mantiene el botón Preguntas alineado a la derecha.
- Desde 540 px, el panel `.botpanel` usa como máximo 720 px y conserva 16 px libres a cada lado.
- En móviles estrechos se mantienen las medidas actuales de 480 px.
- La altura del panel continúa limitada por `78vh` y un máximo de 600 px.
- El botón fijo, las áreas seguras y el espacio inferior del pie se conservan.

### Medición de barra fija y asistente

- En tableta vertical y horizontal, la barra ocupa el ancho disponible.
- En laptop y escritorio, la barra ocupa el ancho completo de `.app`.
- El botón Preguntas permanece alineado a la derecha dentro de `.botwrap`.
- El panel mantiene su posición inferior y no genera desbordamiento horizontal.
- En laptop, el panel tiene máximo 720 px.
- En escritorio, el panel tiene ancho 720 px y está centrado.
- En ventanas bajas, el panel reduce su altura con `78vh` y mantiene visibles el encabezado y el formulario.

### Validación final aplicada

- Se probaron seis perfiles: celular vertical, plegable abierto, tableta horizontal, laptop, escritorio y laptop con altura baja.
- Ninguno presentó desbordamiento horizontal.
- El menú móvil abre y cierra correctamente.
- El formulario genera el mensaje de WhatsApp esperado con nombre, zona, tiempo, intensidad y tipo de consulta.
- La barra fija mantiene altura cercana a 69 px en todos los perfiles.
- El botón flotante mantiene 48 px de altura y permanece alineado a la derecha.
- El panel del asistente abre, tiene posición inferior y reduce su altura en ventanas bajas.
- Las secciones mantienen las proporciones visuales configuradas.
- La sección de opiniones aparece en la configuración actual porque contiene dos opiniones temporales; esto no es un defecto responsivo.

### Corrección aplicada al desplazamiento del menú

- El valor fijo `72px` se sustituyó por `--header-offset`, calculado como `60px + env(safe-area-inset-top)`.
- Los destinos del menú usan `scroll-margin-top: 0` para no sumar una separación adicional al desplazamiento.
- Los enlaces internos del menú se desplazan al `.sec-head` de cada sección, no al inicio del bloque completo con su padding.
- Inicio conserva un desplazamiento directo a la parte superior.
- Las secciones corregidas son doctor, padecimientos, tratamientos, consulta, opiniones, galería, ubicaciones y preguntas frecuentes.
- Inicio no lleva margen adicional y conserva su comportamiento original.
- En la prueba móvil, Doctor, Padecimientos y Tratamientos quedaron aproximadamente 17 px o menos debajo del encabezado fijo después de completar el desplazamiento suave.
- Consulta y Ubicaciones quedaron a aproximadamente 60 px del borde superior, es decir, inmediatamente debajo del encabezado fijo.
- Se confirmó que no existe desbordamiento horizontal durante el desplazamiento.
- Los enlaces de las secciones no ocultan su título debajo del encabezado.

## Cómo quedó el HTML y sus reglas CSS

### Contenedor y ancho disponible

- [clinica-dolor-jalisco.html](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html) conserva la estructura HTML existente y solo agrega distribución responsive mediante CSS.
- Desde 540 px, `.app` usa `width: 100%` y `max-width: none` en [clinica-dolor-jalisco.html:316](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:316).
- Ya no existe el límite de `.app` de 768 px en pantallas mayores.
- `.in` conserva relleno lateral seguro basado en las áreas seguras del dispositivo.
- `overflow-x: clip` continúa evitando desplazamiento horizontal accidental.

### Media queries actuales

| Condición | Ubicación | Resultado |
|---|---:|---|
| `prefers-reduced-motion: reduce` | [300](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:300) | Desactiva desplazamiento suave y algunas animaciones. |
| `min-width: 540px` | [316](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:316) | Amplía `.app`, barra fija y contenedor de Preguntas; limita el panel del asistente a 720 px. |
| Retratos desde 540 px | [337](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:337) | Limita los retratos principal y del doctor a 420 px y a `44vh`. |
| `min-width: 760px` | [346](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:346) | Activa composición de dos columnas en hero, doctor, tratamientos, consulta, galería y ubicaciones. Convierte padecimientos en cuadrícula. |
| `min-width: 1100px` | [460](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:460) | Usa tres columnas en tratamientos y tres columnas internas en la galería. |
| `min-width: 760px and max-height: 700px` | [482](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:482) | Reduce el consultorio y las imágenes de padecimientos en ventanas bajas. |

### Distribución por tamaño

#### Celular vertical

- Una sola columna.
- Hero, doctor, tratamientos, consultorio, ubicaciones y FAQ permanecen apilados.
- Padecimientos conservan carrusel horizontal.
- Galería mantiene dos columnas internas.
- Barra fija ocupa el ancho disponible.
- Retratos conservan la proporción 4/5.

#### Plegable cerrado

- Se comporta como celular vertical.
- Conserva una columna y carrusel horizontal.
- El ancho efectivo sigue determinado por el ancho CSS visible.

#### Plegable abierto y tableta vertical

- Desde 760 px existe composición de dos columnas.
- El hero muestra texto y retrato.
- El doctor muestra fotografía, texto y credenciales distribuidos.
- Los padecimientos usan cuadrícula.
- Los tratamientos ocupan dos columnas.
- El consultorio queda junto al formulario.
- La galería conserva dos columnas principales.
- Las ubicaciones pueden ocupar dos columnas.

#### Tableta horizontal y laptop

- Se aprovecha el ancho disponible sin máximo estrecho de 768 px.
- El hero, doctor y consulta usan dos áreas principales.
- Los padecimientos siguen en cuadrícula.
- Los tratamientos usan dos columnas hasta alcanzar 1100 px efectivos.
- La galería puede usar una cuadrícula amplia.
- Las ubicaciones quedan lado a lado.
- Las imágenes visuales tienen límites por sección y por altura.

#### Laptop ancho y computadora de escritorio

- El contenedor ocupa el ancho disponible.
- Los tratamientos usan tres columnas desde 1100 px.
- La galería usa tres columnas internas desde 1100 px.
- El consultorio y el formulario siguen lado a lado.
- Las ubicaciones quedan lado a lado.
- La barra fija ocupa el ancho disponible.
- El botón Preguntas permanece alineado a la derecha.
- El panel del asistente tiene máximo de 720 px y queda centrado.

### Comportamiento en ventanas bajas

- No se comprimen tamaños de texto ni botones.
- El desplazamiento vertical se conserva.
- Los retratos están limitados por `44vh`.
- El consultorio se reduce mediante `clamp(180px, 26vh, 220px)`.
- Las imágenes de padecimientos usan `clamp(110px, 20vh, 160px)`.
- El panel del asistente mantiene `78vh` como límite superior y 600 px como máximo.

## Próximo paso recomendado

- Validar el resultado actual en dispositivos reales: celular normal, plegable cerrado y abierto, tableta vertical y horizontal, laptop y monitor de escritorio.
- Confirmar la distribución en ventanas bajas sin comprimir texto ni botones.
- Revisar que las fotografías no tengan recortes visualmente molestos bajo `object-fit: cover`.
- Confirmar el menú, el formulario de WhatsApp, la barra fija y el panel del asistente en cada tamaño.
- Comparar el resultado con el respaldo [clinica-dolor-jalisco.respaldo-responsive.html](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.respaldo-responsive.html).
- Después de la aprobación visual, reemplazar los valores temporales de configuración y publicar.
