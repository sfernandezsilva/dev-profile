# Perfil Web Personal | Sergio Fernández

Sitio web personal enfocado en desarrollo backend con Java y Spring Boot. Incluye tarjeta de perfil 3D interactiva, cambio de tema oscuro y claro, filtro de proyectos por tecnología o categoría y sección de contacto directo.

## Qué incluye

- **Tarjeta de perfil 3D interactiva:** presentación principal con tecnologías clave y respaldo visual con iniciales (`SF`) si no se carga `avatar.jpg`.
- **Tema oscuro y claro:** alternancia desde la barra superior con persistencia en `localStorage` y contraste pensado para ambos modos.
- **Habilidades y proyectos filtrables:** clic en cualquier tecnología o categoría para filtrar los proyectos relacionados y limpiar el filtro en un paso.
- **Accesibilidad básica cuidada:** navegación por teclado con foco visible, estados `aria-pressed` y respeto por `prefers-reduced-motion`.

## Stack y estructura

Todo corre con estándares web sin herramientas de compilación ni gestores de paquetes:

- `index.html`: página completa en HTML5, CSS3 y JavaScript Vanilla, con tipografías cargadas vía Google Fonts (`Oswald`, `Poppins` y `JetBrains Mono`).
- `AGENTS.md`: reglas del proyecto sobre stack, diseño y estilo de redacción.
- `.agents/`: documentación del sistema visual *Perspective Glass* (`DESIGN.md` y skill de diseño).

## Cómo abrirlo en local

Abre [index.html](index.html) directamente en tu navegador o levanta un servidor estático simple desde la carpeta raíz:

```bash
python -m http.server 8000
```

Luego entra a `http://localhost:8000`.

## Publicación en GitHub Pages

1. Sube el repositorio a GitHub.
2. Ve a **Settings > Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`.
4. Guarda los cambios y GitHub publicará `index.html` automáticamente.
