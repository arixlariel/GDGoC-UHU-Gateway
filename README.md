# GDGoC Universidad de Huelva — Gateway

Bienvenido al **repositorio principal** de nuestra web! Este proyecto aloja la portada institucional, la cual actúa a modo de gateway al redirigir el resto de apartados con funciones más específicas y complejas. La landing cuenta con un **widget** custom sincronizado con nuestra **web de comunidad** en [Bevy](https://gdg.community.dev/gdg-on-campus-huelva-university-huelva-spain), desde la que extrae información y pone siempre en display los detalles sobre nuestros próximos eventos.

Este repositorio también es hogar para los **enlaces cortos** de la asociación, las **páginas de error** (404), las **páginas de mantenimiento** para todos los estilos visuales y la integración de tarjetas con **Open Graph** para redes de texto.

---

## Índice

1. [Ecosistema](#1-ecosistema)
2. [Tecnologías e Integraciones](#2-tecnologías-e-integraciones)
3. [Estructura de Archivos](#3-estructura-de-archivos)
4. [Eventos automáticos de Bevy en la portada](#4-eventos-automáticos-de-bevy-en-la-portada)
5. [Enlaces cortos permanentes y `/evento` dinámico](#5-enlaces-cortos-permanentes-y-evento-dinámico)
6. [Tarjetas Open Graph (`1200×630`)](#6-tarjetas-open-graph-1200630)
7. [Modo mantenimiento multi-estilo y protección ante caídas](#7-modo-mantenimiento-multi-estilo-y-protección-ante-caídas)
8. [Infraestructura, DNS, Correo (`Resend`) y Despliegue](#8-infraestructura-dns-correo-resend-y-despliegue)

---

## 1. Ecosistema

La plataforma web de GDGoC UHU está dividida en **tres repositorios desacoplados** que conviven de forma transparente bajo el dominio base mediante arquitectura **multi-zone** (middleware) de **Vercel**:

| Ruta | Repositorio | Descripción |
| :--- | :--- | :--- |
| **`https://gdguhu.com/`** | **`GDGoC-UHU-Gateway`** | Landing institucional en estilo oficial de Google, widget de Bevy y routing |
| **`https://gdguhu.com/mantenimiento/*`** | **`GDGoC-UHU-Gateway`** | Páginas globales de mantenimiento, respetando estilos |
| **`https://gdguhu.com/404/*`** | **`GDGoC-UHU-Gateway`** | Páginas globales de error 404, respetando estilos |
| **`https://gdguhu.com/comunidad`**, **`/bevy`**, **`/evento`**, **`/badges`**, **`/certificados`**, **`/ctf`**, **`/ctfs`**, **`/ctfd`**, **`/instagram`**, **`/ig`**, **`/linkedin`**, **`/in`** | **`GDGoC-UHU-Gateway`** | Redirecciones `HTTP 307` en `vercel.json`, redirección dinámica a Bevy en `middleware.js` |
| **`https://gdguhu.com/openbadges/`**, **`/cert/*`**, **`/api/badges/*`**, **`/.well-known/did.json`** | **[`GDGoC-UHU-OpenBadges`](https://github.com/arixlariel/GDGoC-UHU-OpenBadges)** | Proyecto Vercel independiente con un sistema de emisión de certificados Open Badges 2.0 & 3.0 de **1EdTech Global** |
| **`https://gdguhu.com/cybertrainer/`** | **[`GDGoC-UHU-CyberTrainer`](https://github.com/arixlariel/GDGoC-UHU-CyberTrainer)** | Sistema de entrenamiento en CTFs mediante la competición, integrado vía una instancia altamente modificada del sistema CTFd junto a otras universidades |

---

## 2. Tecnologías e Integraciones

- **Cloudflare (DNS-only, Email Routing y DMARC)**
  - Gestión autoritativa del dominio `gdguhu.com` en modo DNS-only, garantizando acceso directo sin interferencias de bloqueos por IP compartidas (La Liga)
  - **Email Routing**: Redirige los envíos y respuestas recibidos en `certificados@gdguhu.com` directamente a la bandeja de `gdgoc.huelva@gmail.com`
  - Registro **DMARC** (`_dmarc.gdguhu.com`) publicado en DNS para blindar la suplantación del dominio
- **Vercel (Hosting, Multi-Zone Rewrites y Edge Routing Middleware)**
  - Despliegue atómico sobre la red Edge global de Vercel, con certificados SSL automáticos para `gdguhu.com` y redirección `308` desde `www.gdguhu.com`
  - **`vercel.json`**: Define las redirecciones cortas `HTTP 307`, los `rewrites` Multi-Zone, las cabeceras de seguridad y la caché inmutable de 1 año para assets estáticos
  - **`middleware.js`** (`@vercel/functions`): Ejecuta el proxy inverso de `/cybertrainer/*`, la redirección en vivo de `/evento` hacia Bevy y el interruptor de modo mantenimiento global o por sección
  - **Vercel Web Analytics & Speed Insights**: Telemetría sin cookies (RGPD-friendly) y medición real de *Core Web Vitals* en el panel de `gdgoc-uhu-gateway` para todo `gdguhu.com`
- **Astro 5, Tailwind CSS 4, Web Components y Bevy API**
  - Sitios estáticos ultrarrápidos con estilos CSS-first inline (`@tailwindcss/vite`), Web Components nativos (`<theme-switcher>`, `<bevy-event-widget>`), efectos de inclinación 3D, sincronización en build y en vivo con la API pública de Bevy (`chapter_id = 3520`) y `sitemap.xml` unificado
  - **Fuente única de verdad (SSOT) del shell compartido**: `Header.astro`, `Footer.astro`, `BaseLayout.astro` y `global.css` viven exclusivamente en este repositorio y `GDGoC-UHU-OpenBadges` los sincroniza automáticamente durante su compilación para mantener cero duplicación y *Zero CLS*
- **GitHub Actions (CI/CD, Cron Bevy y Monitor Uptime)**
  - Compilación, verificación de artefactos y despliegue automático a producción en cada `push` a `main`, además de sincronización programada con Bevy dos veces al día (`00:00` y `15:00 CET`)
  - **Monitor Uptime (`uptime-monitor.yml`)**: Comprueba cada 30 minutos la disponibilidad de los dominios principales (con 3 reintentos y anti-spam), avisando por correo a los organizadores (`monitor@gdguhu.com` → `gdgoc.huelva@gmail.com`) de cualquier caída y recuperación del servicio
- **Resend (Correo transaccional autenticado)**
  - Dominio `gdguhu.com` verificado en la región europea (`eu-west-1`) con registros **DKIM** (`resend._domainkey`), **SPF** (`send.gdguhu.com` MX/TXT) y verificación CNAME en Cloudflare DNS
  - Utilizado por el flujo automatizado de certificados para emitir correos oficiales desde `certificados@gdguhu.com` con `Reply-To` y copia oculta (`BCC`) a `gdgoc.huelva@gmail.com`
- **Open Graph (`1200×630` automatizado)**
  - Generación automática en cada build de tarjetas sociales PNG `1200×630` optimizadas (< 120 KB) mediante **Satori**, **Resvg (`@resvg/resvg-js`)**, **Plus Jakarta Sans** (`@fontsource`) y **Sharp**. Son compatibles con LinkedIn, WhatsApp, Telegram, Discord y Twitter (X)

---

## 3. Estructura de Archivos

```text
Gateway/
├── .github/
│   └── workflows/
│       ├── deploy.yml                   <-- CI/CD a Vercel + cron diario 00:00 y 15:00 CET
│       └── uptime-monitor.yml           <-- Monitor de disponibilidad cada 30 min con alertas Resend
├── public/
│   ├── favicon.* / apple-touch-icon.png <-- Iconos del portal oficial gdguhu.com
│   ├── robots.txt                       <-- Directivas SEO y referencia al sitemap global
│   └── images/                          <-- Logotipos oficiales optimizados de GDGoC UHU
├── scripts/
│   ├── generate-og-images.mjs           <-- Genera /og/hub.png y /og/cybertrainer.png (1200×630)
│   └── check-uptime.mjs                 <-- Comprobación HTTP con reintentos, anti-spam y alertas Resend
├── src/
│   ├── components/
│   │   ├── Header.astro                 <-- Cabecera unificada (SSOT) con candados y `<theme-switcher>`
│   │   ├── Footer.astro                 <-- Pie institucional unificado (SSOT) en todo el ecosistema
│   │   └── MaintenanceCard.astro        <-- Tarjeta común para las 3 vistas de mantenimiento
│   ├── config/
│   │   └── site.ts                      <-- Configuración centralizada de rutas, redes y LinkedIn
│   ├── layouts/
│   │   └── BaseLayout.astro             <-- Layout maestro (SSOT) con 5 temas, SEO, Open Graph y print
│   ├── styles/
│   │   └── global.css                   <-- Configuración CSS-first de Tailwind CSS 4 (`@theme`)
│   ├── pages/
│   │   ├── index.astro                  <-- Portada principal (https://gdguhu.com/) + `<bevy-event-widget>`
│   │   ├── 404.astro                    <-- Página global 404 con buscador de certificados
│   │   ├── sitemap.xml.ts               <-- Sitemap global (sincronizado con Open Badges)
│   │   └── mantenimiento/
│   │       ├── index.astro              <-- Mantenimiento de portada (estilo Google con candado)
│   │       ├── openbadges.astro         <-- Mantenimiento Open Badges (tema guardado / candado cert)
│   │       └── cybertrainer.astro       <-- Mantenimiento Cyber Trainer (estilo Cyber con candado)
│   └── utils/
│       └── bevyEvents.ts                <-- Cliente y formateador de eventos públicos de Bevy
├── middleware.js                        <-- Edge Middleware (proxy CTFd, /evento, mantenimiento)
├── vercel.json                          <-- Enlaces cortos 307, rewrites Multi-Zone y cabeceras
├── astro.config.mjs                     <-- Configuración Astro 5 + `@tailwindcss/vite`
└── package.json                         <-- Dependencias y script `npm run build`
```

---

## 4. Eventos automáticos de Bevy en la portada

La portada [`https://gdguhu.com/`](https://gdguhu.com/) muestra automáticamente una tarjeta **«Próximo evento»** siempre que exista un evento futuro publicado en nuestro capítulo oficial de Bevy (`chapter_id = 3520`):

- **Pre-renderizado automático (`00:00` y `15:00 CET`)**: el cron de `.github/workflows/deploy.yml` reconstruye la página dos veces al día para que cargue al instante sin saltos visuales (*Zero CLS*) y con el contenido indexable para buscadores.
- **Refresco en tiempo real en navegador (`<bevy-event-widget>`)**: Tras la carga inicial, el Web Component nativo `<bevy-event-widget>` consulta directamente la API pública de Bevy (`cache: 'no-store'`), actualizando inmediatamente cambios de título, fecha o descripción y ocultando la tarjeta en cuanto el evento finaliza.

---

## 5. Enlaces cortos permanentes y `/evento` dinámico

Todos los enlaces cortos devuelven **HTTP 307 temporal** para que ningún navegador ni lector QR cachee de forma permanente un destino antiguo si algún día cambia un usuario de red social o un enlace de evento:

| Enlace corto | Destino actual | Gestión |
| :--- | :--- | :--- |
| `gdguhu.com/ig` · `gdguhu.com/instagram` | `https://www.instagram.com/gdgoc.huelva/` | Estático en `vercel.json` |
| `gdguhu.com/linkedin` · `gdguhu.com/in` | `https://www.linkedin.com/company/gdgoc-huelva` | Estático en `vercel.json` |
| `gdguhu.com/comunidad` · `gdguhu.com/bevy` | Página oficial de la comunidad en Bevy | Estático en `vercel.json` |
| `gdguhu.com/ctf` · `gdguhu.com/ctfs` · `gdguhu.com/ctfd` | `https://gdguhu.com/cybertrainer/` | Estático en `vercel.json` |
| `gdguhu.com/badges` · `gdguhu.com/certificados` · `gdguhu.com/openbadges` | `https://gdguhu.com/openbadges/` | Estático en `vercel.json` |
| `gdguhu.com/evento` | Próximo evento activo en Bevy *(o comunidad si no hay ninguno)* | Dinámico en vivo en `middleware.js` |

---

## 6. Tarjetas Open Graph (`1200×630`)

Cada sección del ecosistema dispone de una tarjeta panorámica **Open Graph `1200×630` PNG** optimizada (< 120 KB) para vistas previas en LinkedIn, WhatsApp, Telegram, Discord y X:

- **`https://gdguhu.com/og/hub.png`** — Portada oficial `gdguhu.com` (generada en este repositorio).
- **`https://gdguhu.com/og/cybertrainer.png`** — Plataforma Cyber Trainer estilo Cyber neón (generada en este repositorio).
- **`https://gdguhu.com/og/openbadges.png`** y **`https://gdguhu.com/og/cert/<ID>.png`** — Portal Open Badges y tarjeta personalizada para cada certificado (generadas en `GDGoC-UHU-OpenBadges` y servidas bajo `gdguhu.com` vía Multi-Zone).

---

## 7. Modo mantenimiento multi-estilo y protección ante caídas

### --- Protección automática de Cyber Trainer
Si el servidor CTFd origen (`origin-ctf.gdguhu.com`) tarda más de 12 segundos, no responde o devuelve `502`/`503`/`504`, `middleware.js` intercepta la respuesta automáticamente y muestra la página de mantenimiento Cyber (`HTTP 503`, `Retry-After: 120`) o una respuesta JSON `503` para llamadas `/cybertrainer/api/*`.

### --- Activación manual desde Vercel (`MAINTENANCE_MODE`)
En **Vercel → Proyecto `gdgoc-uhu-gateway` → Settings → Environment Variables**, basta configurar la variable `MAINTENANCE_MODE`:

- `all`: pone toda la web en mantenimiento respetando cada estilo y candado.
- `hub`, `openbadges` o `cybertrainer` (o combinados separados por coma, ej. `openbadges,cybertrainer`): pausa únicamente las secciones indicadas.
- `MAINTENANCE_BYPASS_KEY` *(opcional)*: añadiendo `?bypass=<clave>` a la URL, los organizadores pueden seguir navegando la web real mientras el resto ve el mantenimiento.

Comportamiento visual respetado en cada apartado:
- **`/`**: estilo oficial **Google fijo con candado** (`/mantenimiento/`), sin sobrescribir la preferencia del usuario.
- **`/openbadges/*`**: conserva el **tema elegido por el usuario** con el desplegable activo; si el visitante accedía a un certificado concreto (`/openbadges/cert/<ID>/`), bloquea la vista en el estilo exacto de ese certificado con su candado (`/mantenimiento/openbadges/`).
- **`/cybertrainer/*`**: estilo **Cyber neón fijo con candado** (`/mantenimiento/cybertrainer/`).

*(Los assets estáticos, `/.well-known/did.json` y `/api/badges/*` siguen accesibles durante el mantenimiento para no interrumpir validadores externos.)*

---

## 8. Infraestructura, DNS, Correo (`Resend`) y Despliegue

### --- Secretos requeridos en GitHub Actions (`Settings -> Secrets and variables -> Actions`)
- `VERCEL_TOKEN`: token de despliegue de Vercel.
- `VERCEL_ORG_ID`: identificador del equipo/cuenta en Vercel.
- `VERCEL_PROJECT_ID`: identificador del proyecto `gdgoc-uhu-gateway` en Vercel.
- `RESEND_API_KEY`: clave de API de Resend para enviar alertas de caída y recuperación del monitor de disponibilidad.

### --- Despliegue local o publicación
```bash
git clone https://github.com/arixlariel/GDGoC-UHU-Gateway.git
npm install
npm run dev
```
Cualquier `push` a la rama `main` compila las tarjetas Open Graph, genera el sitio Astro, verifica `middleware.js` y despliega automáticamente a producción en `https://gdguhu.com/`.
