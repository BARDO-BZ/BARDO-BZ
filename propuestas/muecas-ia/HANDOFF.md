# Handoff: Propuesta "Implementación de IA" para Muecas (Bardo)

Documento para retomar este trabajo desde una cuenta sin contexto. Resume qué se pidió, qué se decidió, cómo está armado el deck y qué quedó pendiente.

Última actualización: 16 de diciembre de 2026.

---

## 1. Qué es

Un deck HTML de propuesta comercial de **Bardo** (agencia) para implementar IA a nivel organizacional.

- **Primer cliente:** Muecas (muecas.com.ar). Pont (pont.ar) es su marca hermana y comparte el equipo.
- **Estándar:** el deck está pensado para reutilizarse con otros clientes. Solo la slide 14 y los rótulos dicen "Muecas".
- **Online:** https://propuestas.bardo.bz/muecas-ia-OxNFFdvM/
- **Estado:** borrador interno, todavía no se envió al cliente.
  - No tiene tracking de clics (sin script `/api/t`) ni está cargado en Supabase.
  - Lleva `noindex,nofollow`.
- **Cómo verlo localmente:** abrí `deck/index.html` en el navegador. La copia del zip es autocontenida: las fotos del equipo están en `deck/img/equipo/`.

## 2. Contenido del zip

| Carpeta | Qué hay |
| --- | --- |
| `deck/` | El deck final (`index.html` + `img/`). Es la versión que está online, con las rutas de las fotos del equipo ajustadas para funcionar sola. |
| `mockups/` | Los SVG de referencia que mandó Gonza (Frames 411, 420, 423, 424, 425, 463 y el wordmark Group_34052) y sus renders en `png/`. |
| `storyboard/` | El storyboard de baja/media resolución de la primera etapa (estructura inicial, ya superada). |
| `redaccion/` | `correcciones-propuesta-ia-muecas.md`: las correcciones de copy de Gonza (antes → después → criterio), pensadas como base de una skill de redacción. |
| `referencias/` | Captura y texto de la página de la Cuadrilla de TECHO (go.techo.org/cuadrilla) y el script original del trail de imágenes de Codrops. |
| `fuentes/` | `contexto_ia_bardo.zip`: el material de contexto original. **Ojo:** la carpeta `interno/` (FODA con datos financieros, notas de reunión de socios) es interna y no puede citarse ni copiarse en nada que vea un cliente. |

## 3. Brief original y criterios

**Objetivo:** una propuesta para implementar IA en una organización, con este relato:

1. Contexto: por qué importa, por qué ahora y por qué de esta forma.
2. Un caso de éxito.
3. La propuesta en 5 etapas.

**Datos y fuentes:**
- McKinsey es la autoridad para los datos (The State of AI in 2025).
- Los blogs sirven para sacar ideas, nunca para citarlos.
- Nada de datos de Miro sin fuente.

**Caso TECHO:**
- Se presenta como "TECHO Oficina Internacional", con la Cuadrilla de agentes que armó Rama (Ramiro).
- Va antes de la propuesta.
- Se muestra sobre todo de forma visual (agentes, avatares), sin código ni link.
- El desafío y el impacto son verosímiles pero inventados. Por decisión de Gonza ya no llevan la marca "simulado".

**Las 5 etapas:**
- Kickoff, Escucha y capacitación, Mapeo de procesos, Plan de trabajo, Implementación.
- Las 3 primeras son comunes a todos los proyectos; las 2 últimas se definen a partir de lo que salga de ellas.
- No llevan duraciones.

**Otras definiciones:**
- **Inversión:** placeholder (USD X.XXX para las etapas 01 a 03; "A presupuestar" para la 04 y la 05).
- **Herramientas:** no se nombra ninguna (ni Claude, ni n8n, etc.); se eligen según cada caso.
- **Seguridad y gobernanza:** se plantea como "normas de convivencia" o guidelines construidas con el equipo. La slide específica se sacó.
- **Nombre del servicio:** nada de nombres conceptuales tipo "Centauro".

