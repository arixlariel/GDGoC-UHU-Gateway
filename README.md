# GDGoC Universidad de Huelva — Gateway 🌐

Bienvenido al **repositorio principal** de nuestra web! Este proyecto aloja la portada institucional, la cual actúa a modo de gateway redirigiendo el resto de apartados con funciones más específicas y complejas. Dicha landing page cuenta con un **widget** custom sincronizado con nuestra **web de comunidad** en [Bevy](https://gdg.community.dev/gdg-on-campus-huelva-university-huelva-spain), desde la que extrae información y lleva siempre a display los detalles sobre nuestros próximos eventos

Este repositorio también es hogar para los **enlaces cortos** de la asociación, las **páginas de error** (404), las **páginas de mantenimiento** para todos los estilos visuales y la integración de tarjetas con **Open Graph** para redes de texto

---

## Índice

1. [Ecosistema](#1-ecosistema)
2. [Tecnologías e Integraciones](#2-tecnologías-e-integraciones)
3. [Estructura de Archivos](#3-estructura-de-archivos)
4. [Widget de Bevy](#4-widget-de-bevy)
5. [Protección ante caídas y modo mantenimiento](#5-protección-ante-caídas-y-modo-mantenimiento)
6. [SEO, posicionamiento y analítica](#6-seo-posicionamiento-y-analítica)
7. [Secretos y despliegue](#7-secretos-y-despliegue)

---

## 1. Ecosistema

La plataforma web de GDGoC UHU está dividida en **tres repositorios desacoplados** que conviven de forma transparente bajo el dominio base mediante arquitectura **multi-zone** (middleware) de **Vercel**:

| Ruta | Repositorio | Descripción |
| :--- | :--- | :--- |
| **`https://gdguhu.com/`** | **`GDGoC-UHU-Gateway`** | Landing institucional en estilo oficial de Google, widget de Bevy y routing |
| **`https://gdguhu.com/mantenimiento/*`** | **`GDGoC-UHU-Gateway`** | Páginas globales de mantenimiento, respetando estilos |
| **`https://gdguhu.com/404`** | **`GDGoC-UHU-Gateway`** | Páginas globales de error 404, respetando estilos |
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
  - Sitios estáticos ultrarrápidos con estilos CSS-first inline (`@tailwindcss/vite`), Web Components nativos (`<theme-switcher>`, `<bevy-event-widget>`), efectos de inclinación 3D, sincronización en build con la API pública de Bevy (`chapter_id = 3520`) y `sitemap.xml` unificado
  - **Fuente única de verdad (SSOT)**: `Header.astro`, `Footer.astro`, `BaseLayout.astro` y `global.css` viven exclusivamente en este repositorio. `GDGoC-UHU-OpenBadges` los sincroniza automáticamente durante su compilación para mantener *Zero CLS* sin duplicados
- **GitHub Actions (CI/CD, Cron Bevy y Monitor Uptime)**
  - Compilación, verificación de artefactos y despliegue automático a producción en cada `push` a `main`, además de sincronización programada con Bevy dos veces al día (`00:00` y `15:00 CET`)
  - **Monitor Uptime (`uptime-monitor.yml`)**: Comprueba cada 30 minutos la disponibilidad de los dominios principales (con 3 reintentos y anti-spam), avisando por correo a los organizadores (`monitor@gdguhu.com` → `gdgoc.huelva@gmail.com`) de cualquier caída y recuperación del servicio
- **Resend (Correo transaccional autenticado)**
  - Dominio `gdguhu.com` verificado en la región europea (`eu-west-1`) con registros **DKIM** (`resend._domainkey`), **SPF** (`send.gdguhu.com` MX/TXT) y verificación CNAME en Cloudflare DNS
  - Utilizado por el flujo automatizado de certificados para emitir correos oficiales desde `certificados@gdguhu.com` con `Reply-To` y copia oculta (`BCC`) a `gdgoc.huelva@gmail.com`
- **Open Graph (`1200×630` automatizado)**
  - Generación automática en cada build de tarjetas sociales PNG `1200×630` optimizadas (< 120 KB) mediante **Satori**, **Resvg (`@resvg/resvg-js`)**, **Plus Jakarta Sans** (`@fontsource`) y **Sharp**. Son compatibles con LinkedIn, WhatsApp, Telegram, Discord y X (Twitter)

---

## 3. Estructura de Archivos

```text
Gateway/
├── .github/
│   └── workflows/
│       ├── deploy.yml                   <-- CI/CD a Vercel + Cron diario a las 00:00 y 15:00 CET
│       └── uptime-monitor.yml           <-- Monitor de disponibilidad cada 30 min con alertas Resend
├── public/
│   ├── images/                          <-- Logotipos oficiales optimizados del GDGoC UHU
│   ├── apple-touch-icon.png / favicon.* <-- Iconos del portal oficial gdguhu.com
│   └── robots.txt                       <-- Directivas SEO y referencia al sitemap global
├── scripts/
│   ├── check-uptime.mjs                 <-- Comprobación HTTP con reintentos, anti-spam y alertas Resend
│   └── generate-og-images.mjs           <-- Genera /og/hub.png y /og/cybertrainer.png (1200×630)
├── src/
│   ├── components/
│   │   ├── Footer.astro                 <-- Pie unificado (SSOT) con hiperenlaces
│   │   ├── Header.astro                 <-- Cabecera unificada (SSOT) con <theme-switcher>
│   │   └── MaintenanceCard.astro        <-- Tarjeta común para las 3 vistas de mantenimiento
│   ├── config/
│   │   └── site.ts                      <-- Configuración centralizada de rutas, redes y LinkedIn
│   ├── layouts/
│   │   └── BaseLayout.astro             <-- Layout maestro (SSOT) con 5 estilos + SEO, Open Graph y print
│   ├── pages/
│   │   ├── mantenimiento/
│   │   │   ├── cybertrainer.astro       <-- Mantenimiento de Cyber Trainer (estilo Cyber)
│   │   │   ├── index.astro              <-- Mantenimiento de portada (estilo Google)
│   │   │   └── openbadges.astro         <-- Mantenimiento de Open Badges (estilo guardado)
│   │   ├── 404.astro                    <-- Página global 404 con buscador de certificados
│   │   ├── index.astro                  <-- Portada principal (https://gdguhu.com/) + <bevy-event-widget>
│   │   └── sitemap.xml.ts               <-- Sitemap global (sincronizado con Open Badges)
│   ├── styles/
│   │   └── global.css                   <-- Configuración CSS-first de Tailwind CSS 4 (@theme)
│   ├── utils/
│   │   └── bevyEvents.ts                <-- Cliente y formateador de eventos públicos de Bevy
│   └── env.d.ts                         <-- Declaraciones de tipos de Astro
├── .gitignore                           <-- Archivos y artefactos excluidos de Git
├── LICENSE                              <-- Licencia del repositorio
├── README.md                            <-- Documentación principal del proyecto
├── astro.config.mjs                     <-- Configuración Astro 5 + @tailwindcss/vite
├── middleware.js                        <-- Edge Routing Middleware (proxy CTFd, /evento, mantenimiento)
├── package.json                         <-- Dependencias y script npm run build
├── tsconfig.json                        <-- Configuración de TypeScript y alias @/*
└── vercel.json                          <-- Enlaces cortos 307, rewrites Multi-Zone y cabeceras
```

---

## 4. Widget de Bevy

La portada [`https://gdguhu.com/`](https://gdguhu.com/) muestra automáticamente la tarjeta **`Próximo evento`** siempre que exista un evento futuro publicado en nuestro capítulo oficial en la web de comunidad de Bevy (`chapter_id = 3520`)

- **Pre-renderizado automático (`00:00` y `15:00 CET`)**: El cron de `.github/workflows/deploy.yml` reconstruye la página dos veces al día para que cargue al instante sin saltos y con el contenido indexable
- **Refresco en tiempo real en el navegador (`<bevy-event-widget>`)**: El Web Component nativo `<bevy-event-widget>` consulta tras la carga inicial la API pública de Bevy (`cache: 'no-store'`), lo que actualiza inmediatamente toda la información para evitar confusiones

---

## 5. Protección ante caídas y modo mantenimiento

### Protección automática de Cyber Trainer
Si el servidor origen de CTFd (`origin-ctf.gdguhu.com`) tarda más de 15 segundos en responder, no lo hace o devuelve `502`/`503`/`504`, será `middleware.js` quien intercepte la respuesta automáticamente y muestre la página de mantenimiento Cyber (`HTTP 503`, `Retry-After: 50`) o una respuesta JSON `503` para llamadas `/cybertrainer/api/*`

### Activación manual del modo mantenimiento
En **Vercel → `gdgoc-uhu-gateway` → Settings → Environment Variables**, se debe configurar `MAINTENANCE_MODE`:

- `all`: Pone toda la web en mantenimiento
- `gateway`, `openbadges` o `cybertrainer` (o combinados separados por coma): Mantenimiento contenido
- `MAINTENANCE_BYPASS_KEY` (opcional): Añadiendo `?bypass=<clave>` a la URL, los organizadores pueden seguir navegando la web real mientras el resto ve el mantenimiento

(Los assets estáticos, `/.well-known/did.json` y `/api/badges/*` siguen accesibles durante el mantenimiento para no interrumpir los validadores externos)

---

## 6. SEO, posicionamiento y analítica

Toda la estrategia de posicionamiento e indexación de `gdguhu.com` se centraliza desde este repositorio para que Google y las redes sociales interpreten el ecosistema como un único portal coherente:

- **Metadatos, URL canónica y datos estructurados (`Schema.org`)**: `BaseLayout.astro` inyecta en todas las páginas `<title>`, `description`, `<link rel="canonical">`, directivas `robots` (`index, follow, max-image-preview:large`) y un grafo **JSON-LD** (`EducationalOrganization` + `WebSite`) que vincula el dominio con nuestras páginas oficiales de Bevy, LinkedIn e Instagram. En `/cybertrainer/*`, `middleware.js` inyecta además el `<link rel="canonical">` y el idioma (`lang`) al vuelo en el HTML de CTFd
- **Sitemap unificado (`sitemap.xml`) y `robots.txt`**: `src/pages/sitemap.xml.ts` genera en cada compilación (y en el cron diario) un mapa global para `gdguhu.com` con la portada, `/openbadges/`, `/cybertrainer/` y únicamente los certificados públicos de la vitrina obtenidos desde `/api/badges/showcase.json`. `public/robots.txt` habilita el rastreo y enlaza directamente a `https://gdguhu.com/sitemap.xml`
- **Control de indexación y privacidad (`noindex`)**: Las pantallas de mantenimiento (`/mantenimiento/*`), la redirección dinámica `/evento` (`X-Robots-Tag: noindex, nofollow`) y los certificados individuales de asistentes fuera de la vitrina pública llevan `noindex` para proteger datos personales y evitar indexar vistas temporales. Además, `www.gdguhu.com` redirige con `HTTP 308` permanente a `https://gdguhu.com` para consolidar la autoridad en un único dominio
- **Open Graph (`1200×630`) y rendimiento (*Core Web Vitals*)**: Cada sección expone etiquetas `og:*` y `twitter:card` (`summary_large_image`) con tarjetas PNG optimizadas (< 120 KB), combinadas con HTML estático pre-renderizado, estilos inline, fuentes no bloqueantes, caché inmutable de 1 año para assets y telemetría real sin cookies mediante **Vercel Web Analytics & Speed Insights**

---

## 7. Secretos y despliegue

### Secretos requeridos en GitHub Actions
- `VERCEL_TOKEN`: Token de despliegue de Vercel
- `VERCEL_ORG_ID`: Identificador del equipo/cuenta en Vercel
- `VERCEL_PROJECT_ID`: Identificador del proyecto (`gdgoc-uhu-gateway`) en Vercel
- `RESEND_API_KEY`: Clave de la API de Resend para poder enviar las alertas de caída y recuperación del monitor

### Despliegue local o publicación
```bash
git clone https://github.com/arixlariel/GDGoC-UHU-Gateway.git
npm install
npm run dev
```
Cualquier `push` a la rama `main` genera el sitio Astro, verifica `middleware.js`, compila las tarjetas Open Graph y despliega automáticamente a producción en `https://gdguhu.com/`
