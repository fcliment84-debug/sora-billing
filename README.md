# sora-billing

Software de facturación SaaS para autónomos y freelancers en España.

## Stack

- **Frontend:** React + TypeScript + Tailwind CSS
- **Backend:** Lovable Cloud (auth, database, storage)
- **Charts:** Recharts / Chart.js
- **PDF:** jsPDF

## MVP

- Autenticación (registro/login)
- Configuración del emisor (datos fiscales, emails, cuentas bancarias)
- Personalización visual (logo propio, 3 fuentes, 3 temas de colores)
- Gestión de clientes (CRUD con contactos y tarifas)
- Facturación (CRUD, líneas dinámicas, generación PDF, estados cobrada/pendiente)
- Dashboard (KPIs, gráficos de evolución, margen neto, estimación IRPF)

## Documentación

| Archivo | Contenido |
|---------|-----------|
| `PRD.md` | Product Requirements Document completo |
| `database-schema.md` | Esquema de datos (tablas, campos, relaciones) |
| `design/design-system.md` | Sistema de diseño, tokens, temas, componentes |

## Despliegue

1. Importar este repositorio en [Lovable](https://lovable.dev)
2. Lovable Cloud provisionará automáticamente la base de datos, autenticación y storage
3. Alimentar el PRD como contexto para la generación de la app