**Tono:**
- Español rioplatense con voseo.
- Oraciones completas y naturales.
- Evitar las fórmulas típicas de redacción con IA ("no es X, es Y", contrapuntos cortos paralelos, elipsis sin verbo). Detalle en `redaccion/`.

## 4. Estructura actual (24 slides)

| # | Fondo | Contenido |
| --- | --- | --- |
| 01 | claro | `_HOLA.` + rayas + flor blanca a la derecha (Frame 411) |
| 02 | negro | Lockup "Somos / BARDO / Potenciamos tu propósito." con trail de imágenes del portfolio |
| 03 | coral | "Hablemos de cómo implementar IA / para humanos." (2 renglones) |
| 04 | negro | 88% de las organizaciones ya usa IA en al menos un área (McKinsey) |
| 05 | blanco | "Pero que todo el mundo la use no quiere decir que se esté usando bien." 2 de 3 / 39% |
| 06 | blanco | Las pymes vienen más atrás: barras por tamaño de empresa, sin cifras en USD |
| 07 | negro | "La IA amplifica lo que ya existe. Para bien o para mal." + por eso empezamos por las personas |
| 08 | azul TECHO | Portada del caso real: TECHO Oficina Internacional |
| 09 | blanco | El desafío |
| 10 | azul TECHO | La Cuadrilla: 12 avatares (11 agentes + Techita) |
| 11 | blanco | Un agente para cada rol: Mora, Tic, Ciro, con permisos Solo / Con OK / Nunca |
| 12 | negro | Lo que cambió (impacto) |
| 13 | coral | "Para escalarlo, cada equipo arma su propia cuadrilla." |
| 14 | bordó Muecas | Portada de la propuesta, con logo y foto de Muecas |
| 15 | blanco | 5 etapas (cards; la 04 y la 05 en línea punteada) |
| 16–18 | blanco | Detalle de las etapas (pills de color) |
| 19 | negro | Qué se llevan |
| 20 | blanco | Inversión (placeholder) |
| 21 | claro | "QUIÉNES.": 4 cards con marco de puntos (Fede, Gonza, Rama, Lara), fotos color |
| 22 | negro | "Moverse rápido no alcanza. Hay que moverse con criterio." |
| 23 | negro | "Hagamos / bardo / juntos." + botón Aceptar (mailto a rama@bardo.bz) + T&C en modal (Frame 423) |
| 24 | claro | Wordmark BARDO + flores a los costados (Frame 424) |

## 5. Sistema visual

**Colores:**

| Uso | Valor |
| --- | --- |
| Coral | `#FD8477` |
| Fondo negro (todas las slides negras) | `#131313` |
| Texto negro | `#0A0A0A` |
| Blanco | `#EDEDEF` |
| Gris | `#9B9BA3` |
| Fondo claro (estilo HQ) | `#F2F1F1` |
| Tinta sobre claro | `#0E0E0E` |

**Ritmo de fondos:** blanco para desarrollo, negro para cambios de ritmo, coral para momentos fuertes. La portada, el equipo y el logo final usan el fondo claro con flores.

**Tipografías (corregidas por Gonza):**

| Uso | Fuente |
| --- | --- |
| Títulos | Plus Jakarta Sans |
| Textos | Manrope |
| Monoespaciada | Geist Mono |

Fredoka se usa solo en los paneles de TECHO.

**Componentes del estilo claro** (portados de la propuesta Boost del mismo repo):
- Flores blancas desde un sprite SVG (`#flor-trebol`, `#flor-4`).
- `.rayas`: líneas de 1px cada 26px.
- `.marco`: 4 puntos a 25px de las esquinas.
  - En el equipo, las cards se arman en una grilla que solapa 6px en ambos ejes, así los puntos vecinos coinciden y se ven como uno solo.
  - Funciona en 4, 2 y 1 columna.

