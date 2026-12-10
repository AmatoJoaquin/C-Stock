---
name: C-Stock
description: Toma de inventario por ubicación, de pie y con una mano; la ubicación activa es el color de la app.
colors:
  loc-0120: "#1859c9"
  loc-0120-soft: "#e8effc"
  loc-0056: "#1a7f4b"
  loc-0056-soft: "#e5f4ec"
  loc-ex: "#94600e"
  loc-ex-soft: "#fbf1dc"
  bg: "#f4f5f7"
  surface: "#ffffff"
  surface-2: "#f7f8fa"
  surface-3: "#eef1f5"
  line: "#d9dee6"
  line-soft: "#eef0f3"
  card-border: "#e3e6eb"
  ink: "#0f172a"
  ink-2: "#334155"
  muted: "#536072"
  state-ok: "#127a42"
  state-short: "#b26200"
  state-surplus: "#b42318"
  state-pending: "#6b7585"
  state-delivered: "#1849a3"
  ok-soft: "#e7f6ed"
  ok-ink: "#17613b"
  amber-soft: "#fff5df"
  amber-ink: "#80520a"
  revision-violet: "#6b4fbb"
  loc-0120-dark: "#2563d8"
  loc-0120-soft-dark: "#18243b"
  loc-0056-dark: "#1d7f4c"
  loc-0056-soft-dark: "#142a1f"
  loc-ex-dark: "#93600f"
  loc-ex-soft-dark: "#2c2312"
  bg-dark: "#0f1115"
  surface-dark: "#171a1f"
  surface-2-dark: "#1c2026"
  surface-3-dark: "#232830"
  line-dark: "#333943"
  card-border-dark: "#262b33"
  ink-dark: "#eef1f5"
  ink-2-dark: "#c9d0da"
  muted-dark: "#9aa3b2"
  state-ok-dark: "#4cc68a"
  state-short-dark: "#f0a649"
  state-surplus-dark: "#ff7b72"
  state-pending-dark: "#8a94a4"
  state-delivered-dark: "#8fb3ff"
  ok-soft-dark: "#173528"
  ok-ink-dark: "#86e0b1"
  amber-soft-dark: "#342a16"
  amber-ink-dark: "#f0c773"
typography:
  display:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "44px"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.03em"
    fontFeature: "tnum"
  headline:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "20px"
    fontWeight: 750
    letterSpacing: "-0.02em"
  code-input:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "22px"
    fontWeight: 700
  title:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "16px"
    fontWeight: 800
    lineHeight: 1.25
  body:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.45
  meta:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.3
  label:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "12px"
    fontWeight: 750
    lineHeight: 1.2
rounded:
  sm: "10px"
  md: "12px"
  lg: "14px"
  sheet: "18px"
  band: "22px"
  pill: "999px"
spacing:
  xs: "6px"
  sm: "8px"
  md: "12px"
  lg: "14px"
  xl: "18px"
  touch: "44px"
components:
  topbar:
    backgroundColor: "{colors.loc-0120}"
    textColor: "{colors.surface}"
  loc-segment:
    backgroundColor: "{colors.loc-0120}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    height: "54px"
  loc-segment-selected:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.loc-0120}"
    rounded: "{rounded.md}"
    height: "54px"
  button-primary:
    backgroundColor: "{colors.loc-0120}"
    textColor: "{colors.surface}"
    typography: "{typography.title}"
    rounded: "{rounded.lg}"
    height: "56px"
  button-primary-delivered:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    height: "56px"
  button-secondary:
    backgroundColor: "{colors.surface-3}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  button-outline:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  button-ghost-danger:
    backgroundColor: "transparent"
    textColor: "{colors.state-surplus}"
    rounded: "{rounded.lg}"
    height: "44px"
  code-input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.code-input}"
    rounded: "{rounded.lg}"
    height: "58px"
  card:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
  filter-chip:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-2}"
    rounded: "{rounded.pill}"
    height: "44px"
    padding: "0 12px"
  scope-chip:
    backgroundColor: "{colors.loc-0120-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    height: "44px"
  scan-confirm-ok:
    backgroundColor: "{colors.ok-soft}"
    textColor: "{colors.ok-ink}"
    rounded: "{rounded.md}"
    padding: "8px 8px 8px 12px"
  scan-confirm-unknown:
    backgroundColor: "{colors.amber-soft}"
    textColor: "{colors.amber-ink}"
    rounded: "{rounded.md}"
    padding: "8px 8px 8px 12px"
  tab-bar:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    height: "52px"
  bottom-sheet:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sheet}"
