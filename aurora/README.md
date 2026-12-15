# Mis XV Años · Aurora Hukari

Invitación digital para los XV años de **Aurora Hukari Peralta Mérida**.
Noviembre de 2027 · Atizapán de Zaragoza, Estado de México.

Es una sola página HTML, sin frameworks ni proceso de build: todo el CSS y el JavaScript viven dentro de `index.html`.

**Estilo:** medieval y gótico. Un pergamino que se desenrolla en un bosque de noche y, ya abierto, una hoja de pergamino rasgado sobre un bosque de luz filtrada, con enredaderas, luciérnagas, libélulas y hojas que caen.

---

## Contenido de la carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la invitación: estructura, estilos, lógica y configuración. |
| `favicon.svg` | Ícono de la pestaña: el mismo sello de cera del pergamino (laurel y "A"), con los detalles aclarados para que se lean a tamaño pequeño. |
| `Caribbean Blue (2009 Remaster).mp3` | Canción de fondo (Enya). Ver la nota de derechos más abajo. |
| `README.md` | Este documento. |

No hay dependencias locales. De internet solo se cargan las fuentes, desde Google Fonts:

- Cinzel y Cinzel Decorative (títulos y mayúsculas)
- Cormorant Garamond (texto)
- Grenze Gotisch (letra gótica)
- Noto Sans Runic (runas)

---

## Cómo verla en local

Abre `index.html` con doble clic en cualquier navegador. Funciona sin servidor.

Si prefieres servirla, desde esta carpeta:

```bash
npx serve .
# o
python -m http.server 8000
```

> El botón **"Agregar al calendario"** y el **mapa incrustado** necesitan internet. El resto funciona sin conexión, salvo las fuentes: sin internet se usan fuentes de respaldo.

---

## Cómo editar los datos

Todo lo editable está en el objeto `CONFIG`, al inicio del `<script>` de `index.html` (busca `const CONFIG`). No hace falta tocar nada más.

| Campo | Qué hace | Valor actual |
|---|---|---|
| `fecha` | Fecha y hora del evento. **El mes va de 0 a 11** (`10` = noviembre). | `new Date(2027, 10, 20, 17, 0, 0)` (tentativa) |
| `fin` | Hora de término, usada en el evento de calendario. | `new Date(2027, 10, 21, 2, 0, 0)` |
| `fechaConfirmada` | En `false` muestra "Fecha tentativa". En `true` muestra la fecha completa y quita el aviso. | `false` |
| `frase` | Texto de la sección de la frase (la primera letra se convierte en capitular gótica). | — |
| `ceremonia` | `lugar`, `direccion`, `hora`, `mapa` (enlace de Google Maps) y `coords` (`"lat,lng"`, muestra un mapa incrustado). | vacíos → "Por confirmar" |
| `recepcion` | Igual que ceremonia, sin `coords`. | vacíos → "Por confirmar" |
| `itinerario` | Lista de `{ t: título, h: hora, ico: ícono }`. Íconos disponibles: `cathedral`, `castle`, `goblets`, `crown`, `lute`, `chest`, `gown`, `compass`, `musicbox`. | 5 momentos, sin hora |
| `regalo` | `texto` y `detalle`. Si `texto` queda vacío, se oculta la sección. | "Lluvia de sobres" |
| `vestimenta` | `codigo`, `nota` y `colores` (lista de `["#hex", "NOMBRE"]`). | Preferentemente formal, 5 tonos claros del bosque |
| `fotos` | `portada` (ruta), `galeria` (hasta 3 rutas) y `lugar` (hasta 3 rutas). **Si no hay fotos, sus secciones se ocultan solas.** | vacías |
| `padres`, `padrinos` | Listas de nombres. Vacías muestran "Por confirmar" en la página y en la hoja impresa. | vacías |
| `cancion` | `src` (archivo de audio), `titulo` y `artista`. | Caribbean Blue · Enya |

### Ejemplo con los datos ya confirmados

