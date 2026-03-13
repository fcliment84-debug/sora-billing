# PRD — sora-billing

**Software de facturación SaaS para autónomos y freelancers en España.**

Aplicación web que permite a autónomos gestionar su facturación, gastos, clientes y obligaciones fiscales desde una interfaz moderna y personalizable.

---

## Stack tecnológico

- **Frontend:** React + TypeScript + Tailwind CSS
- **Backend:** Lovable Cloud (auth, base de datos Postgres, file storage)
- **Charts:** Recharts o Chart.js (librería de gráficos compatible con React)
- **PDF:** jsPDF (generación de facturas en PDF client-side)
- **Idioma de la UI:** Español (España)
- **Formato numérico:** Europeo (1.234,56 €)

---

## Alcance MVP

1. **Autenticación** (registro, login, rutas protegidas)
2. **Configuración del emisor** (datos fiscales, emails, cuentas bancarias)
3. **Personalización visual** (logo, fuente, tema de colores)
4. **Gestión de clientes** (CRUD con contactos y tarifas)
5. **Facturación** (CRUD, líneas dinámicas, PDF, estados cobrada/pendiente)
6. **Dashboard** (KPIs, gráficos, estimación IRPF)

---

## 1. Autenticación

### Registro
- Campos: email, contraseña, nombre completo
- Confirmación por email vía Lovable Cloud Auth
- Al completar registro, crear automáticamente:
  - Perfil (`profiles`)
  - Configuración visual (`user_settings` con defaults)
  - Emisor vacío (`emisores`)
  - 7 categorías de gasto por defecto (`categorias_gasto`)

### Login
- Email + contraseña
- Opción "Recordarme"
- Enlace "¿Olvidaste tu contraseña?" con flujo de reset

### Rutas protegidas
- Todas las rutas excepto /login y /registro requieren autenticación
- Redirect a /login si no hay sesión activa
- Tras login, redirect a /dashboard

---

## 2. Configuración del Emisor

Página `/configuracion` con pestañas:

### Pestaña: Datos fiscales
- **Campos:** Nombre/Razón social, NIF, Dirección, Código postal, Ciudad, Teléfono
- **Validaciones:**
  - NIF/CIF español: formato `12345678A`, `A12345678`, `X1234567A` (letras en mayúscula, sin espacios ni guiones)
  - Teléfono español: 9 dígitos, formato `612 345 678`
- **Botón:** "Guardar cambios"

### Pestaña: Emails de contacto
- Lista de emails con: email, etiqueta (opcional), badge "Por defecto"
- Acciones: Añadir nuevo, Eliminar, Marcar como por defecto
- Mínimo 1 email (el por defecto no se puede eliminar si es el único)

### Pestaña: Cuentas bancarias
- Lista con: banco, IBAN (formato monospace), badge "Por defecto"
- Acciones: Añadir nueva, Eliminar, Marcar como por defecto
- IBAN se muestra en grupos de 4: `ES12 3456 7890 1234 5678 9012`

### Pestaña: Personalización
- **Logo:** Zona drag & drop para subir imagen (PNG, JPG, SVG, max 2MB). Preview circular. Botón eliminar.
- **Nombre comercial:** Input de texto. Aparece en el header de la app y en las facturas PDF.
- **Fuente:** 3 tarjetas seleccionables con preview tipográfico en vivo:
  - **Modern** (Inter) — "Limpio y actual"
  - **Classic** (Playfair Display + Source Sans 3) — "Elegante y tradicional"
  - **Minimal** (DM Sans) — "Minimalista y suave"
- **Estilo visual:** 3 tarjetas con preview de paleta de colores:
  - **Professional** (azul/slate) — "Corporativo y serio"
  - **Warm** (ámbar/stone) — "Cálido y acogedor"
  - **Bold** (violeta/slate) — "Vibrante y moderno"
- Cambios se aplican en tiempo real (sin recargar)
- **Botón:** "Guardar personalización"

---

## 3. Gestión de Clientes

