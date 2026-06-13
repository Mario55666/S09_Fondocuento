# 📚 Fondos de Cuentos — Guía Interactiva de Diseño

Aplicación web educativa para el desarrollo de habilidades en el diseño de fondos de páginas para cuentos utilizando la técnica de marcadores.

---

## 🎯 Objetivo del aprendizaje

Desarrollar habilidades en el diseño de fondos de páginas para cuentos utilizando marcadores, complementados con otras herramientas, asegurando la aplicación de colores y estilos acordes a una presentación profesional y artística.

---

## 📁 Estructura del proyecto

```
fondos-cuentos/
└── fondos-de-cuentos.html   ← Archivo único de la aplicación
```

La app es un único archivo HTML autocontenido. No requiere instalación, servidor ni dependencias locales.

---

## 🌐 Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 semántico | Estructura accesible y navegable por teclado |
| CSS3 con variables OKLCH | Sistema de diseño con modo claro/oscuro |
| JavaScript vanilla | Lógica de tabs, acordeón, checklist y cuestionario |
| Google Fonts | Tipografías: Fraunces (display) + DM Sans (cuerpo) |
| Lucide Icons (CDN) | Iconografía consistente |
| YouTube Embed API | Videos tutoriales incrustados |

---

## 📐 Secciones de la aplicación

| Sección | ID | Descripción |
|---|---|---|
| Hero | `#hero` | Presentación general con imagen ilustrativa |
| Objetivo | `#objetivo` | Meta de aprendizaje y competencias clave |
| Materiales | `#materiales` | Lista de insumos y comparativa de formatos de lámina |
| Cantidad de páginas | `#paginas` | Rango permitido: mínimo 8, máximo 12 páginas |
| Paso a paso | `#pasos` | 6 pasos secuenciales con consejos integrados |
| Técnicas | `#tecnicas` | 9 técnicas en 3 pestañas con muestra visual y enlace a YouTube |
| Videos | `#videos` | 4 tutoriales sobre perspectiva invertida (Reverse Perspective) |
| Checklist | `#checklist` | 14 ítems de seguimiento con barra de progreso |
| Consejos | `#consejos` | 5 acordeones con mejores prácticas |
| Limitantes | `#limitantes` | Qué está permitido y qué no en el diseño de fondos |
| Cuestionario | `#cuestionario` | Formulario de evaluación con envío al docente |

---

## 🎨 Sistema de diseño

- **Paleta:** Terracota (`#b05a1e`) como acento primario, verde (`#2e7d5e`) como acento secundario
- **Tipografía:** Fraunces (serif itálica, para títulos) + DM Sans (sans-serif, para cuerpo)
- **Modo oscuro:** Automático por `prefers-color-scheme`, con toggle manual en el header
- **Espaciado:** Sistema de 4 px con tokens CSS (`--space-1` a `--space-20`)
- **Tamaños de texto:** Escala fluida con `clamp()` para adaptación entre 375px y 1280px+

---

## 📝 Cuestionario de evaluación

El cuestionario incluye:

- **Registro del estudiante:** nombres, apellidos, correo institucional y sección
- **8 preguntas objetivas** de opción múltiple con autocorrección
- **2 preguntas abiertas** de desarrollo
- **Envío automático** al correo del docente vía `mailto:`

### Respuestas correctas (referencia docente)

| Pregunta | Respuesta correcta |
|---|---|
| P1 — Función del fondo | b) Crear el ambiente o atmósfera de la escena |
| P2 — Mínimo de páginas | c) 8 páginas |
| P3 — Técnica de puntos | c) Stippling o punteado |
| P4 — Orden de aplicación de color | b) Primero áreas grandes, luego detalles |
| P5 — Ventaja del formato 20×40 | b) Permite escenas panorámicas de doble página |
| P6 — Propósito de prueba en papel aparte | b) Verificar mezcla y sangrado |
| P7 — Elemento no permitido | c) Escenas figurativas complejas con personajes |
| P8 — Técnica de perspectiva invertida | b) Reverse Perspective Room |

### Destino del correo

- **Docente:** mquiroz@idc.edu.pe
- **Copia (CC):** correo institucional del estudiante

---

## 🎬 Videos de referencia incluidos

| Video | Canal | Tipo |
|---|---|---|
| Reverse Perspective Room Art Tutorial | My Sweet Adeline | **Destacado** (incrustado) |
| Reverse Perspective Rooms | Mrs. Belzer | Tutorial con plantilla |
| Perspectiva Invertida: Una Nueva Forma de Mirar el Espacio | Prof. Carlos Jiménez | Paso a paso |
| These 'Reverspective' Paintings are Mind-Boggling | Insider Tech | Referencia artística |

### Tutoriales por técnica (sección de Técnicas)

| Técnica | Video |
|---|---|
| Degradado suave | 3 técnicas de degradado con marcadores |
| Color plano | Top 7 consejos para pintar con marcadores |
| Multicolor en capas | Paso a paso degradado con marcadores Karin |
| Patrón geométrico | Guía para principiantes con marcadores Ohuhu |
| Stippling | Técnica del Stippling — Punteado, Lección 3 |
| Tramas y líneas | Cómo dibujar con técnica de entramado (Crosshatching) |
| Capas superpuestas | Top 7 consejos para pintar con marcadores |
| Difuminado húmedo | Cómo pintar degradados con plumón y agua |
| Trama cruzada | El arte de dominar el Crosshatching |

---

## ♿ Accesibilidad

- Enlace de salto al contenido principal (`Skip to main`)
- Navegación por teclado completa (Tab, Enter, Space, Escape)
- Etiquetas ARIA en todos los elementos interactivos
- Indicadores de foco visibles (`:focus-visible`)
- Respeto a `prefers-reduced-motion`
- Contraste WCAG AA en modo claro y oscuro
- Textos alternativos en todas las imágenes

---

## 📱 Compatibilidad

- ✅ Chrome / Edge (últimas 2 versiones)
- ✅ Firefox (últimas 2 versiones)
- ✅ Safari / iOS Safari
- ✅ Móvil desde 375 px (iPhone SE)
- ✅ Tablet desde 768 px
- ✅ Escritorio desde 1024 px

---

## 🚀 Uso

1. Descarga el archivo `fondos-de-cuentos.html`
2. Ábrelo en cualquier navegador moderno
3. No requiere conexión a internet (excepto para videos de YouTube y tipografías de Google Fonts)

### Despliegue en línea (opcional)

Puede alojarse directamente en:
- **GitHub Pages** — subir el archivo a un repositorio y activar Pages
- **Vercel** — arrastrar la carpeta al dashboard de Vercel
- **Netlify Drop** — arrastrar el archivo a netlify.com/drop

---

## 👨‍🏫 Datos del curso

- **Docente:** Prof. Mario Rafael Quiroz Martínez
- **Institución:** Instituto IDC — Lima, Perú
- **Correo:** mquiroz@idc.edu.pe
- **Área:** Diseño Gráfico / Ilustración Editorial

---

## 📄 Licencia

Uso educativo interno. Todos los derechos reservados © 2026.
