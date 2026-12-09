# ITALIANO / INSIEME

Sitio web estático para practicar italiano A1 con actividades de las lecciones 1 y 2.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo: `italiano-insieme`).
2. Sube `index.html` a la raíz del repositorio. Puedes subir también este README.
3. En el repositorio, entra en **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)` y pulsa **Save**.
6. Espera a que GitHub Pages publique el sitio. La dirección aparecerá en esa misma sección y tendrá un formato parecido a `https://TU-USUARIO.github.io/italiano-insieme/`.

## Importante sobre los datos

Esta versión es un sitio estático. Las actividades, el perfil, las tareas y las entregas se guardan en el almacenamiento local del navegador (`localStorage`). Eso significa que:

- Los cambios no se sincronizan entre dispositivos ni entre alumnos.
- Una tarea que la profesora agregue en su navegador no aparece automáticamente en el navegador de los estudiantes.
- Las entregas de los estudiantes no llegan a la profesora por Internet.
- El modo docente y el modo estudiante son una demostración local, no cuentas protegidas.

Para convertirlo en un campus compartido real, con cuentas individuales, tareas visibles para todos y entregas centralizadas, hay que conectar un backend/base de datos (por ejemplo, Supabase) y configurar autenticación y permisos. No introduzcas datos personales sensibles en esta versión de demostración.
