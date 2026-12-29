[readme.md](https://github.com/user-attachments/files/36976055/readme.md)
# Lengua-castellana-y-pfc
Este espacio es un repositorio de actividades-talleres, guías de aprendizaje, documentos, ensayos y demás textos. Así mismo se compartirá enlaces donde subir alguna actividad o google forms.

# Lengua Castellana y PFC

Portal educativo base de la **I.E. Escuela Normal Superior del Bajo Cauca** (Caucasia, Antioquia), diseñado para ir agregando guías, lecturas, talleres y actividades interactivas por curso.

**Docente:** Juan David Bettín Hoyos

## Estructura del portal

- **Inicio:** tarjetas de acceso rápido y buscador.
- **Grado 7°, Grado 10°, Grado 11° y PFC / POLE:** secciones con bloques de unidades listos para editar.
- **Práctica interactiva:** plantilla de cuestionario autoevaluable editable desde el bloque `quizData` en `index.html`.

## Cómo editar el contenido

1. Abre `index.html` en tu repositorio (icono de lápiz) o en un editor en tu Mac.
2. Busca los comentarios `<!-- EDITA AQUÍ: ... -->` para cambiar títulos, descripciones, unidades y temas.
3. Para agregar una nueva unidad en cualquier grado, copia y pega un bloque `<article class="card">...</article>` dentro del `<div class="grid">`.
4. Para editar o agregar preguntas al cuestionario, modifica la lista `quizData` al final del archivo.

## Cómo activar GitHub Pages

1. Sube `index.html` y `README.md` a la rama `main`.
2. Ve a **Settings → Pages**.
3. En **Source**, selecciona **Deploy from a branch** → rama **main** → carpeta **/ (root)** → **Save**.
4. Tu sitio quedará disponible en `https://profelc.github.io/Lengua-castellana-y-pfc/`.
