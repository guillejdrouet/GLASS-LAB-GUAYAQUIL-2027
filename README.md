# Grass Lab 2027

Sitio estático para publicar en **GitHub Pages**. Los datos (inscripciones) y el acceso de administrador
funcionan con **Firebase** (Authentication + Cloud Firestore); GitHub solo aloja la página.

Contenido de esta carpeta: `index.html` y la carpeta `img/`. Se sube tal cual.

## Pasos

1. **Firebase** (console.firebase.google.com)
   - Crea un proyecto y registra una app web (`</>`) para obtener las credenciales.
   - Authentication → activa "Correo/contraseña" y crea tu usuario administrador.
   - Firestore Database → crear base de datos en modo producción.
   - Firestore → pestaña Reglas → pega el archivo `NO-SUBIR-A-GITHUB_firestore.rules`
     (cambia `TU_CORREO_ADMIN@gmail.com` por tu correo) y pulsa Publicar.
2. **Credenciales:** abre `index.html`, busca el bloque **PASO 1** y reemplaza los textos `PEGA_AQUI...`.
3. **GitHub:** crea un repositorio (por ejemplo `grass-lab-2027`) y sube `index.html` y la carpeta `img`
   (botón Add file → Upload files).
4. **GitHub Pages:** Settings → Pages → Source: *Deploy from a branch* → rama `main`, carpeta `/ (root)` → Save.
   En 1 o 2 minutos tu sitio queda en `https://TU-USUARIO.github.io/grass-lab-2027/`.
5. **Autorizar el dominio en Firebase:** Authentication → Settings → Authorized domains → Add domain →
   `TU-USUARIO.github.io`.

## Administración
Abre `https://TU-USUARIO.github.io/grass-lab-2027/#admin` e inicia sesión para ver las inscripciones en vivo.

## Recomendado
- En Google Cloud Console → APIs y servicios → Credenciales → tu clave de API → restricción por sitios web:
  `https://TU-USUARIO.github.io/*`.
- No subas el archivo de reglas si tu repositorio es público: contiene tu correo de administrador.
- Para cambiar textos o fechas: edita `index.html` en GitHub (lápiz) y la página se actualiza sola.
