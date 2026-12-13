---
name: design-system
description: >-
  Especificación de diseño Perspective Glass del proyecto con soporte dual de tema
  oscuro y tema claro (superficies de vidrio translúcido, tipografía equilibrada,
  ancho fluido en monitores grandes, radios, profundidad espacial y tokens CSS).
  Úsala siempre que vayas a crear, maquetar, estilizar o revisar interfaces
  HTML/CSS, componentes visuales, páginas o estilos en este repositorio.
---

# Sistema de diseño: Perspective Glass (Oscuro + Claro)

Esta skill traduce la especificación de [DESIGN.md](../../DESIGN.md) a tokens y reglas listas para usar en HTML, CSS y JS estándar. Si sospechas que la especificación cambió recientemente, consulta [DESIGN.md](../../DESIGN.md) como fuente de verdad.

## Dirección visual

* **Concepto:** diseño espacial con superficies de vidrio translúcido (*glass surfaces*), profundidad por capas, iluminación ambiental esmeralda suave y soporte nativo para **tema oscuro (predeterminado)** y **tema claro** mediante `data-theme="dark" | "light"` en `<html>`.
* **Carácter:** moderno, limpio, sobrio y con contraste verificado en ambos temas.
* **Restricciones:** usa únicamente estándares web (HTML, CSS y JS) con dependencias cargadas por CDN. Evita degradados púrpuras saturados, neones exagerados o decoración sin propósito.

## Tokens de diseño

### Colores compartidos y por tema

| Token | Tema oscuro (`:root`) | Tema claro (`[data-theme="light"]`) | Uso principal |
| :--- | :--- | :--- | :--- |
| `--color-canvas` | `#0D1420` | `#F5F8FB` | Fondo principal del lienzo (slate-navy legible en oscuro) |
| `--color-canvas-elevated` | `#141E2E` | `#FFFFFF` | Marcos internos y superficies base |
| `--color-primary` | `#00BD7D` | `#00BD7D` | Resplandor ambiental, bordes de énfasis y foco |
| `--color-primary-text` | `#00BD7D` | `#00875A` | Texto y badges esmeralda con contraste WCAG AA |
| `--color-accent-action` | `#1D63ED` | `#1D63ED` | Botones principales en cápsula (hover `#2E73FA`) |
| `--color-ink-light` | `#F8FAFC` | `#111827` | Texto principal |
| `--color-ink-muted` | `rgba(248, 250, 252, 0.82)` | `rgba(17, 24, 39, 0.74)` | Descripciones y texto secundario |
| `--color-ink-subtle` | `rgba(248, 250, 252, 0.64)` | `rgba(17, 24, 39, 0.56)` | Etiquetas superiores y metadatos |
| `--color-glass-bg` | `rgba(255, 255, 255, 0.07)` | `rgba(255, 255, 255, 0.78)` | Tarjetas translúcidas |
| `--color-glass-subcard` | `rgba(20, 32, 50, 0.88)` | `rgba(241, 245, 249, 0.88)` | Sub-tarjetas internas y bloques de aporte |
| `--color-glass-border` | `rgba(255, 255, 255, 0.17)` | `rgba(17, 24, 39, 0.11)` | Bordes finos de vidrio |
| `--color-chip-bg` / `--color-chip-border` | `rgba(255, 255, 255, 0.10)` / `0.24` | `rgba(17, 24, 39, 0.06)` / `0.18` | Botones de filtro y píldoras visibles en reposo |
| `--color-active-pill-bg` | `#FFFFFF` | `#111827` | Fondo de filtros y píldoras activas |
| `--color-active-pill-text` | `#111827` | `#FFFFFF` | Texto sobre píldoras activas |
| `--color-success` / `warning` / `danger` | `#16A34A` / `#D97706` / `#DC2626` | `#16A34A` / `#D97706` / `#DC2626` | Estados semánticos |

### Tipografía y jerarquía

* **Display (`h1`):** `Oswald`, `clamp(2.125rem, 2.6vw, 2.625rem)` (`34px` a `42px`). Protagonista visual.
* **Encabezados secundarios en hero (`subhero`):** `Oswald`, `clamp(1.5rem, 1.9vw, 1.875rem)` (`24px` a `30px`), proporcionados al bloque principal.
* **Títulos de sección (`h2`) y tarjetas (`h3`):** `Oswald`, `clamp(1.625rem, 2vw, 2rem)` y `1.5rem` (`24px`).
* **Cuerpo (`body-md` / `body-sm`):** `Poppins`, `1.0625rem` (`17px`) y `1rem` (`16px`).
* **Etiquetas, contadores y píldoras (`label-caps`):** `JetBrains Mono`, `0.875rem` (`14px`), con relleno cómodo (`6px 12px` o `8px 14px`).

### Layout, espaciado y radios

* **Ancho aprovechable en monitores grandes:** `min(1440px, 92vw)` con relleno lateral fluido `clamp(16px, 3vw, 40px)`.
* **Tarjetas amplias:** relleno de `24px` en módulos compactos y `32px` en tarjetas principales/proyectos; grilla de habilidades `repeat(auto-fit, minmax(360px, 1fr))` (colapsando a `1fr` en móvil) y proyectos en 2 columnas en escritorio.
* **Espaciado:** `4 / 8 / 12 / 16 / 24 / 32` px (`sm: 4px`, `md: 8px`).
* **Radios:** `sm: 4px`, `md: 8px`, `pill: 999px`.
* **Navegación minimalista:** barra superior translúcida con navegación centrada en cápsula, botón de cambio de tema (claro/oscuro) visible en escritorio y móvil, y acción principal a la derecha, sin íconos decorativos redundantes a la izquierda.

