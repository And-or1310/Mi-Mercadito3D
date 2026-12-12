# 🚀 Subir a GitHub y desplegar en Vercel

Necesitas una cuenta gratis en https://github.com y otra en https://vercel.com
(puedes entrar a Vercel con tu cuenta de GitHub).

## Parte 1 · Subir a GitHub

### Opción A: desde la página web (sin instalar nada)
1. Entra a GitHub → botón **+** (arriba a la derecha) → **New repository**.
2. Nombre: `mi-mercadito-3d`. Déjalo **Public** (o Private, Vercel funciona con ambos). No marques README, .gitignore ni licencia.
3. Clic en **Create repository**.
4. En la página nueva, clic en **uploading an existing file**.
5. Descomprime el zip y arrastra **todos los archivos** (`index.html`, `vercel.json`, `README.md`, etc.), no la carpeta, para que `index.html` quede en la raíz.
6. Abajo, clic en **Commit changes**.

### Opción B: con la terminal (Git)
```bash
cd mi-mercadito-3d            # la carpeta descomprimida
git init
git add .
git commit -m "Mi Mercadito 3D: primera versión"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/mi-mercadito-3d.git
git push -u origin main
```
Cambia `TU_USUARIO` por tu usuario de GitHub. Si te pide contraseña, usa un *Personal Access Token* o inicia sesión con GitHub CLI (`gh auth login`).

## Parte 2 · Desplegar en Vercel
1. Entra a https://vercel.com y accede con **Continue with GitHub**.
2. Clic en **Add New… → Project**.
3. Busca `mi-mercadito-3d` y clic en **Import** (la primera vez te pedirá dar permiso a Vercel para ver tus repos).
4. Configuración:
   - **Framework Preset:** Other
   - **Build Command:** déjalo vacío
   - **Output Directory:** déjalo vacío (o `.`)
5. Clic en **Deploy**. En menos de un minuto tendrás un link como `https://mi-mercadito-3d.vercel.app`.

### Actualizaciones
Cada vez que hagas un cambio en `index.html` y lo subas a GitHub (commit en la rama `main`), Vercel vuelve a desplegar solo.

### Alternativa sin GitHub
Con la CLI: `npm i -g vercel`, luego dentro de la carpeta `vercel` y responde las preguntas (en "Want to override settings" di que no).

## Cosas a tener en cuenta
- **Plan gratis (Hobby) = solo uso personal y no comercial.** Anuncios, afiliados o donaciones cuentan como comercial; para eso necesitarías el plan Pro u otro hosting. Revisa las condiciones actuales en https://vercel.com/docs/limits/fair-use-guidelines
- **El progreso se guarda en cada navegador** (`localStorage`). Cada jugador tiene su propia partida; no hay ranking ni partidas compartidas.
- Si cambias de dominio o usas otro navegador, la partida empieza de cero.
- Para ver cambios en tu celular, abre el link de Vercel; funciona igual que en computadora.
- Si quieres un nombre más bonito, en Vercel → tu proyecto → **Settings → Domains** puedes cambiar el subdominio o conectar uno propio.