---

# Design System: C-Stock

## Overview

**Creative North Star: "El color dice dónde estás"**

C-Stock es una app nativa, clara y profesional para contar inventario en el pasillo: de pie, con el celular en una mano, a veces con guantes y con luz mala. El sistema descansa sobre un fondo gris neutro con superficies blancas (o grafito en oscuro) de borde fino y tinta casi negra. Sobre esa base sobria hay un solo color fuerte, y no es una marca: es la ubicación activa. 0120 pinta la app de azul, 0056 de verde y EX de ámbar; la barra superior, el control de ubicación, la barra de avance, el borde del campo de código y el botón principal cambian juntos. Así se sabe dónde se está cargando sin leer nada.

La densidad es de herramienta, no de folleto: filas compactas en Stock, cifras tabulares en todas las pantallas, lo que se usa en cada escaneo al alcance del pulgar y lo demás plegado. Los estados (OK, parcial, sobrante, pendiente, entregado) tienen colores fijos que nunca se confunden con el color de ubicación. Lo dudoso se pinta de ámbar y queda a la vista hasta el próximo escaneo.

Reemplaza al viejo panel admin navy con degradé y tiles de KPI: nada de degradés, sombras de color ni franjas laterales.

**Key Characteristics:**
- Un color de ubicación que tiñe toda la app; el resto es neutro.
- Modo claro y oscuro completos, con los mismos roles.
- system-ui, pesos altos (700 a 800) y cifras tabulares.
- Objetivos táctiles de 44px o más; botón principal de 56px fijo sobre la barra inferior.
- Íconos SVG de trazo 1.8, sin glifos ni emoji.
- Hojas inferiores para elegir y confirmar.

## Colors

Neutros fríos y discretos más un color de ubicación saturado y una paleta de estados fija.

### Primary
- **Azul Depósito Externo** (loc-0120): color de la app cuando la ubicación es 0120; es el valor por defecto.
- **Verde Depósito Local** (loc-0056): color de la app en 0056.
- **Ámbar Exhibición** (loc-ex): color de la app en EX; oscuro para que el texto blanco encima siga legible.
- Cada uno tiene su versión suave (`-soft`) para la píldora de la pestaña activa, la sugerencia seleccionada, el chip de alcance en Stock y el `:active` del stepper. En el código se resuelven como `--loc-active` / `--loc-active-soft` según `data-loc` en la raíz.

### Secondary (estados)
- **Verde OK** (state-ok): contado igual al sistema, sincronizado, resultado correcto.
- **Naranja Parcial** (state-short): faltante parcial, duplicados, aviso.
- **Rojo Sobrante** (state-surplus): sobrante y acciones de borrar.
- **Gris Pendiente** (state-pending): sin contar.
- **Azul Entregado** (state-delivered): entregado con comprobante; también el toggle "Entregado" activo.
- **Confirmación verde** (ok-soft / ok-ink) y **Aviso ámbar** (amber-soft / amber-ink): fondos y tintas de los mensajes de escaneo.

### Tertiary
- **Violeta Revisión** (revision-violet): solo para las tarjetas del modo revisión y de cierre de revisión, mezclado al 6% en el fondo y al 45% en el borde.

### Neutral
- **Gris Pasillo** (bg): fondo de la app.
- **Superficie** (surface), **Superficie 2** (surface-2) y **Superficie 3** (surface-3): tarjetas, botones del stepper, bloques de resumen, botón secundario.
- **Línea** (line), **Línea suave** (line-soft) y **Borde de tarjeta** (card-border): bordes de campos, separadores de filas de Stock y contorno de tarjetas.
- **Tinta** (ink), **Tinta 2** (ink-2) y **Apagado** (muted): texto principal, secundario y metadatos.

### Named Rules
**La Regla del Color de Ubicación.** El color saturado de la app es siempre el de la ubicación activa y aparece en barra superior, control de ubicación, avance, campo de código, pestaña activa y botón principal. Ningún otro elemento lo usa como decoración.