**Rótulos:** verticales en mono a la izquierda ("Muecas · …" arriba, "Bardo" abajo) y número de slide abajo a la derecha.

## 6. Detalles de la slide 2 (la más trabajada)

**Lockup:**
- Se armó con los paths vectorizados del mockup (Frame 463), en lugar de texto.
- Está alineado ópticamente con los límites reales de los glifos:
  - "Somos" corrido −1,34 para alinear su borde izquierdo con el del logo.
  - "Potenciamos tu propósito." corrido +3,74 para alinear su borde derecho con el del logo.
- Ancho: `min(561px, 54.4vw)`, un 15% menos que la primera versión.
- Logo en blanco puro `#FFFFFF`.

**Capas:** los textos quedan por debajo de las imágenes y el logo por encima. Para eso el SVG está duplicado: la capa `.capa-txt` (z 0) muestra los textos y la capa `.capa-logo` (z 2) muestra el logo. El trail va en el medio (z 1).

**Trail:**
- Basado en "Image Motion Trail Effect" de Codrops (webflow.com/made-in-webflow/website/image-motion-trail-effect), versión **Classic**.
  - Cada 80px de recorrido del mouse aparece una imagen, sigue al cursor 0,4 s y después se desvanece y se achica.
  - Con el mouse quieto no queda ninguna.
  - Antes se probó la variante 7 "Persistance" y se descartó.
- Usa GSAP 3.12.5 desde cdnjs.
- Imágenes: 13 del portfolio en `deck/img/trail/` (webp, alrededor de 640px).
- Se apaga en pantallas táctiles y con `prefers-reduced-motion`.
- Licencia de Codrops: uso comercial libre; no se puede revender tal cual.

## 7. Infraestructura

**Repositorio:**
- Repo `propuestas-bardo`, carpeta `muecas-ia-OxNFFdvM/`.
- Push a `main` → deploy automático en Vercel a propuestas.bardo.bz.
- Solo se admiten deploys desde git.

**Recursos compartidos:**
- Las fotos del equipo salen de `assets/equipo/` del repo.
- La foto de Rama está en `img/rama.jpg`.

**Al enviar la propuesta al cliente** (no hecho todavía):
1. Registrarla en Supabase.
2. Agregar el script de tracking del template (`_template-deck`).
3. Sacar el comentario "BORRADOR INTERNO".
4. Reemplazar el mailto del botón por el flujo real de aceptación.

**Copia vieja:** hay una copia desactualizada del deck en el repo `bardo-bz/bardo-bz` (`propuestas/muecas-ia/`). La fuente de verdad es `propuestas-bardo`.

## 8. Pendientes y decisiones abiertas

- **Inversión:** completar el monto real (hoy "USD X.XXX").
- **Equipo:** revisar la bajada "El equipo que los va a acompañar". La propuso Claude para replicar la estructura del Frame 425; Gonza no la validó explícitamente.
- **Tipografías en otras propuestas:** la propuesta Boost y probablemente el template base tienen el mismo cruce (Manrope en títulos, Plus Jakarta en textos). Conviene corregirlo en el template para que no se siga propagando.
- **Tracking y aceptación:** pasarla a estado "enviada" (ver la sección 7).
- **Datos de TECHO:** el impacto y el desafío son simulados. Si se consiguen datos reales de Rama, reemplazarlos.
- **Skill de redacción:** usar `redaccion/correcciones-propuesta-ia-muecas.md` como punto de partida.

## 9. Cómo retomar con Claude

Prompt sugerido para la otra cuenta:

> Te paso el zip de una propuesta HTML de Bardo (deck de 24 slides) para Muecas sobre implementación de IA. Leé primero `README-SESION.md` y `redaccion/correcciones-propuesta-ia-muecas.md`. El deck está en `deck/index.html`. Quiero seguir iterándolo respetando el sistema visual y el tono que están documentados ahí.
