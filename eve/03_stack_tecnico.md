# ⚙️ Stack Técnico
## Demo: Invitación Web Digital — XV Años
**Gudino Dev** | Jose Enrique Gudino Gomez  
Versión: 1.0 | Febrero 2025

---

## 1. Filosofía del Stack

> **"Máxima velocidad de entrega, cero costos, máxima compatibilidad."**

Para el demo y para el producto final con clientes de la agencia, se prioriza:

- ✅ Vanilla (sin frameworks) — sin tiempo de compilación, sin dependencias frágiles
- ✅ Un solo archivo `index.html` — fácil de entregar, editar y desplegar
- ✅ CDN gratuitos para librerías — sin npm, sin build tools
- ✅ Hosting gratuito — GitHub Pages o Netlify
- ✅ Imágenes externas vía URL — sin subir assets pesados al repo

---

## 2. Stack Completo

### Frontend

| Capa | Tecnología | Versión | Por qué |
|------|-----------|---------|---------|
| Estructura | HTML5 semántico | — | Estándar, sin dependencias |
| Estilos | CSS3 + Custom Properties | — | Variables CSS para temas fáciles de cambiar por evento |
| Lógica | JavaScript ES6+ Vanilla | — | Nativo del browser, cero overhead |
| Fuentes | Google Fonts (CDN) | — | Gratuito, rápido, amplia variedad |
| Íconos | Font Awesome (CDN) | 6.x | Íconos de WhatsApp, ubicación, música |

```html
<!-- CDNs requeridos en <head> -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Dancing+Script:wght@600&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
```

### Funcionalidades JavaScript Clave

| Feature | Implementación | Librería |
|---------|---------------|---------|
| Cuenta regresiva | `setInterval` + Date API | Nativa |
| Animaciones al scroll | `IntersectionObserver` | Nativa |
| Control de música | `HTMLAudioElement` API | Nativa |
| Galería touch | CSS scroll-snap | Nativa |
| WhatsApp link | URL scheme `wa.me/` | Nativa |
| Google Maps | Link a `maps.google.com` | Externa |

---

## 3. Hosting — Comparativa de Opciones Gratuitas

| Opción | Velocidad de deploy | URL personalizable | Dominio propio | Recomendado para |
|--------|--------------------|--------------------|---------------|-----------------|
| **GitHub Pages** | ⭐⭐⭐ (3–5 min) | Sí (repo name) | Sí (gratis) | Demo + producción |
| **Netlify Drop** | ⭐⭐⭐⭐⭐ (< 1 min) | Sí (random o custom) | Sí (gratis) | Demo rápido |
| **Vercel** | ⭐⭐⭐ (via CLI/GitHub) | Sí | Sí (gratis) | Alternativa |
| Tiiny.host | ⭐⭐⭐⭐ (< 1 min) | Limitado | No (plan gratis) | Solo mostrar demo |

**Recomendación para el demo inicial:** Netlify Drop (netlify.com/drop)  
**Recomendación para producción/clientes:** GitHub Pages con dominio propio del cliente

---

## 4. Estrategia de Imágenes

### Para el Demo
Imágenes cargadas directamente desde **Unsplash CDN** — sin descarga ni hosting:

```html
<!-- Hero: solo cambiar la URL por foto del festejado/a -->
<img src="https://images.unsplash.com/photo-1515934751635-c81c6bc9a2d8?w=1200&q=80" 
     alt="Valentina" 
     loading="lazy">
```

**Parámetros de optimización Unsplash:**
- `?w=1200` — ancho máximo en px
- `?w=600&q=70` — galería, calidad reducida para velocidad
- `&auto=format` — formato óptimo automático (WebP si disponible)

### Para Producción (Clientes Reales)
- Cliente entrega fotos por WhatsApp o formulario
- Comprimir con **Squoosh** (squoosh.app) antes de subir — gratuito, online
- Subir al repositorio del cliente o a Cloudinary (plan gratuito: 25 GB)
- Target: < 200 KB por imagen para carga rápida en señal débil

---

## 5. Audio

### Para el Demo
```html
<!-- Audio libre de royalties desde GitHub mismo o Pixabay -->
<audio id="bgMusic" loop>
  <source src="musica-fondo.mp3" type="audio/mpeg">
</audio>
```

**Fuentes de música gratuita y legal:**
- `pixabay.com/music` — buscar "romantic piano", "elegant"
- `freemusicarchive.org` — licencias Creative Commons
- `incompetech.com` — Kevin MacLeod, uso libre con atribución

**Consideración importante:** Los navegadores modernos bloquean autoplay. El control de música debe ser activado manualmente por el usuario (botón visible).

---

## 6. Estructura del Archivo `index.html`

```
index.html
├── <head>
│   ├── Meta tags (viewport, charset, OG para preview en WhatsApp)
│   ├── Google Fonts
│   ├── Font Awesome
│   └── <style> — todo el CSS embebido
│
├── <body>
│   ├── #hero
│   ├── #countdown
│   ├── #detalles
│   ├── #galeria
│   ├── #dresscode
│   ├── #confirmacion
│   └── #music-control (fixed)
│
└── <script> — todo el JS embebido
    ├── Cuenta regresiva
    ├── Intersection Observer (animaciones)
    └── Control de audio
```

---

## 7. Meta Tags para Preview en WhatsApp/Redes

```html
<!-- OG Tags — permiten preview rico cuando se comparte el link -->
<meta property="og:title" content="XV Años Valentina Herrera 🌸">
<meta property="og:description" content="Te invito a celebrar mis XV años. 15 de Junio 2025">
<meta property="og:image" content="[URL foto hero]">
<meta property="og:url" content="[URL del demo]">
<meta name="theme-color" content="#C9A84C">
```

Esto hace que cuando el cliente envíe el link por WhatsApp, se muestre una preview atractiva con foto, título y descripción.

---

## 8. Flujo de Entrega al Cliente Final (Agencia)

```
Agencia envía materiales
        ↓
[Checklist de materiales]
• Fotos (mínimo 6, preferente JPG/PNG)
• Nombre completo del festejado/a
• Fecha, hora y lugar del evento
• Música deseada (o confirmar genérica)
• Número WhatsApp para RSVP
• Link Google Maps del salón
• Colores de vestimenta
        ↓
Gudino Dev recibe y confirma
        ↓
Desarrollo: 24–48 horas
        ↓
Deploy en GitHub Pages del cliente
        ↓
Entrega de URL + instrucciones básicas
        ↓
Revisiones: máx 2 rondas incluidas
```

---

## 9. Escalabilidad del Modelo

Para manejar carga semanal de la agencia eficientemente:

- **Plantilla base por tipo de evento** (XV, boda, bautizo) con variables CSS
- **Checklist de materiales** estandarizado para reducir ida y vuelta
- **Repositorio template** en GitHub — clonar y personalizar en < 1 hora
- A futuro: formulario de captura de datos → genera invitación semi-automática

---

## 10. Estimado de Tiempos por Invitación

| Tarea | Tiempo estimado |
|-------|----------------|
| Clonar template + personalizar datos | 20 min |
| Adaptar imágenes y optimizar | 15 min |
| Ajustes de diseño / colores | 20 min |
| Deploy y pruebas | 10 min |
| **Total por invitación (con template)** | **~65 minutos** |

> Con volumen de 8+ invitaciones/mes el modelo es altamente eficiente y rentable.

---

*Gudino Dev | catrin101.github.io | (+52) 686 460 2677*