**La Regla de Estados Fijos.** Verde OK, naranja parcial, rojo sobrante, gris pendiente y azul entregado significan lo mismo en Escanear, Stock, Panel y la planilla. No se reasignan.

**La Regla del Ámbar Dudoso.** Todo escaneo dudoso (código desconocido, de otro grupo) se muestra en amber-soft con texto amber-ink, completo, hasta el próximo escaneo.

## Typography

**Display Font:** system-ui (con -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif)
**Body Font:** la misma pila system-ui

**Character:** Una sola familia del sistema, nativa en cada teléfono, que gana jerarquía por peso (750 a 850) y tamaño, no por contraste de familias. Toda cifra va con `font-variant-numeric: tabular-nums`.

### Hierarchy
- **Display** (800, 44px, 1): porcentaje de avance en el Panel.
- **Headline** (750, 20px, -0.02em): título de la barra superior.
- **Código** (700, 22px): texto del campo de código, para leerlo de un vistazo.
- **Title** (800, 16px, 1.25): código y cantidad en filas de Stock, código confirmado, título de hoja inferior. Las cifras grandes del resumen de cierre van a 26px/800.
- **Body** (400, 15px, 1.45): texto corriente y explicación de consecuencias en el cierre.
- **Meta** (400, 13px, 1.3): descripción de artículo, alcance, línea de sincronización.
- **Label** (650 a 750, 12px): etiquetas de pestañas, estado por fila, subtítulos del control de ubicación. Nunca menos de 12px.

### Named Rules
**La Regla de los Números Parejos.** Toda cantidad, porcentaje o conteo usa cifras tabulares para que las columnas no bailen y los números se comparen igual que en la planilla.

## Layout

Una columna móvil. La barra superior y el control de ubicación forman una sola banda del color de ubicación, a todo el ancho, que cierra con esquinas inferiores de 22px. Debajo: fila de grupo con avance (barra de 6px), campo de código, cantidad con −/+, opciones plegadas y el botón principal pegajoso a `calc(64px de barra + safe-area + 10px)` del borde inferior. Con el teclado en pantalla la barra de pestañas se esconde y el botón baja a 10px.

Ritmo de espaciado corto: 6, 8, 12, 14 y 18px. Las filas de Stock son de 60px mínimo, separadas por una línea suave en vez de tarjetas. Los filtros entran en dos filas con salto de línea, sin scroll horizontal. Desde 720px, Escanear se centra en una columna de 560px y las hojas inferiores pasan a diálogo centrado.

## Elevation & Depth

Casi plano. La profundidad la dan los tonos de superficie y el borde fino; las sombras son mínimas y en modo oscuro desaparecen.

### Shadow Vocabulary
- **Reposo** (`box-shadow: 0 1px 2px rgba(15, 23, 42, 0.05)`): tarjetas en modo claro. En oscuro, `none`.
- **Botón principal** (`box-shadow: 0 6px 16px rgba(15, 23, 42, 0.18)`): solo en claro, para separar el botón pegajoso del contenido que pasa por debajo.
- **Segmento elegido** (`box-shadow: 0 1px 3px rgba(15, 23, 42, 0.18)`): píldora blanca del control de ubicación.
- **Capa superpuesta** (`box-shadow: 0 16px 40px rgba(15, 23, 42, 0.18)`; oscuro `0 18px 44px rgba(0, 0, 0, 0.5)`): hojas inferiores, sobre un fondo `rgba(6, 12, 20, 0.5)`.

### Named Rules
**La Regla Sin Color en la Sombra.** Las sombras son de tinta neutra y nunca del color de ubicación; la barra superior no lleva sombra ni degradé.

## Shapes

Esquinas suaves y consistentes: 14px para tarjetas, botones y el campo de código; 12px para segmentos, campos secundarios, fila de grupo y bloques internos; 10px para el ícono de marca y botones chicos; 18px para hojas inferiores; píldora (999px) para filtros, chips y el indicador de pestaña activa. Bordes de 1px (1.5px en el campo de código y botones fantasma). Los estados se marcan con borde completo tenue, nunca con franja lateral.

## Components