### Lista de clientes (`/clientes`)
- **Header:** Título "Clientes" + botón "Nuevo cliente"
- **Filtros:** Barra de búsqueda (por nombre o ID fiscal) + toggle "Solo activos"
- **Tabla:**
  | Columna | Contenido |
  |---------|-----------|
  | Razón social | Nombre del cliente |
  | ID Fiscal | NIF/CIF/VAT con tipo |
  | País | Badge "Nacional" (azul) o nombre del país |
  | Condiciones de pago | Texto |
  | Facturas | Contador numérico |
  | Estado | Badge "Activo" (verde) o "Baja" (rojo) |
  | Acciones | Editar, Activar/Desactivar |
- Filas de clientes inactivos en gris atenuado

### Formulario cliente (`/clientes/nuevo`, `/clientes/:id/editar`)
- **Layout dos columnas:**

**Columna izquierda — Datos fiscales:**
- Razón social (required)
- País (select, required) — al cambiar país se actualiza:
  - Tipo ID fiscal: España → NIF/CIF/NIE, otros → VAT/RFC/TAX_ID
  - IVA: España 21%, internacional 0%
  - IRPF: España 15%, internacional 0%
- Tipo ID fiscal (select, dinámico según país)
- ID Fiscal (required, validación según tipo)
- Dirección, Código postal, Ciudad
- Email, Teléfono
- Condiciones de pago (select): "al contado", "15 días", "30 días", "60 días"

**Columna derecha — Contactos y Tarifas:**
- **Card Contactos:** Filas dinámicas (añadir/eliminar)
  - Nombre, Apellidos, Email, Teléfono
- **Card Tarifas:** Filas dinámicas (añadir/eliminar)
  - Tipo de trabajo, Precio (€), Unidad (select: hora/proyecto/servicio)

- **Botones:** "Guardar" + "Cancelar"

---

## 4. Facturación

### Lista de facturas (`/facturas`)
- **Header:** Título "Facturas" + botón "Nueva factura"
- **Filtros (una fila):**
  - Estado (select: Todas, Emitida, Cobrada)
  - Cliente (select con todos los clientes)
  - Fecha desde / Fecha hasta (date inputs)
  - Año (select: 2024-2027)
  - Botón "Filtrar"

- **Tabla:**
  | Columna | Contenido |
  |---------|-----------|
  | Nº Factura | Número + badge "Rectificativa" si aplica (naranja) |
  | Fecha | DD/MM/YYYY |
  | Cliente | Razón social |
  | Base imponible | Formato euro |
  | Total | Formato euro |
  | Estado | Badge "Cobrada" (verde) o "Pendiente" (naranja) |
  | Acciones | Ver PDF, Editar, Marcar cobrada/pendiente, Duplicar, Rectificativa, Eliminar |

- **Footer:** Fila de totales (base total, total facturado) + aviso "Pendiente de cobro: X,XX €" si hay pendientes

### Formulario factura (`/facturas/nueva`, `/facturas/:id/editar`)
- **Layout dos columnas:**

**Columna izquierda — Datos de la factura:**
- Nº Factura (readonly, autogenerado: F-YYYY-NN)
- Fecha de emisión (date, required, default hoy)
- Cliente (select, required) — al seleccionar:
  - Cargar IVA% e IRPF% según nacionalidad del cliente
  - Cargar condiciones de pago por defecto
  - Cargar tarifas disponibles
- Email emisor (select entre emails del emisor)
- Forma de pago (text, prellenado con condiciones del cliente)
- Cuenta bancaria (select entre cuentas del emisor)
- Si es rectificativa: alert informativo con referencia a factura original

**Columna derecha — Resumen de totales:**
- Card con tabla en tiempo real:
  - Base imponible: X.XXX,XX €
  - IVA (21%): X.XXX,XX €
  - IRPF (-15%): -X.XXX,XX €
  - **Total a pagar: X.XXX,XX €** (destacado)
- Para clientes internacionales: solo base + total (sin IVA ni IRPF)

**Ancho completo — Líneas de concepto:**
- Tabla editable:
  | Concepto | Cantidad | Precio unitario | Importe | Eliminar |
  |----------|----------|-----------------|---------|----------|
  | Input text | Input number | Input number | Calculado | Botón × |
