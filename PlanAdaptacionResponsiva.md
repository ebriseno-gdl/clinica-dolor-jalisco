# Plan de adaptación responsiva

## Objetivo

Adaptar gradualmente [clinica-dolor-jalisco.html](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html) para:

- Celulares verticales.
- Celulares plegables cerrados y abiertos.
- Tabletas verticales y horizontales.
- Laptops.
- Computadoras de escritorio.

La adaptación debe conservar el *look-and-feel* existente:

- Colores azul acero, blanco, gris claro y dorado.
- Tipografías `Newsreader` y `Figtree`.
- Botones, bordes, tarjetas y espacios actuales.
- El carrusel horizontal de padecimientos en pantallas estrechas.
- La cuadrícula de padecimientos en pantallas suficientemente amplias.
- Las proporciones originales de las fotografías.
- El desplazamiento vertical normal en pantallas bajas.

El celular vertical normal es la referencia visual que debe conservarse.

## Filosofía general

La adaptación debe basarse en cuatro decisiones:

1. **El ancho decide la composición.**
   - Una columna en móvil.
   - Dos columnas en tableta.
   - Tres columnas cuando exista suficiente espacio.

2. **La altura decide cuánto pueden crecer las imágenes.**
   - Una ventana baja no debe obligar a comprimir texto o botones.
   - Solo se deben limitar imágenes y áreas visuales.

3. **Las imágenes se controlan por sección.**
   - Los retratos necesitan límites distintos a los padecimientos.
   - Los tratamientos necesitan límites distintos a la galería.
   - Una regla global sobre todos los `.slot` sería demasiado rígida.

4. **Cada cambio se prueba de forma aislada.**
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
- Cambiar `.app` a un ancho muy grande puede hacer que las imágenes ocupen toda la pantalla.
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

### Media queries actuales

| Condición | Línea | Comportamiento actual |
|---|---:|---|
| `prefers-reduced-motion: reduce` | [300](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:300) | Desactiva desplazamiento suave y algunas animaciones. |
| `min-width: 540px` | [316](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:316) | Amplía `.app` hasta 768 px. |
| `min-width: 760px` | [322](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:322) | Convierte `.rail` en cuadrícula. |
| `min-width: 760px` | [340](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:340) | Limita las imágenes de padecimientos con altura adaptable. |
| `min-width: 760px` y `max-height: 700px` | [346](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:346) | Reduce aún más las imágenes de padecimientos. |

### Interpretación

La adaptación actual trata principalmente el ancho del contenedor y el carrusel de padecimientos. Las demás secciones todavía no tienen una adaptación equivalente basada en ancho y altura.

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
- CSS: [clinica-dolor-jalisco.html:269](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:269).
- Botón Preguntas: [clinica-dolor-jalisco.html:618](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:618).
- Panel del asistente: [clinica-dolor-jalisco.html:620](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:620).
- CSS del asistente: [clinica-dolor-jalisco.html:277](/C:/Dev/clinica-dolor-jalisco/clinica-dolor-jalisco.html:277).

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
│ Espacio exterior             │
│ ┌────────────────────────┐   │
│ │ Marca           Menú   │   │
│ ├────────────────────────┤   │
│ │ Texto │ Retrato        │   │
│ ├────────┼───────────────┤   │
│ │ Foto   │ Biografía     │   │
│ │ doctor │ Credenciales  │   │
│ ├────────┴───────────────┤   │
│ │ Tarjeta │ Tarjeta      │   │
│ │ Tarjeta │ Tarjeta      │   │
│ ├────────────────────────┤   │
│ │ Tratamiento 1 │ 2      │   │
│ │ Tratamiento 3          │   │
│ ├────────────┬───────────┤   │
│ │ Consultorio│Formulario│   │
│ ├────────────┴───────────┤   │
│ │ Galería / Ubicaciones  │   │
│ └────────────────────────┘   │
└──────────────────────────────┘
```

**Explicación:** `.app` puede alcanzar 768 px. La composición pasa a dos columnas en varias secciones. Las imágenes deben tener ancho limitado; no deben crecer porque el contenedor aumentó. En altura baja, se reducen las fotografías antes que el texto.

### Tableta horizontal

```text
┌─────────────────────────────────────────┐
│ Espacio exterior                        │
│ ┌───────────────────────────────────┐   │
│ │ Marca                    Menú     │   │
│ ├───────────────────────────────────┤   │
│ │ Texto de portada │ Retrato        │   │
│ ├──────────────────┼────────────────┤   │
│ │ Foto doctor      │ Biografía      │   │
│ ├────────┬─────────┼────────────────┤   │
│ │ Pad. 1 │ Pad. 2  │ Pad. 3         │   │
│ │ Pad. 4 │ Pad. 5  │                │   │
│ ├────────┴─────────┴────────────────┤   │
│ │ Tratamiento 1 │ 2 │ 3             │   │
│ ├────────────────┬──────────────────┤   │
│ │ Consultorio    │ Formulario       │   │
│ ├────────────────┴──────────────────┤   │
│ │ Galería                         │   │
│ ├─────────────────────────────────┤   │
│ │ Ubicación 1 │ Ubicación 2       │   │
│ └───────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