### Barra superior y control de ubicación
Una banda continua del color de ubicación. Título de 20px/750 en blanco, subtítulo al 92% de opacidad, estado de sincronización en cápsula `rgba(0,0,0,0.2)`. Debajo, tres segmentos de 54px (0120 / 0056 / EX con subtítulo) sobre el mismo color: inactivos en `rgba(0,0,0,0.2)` con texto blanco; el elegido es una píldora blanca con el texto en el color de su ubicación. El fondo cambia con `background-color 0.25s ease`.

### Botones
- **Shape:** curva media (14px), peso 750.
- **Primary:** color de ubicación con texto blanco; en Escanear es pegajoso, 56px de alto y 17px. Con "Entregado" activo pasa a tinta sobre superficie para marcar que es otra operación.
- **Secondary:** surface-3 con tinta. **Outline:** superficie con borde line.
- **Ghost danger:** transparente, borde 1.5px line, texto rojo sobrante; para borrar por fila y "vaciar" al final, con altura de 44px.

### Campo de código y stepper
- **Campo de código:** 58px, borde 1.5px del color de ubicación, texto 22px/700; foco con anillo de 4px del color de ubicación al 16%. El cursor también toma ese color.
- **Campos y stepper:** borde line, 12 a 14px de radio, foco con anillo de 3px del color de ubicación al 16%; los botones −/+ en surface-2 y, al presionar, en la versión suave de la ubicación.

### Confirmación de escaneo
Tira de 12px de radio con ícono SVG de 22px, código en 16px/850 tabular, descripción en dos líneas y botón "Deshacer" de 44px con borde del color actual. Verde (ok-soft / ok-ink) cuando entra bien; a los 6s se compacta a una línea. **Variante ámbar** (amber-soft / amber-ink, trazo 2.2) para código desconocido o de otro grupo: no se compacta ni recorta, queda completa hasta el próximo escaneo. La ranura reserva 62px para no empujar el formulario.

### Chips y filtros
- **Filtros de Stock:** píldoras de 44px con nombre y conteo tabular; el conteo lleva el color del estado. Activo: fondo y borde del color del estado, texto en superficie.
- **Chip de alcance:** píldora en la versión suave de la ubicación con el grupo filtrado y un botón × de 44px.
- **Chips de observación:** píldoras de 44px; activos llevan un tilde dibujado con máscara SVG.

### Tarjetas y filas
Tarjetas en superficie, borde 1px card-border, 14px de radio, sombra de reposo. Las filas de Stock no son tarjetas: grilla de dos columnas (código + descripción / cantidad + estado) separadas por line-soft, que se despliegan como `details`.

### Navegación inferior
Cuatro pestañas fijas, superficie al 94% con desenfoque de 14px y borde superior card-border. Ícono SVG de 24px con trazo 1.8 y etiqueta 12px/650 en muted. La activa toma el color de ubicación (750) con una píldora de 54×30px en la versión suave detrás del ícono.

### Hojas inferiores
Diálogo nativo que sube desde abajo, ancho máximo 560px, esquinas superiores de 18px, cabecera pegajosa con título 16px y botón cerrar de 44px en surface-2. Se usa para elegir grupo y para el cierre definitivo; el cierre muestra tres cifras grandes (26px/800) en bloques surface-2, el texto de consecuencias y acciones de 52px a todo el ancho.

## Do's and Don'ts

### Do:
- **Do** pintar con el color de ubicación activa (vía `--loc-active`) la barra, el control de ubicación, el avance, el campo de código, la pestaña activa y el botón principal, y nada más.
- **Do** usar los cinco colores de estado con el mismo significado en todas las pantallas.
- **Do** mostrar todo escaneo dudoso en ámbar, completo y con acción, hasta el próximo escaneo.
- **Do** mantener objetivos táctiles de 44px o más y el botón principal pegajoso de 56px al alcance del pulgar.
- **Do** usar cifras tabulares en toda cantidad y porcentaje.
- **Do** dibujar íconos como SVG de trazo 1.8 con `currentColor`.
- **Do** definir cada color nuevo en claro y en oscuro.

### Don't:
- **Don't** volver al panel admin navy con degradé y tiles de KPI.
- **Don't** usar degradés ni sombras de color en la barra superior o en botones.
- **Don't** marcar estados con franjas laterales gruesas; usar borde completo tenue o el color del texto.
- **Don't** usar el color de ubicación para un estado ni un color de estado para la ubicación.
- **Don't** usar glifos de texto o emoji como íconos.
- **Don't** bajar de 12px en ningún texto.
