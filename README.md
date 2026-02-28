# 🌸 Demo: Invitación Digital XV Años — Valentina Herrera

Invitación web digital para un evento ficticio de XV años. Demo funcional creado por **Gudino Dev**.

## 🚀 Ver en Vivo

**URL:** [catrin101.github.io/demo-xv-valentina](https://catrin101.github.io/demo-xv-valentina)

## ✨ Funcionalidades

- 📸 Hero con foto de portada full-screen
- ⏱️ Cuenta regresiva en tiempo real
- 📍 Botón de ubicación → Google Maps
- 🖼️ Galería de fotos responsive (2 col mobile / 3 col desktop)
- 👗 Código de vestimenta con paleta visual
- 💬 Confirmación de asistencia vía WhatsApp
- 🎵 Control de música de fondo
- ✨ Animaciones de entrada al hacer scroll
- 📱 100% responsive (mobile-first)

## 📂 Estructura

```
demo-xv-valentina/
├── index.html          ← Página completa (HTML + CSS + JS embebido)
├── README.md           ← Este archivo
├── eve/                ← Documentación de diseño y desarrollo
│   ├── 01_documento_desarrollo.md
│   ├── 02_documento_diseno.md
│   └── 03_stack_tecnico.md
└── assets/
    └── musica-fondo.mp3  ← Audio libre de royalties (opcional)
```

## 🛠️ Deploy

### GitHub Pages (recomendado)

```bash
git add .
git commit -m "Invitación XV Valentina"
git push origin main
# GitHub → Settings → Pages → Source: main / root → Save
```

### Netlify Drop (más rápido)

1. Ir a [netlify.com/drop](https://netlify.com/drop)
2. Arrastrar la carpeta del proyecto
3. ¡Listo!

## 🎨 Personalización

Para adaptar a otro evento, modificar en `index.html`:

| Dato | Buscar en el archivo |
|------|---------------------|
| Nombre | `Valentina` |
| Fecha del evento | `2025-06-15T19:00:00` |
| Lugar | `Salón El Jardín Real` |
| WhatsApp RSVP | `5216864602677` |
| Colores | Variables CSS en `:root` |
| Fotos | URLs de Unsplash en `<img>` |

---

*Gudino Dev · [catrin101.github.io](https://catrin101.github.io)*
