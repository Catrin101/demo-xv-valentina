# 📋 Documento de Desarrollo
## Demo: Invitación Web Digital — XV Años (Ficticio)
**Gudino Dev** | Jose Enrique Gudino Gomez  
Versión: 1.0 | Febrero 2025

---

## 1. Objetivo del Demo

Crear una invitación web digital funcional para un evento de XV años ficticio que demuestre al cliente (agencia de invitaciones) todas las funcionalidades que ofrece Gudino Dev. El demo debe ser:

- Visualmente impactante desde el primer segundo
- 100% responsive (mobile-first)
- Rápido de cargar incluso con señal débil
- Levantado en hosting gratuito en menos de 30 minutos

---

## 2. Funcionalidades a Implementar

| # | Funcionalidad | Estado en Demo | Notas |
|---|---------------|---------------|-------|
| 1 | Hero / foto principal de la festejada | ✅ Funcional | Imagen de stock Unsplash |
| 2 | Galería de fotografías | ✅ Funcional | 4–6 fotos de stock |
| 3 | Música de fondo | ✅ Funcional | Audio libre de royalties |
| 4 | Botón de ubicación → Google Maps | ✅ Funcional | Link a ubicación ficticia |
| 5 | Botón RSVP via WhatsApp | ✅ Funcional | Número de demo configurado |
| 6 | Código de vestimenta | ✅ Funcional | Sección visual con iconos |
| 7 | Cuenta regresiva al evento | ✅ Funcional | Fecha ficticia futura |
| 8 | Diseño responsivo | ✅ Funcional | Mobile-first CSS |
| 9 | Animaciones de entrada | ✅ Funcional | CSS Intersection Observer |

---

## 3. Datos Ficticios del Evento

```
Nombre:         Valentina Herrera González
Evento:         XV Años
Fecha:          15 de Junio de 2025, 7:00 PM
Lugar:          Salón El Jardín Real, Mexicali, B.C.
Dress Code:     Formal — Paleta de colores: rosa y dorado
WhatsApp RSVP:  +52 686 460 2677 (número real de Gudino Dev)
```

---

## 4. Estructura de Archivos

```
demo-xv-valentina/
│
├── index.html          ← Página principal (todo en un solo archivo)
├── README.md           ← Instrucciones de despliegue
└── assets/             ← Solo si se usan imágenes locales (opcional)
```

> **Nota:** Para máxima portabilidad y velocidad de deploy, todo el CSS y JS va embebido en `index.html`. Las imágenes se cargan desde Unsplash CDN directamente.

---

## 5. Flujo de Desarrollo

1. **Crear `index.html`** con estructura completa (HTML + CSS + JS en un solo archivo)
2. **Validar** en mobile (Chrome DevTools → modo iPhone)
3. **Crear repositorio** en GitHub
4. **Activar GitHub Pages** (Settings → Pages → Deploy from main)
5. **Obtener URL pública** y enviar al cliente vía Messenger

**Tiempo estimado de desarrollo:** 3–5 horas  
**Tiempo estimado de deploy:** 5 minutos

---

## 6. Hosting — GitHub Pages (Gratuito)

### Requisitos
- Cuenta GitHub gratuita (ya existente: `catrin101`)
- Repositorio público

### Pasos de Deploy
```bash
# 1. Crear repo en github.com → "demo-xv-valentina" (público)
# 2. Subir index.html
git init
git add .
git commit -m "Demo invitación XV Valentina"
git branch -M main
git remote add origin https://github.com/catrin101/demo-xv-valentina.git
git push -u origin main

# 3. Activar GitHub Pages
# GitHub → Settings → Pages → Source: main / root → Save
# URL resultante: https://catrin101.github.io/demo-xv-valentina
```

### Alternativa: Netlify Drop (aún más rápido)
- Ir a **netlify.com/drop**
- Arrastrar la carpeta `demo-xv-valentina/`
- Obtener URL en menos de 60 segundos
- No requiere cuenta (aunque se recomienda crear una gratis)

---

## 7. Restricciones Técnicas

- **Sin frameworks pesados** — Vanilla HTML/CSS/JS únicamente
- **Sin backend** — Todo estático
- **Sin dependencias de pago** — Librerías CDN gratuitas únicamente
- **Peso máximo objetivo:** < 500 KB total (excluyendo imágenes externas)
- **Imágenes:** Cargadas desde Unsplash CDN (sin descarga local necesaria)

---

## 8. Criterios de Éxito del Demo

- [ ] Abre correctamente en celular en menos de 3 segundos con 4G
- [ ] La cuenta regresiva funciona en tiempo real
- [ ] El botón de WhatsApp abre la app con mensaje prellenado
- [ ] El botón de ubicación abre Google Maps
- [ ] La galería es swipeable en touch
- [ ] La música se puede activar/desactivar
- [ ] Se ve bien en iOS Safari y Android Chrome

---

*Gudino Dev | catrin101.github.io*