## Base lista para copiar (HTML, CSS y JS)

### 1. Carga de fuentes y prevención de parpadeo de tema (`<head>`)

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@100..800&family=Oswald:wght@200..700&family=Poppins:wght@100;200;300;400;500;600;700;800;900&display=swap" rel="stylesheet">
<script>
  (function () {
    try {
      var saved = localStorage.getItem("perspective-theme");
      if (saved === "light" || saved === "dark") {
        document.documentElement.setAttribute("data-theme", saved);
      }
    } catch (_err) {}
  })();
</script>
```

### 2. Variables CSS (`:root` oscuro + `[data-theme="light"]`)

```css
:root {
  color-scheme: dark;
  --color-primary: #00BD7D;
  --color-primary-text: #00BD7D;
  --color-secondary: #00BD7D;
  --color-accent-action: #1D63ED;
  --color-accent-action-hover: #2E73FA;
  --color-success: #16A34A;
  --color-warning: #D97706;
  --color-danger: #DC2626;
  --color-surface: #FFFFFF;

  --color-canvas: #0D1420;
  --color-canvas-elevated: #141E2E;
  --color-header-bg: rgba(13, 20, 32, 0.86);
  --color-glass-bg: rgba(255, 255, 255, 0.07);
  --color-glass-bg-strong: rgba(255, 255, 255, 0.13);
  --color-glass-subcard: rgba(20, 32, 50, 0.88);
  --color-glass-border: rgba(255, 255, 255, 0.17);
  --color-glass-border-hover: rgba(255, 255, 255, 0.34);
  --color-chip-bg: rgba(255, 255, 255, 0.10);
  --color-chip-border: rgba(255, 255, 255, 0.24);
  --color-ink-light: #F8FAFC;
  --color-ink-muted: rgba(248, 250, 252, 0.82);
  --color-ink-subtle: rgba(248, 250, 252, 0.64);
  --color-active-pill-bg: #FFFFFF;
  --color-active-pill-text: #111827;
  --color-emerald-tint: rgba(0, 189, 125, 0.14);
  --color-emerald-border: rgba(0, 189, 125, 0.32);

  --font-display: "Oswald", sans-serif;
  --font-body: "Poppins", sans-serif;
  --font-mono: "JetBrains Mono", monospace;

  --text-xs: 0.875rem;
  --text-sm: 1rem;
  --text-md: 1.0625rem;
  --text-lg: 1.5rem;
  --text-xl: clamp(1.625rem, 2vw, 2rem);
  --text-2xl: clamp(2.125rem, 2.6vw, 2.625rem);
  --text-subhero: clamp(1.5rem, 1.9vw, 1.875rem);

  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;

  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-pill: 999px;

  --container-max: min(1440px, 92vw);
  --container-pad: clamp(16px, 3vw, 40px);
}

:root[data-theme="light"] {
  color-scheme: light;
  --color-primary-text: #00875A;
  --color-canvas: #F5F8FB;
  --color-canvas-elevated: #FFFFFF;
  --color-header-bg: rgba(245, 248, 251, 0.84);
  --color-glass-bg: rgba(255, 255, 255, 0.78);
  --color-glass-bg-strong: rgba(255, 255, 255, 0.96);
  --color-glass-subcard: rgba(241, 245, 249, 0.88);
  --color-glass-border: rgba(17, 24, 39, 0.11);
  --color-glass-border-hover: rgba(17, 24, 39, 0.24);
  --color-ink-light: #111827;
  --color-ink-muted: rgba(17, 24, 39, 0.74);
  --color-ink-subtle: rgba(17, 24, 39, 0.56);
  --color-active-pill-bg: #111827;
  --color-active-pill-text: #FFFFFF;
  --color-emerald-tint: rgba(0, 189, 125, 0.12);
  --color-emerald-border: rgba(0, 135, 90, 0.30);
}
```

### 3. Reglas de profundidad, vidrio y cambio de tema

* Usa `backdrop-filter: blur(14px–20px)` con bordes finos `--color-glass-border`, sub-tarjetas `--color-glass-subcard` y un resplandor radial esmeralda suave detrás del protagonista.
* Reserva inclinaciones 3D (`perspective`, `transform-style: preserve-3d`, `translateZ`) para tarjetas protagonistas, nunca para bloques largos de lectura ni formularios.
* El botón de cambio de tema debe alternar `data-theme="light"` / `data-theme="dark"`, guardar la preferencia en `localStorage` dentro de `try/catch` y actualizar `aria-pressed` + texto accesible.
* Respeta `@media (prefers-reduced-motion: reduce)` desactivando inclinaciones 3D y transiciones.

## Copy e interfaz

* Redacta todo el texto visible en español claro y directo.
* Evita el tono corporativo, el abuso de guiones y fórmulas repetitivas de texto generado por IA.

## Lista de verificación antes de entregar UI

1. Todos los colores salen de variables CSS y cumplen contraste WCAG AA tanto en tema oscuro como en tema claro.
2. Las tres fuentes (`Oswald`, `Poppins`, `JetBrains Mono`) cargan desde CDN y mantienen jerarquía proporcionada.
3. El botón de cambio de tema funciona sin parpadeos, persiste en `localStorage` y es visible en escritorio y móvil.
4. El contenedor aprovecha monitores grandes (`min(1440px, 92vw)`) y las tarjetas conservan relleno amplio (`24px–32px`) sin desbordamiento horizontal en móvil.
5. Los controles interactivos incluyen `:focus-visible`, `aria-pressed` y respeto por `prefers-reduced-motion`.
6. No se introdujeron dependencias locales (`npm`/`yarn`); todo corre con HTML, CSS y JS estándar.