```js
fecha: new Date(2027, 10, 20, 17, 0, 0),
fechaConfirmada: true,
ceremonia: {
  lugar: "Parroquia de …",
  direccion: "Calle …, Atizapán de Zaragoza",
  hora: "5:00 pm",
  mapa: "https://maps.app.goo.gl/…",
  coords: "19.56,-99.25"
},
padres: ["Nombre del papá", "Nombre de la mamá"],
fotos: { portada: "fotos/portada.jpg", galeria: ["fotos/1.jpg", "fotos/2.jpg", "fotos/3.jpg"], lugar: [] },
```

Las fotos se guardan en una carpeta (por ejemplo `fotos/`) junto a `index.html` y se referencian con ruta relativa.

---

## Recorrido de la invitación

1. **Intro.** Bosque de noche con luciérnagas y un pergamino enrollado entre dos varas de madera, atado con un cordón y sellado con cera. Al tocar el sello, este se rompe, el pergamino se desenrolla y empieza la música.
2. **Portada.** "Mis XV Años", el nombre en letra gótica, una espada como separador y la fecha grande.
3. **Frase**, con capitular gótica.
4. **Mi canción.** Caja de música dibujada a mano: al tocarla suena, gira la manivela y salen notas. Tiene barra de avance, repetir, ±10 s y silencio.
5. **Foto principal** (solo si existe).
6. **Ceremonia**, con ícono de catedral, mapa y fotos del lugar si se configuran.
7. **Familia.** "Con todo mi cariño, en compañía de": padres y padrinos.
8. **Galería** de 3 fotos con visor (solo si existen).
9. **Recepción**, con ícono de castillo.
10. **Reserva la fecha.** Calendario del mes con el día encerrado a mano, cuenta regresiva, **Agregar al calendario** (Google) y **Descargar evento** (.ics para iPhone).
11. **Itinerario**, con íconos en línea de tiempo.
12. **Regalo y vestimenta**, con la paleta de colores sugerida.
13. **Cierre.** "¡Te espero!", sello de cera con anillo de texto giratorio y descarga en PDF.

**Elementos fijos en pantalla:**

- barra de progreso arriba
- botón de música arriba a la derecha
- puntos de navegación por sección (solo en escritorio)
- barra inferior con **Agendar** y **Ubicación**

### Dibujos que se trazan solos

Todos los íconos (catedral, castillo, copas, corona, laúd, cofre, vestido, rosa de los vientos, caja de música) y los separadores (ciclo lunar, espada) se dibujan trazo por trazo cuando aparecen en pantalla, con un efecto de tinta a mano. Los íconos esperan a estar bien a la vista antes de empezar.

### Hoja imprimible / PDF

El botón **"Descargar en PDF"** abre el diálogo de impresión del navegador; desde ahí se elige *Guardar como PDF*. Genera una hoja de **media carta** con:

- nombre, fecha, ceremonia y recepción con sus íconos
- itinerario completo
- regalo y vestimenta con los colores sugeridos
- padres y padrinos
- enlaces de ubicación y de la invitación (cuando está publicada)
- sello de cera
- aviso: *"esta invitación impresa no equivale a un acceso al evento; para confirmar tu asistencia, consúltalo con los organizadores"*

Se puede imprimir **1 o 2 por hoja**.

---

## Sorpresa oculta (detalle personal)

> ⚠️ Es un regalo secreto para Aurora de parte de su tío Kazu. **Si el repositorio es público, ella podría leer esta sección.** Considera mantener el repositorio privado o quitar esta sección antes de publicarlo.

**Cómo se activa:** tocar **9 veces** (3 × 3) el sello de cera del cierre. Cada 3 toques salen chispas; no hay ninguna pista visible.

**Qué pasa:**