**Explicación:** el ancho permite tres columnas en padecimientos y tratamientos. El contenedor sigue limitado. Las imágenes deben mantener altura moderada. Una ventana baja puede mostrar menos contenido por pantalla, pero no debe comprimir los textos.

### Laptop

```text
┌──────────────────────────────────────────────┐
│ Fondo exterior                                │
│          ┌──────────────────────────┐         │
│          │ Marca            Menú   │         │
│          ├──────────────────────────┤         │
│          │ Texto │ Retrato         │         │
│          ├────────┼─────────────────┤         │
│          │ Doctor │ Biografía      │         │
│          ├────┬───┴─────────────────┤         │
│          │ P1 │ P2 │ P3 │ P4 │ P5  │         │
│          ├────┴────┴────┴────┴─────┤         │
│          │ Trat. 1 │ 2 │ 3         │         │
│          ├─────────┬────────────────┤         │
│          │Consult. │ Formulario    │         │
│          ├─────────┴────────────────┤         │
│          │ Galería / Ubicaciones   │         │
│          └──────────────────────────┘         │
└──────────────────────────────────────────────┘
 [WhatsApp]                    [Preguntas]
```

**Explicación:** el contenedor debe permanecer centrado y limitado. No conviene aumentar el ancho hasta 1920 px sin controlar las imágenes. Los retratos, tratamientos y ubicaciones deben usar alturas máximas específicas. En ventanas bajas se reduce la altura visual, no el tamaño del texto.

### Computadora de escritorio

```text
┌────────────────────────────────────────────────┐
│                                                │
│  Fondo exterior                         Fondo   │
│             ┌────────────────────┐             │
│             │ Contenido limitado │             │
│             │ y centrado         │             │
│             ├────────────────────┤             │
│             │ Secciones en 2–3  │             │
│             │ columnas           │             │
│             │ Imágenes moderadas │             │
│             └────────────────────┘             │
│                                                │
└────────────────────────────────────────────────┘
```

**Explicación:** el ancho de escritorio no significa que las fotografías deban ocupar más espacio. El contenedor debe seguir limitado y centrado. Las imágenes pueden usar una altura máxima consistente, mientras el usuario continúa desplazándose verticalmente.

## Problemas pendientes

1. Los retratos pueden crecer demasiado fuera del celular vertical.
2. Las tarjetas de padecimientos tienen límites de altura solo en una parte de sus reglas.
3. Los tratamientos todavía usan el ancho completo en pantallas amplias.
4. El consultorio puede ocupar demasiada altura antes del formulario.
5. La galería puede crecer más de lo necesario en pantallas grandes.
6. Las ubicaciones pueden ocupar una superficie excesiva.
7. El contenedor `.app` todavía puede ampliarse sin limitar todas sus imágenes.
8. Las reglas de altura no están separadas por categoría.
9. No existe una matriz final de pruebas para todas las combinaciones de ancho y alto.
10. Los valores temporales de configuración deben reemplazarse antes de publicar.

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
- Limitar ancho y altura por media query.
- Mantener proporción 4/5.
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
- Revisar barra fija y botón Preguntas.
- Comprobar el panel del asistente en ventanas bajas.

**Entrega:** ubicaciones y controles flotantes estabilizados.

### Horas 19–20: validación final

- Repetir todas las pruebas.
- Revisar accesibilidad básica.
- Confirmar que no haya desplazamiento horizontal accidental.
- Confirmar que las imágenes no estén deformadas.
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
3. Limitar ancho y altura por tamaño de pantalla.
4. Probar el celular vertical primero.
5. Probar plegable abierto.
6. Probar tableta vertical y horizontal.
7. Probar laptop.
8. Probar una ventana baja.
9. No continuar con otras secciones hasta confirmar que los retratos conservan el diseño.
