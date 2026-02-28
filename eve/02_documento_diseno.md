# 🎨 Documento de Diseño
## Demo: Invitación Web Digital — XV Años "Valentina"
**Gudino Dev** | Jose Enrique Gudino Gomez  
Versión: 1.0 | Febrero 2025

---

## 1. Concepto Visual

**Estilo:** Elegante romántico con toques modernos  
**Mood:** Sofisticado, cálido, femenino pero no infantil  
**Referencia visual:** Invitaciones de lujo estilo Pinterest — fondo oscuro con detalles dorados y florales

---

## 2. Paleta de Colores

| Rol | Color | Hex | Uso |
|-----|-------|-----|-----|
| Fondo principal | Negro cálido | `#0D0D0D` | Fondo de toda la página |
| Acento principal | Dorado | `#C9A84C` | Títulos, líneas decorativas, bordes |
| Acento secundario | Rosa palo | `#E8B4B8` | Subtítulos, detalles florales |
| Texto general | Blanco cálido | `#F5F0E8` | Párrafos y etiquetas |
| Superficie | Gris oscuro | `#1A1A1A` | Cards y secciones alternas |
| CTA WhatsApp | Verde | `#25D366` | Solo el botón de WhatsApp |

---

## 3. Tipografía

| Tipo | Fuente | Fuente alternativa | Uso |
|------|--------|--------------------|-----|
| Display | `Playfair Display` (Google Fonts) | serif | Nombre de la festejada, títulos principales |
| Cuerpo | `Lato` o `Montserrat` (Google Fonts) | sans-serif | Párrafos, etiquetas, botones |
| Decorativa | `Dancing Script` (Google Fonts) | cursive | Detalles como "Te invita a celebrar..." |

```html
<!-- Importar en <head> -->
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Dancing+Script:wght@600&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
```

---

## 4. Estructura de Secciones (Scroll vertical, una por una)

```
┌─────────────────────────────┐
│  [HERO]                     │
│  Foto de portada full-screen│
│  Nombre: "Valentina"        │
│  "Mis XV Años"              │
│  ↓ scroll indicator         │
└─────────────────────────────┘
┌─────────────────────────────┐
│  [CUENTA REGRESIVA]         │
│  Días | Horas | Min | Seg   │
└─────────────────────────────┘
┌─────────────────────────────┐
│  [DETALLES DEL EVENTO]      │
│  📅 Fecha y hora            │
│  📍 Lugar + botón Mapa      │
└─────────────────────────────┘
┌─────────────────────────────┐
│  [GALERÍA]                  │
│  Grid de fotos / Carousel   │
└─────────────────────────────┘
┌─────────────────────────────┐
│  [DRESS CODE]               │
│  Paleta de colores visual   │
│  Indicaciones de vestimenta │
└─────────────────────────────┘
┌─────────────────────────────┐
│  [CONFIRMACIÓN ASISTENCIA]  │
│  Botón WhatsApp (verde)     │
└─────────────────────────────┘
┌─────────────────────────────┐
│  [MÚSICA]                   │
│  Control flotante (esquina) │
└─────────────────────────────┘
```

---

## 5. Componentes UI

### 5.1 Hero Section
- Imagen full-screen con `object-fit: cover`
- Overlay gradiente de negro 40% para legibilidad
- Nombre en Playfair Display, tamaño grande, centrado
- Separador decorativo: línea dorada con ❧ en el centro
- Animación: fade-in al cargar (0.8s ease)

### 5.2 Cuenta Regresiva
- 4 bloques (Días / Horas / Minutos / Segundos)
- Números grandes en Playfair Display dorado
- Etiquetas en Lato blanco, uppercase, tracking amplio
- Fondo semi-transparente oscuro

### 5.3 Galería
- Grid de 2 columnas en mobile, 3 en desktop
- Hover effect: zoom suave 1.05x
- Fotos con `border-radius: 4px` y borde dorado sutil
- **Imágenes a usar (Unsplash CDN, copiar URLs directamente):**

```
Foto 1 – Retrato: https://images.unsplash.com/photo-1516726817505-f5ed825624d8?w=600
Foto 2 – Vestido: https://images.unsplash.com/photo-1549298222-1c26cbbe4e35?w=600
Foto 3 – Flores:  https://images.unsplash.com/photo-1490750967868-88df5691cc7e?w=600
Foto 4 – Salón:   https://images.unsplash.com/photo-1464366400600-7168b8af9bc3?w=600
Foto 5 – Tiara:   https://images.unsplash.com/photo-1583397786765-64836b3e0b74?w=600
Foto 6 – Globos:  https://images.unsplash.com/photo-1527529482837-4698179dc6ce?w=600
```

> **Imagen de Hero (portada):**
> ```
> https://images.unsplash.com/photo-1515934751635-c81c6bc9a2d8?w=1200
> ```
> (Quinceañera / joven elegante con vestido — ajustar si Unsplash lo cambia)

### 5.4 Dress Code
- Título: "Código de Vestimenta"
- 3–4 círculos de colores con etiqueta debajo (Rosa, Dorado, Blanco, Negro)
- Texto: "Formal. Les pedimos evitar el color blanco y rojo."
- Ícono de vestido/traje con emoji o SVG simple

### 5.5 Botones CTA

```css
/* Botón principal (Ubicación) */
.btn-location {
  background: transparent;
  border: 2px solid #C9A84C;
  color: #C9A84C;
  padding: 14px 32px;
  border-radius: 2px;
  letter-spacing: 2px;
  text-transform: uppercase;
  font-family: 'Lato', sans-serif;
  font-size: 13px;
}

/* Botón WhatsApp */
.btn-whatsapp {
  background: #25D366;
  color: white;
  border: none;
  padding: 16px 40px;
  border-radius: 50px;
  font-size: 16px;
  font-weight: 700;
  box-shadow: 0 4px 20px rgba(37, 211, 102, 0.4);
}
```

### 5.6 Control de Música
- Posición: `fixed`, esquina inferior derecha
- Ícono de nota musical / ▶ ⏸
- Circular, 52px x 52px, fondo dorado
- Al dar play, el ícono cambia suavemente

---

## 6. Animaciones

| Elemento | Animación | Duración |
|----------|-----------|----------|
| Hero texto | Fade in + slide up | 0.8s |
| Secciones al hacer scroll | Fade in (Intersection Observer) | 0.6s |
| Hover en fotos galería | Scale 1.05 | 0.3s |
| Botones hover | Brillo + ligero scale | 0.2s |
| Cuenta regresiva | Flip de números | 0.4s |

---

## 7. Responsive Breakpoints

```css
/* Mobile first */
/* Base: 0px → 767px (mobile) */
/* Tablet: 768px → 1023px */
/* Desktop: 1024px+ */
```

- **Mobile:** columna única, fuentes reducidas 15%, galería 2 col
- **Tablet:** galería 2–3 col, secciones más amplias
- **Desktop:** layout centrado max-width 900px, galería 3 col

---

## 8. Recursos de Audio

Música libre de royalties recomendada (Pixabay — descarga gratuita y legal):
- Buscar: `pixabay.com/music` → "romantic piano" o "elegant waltz"
- Descargar MP3 y subir al repo de GitHub
- Formato recomendado: MP3, máximo 3 MB

**Alternativa sin descarga:** Usar la Web Audio API para generar tonos ambientales simples (no requiere archivo).

---

*Gudino Dev | catrin101.github.io*