1. Aparece un cielo estrellado con profundidad: estrellas que avanzan, nebulosas en movimiento y estrellas fugaces. Flotan runas de bendición como sigilos.
2. Se abre un abanico de 9 cartas de tarot (reverso con esfera celeste, la triple luna, llaves y constelaciones, con estrellas que giran como sobre un cilindro).
3. Se van todas menos una, que se voltea: **XVII · La Estrella**. Su grabado en oro se dibuja solo (estrella, siete estrellas, figura arrodillada con dos ánforas, estanque, árbol con ibis) mientras un anillo de runas gira detrás.
4. Se despliega un pergamino con:
   - el significado de la carta: palabras clave (esperanza, fe, renovación, inspiración, sanación, guía), Acuario · Aire · 17, y un mensaje breve
   - una invocación y un hechizo de protección en rima
   - la firma **"Tu tío Kazu"**

Se cierra con la × o con la tecla Esc.

**Runas** (Elder Futhark, transliteración letra por letra):

| Runas | Lectura | Significado |
|---|---|---|
| ᛋᛏᛃᚨᚱᚾᚨ | *stjarna* | "estrella" en nórdico antiguo |
| ᚨᚢᚱᛟᚱᚨ · ᚺᚢᚲᚨᚱᛁ | aurora · hukari | su nombre |
| ᛒᚱᚢᛃᚨ · ᚲᚨᛉᚢ | bruja kazu | bajo la firma |
| ᛉ ᛏ ᛞ ᛋ ᛒ ᚹ ᚷ ᛟ | Algiz, Tiwaz, Dagaz, Sowilo, Berkano, Wunjo, Gebo, Othala | protección, guía, amanecer, luz, crecimiento, alegría, don y familia (runas flotantes y anillo interior) |

En el pergamino del secreto, las runas están dibujadas como trazos SVG para que todas tengan la misma altura. En el anillo y en las runas flotantes se usa la fuente Noto Sans Runic.

---

## Publicación

Es un sitio **estático**: basta con subir la carpeta a cualquier hosting de archivos estáticos (GitHub Pages, Netlify, Vercel, Openship en modo "Estático", etc.). No necesita servidor, base de datos ni variables de entorno.

- El archivo de entrada es `index.html`.
- El nombre del mp3 tiene espacios y paréntesis; funciona porque el código usa `encodeURI`. Si lo renombras, actualiza `cancion.src`.
- En el primer toque (el sello) el navegador permite reproducir audio. Si se bloquea, el botón de música permite iniciarlo.

### Nota sobre derechos de la canción

*Caribbean Blue* (Enya) tiene derechos de autor. Para un repositorio **público**, considera no versionar el mp3: agrégalo a `.gitignore` y súbelo solo al hosting, o usa una pieza con licencia libre. En un repositorio privado y para uso familiar no hay problema práctico.

---

## Detalles técnicos

- **Rendimiento:** las luciérnagas se dibujan en `<canvas>` y la densidad se ajusta al tamaño de pantalla. Las animaciones se pausan cuando la pestaña no está visible.
- **Accesibilidad:** respeta `prefers-reduced-motion` (reduce animaciones; no aparecen libélulas, hojas ni runas flotantes). Los botones tienen `aria-label` y hay foco visible al navegar con teclado.
- **Barras de desplazamiento:** ocultas a propósito; el desplazamiento funciona normal.
- **Bordes del pergamino:** la silueta rasgada se genera con una máscara SVG que se recalcula cuando cambia el tamaño de la hoja (`ResizeObserver`).
- **Íconos:** definidos como trazos SVG en el objeto `ICONS`. La función `sketchify()` les da el aspecto de tinta a mano (trazo principal más un "fantasma" con desplazamiento) y el retraso escalonado del dibujado.
- **Compatibilidad:** probado en Chrome (escritorio y vista móvil). Usa `initial-letter` para la capitular, con respaldo automático en navegadores que no lo soportan.

---

## Pendientes antes de publicar

- [ ] Confirmar la fecha exacta y poner `fechaConfirmada: true`
- [ ] Lugares, direcciones, horas y enlaces de mapa de ceremonia y recepción
- [ ] Horario del itinerario
- [ ] Nombres de padres y padrinos
- [ ] Fotos (opcional): portada, galería y lugar
- [ ] Decidir el manejo del mp3 según la visibilidad del repositorio
- [ ] Decidir si la sección *Sorpresa oculta* se queda en este README
