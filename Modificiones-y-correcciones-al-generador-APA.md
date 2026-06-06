Después de el breve testeo al generador APA en todo el tipo de fuentes que tiene (Libro, articulo de revista, podcast, etc.) se realizan correcciones y modifcaciones para que el generador quede lo mas optimo posible para su uso, a ontinuaión el listado:

### 1.Corrección de la inicial del nombre (Libro, Artículo de Revista, Página Web)
**Problema:** Si el usuario escribía el nombre completo (ej. "Jorge"), aparecía completo en la referencia.  
**Solución:** Se creó la función `extraerInicial()` que toma solo la primera letra del campo, sin importar si el usuario escribe "Jorge", "J." o "J. A." — siempre produce `J.` en la referencia.

---

### 2.Página Web — eliminado "Recuperado de"
**Problema:** La referencia incluía `Recuperado de`, lo cual no aplica en APA 7ma edición.  
**Solución:** Se elimita esa etiqueta para que el template con la referencia termine directamente con la URL, sin esa etiqueta.

---

### 3.Imágenes (con y sin atribución) — campo de autor libre
**Problema:** Los campos de Primer Apellido + Segundo Apellido + Iniciales impedían generar cuando el autor solo tenía nombre de usuario.  
**Solución:**  
- Se eliminaron esos tres inputs y se reemplazaron por un solo campo: `"Nombre de autor o nombre de usuario"`
- La nota de figura y la referencia usan exactamente lo que el usuario escriba
- Si se deja vacío, el generador alerta y no produce nada.

---

### 4.Video YouTube — eliminación de campo "Año"
**Problema:** Había dos campos de fecha (Año y Fecha exacta), lo que era redundante.  
**Solución:** El campo "Año" se oculta automáticamente para YouTube, quedando solo "Fecha exacta".

---
### 5.Podcast — varios cambios
| Cambio | Detalle |
|--------|---------|
| Eliminado "Año" | Solo queda "Fecha exacta" |
| Autores opcionales | Si no se llenan, se usa el nombre del podcast como autor tanto en cita como en referencia |
| Nuevo campo "Rol" | Placeholder: `"Anfitrión o Invitado"` — aparece entre paréntesis en la referencia |
| Nota informativa | Texto explicativo debajo de los campos de autores |

Formato de referencia con autores: `Ramos, L. (Anfitrión). (13 de abril de 2020). ...`  
Formato de referencia sin autores: `Nombre del Podcast. (fecha). ...`

---

### 6.Publicación en X/Twitter — simplificado
**Cambios:**
- Se eliminan los campos "Año" y sección "Autor/es"
- Nueva sección con solo el campo "Usuario de X (sin @)"
- Ese username se usa como autor en cita y referencia

Formato: `usuario [@usuario]. (fecha). *Texto del post* [Post]. X. URL`

---

### 7.Wikipedia — formato APA 7 corregido
**Cambios:**
- Referencia: `Título del artículo. (Fecha exacta). En *Wikipedia*. URL`
- Cita narrativa: `"Título del artículo" (año)`
- Cita parentética: `("Título del artículo," año)`
- El título ya no va en itálicas (es artículo, no libro)
- No requiere autores ni campo Año (usa solo Fecha exacta y URL)

Con estas modificaciones y correcciones el generador de APA 7 ya está listo para su lanzamiento público, previo a unas pequeñas configuraciónes.

Reportes de errores y sugerencias envarlas al correo: [jorgefernandezcr@proton.me](mailto:jorgefernandezcr@proton.me)

El **testeo al generador** se puede ver aqui: https://github.com/jorgefernandez88/Nube-Unediana/wiki/Test--generador-de-citas-y-referencias-APA-7 

La **versión de pruebas** de la Nube se puede tener aquí: https://jorgefernandez88.github.io/pruebas-nube-unediana/generadorapa.html 

Finalmente, quedan pendientes varias features a implementar para proximas versiones:

1. Manejo de ediciones y autores editores en la fuente libros.

1. Integrar un selector de tipos de imágenes (ilustraciones, fotografías, gráficos, etc) en la fuente de Imágenes que requieren atribución y que no.

1. Integrar una fuente relacionada a contenido elaborado por IA.

1. Revisar el cumplimiento de la norma en la fuente de imagen que no requiere atribución.

1. Valorar si se puede implementar la función de que el gestor genere las citas referencias ingresando una enlace y documento.