- Botón "Añadir línea" debajo de la tabla
- Cálculo en tiempo real al escribir
- Al seleccionar tarifa del cliente, prerellenar concepto + precio

**Botones:** "Guardar factura" + "Cancelar"

### Acciones sobre facturas
- **Marcar cobrada/pendiente:** Toggle del estado. Si se marca cobrada, registrar fecha_cobro = hoy.
- **Duplicar:** Crea copia con nuevo número y fecha = hoy. Líneas copiadas.
- **Rectificativa:** Crea nueva factura referenciando la original, con líneas en negativo. Badge "Rectificativa".
- **Eliminar:** Confirmación antes de borrar. Borra factura + líneas.
- **PDF:** Genera y descarga PDF con:
  - Logo del usuario (si tiene) en esquina superior izquierda
  - Nombre comercial o nombre del emisor
  - Datos emisor y cliente
  - Tabla de líneas
  - Desglose IVA/IRPF/Total
  - Datos bancarios para el pago
  - Formato europeo de números

---

## 5. Dashboard

Página principal tras login (`/dashboard`).

### Header
- Título "Dashboard" + selector de año (default: año actual)

### KPIs (fila de 6 cards)
| KPI | Color | Cálculo |
|-----|-------|---------|
| Facturado (mes) | Verde/success | Suma base_imponible facturas del mes actual |
| Facturado (trimestre) | Verde/success | Suma base_imponible facturas del trimestre actual |
| Facturado (año) | Verde/success | Suma base_imponible facturas del año |
| Gastos | Rojo/danger | Suma base_imponible gastos del año |
| Beneficio bruto | Condicional (verde si >0, rojo si <0) | Facturado año - Gastos año |
| Pendiente de cobro | Naranja/warning | Suma total_a_pagar facturas con estado='emitida' |

Todos los importes en formato europeo: `1.234,56 €`

### Gráfico: Evolución mensual (col 8/12)
- Tipo: Barras apiladas (stacked bar chart)
- Eje X: Meses (Ene - Dic)
- Barras: Una por cliente, apiladas
  - Color sólido = factura cobrada
  - Textura de rayas diagonales = factura pendiente de cobro
- Overlay: Línea o barras semitransparentes con gastos mensuales
- Leyenda: Nombre de cada cliente con su color

### Panel IRPF resumido (col 4/12)
- Card junto al gráfico de evolución
- Tabla resumen:
  - Cuota íntegra estimada
  - Retenciones ya practicadas (15% sobre facturas cobradas)
  - Resultado: a pagar / a devolver
- Color del resultado: rojo si a pagar, verde si a devolver
- Link "Ver simulador completo" → /fiscal (futuro)

### Gráfico: Margen neto real (col 8/12)
- Tipo: Mixed bar + line chart
- Barras apiladas: Facturación (verde), Gastos (rojo), Provisión IRPF adicional (gris)
- Línea superpuesta: Margen neto real mensual
- Eje X: Meses

**Cálculo del margen neto mensual:**
```
tipo_efectivo_real = cuota_integra_irpf / ingresos_totales_anuales
irpf_total_mes = facturacion_mes * tipo_efectivo_real
retencion_15_mes = facturacion_mes * 0.15
irpf_adicional_mes = max(0, irpf_total_mes - retencion_15_mes)
margen_neto_mes = facturacion_mes - gastos_mes - irpf_adicional_mes
```

### Card explicativa margen neto (col 4/12)
- Junto al gráfico
- Explica: "El margen neto tiene en cuenta la provisión de IRPF que excede la retención del 15%"
- Muestra tipo efectivo real como porcentaje

### Gráfico: Facturación por cliente (col 6/12)
- Tipo: Doughnut chart
- Debajo: Tabla ranking clientes (nombre, importe, % del total)

### Gráfico: Gastos por categoría (col 6/12)
- Tipo: Doughnut chart
- Debajo: Tabla ranking categorías (badge color, importe, % del total)

---

## 6. Cálculo IRPF (lógica interna)

El dashboard usa esta lógica para la estimación fiscal. Tramos IRPF España 2025-2026:

