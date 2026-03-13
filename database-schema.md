# Database Schema — sora-billing

Esquema de referencia para Lovable Cloud. Define las tablas, relaciones y restricciones del modelo de datos multi-tenant.

> Lovable Cloud provisiona la base de datos Postgres automáticamente. Este documento sirve como especificación para que las tablas generadas sean correctas.

---

## 1. profiles

Extiende `auth.users` de Lovable Cloud. Se crea automáticamente al registrarse.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK, = auth.uid() | ID del usuario |
| email | TEXT | NOT NULL | Email del usuario |
| nombre | TEXT | NOT NULL | Nombre completo |
| created_at | TIMESTAMPTZ | DEFAULT now() | Fecha de registro |

**Trigger on INSERT:** Crear automáticamente `user_settings`, `emisor` vacío y 7 `categorias_gasto` por defecto.

---

## 2. user_settings

Configuración de personalización visual por usuario. 1:1 con profiles.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK, DEFAULT gen_random_uuid() | |
| user_id | UUID | FK → profiles(id), UNIQUE, NOT NULL | |
| logo_url | TEXT | nullable | URL del logo en Storage |
| nombre_comercial | TEXT | DEFAULT '' | Nombre que aparece en header y facturas |
| font_choice | TEXT | DEFAULT 'modern', CHECK IN ('modern', 'classic', 'minimal') | Fuente seleccionada |
| theme_choice | TEXT | DEFAULT 'professional', CHECK IN ('professional', 'warm', 'bold') | Tema visual seleccionado |

### Opciones de fuente

| Clave | Headings | Body | Carácter |
|-------|----------|------|----------|
| `modern` | Inter | Inter | Limpio, tech, actual |
| `classic` | Playfair Display | Source Sans 3 | Elegante, tradicional |
| `minimal` | DM Sans | DM Sans | Minimalista, suave |

### Opciones de tema (paleta de colores)

| Clave | Primary | Accent | Success | Warning | Carácter |
|-------|---------|--------|---------|---------|----------|
| `professional` | #1e293b | #3b82f6 | #22c55e | #f59e0b | Corporativo, serio |
| `warm` | #292524 | #d97706 | #65a30d | #ea580c | Cálido, acogedor |
| `bold` | #0f172a | #8b5cf6 | #10b981 | #f43f5e | Vibrante, moderno |

---

## 3. emisores

Datos fiscales del emisor (autónomo/empresa que factura). 1 por usuario.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK → profiles(id), NOT NULL | |
| nombre | TEXT | NOT NULL | Nombre o razón social |
| nif | TEXT | NOT NULL | NIF/CIF del emisor |
| direccion | TEXT | NOT NULL | Dirección fiscal |
| codigo_postal | TEXT | DEFAULT '' | |
| ciudad | TEXT | DEFAULT '' | |
| telefono | TEXT | nullable | |

---

## 4. emails_emisor

Emails del emisor. Puede tener varios, uno marcado como por defecto.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK | |
| emisor_id | UUID | FK → emisores(id), ON DELETE CASCADE, NOT NULL | |
| email | TEXT | NOT NULL | |
| etiqueta | TEXT | nullable | Ej: "Trabajo", "Personal" |
| por_defecto | BOOLEAN | DEFAULT false | |

---

## 5. cuentas_bancarias

Cuentas bancarias del emisor para cobros.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK | |
| emisor_id | UUID | FK → emisores(id), ON DELETE CASCADE, NOT NULL | |
| banco | TEXT | NOT NULL | Nombre del banco |
| iban | TEXT | NOT NULL | Número IBAN |
| por_defecto | BOOLEAN | DEFAULT false | |

---

## 6. clientes

Clientes a los que se factura. CRM básico.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK → profiles(id), NOT NULL | |
| razon_social | TEXT | NOT NULL | Nombre o razón social |
| id_fiscal | TEXT | NOT NULL | NIF, CIF, VAT number, RFC, etc. |
| tipo_id_fiscal | TEXT | DEFAULT 'CIF' | 'NIF', 'CIF', 'NIE', 'VAT', 'RFC', 'TAX_ID' |
| direccion | TEXT | nullable | |
| codigo_postal | TEXT | DEFAULT '' | |
| ciudad | TEXT | DEFAULT '' | |
| pais | TEXT | NOT NULL, DEFAULT 'España' | |
| email | TEXT | nullable | |
| telefono | TEXT | nullable | |
| condiciones_pago_defecto | TEXT | DEFAULT 'al contado' | |
| activo | BOOLEAN | DEFAULT true | |

**Propiedades derivadas (lógica frontend):**
- `es_nacional` → true si pais = 'España'
- `tipo_iva` → 21% si nacional, 0% si internacional
- `tipo_irpf` → 15% si nacional, 0% si internacional

---

## 7. contactos_cliente

Personas de contacto del cliente. 0..N por cliente.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK | |
| cliente_id | UUID | FK → clientes(id), ON DELETE CASCADE, NOT NULL | |
| nombre | TEXT | NOT NULL | |
| apellidos | TEXT | DEFAULT '' | |
| email | TEXT | nullable | |
| telefono | TEXT | nullable | |

---

## 8. tarifas_cliente

