# Design System — sora-billing

Sistema de diseño neutro y personalizable. La app tiene una base visual limpia que se adapta según las preferencias del usuario (fuente y tema de colores).

---

## 1. Base visual (compartida por todos los temas)

### Fondos y superficies
| Elemento | Valor | Descripción |
|----------|-------|-------------|
| Body background | `#f8fafc` (slate-50) | Fondo general de la app |
| Card background | `#ffffff` | Fondo de tarjetas y paneles |
| Card border-radius | `12px` | Esquinas redondeadas |
| Card shadow | `0 1px 3px rgba(0,0,0,0.1)` | Sombra sutil |
| Card shadow hover | `0 4px 12px rgba(0,0,0,0.1)` | Sombra al pasar el ratón |

### Bordes
| Elemento | Valor |
|----------|-------|
| Border color | `#e2e8f0` (slate-200) |
| Border radius (buttons) | `8px` |
| Border radius (inputs) | `8px` |
| Border radius (badges) | `6px` |
| Divider | `1px solid #e2e8f0` |

### Spacing (Tailwind scale)
| Uso | Clase | Valor |
|-----|-------|-------|
| Padding card | `p-6` | 24px |
| Gap entre cards | `gap-6` | 24px |
| Padding botón | `px-4 py-2` | 16px / 8px |
| Padding input | `px-3 py-2` | 12px / 8px |
| Gap entre form fields | `gap-4` | 16px |
| Margen sección | `mb-8` | 32px |

### Tipografía base
| Elemento | Tamaño | Peso | Extra |
|----------|--------|------|-------|
| H1 (page title) | `1.875rem` (30px) | 700 | — |
| H2 (section title) | `1.5rem` (24px) | 600 | — |
| H3 (card title) | `1.125rem` (18px) | 600 | — |
| Body text | `0.875rem` (14px) | 400 | line-height 1.5 |
| Small / muted | `0.75rem` (12px) | 400 | color slate-500 |
| Table header | `0.75rem` (12px) | 600 | uppercase, letter-spacing 0.05em |
| Table body | `0.875rem` (14px) | 400 | — |
| Button text | `0.875rem` (14px) | 500 | — |
| Badge text | `0.75rem` (12px) | 500 | — |
| Input text | `0.875rem` (14px) | 400 | — |
| Label | `0.875rem` (14px) | 500 | — |

### Colores neutros (fijos, no cambian con el tema)
| Token | Valor | Uso |
|-------|-------|-----|
| `--color-text` | `#0f172a` (slate-900) | Texto principal |
| `--color-text-secondary` | `#64748b` (slate-500) | Texto secundario, labels |
| `--color-text-muted` | `#94a3b8` (slate-400) | Placeholders, hints |
| `--color-border` | `#e2e8f0` (slate-200) | Bordes |
| `--color-background` | `#f8fafc` (slate-50) | Fondo body |
| `--color-surface` | `#ffffff` | Fondo cards |
| `--color-danger` | `#ef4444` (red-500) | Errores, eliminar (fijo en todos los temas) |

---

## 2. Temas de colores (seleccionable por el usuario)

Cada tema define 4 colores semánticos que se aplican vía CSS custom properties.

### Professional (default)
Corporativo, serio, confiable.

| Token | Valor | Tailwind | Uso |
|-------|-------|----------|-----|
| `--color-primary` | `#1e293b` | slate-800 | Botones primarios, header nav, textos destacados |
| `--color-accent` | `#3b82f6` | blue-500 | CTAs, enlaces, focus ring, selección activa |
| `--color-success` | `#22c55e` | green-500 | Ingresos, cobrado, badges positivos |
| `--color-warning` | `#f59e0b` | amber-500 | Pendiente, precaución, badges de atención |

### Warm
Cálido, acogedor, artesanal.

| Token | Valor | Tailwind | Uso |
|-------|-------|----------|-----|
| `--color-primary` | `#292524` | stone-800 | Botones primarios, header nav |
| `--color-accent` | `#d97706` | amber-600 | CTAs, enlaces, focus ring |
| `--color-success` | `#65a30d` | lime-600 | Ingresos, cobrado |
| `--color-warning` | `#ea580c` | orange-600 | Pendiente, precaución |

### Bold
Vibrante, moderno, energético.

| Token | Valor | Tailwind | Uso |
|-------|-------|----------|-----|
| `--color-primary` | `#0f172a` | slate-900 | Botones primarios, header nav |
| `--color-accent` | `#8b5cf6` | violet-500 | CTAs, enlaces, focus ring |
| `--color-success` | `#10b981` | emerald-500 | Ingresos, cobrado |
| `--color-warning` | `#f43f5e` | rose-500 | Pendiente, precaución |

### Implementación del theming
```css
/* Base (Professional por defecto) */
:root {
  --color-primary: #1e293b;
  --color-accent: #3b82f6;
  --color-success: #22c55e;
  --color-warning: #f59e0b;
  --color-danger: #ef4444;
  --font-heading: 'Inter', sans-serif;
  --font-body: 'Inter', sans-serif;
}

/* Tema Warm */
[data-theme="warm"] {
  --color-primary: #292524;
  --color-accent: #d97706;
  --color-success: #65a30d;
  --color-warning: #ea580c;
}

/* Tema Bold */
[data-theme="bold"] {
  --color-primary: #0f172a;
  --color-accent: #8b5cf6;
  --color-success: #10b981;
  --color-warning: #f43f5e;
}
```

Se aplica con `data-theme` attribute en el `<html>` o `<body>`, leído de `user_settings.theme_choice`.

---

## 3. Fuentes (seleccionable por el usuario)