| Tramo | Tipo |
|-------|------|
| 0 - 12.450 € | 19% |
| 12.450 - 20.200 € | 24% |
| 20.200 - 35.200 € | 30% |
| 35.200 - 60.000 € | 37% |
| 60.000 - 300.000 € | 45% |
| > 300.000 € | 47% |

**Parámetros:**
- Mínimo personal: 5.550 €
- Reducción gastos difícil justificación: 5% del rendimiento neto, máximo 2.000 €

**Cálculo:**
1. Ingresos totales = suma base_imponible facturas (real + proyección resto año)
2. Gastos totales = suma base_imponible gastos (real + proyección resto año)
3. Rendimiento neto = Ingresos - Gastos
4. Reducción 5% = min(Rendimiento neto * 0.05, 2000)
5. Rendimiento neto reducido = Rendimiento neto - Reducción 5%
6. Base liquidable = max(0, Rendimiento neto reducido - 5.550)
7. Aplicar tramos progresivos
8. Resultado = Cuota íntegra - Retenciones ya practicadas

**Proyección:** Para meses futuros del año, se estima la media mensual basada en los meses transcurridos.

---

## 7. Navegación

### Sidebar o Navbar
- Logo del usuario (o placeholder si no tiene) + nombre comercial
- Items de navegación:
  - 📊 Dashboard (`/dashboard`)
  - 📄 Facturas (`/facturas`)
  - 💰 Gastos (`/gastos`) — MVP: solo lectura / vista básica
  - 👥 Clientes (`/clientes`)
  - ⚙️ Configuración (`/configuracion`)
- Botón de cerrar sesión

### Responsive
- Desktop: sidebar fijo a la izquierda (240px) + contenido principal
- Tablet: sidebar colapsable (hamburger menu)
- Móvil: navbar inferior con iconos principales

---

## 8. Formato de números y fechas

- **Moneda:** `1.234,56 €` (punto como separador de miles, coma decimal, símbolo € al final con espacio)
- **Fechas:** `DD/MM/YYYY` en la UI
- **Porcentajes:** `21%`, `15%`
- **IBAN:** `ES12 3456 7890 1234 5678 9012` (grupos de 4)
- **Teléfono:** `612 345 678` (grupos de 3)
- **NIF:** `12345678A` (sin espacios ni guiones)

---

## 9. Estados y badges

| Badge | Color | Uso |
|-------|-------|-----|
| Cobrada | Verde (success) | Factura pagada |
| Pendiente / Emitida | Naranja (warning) | Factura pendiente de cobro |
| Rectificativa | Naranja claro | Factura correctiva |
| Activo | Verde (success) | Cliente activo |
| Baja | Rojo (danger) | Cliente inactivo |
| Nacional | Azul (accent) | Cliente español (IVA + IRPF) |
| Internacional | Gris | Cliente extranjero (sin IVA/IRPF) |

---

## 10. Validaciones

### NIF/CIF español
- NIF: 8 dígitos + 1 letra (`12345678A`)
- CIF: 1 letra + 7 dígitos + 1 carácter (`A1234567B`)
- NIE: X/Y/Z + 7 dígitos + 1 letra (`X1234567A`)
- Automáticamente convertir a mayúsculas, eliminar espacios y guiones

### Teléfono español
- 9 dígitos exactos
- Formatear en grupos de 3: `612 345 678`
- Acepta también formato internacional: `+34 612 345 678`

### Email
- Formato estándar de email

### IBAN
- Validar longitud según país (España: 24 caracteres)
- Formatear en grupos de 4

### Importes
- Solo números positivos (excepto rectificativas que son negativos)
- Máximo 2 decimales
- Parsear formato europeo (coma como decimal)

---

## Fuera del MVP (roadmap futuro)

- **Gastos CRUD completo** con parsing de facturas PDF de proveedores
- **Simulador IRPF completo** con proyecciones editables y desglose por tramos
- **Exportación** CSV y ZIP de PDFs por trimestre
- **Dark mode**
- **Multi-idioma** (inglés, catalán)
- **Notificaciones** de facturas pendientes
- **Integraciones** con bancos (PSD2), AEAT
- **Plan de suscripción** (free tier + premium)