Precios acordados con cada cliente por tipo de servicio.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK | |
| cliente_id | UUID | FK → clientes(id), ON DELETE CASCADE, NOT NULL | |
| tipo_trabajo | TEXT | NOT NULL | Ej: "Diseño web", "Consultoría" |
| precio | NUMERIC(10,2) | NOT NULL | |
| unidad | TEXT | DEFAULT 'servicio' | Ej: "hora", "proyecto", "servicio" |

---

## 9. facturas

Facturas emitidas. Core del sistema.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK → profiles(id), NOT NULL | |
| numero | TEXT | UNIQUE, NOT NULL | Formato: F-YYYY-NN |
| fecha_emision | DATE | NOT NULL, DEFAULT CURRENT_DATE | |
| cliente_id | UUID | FK → clientes(id), NOT NULL | |
| email_emisor | TEXT | nullable | Email usado en esta factura |
| forma_pago | TEXT | DEFAULT 'al contado' | |
| base_imponible_total | NUMERIC(10,2) | DEFAULT 0 | Suma de líneas |
| iva_porcentaje | NUMERIC(5,2) | DEFAULT 21 | |
| iva_importe | NUMERIC(10,2) | DEFAULT 0 | |
| irpf_porcentaje | NUMERIC(5,2) | DEFAULT 15 | |
| irpf_importe | NUMERIC(10,2) | DEFAULT 0 | |
| total_a_pagar | NUMERIC(10,2) | DEFAULT 0 | base + IVA - IRPF |
| estado | TEXT | DEFAULT 'emitida' | 'emitida' o 'cobrada' |
| fecha_cobro | DATE | nullable | Fecha en que se cobró |
| es_rectificativa | BOOLEAN | DEFAULT false | |
| factura_original_id | UUID | FK → facturas(id), nullable | Si es rectificativa |
| cuenta_bancaria_id | UUID | FK → cuentas_bancarias(id), nullable | Cuenta para el cobro |

**Cálculo de totales (lógica frontend):**
```
base_imponible_total = SUM(lineas.cantidad * lineas.precio_unitario)
iva_importe = base_imponible_total * iva_porcentaje / 100
irpf_importe = base_imponible_total * irpf_porcentaje / 100
total_a_pagar = base_imponible_total + iva_importe - irpf_importe
```

**Numeración automática:**
- Formato: `F-{año}-{secuencial con padding 2 dígitos}`
- Ejemplo: F-2026-01, F-2026-02, ...
- Secuencial reinicia cada año

---

## 10. lineas_factura

Líneas de concepto de cada factura.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK | |
| factura_id | UUID | FK → facturas(id), ON DELETE CASCADE, NOT NULL | |
| concepto | TEXT | NOT NULL | Descripción del servicio |
| cantidad | NUMERIC(10,2) | NOT NULL, DEFAULT 1 | |
| precio_unitario | NUMERIC(10,2) | NOT NULL | |

**Derivado:** `base_imponible = cantidad * precio_unitario`

---

## 11. categorias_gasto

Categorías para clasificar gastos.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK → profiles(id), NOT NULL | |
| nombre | TEXT | NOT NULL | |
| activa | BOOLEAN | DEFAULT true | |

**UNIQUE:** (user_id, nombre)

**Categorías por defecto** (seed al crear cuenta):
1. Licencias de software
2. Material de oficina
3. Dietas y viajes
4. Asesoría/Gestoría
5. Seguridad Social
6. Formación
7. Otros

---

## 12. gastos

Gastos deducibles del autónomo.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|---------------|-------------|
| id | UUID | PK | |
| user_id | UUID | FK → profiles(id), NOT NULL | |
| fecha | DATE | NOT NULL, DEFAULT CURRENT_DATE | |
| proveedor | TEXT | NOT NULL | |
| concepto | TEXT | NOT NULL | |
| categoria_id | UUID | FK → categorias_gasto(id), NOT NULL | |
| base_imponible | NUMERIC(10,2) | NOT NULL, DEFAULT 0 | |
| iva_soportado | NUMERIC(5,2) | NOT NULL, DEFAULT 0 | % IVA (21, 10, 4, 0) |
| iva_importe | NUMERIC(10,2) | NOT NULL, DEFAULT 0 | |
| importe_total | NUMERIC(10,2) | NOT NULL, DEFAULT 0 | |
| justificante_url | TEXT | nullable | URL del archivo en Storage |

**Cálculo:**
```
iva_importe = base_imponible * iva_soportado / 100
importe_total = base_imponible + iva_importe
```

---

## Diagrama de relaciones

```
profiles (1) ──── (1) user_settings
    │
    ├── (1) emisores ──── (N) emails_emisor
    │                └─── (N) cuentas_bancarias
    │
    ├── (N) clientes ──── (N) contactos_cliente
    │                └─── (N) tarifas_cliente
    │
    ├── (N) facturas ──── (N) lineas_factura
    │       └── FK → clientes
    │       └── FK → cuentas_bancarias
    │       └── FK → facturas (rectificativa)
    │
    ├── (N) categorias_gasto
    │
    └── (N) gastos
            └── FK → categorias_gasto
```

---

## Aislamiento multi-tenant

- Todas las tablas de primer nivel tienen `user_id` → aislamiento por usuario
- Tablas hijas (contactos, tarifas, líneas, emails, cuentas) heredan el acceso vía la tabla padre
- Storage bucket `logos`: aislado por `user_id` en la ruta del archivo
- Lovable Cloud gestiona las policies de Row Level Security automáticamente