### Modern (default)
```css
[data-font="modern"] {
  --font-heading: 'Inter', system-ui, sans-serif;
  --font-body: 'Inter', system-ui, sans-serif;
}
```
- **Carácter:** Limpio, tecnológico, actual
- **Ideal para:** Startups, tech, consultoras digitales

### Classic
```css
[data-font="classic"] {
  --font-heading: 'Playfair Display', Georgia, serif;
  --font-body: 'Source Sans 3', 'Segoe UI', sans-serif;
}
```
- **Carácter:** Elegante, tradicional, sofisticado
- **Ideal para:** Abogados, arquitectos, consultoras tradicionales

### Minimal
```css
[data-font="minimal"] {
  --font-heading: 'DM Sans', system-ui, sans-serif;
  --font-body: 'DM Sans', system-ui, sans-serif;
}
```
- **Carácter:** Minimalista, suave, moderno
- **Ideal para:** Diseñadores, creativos, freelancers

### Carga de fuentes (Google Fonts)
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:wght@600;700&family=Source+Sans+3:wght@400;500;600&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
```

---

## 4. Componentes

### Botones
| Variante | Estilo |
|----------|--------|
| Primary | `bg-[--color-primary] text-white` — acción principal |
| Accent | `bg-[--color-accent] text-white` — CTAs secundarios |
| Outline | `border border-slate-300 text-slate-700` — acciones secundarias |
| Danger | `bg-red-500 text-white` — eliminar, acciones destructivas |
| Ghost | `text-slate-600 hover:bg-slate-100` — acciones terciarias |

Todos: `px-4 py-2 rounded-lg font-medium text-sm transition-colors`

### Badges
| Variante | Estilo |
|----------|--------|
| Success | `bg-green-100 text-green-800` |
| Warning | `bg-amber-100 text-amber-800` |
| Danger | `bg-red-100 text-red-800` |
| Info | `bg-blue-100 text-blue-800` |
| Neutral | `bg-slate-100 text-slate-600` |

Todos: `px-2.5 py-0.5 rounded-md text-xs font-medium`

### Inputs
```
border border-slate-200 rounded-lg px-3 py-2 text-sm
focus:ring-2 focus:ring-[--color-accent]/25 focus:border-[--color-accent]
placeholder:text-slate-400
```

### Cards
```
bg-white rounded-xl shadow-sm border border-slate-100 p-6
hover:shadow-md transition-shadow
```

### Tablas
- Header: `text-xs font-semibold uppercase tracking-wider text-slate-500 border-b`
- Rows: `text-sm border-b border-slate-100 hover:bg-slate-50`
- Responsive: scroll horizontal en móvil

### Alertas / Flash messages
| Tipo | Fondo | Borde izquierdo |
|------|-------|-----------------|
| Success | `bg-green-50` | `border-l-4 border-green-500` |
| Warning | `bg-amber-50` | `border-l-4 border-amber-500` |
| Error | `bg-red-50` | `border-l-4 border-red-500` |
| Info | `bg-blue-50` | `border-l-4 border-blue-500` |

---

## 5. Layout

### Desktop (≥ 1024px)
```
┌──────────────────────────────────────────────┐
│ Sidebar (240px)  │  Main content (flex-1)    │
│                  │                           │
│ [Logo]           │  Page header              │
│ [Nombre]         │  ─────────────            │
│                  │                           │
│ Dashboard        │  Content area             │
│ Facturas         │                           │
│ Gastos           │                           │
│ Clientes         │                           │
│ Configuración    │                           │
│                  │                           │
│ [Cerrar sesión]  │                           │
└──────────────────────────────────────────────┘
```

### Tablet (768px - 1023px)
- Sidebar colapsable con botón hamburguesa
- Contenido ocupa ancho completo

### Móvil (< 768px)
- Sin sidebar
- Navbar inferior con iconos: Dashboard, Facturas, Clientes, Más (menú)
- Cards apiladas verticalmente
- Tablas con scroll horizontal

---

## 6. Gráficos (Dashboard)

### Paleta de colores para gráficos
Colores para representar clientes (hasta 8 colores distintos):
```
#3b82f6  (blue-500)
#8b5cf6  (violet-500)
#ec4899  (pink-500)
#f59e0b  (amber-500)
#10b981  (emerald-500)
#6366f1  (indigo-500)
#14b8a6  (teal-500)
#f97316  (orange-500)
```

### Patrón diagonal (pendiente de cobro)
Para facturas pendientes: mismo color del cliente pero con textura de rayas diagonales a 45°, creada con canvas pattern o SVG pattern.

### Colores semánticos en gráficos
- Facturación: `--color-success` (verde)
- Gastos: `--color-danger` (rojo)
- IRPF adicional: `#94a3b8` (slate-400)
- Margen neto (línea): `--color-accent`

---

## 7. Logo del usuario

### Placeholder (sin logo)
- Círculo con iniciales del nombre comercial o nombre del emisor
- Fondo: `--color-primary` con opacidad 10%
- Texto: `--color-primary`, font-weight 600

### Con logo
- Imagen circular con `object-fit: cover`
- Tamaño en sidebar: 48px × 48px
- Tamaño en factura PDF: ~80px de alto

### Upload
- Zona drag & drop: borde dashed, icono de upload
- Formatos: PNG, JPG, SVG
- Tamaño máximo: 2MB
- Preview circular inmediato al subir

---

## 8. Animaciones y transiciones

| Elemento | Transición |
|----------|-----------|
| Botones | `transition-colors duration-150` |
| Cards hover | `transition-shadow duration-200` |
| Sidebar collapse | `transition-transform duration-300` |
| Alerts | `animate-slideDown` (slide from top) |
| Theme change | `transition-colors duration-300` en todos los elementos con custom properties |
| Focus ring | `transition-shadow duration-150` |
