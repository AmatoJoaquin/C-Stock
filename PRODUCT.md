# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Hoy:** solo usuarios ADMIN usan la App. Hacen el conteo con el celular (en depósito externo, depósito local y salón de exhibición) y también cierran el conteo desde la App.
- **En PC:** revisan en la planilla de Google Sheets los movimientos, faltantes y sobrantes.
- **Previstos por el sistema** (roles ya existentes en la hoja Usuarios): SUPERVISOR y OPERARIO. El OPERARIO solo escanea y modifica sus propios registros; SUPERVISOR y ADMIN revisan y cierran. La App debe seguir funcionando bien para un operario aunque hoy no lo haya.

Situación de uso al contar: de pie, caminando entre productos grandes (línea blanca, aires, TV), con el celular en una mano, a veces con guantes, luz fuerte o pobre y señal intermitente.

## Product Purpose

C-Stock es la toma de inventario de una sucursal de electrodomésticos. Compara lo contado físicamente en cada ubicación contra el stock del sistema que se importa a la planilla, por familia y subfamilia, y deja las diferencias listas para revisar, cerrar y reportar.

Éxito: contar rápido y sin errores de carga, no perder ningún escaneo aunque no haya señal, y llegar al cierre con diferencias reales (no errores de tipeo ni de ubicación).

## Positioning

Herramienta propia de la sucursal, hecha a la medida del circuito real: ubicaciones con códigos propios (0120 depósito externo, 0056 depósito local, EX exhibición), artículos que vienen en varias partes (divisores), entregados durante el conteo con su comprobante, cierre por familia o subfamilia, y Faltantes/Sobrantes con seguimiento para vendedores. Funciona sin conexión y sincroniza solo.

## Operating Context

- **Carga de códigos:** hoy se escribe el código a mano en el celular. A futuro se usará un lector Bluetooth que tipea el código y Enter. No está previsto escanear con la cámara.
- **Ciclo de un conteo:** importar el stock del sistema por subfamilia desde la planilla → contar por ubicación en la App → revisar diferencias y cerrar el conteo (familia o subfamilia) → informe PDF de auditoría y Faltantes/Sobrantes en la planilla → informe diario para vendedores.
- **Backend:** planilla de Google Sheets por sucursal con Google Apps Script; la planilla es la fuente de verdad y donde se trabaja en PC.
- **Multi-sucursal:** cada sucursal tiene su planilla y su enlace; Cosquín publica el registro de sucursales habilitadas.

## Capabilities and Constraints

- PWA instalable en un solo `index.html` (GitHub Pages), sin framework ni build; service worker versionado.
- Login con Google (Firebase Auth); roles y usuarios activos se leen de la hoja Usuarios.
- Cola offline con reintento e idempotencia: ningún escaneo se pierde ni se duplica.
- Términos del dominio que la UI debe respetar: ubicación, familia, subfamilia (grupo), sistema, contado, faltante, sobrante, parcial, entregado, comprobante (factura o remito), partes/divisor, cierre de conteo, revisión.
- Idioma: español rioplatense (voseo: "Escaneá", "Iniciá sesión").

## Brand Commitments

- C-Stock es una herramienta con identidad propia: no tiene que respetar colores ni logo de la empresa. El nombre de la empresa solo aparece en los reportes PDF.
- Voz: directa, en rioplatense, con causa y acción en cada mensaje.

## Evidence on Hand

- Ícono de la App: `icons/icon-source.svg` y sus PNG.
- Datos de prueba sin login: `preview-escaneo/demo-harness.js` (copia demo local, no se publica).
- No hay testimonios, métricas de uso ni capturas oficiales: no inventarlos.

## Product Principles

1. **Ningún escaneo se pierde ni se carga mal en silencio:** todo resultado dudoso (código desconocido, fuera del grupo, cantidad rara, ubicación) se distingue a simple vista y al tacto.
2. **El conteo se hace con una mano y de pie:** lo que se usa en cada escaneo va al alcance del pulgar; lo demás, plegado.
3. **Los números dicen lo mismo en todas las pantallas** y en la planilla.
4. **Los pasos irreversibles explican su consecuencia** antes de confirmarse (cerrar conteo, borrar, vaciar).
5. **La planilla es la oficina; la App es el pasillo:** la App muestra lo necesario para contar y cerrar; el análisis fino vive en la planilla.

## Accessibility & Inclusion

- Legible y usable con luz fuerte y pobre, con guantes: contraste alto y objetivos táctiles de 44px o más.
- Funciona con teclado de lector Bluetooth (código + Enter) además del teclado en pantalla.
- Respeta `prefers-reduced-motion` y los temas claro y oscuro.
