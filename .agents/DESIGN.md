---
name: Perspective Glass
defaultTheme: dark
themes:
  - dark
  - light
colors:
  primary: "#00BD7D"
  secondary: "#00BD7D"
  action: "#1D63ED"
  actionHover: "#2E73FA"
  success: "#16A34A"
  warning: "#D97706"
  danger: "#DC2626"
  dark:
    canvas: "#0D1420"
    canvasElevated: "#141E2E"
    text: "#F8FAFC"
    textMuted: "rgba(248, 250, 252, 0.82)"
    textSubtle: "rgba(248, 250, 252, 0.64)"
    primaryText: "#00BD7D"
    glassSurface: "rgba(255, 255, 255, 0.07)"
    glassSurfaceStrong: "rgba(255, 255, 255, 0.13)"
    glassSubcard: "rgba(20, 32, 50, 0.88)"
    glassBorder: "rgba(255, 255, 255, 0.17)"
    glassBorderHover: "rgba(255, 255, 255, 0.34)"
    chipBg: "rgba(255, 255, 255, 0.10)"
    chipBorder: "rgba(255, 255, 255, 0.24)"
    activePillBg: "#FFFFFF"
    activePillText: "#111827"
  light:
    canvas: "#F5F8FB"
    canvasElevated: "#FFFFFF"
    text: "#111827"
    textMuted: "rgba(17, 24, 39, 0.74)"
    textSubtle: "rgba(17, 24, 39, 0.56)"
    primaryText: "#00875A"
    glassSurface: "rgba(255, 255, 255, 0.78)"
    glassSurfaceStrong: "rgba(255, 255, 255, 0.94)"
    glassSubcard: "rgba(241, 245, 249, 0.86)"
    glassBorder: "rgba(17, 24, 39, 0.11)"
    glassBorderHover: "rgba(17, 24, 39, 0.24)"
    activePillBg: "#111827"
    activePillText: "#FFFFFF"
typography:
  h1:
    fontFamily: "Oswald"
    fontSize: "clamp(2.125rem, 2.6vw, 2.625rem)"
  h2:
    fontFamily: "Oswald"
    fontSize: "clamp(1.625rem, 2vw, 2rem)"
  h3:
    fontFamily: "Oswald"
    fontSize: "1.5rem"
  subhero:
    fontFamily: "Oswald"
    fontSize: "clamp(1.5rem, 1.9vw, 1.875rem)"
  body-md:
    fontFamily: "Poppins"
    fontSize: "1.0625rem"
  body-sm:
    fontFamily: "Poppins"
    fontSize: "1rem"
  label-caps:
    fontFamily: "JetBrains Mono"
    fontSize: "0.875rem"
  sourceScale: "14/16/17/20/24/32/42"
  weights: "300, 400, 500, 600, 700"
layout:
  containerMax: "min(1440px, 92vw)"
  containerPadding: "clamp(16px, 3vw, 40px)"
  cardPadding: "24px a 32px"
  skillsGridMin: "360px"
  projectsColumnsDesktop: 2
rounded:
  sm: 4px
  md: 8px
  pill: 999px
spacing:
  sm: 4px
  md: 8px
  sourceScale: "4/8/12/16/24/32"
---

## Overview

Sistema visual espacial con superficies de vidrio translúcido (*glass surfaces*), profundidad por capas, iluminación ambiental esmeralda suave y **soporte nativo para tema oscuro y tema claro** mediante `data-theme="dark" | "light"` en el elemento `<html>`.

## Style Foundations

- **Visual style:** moderno, limpio, vidrio translúcido, alto contraste en modo oscuro y modo claro
- **Cambio de tema (oscuro / claro):**
  - Tema predeterminado: `dark` (`#0D1420`, azul pizarra oscuro legible sin caer en negro plano).
  - Tema alternativo: `light` (`#F5F8FB` con tarjetas de vidrio claro `#FFFFFF` translúcido y texto `#111827`).
  - Controles y filtros claramente reconocibles en reposo (sin depender del hover): botones de categoría y píldoras con superficie diferenciada (`--color-chip-bg`), borde nítido (`--color-chip-border`), sombra sutil e ícono de filtro en encabezados interactivos.
  - Persistencia en `localStorage` (clave reutilizable `perspective-theme`) con respaldo seguro si el almacenamiento no está disponible.
  - Botón de alternancia visible en el encabezado (escritorio y móvil) con ícono sol/luna, etiqueta clara y atributos accesibles (`aria-pressed`, `aria-label`).
- **Ancho aprovechable en monitores grandes:** contenedor fluido `min(1440px, 92vw)` con relleno lateral `clamp(16px, 3vw, 40px)`.
- **Tarjetas amplias:** relleno generoso (`24px` en bloques compactos y `32px` en tarjetas principales/proyectos), bordes translúcidos finos y `backdrop-filter: blur(14px–20px)`.
- **Jerarquía tipográfica equilibrada:**
  - `Oswald` para títulos y nombres principales (`h1` como protagonista, `34px–42px`; encabezados secundarios en hero `24px–30px`, nunca desproporcionados frente al bloque principal).
  - `Poppins` para cuerpo (`16px–17px`).
  - `JetBrains Mono` para etiquetas técnicas, contadores y píldoras (`14px` con relleno cómodo `6px 12px` / `8px 14px`).
- **Navegación minimalista:** barra superior translúcida con navegación centrada en cápsula (`border-radius: 999px`), botón de cambio de tema y acción principal a la derecha, sin íconos decorativos redundantes a la izquierda.

## Colors

- **Primary / Secondary (`#00BD7D`):** Resplandor ambiental, indicadores de estado, checks circulares y acentos técnicos. En tema claro, usar `#00875A` (`--color-primary-text`) para texto esmeralda sobre fondos claros garantizando contraste WCAG AA.
- **Action (`#1D63ED` / hover `#2E73FA`):** Botones principales de llamada a la acción en formato cápsula.
- **Active Pill (`--color-active-pill-bg` / `--color-active-pill-text`):** Blanco sobre oscuro (`#FFFFFF` / `#111827`) en tema oscuro y oscuro sobre claro (`#111827` / `#FFFFFF`) en tema claro.
- **Success (`#16A34A`), Warning (`#D97706`), Danger (`#DC2626`):** Estados semánticos y confirmaciones.

## Accessibility & Motion

- Cumplir contraste WCAG AA en **ambos temas** (oscuro y claro), incluyendo badges, píldoras activas y enlaces.
- Mantener `:focus-visible` visible (`2px solid var(--color-primary)`, `outline-offset: 3px`) y atributos `aria-pressed` en filtros y en el botón de tema.
- Respetar `@media (prefers-reduced-motion: reduce)` desactivando inclinaciones 3D y transiciones.
