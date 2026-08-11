# WebTrack 2

WebTrack 2 es una PWA de finanzas personales que construí para llevar una idea desde cero hasta una demo funcional publicada.

El proyecto nació con una meta concreta: registrar y consultar gastos desde navegador móvil, con autenticación, datos persistentes en cloud y buenas prácticas de privacidad desde el diseño.

- Demo pública: https://webtrack-2.pages.dev
- Portafolio: https://epinki07.github.io/portfolio/
- Estado: demo pública para revisión profesional
- Código fuente: privado por seguridad y protección de propiedad

## Capturas

![Dashboard de WebTrack 2](assets/dashboard.png)

![Movimientos y filtros](assets/movimientos.png)

![Calendario financiero](assets/calendario.png)

## Qué incluye

- Registro e inicio de sesión con Supabase Auth.
- Recuperación y cambio de contraseña.
- Dashboard mensual con gasto del mes, presupuesto, tendencia y movimientos recientes.
- Registro, edición, confirmación y eliminación de movimientos.
- Filtros por texto, mes, categoría y tarjeta.
- Tarjetas guardadas por alias, tipo y últimos 4 dígitos.
- Presupuestos mensuales y por categoría.
- Deudas o préstamos con estado pendiente, pagado o cancelado.
- Metas de ahorro con abonos y progreso.
- Gastos recurrentes.
- Calendario financiero para pagos planeados, fechas de tarjeta, deudas y recurrentes.
- Exportación CSV y PDF.
- Backup e importación JSON.
- Eliminación de cuenta y datos mediante una Edge Function.

## Arquitectura

```text
Usuario
  -> WebTrack 2 PWA
  -> Cloudflare Pages
  -> Supabase Auth
  -> Supabase PostgreSQL con Row Level Security
  -> Supabase Edge Functions para operaciones sensibles
```

La primera versión evita operar un servidor propio. El frontend se despliega como sitio estático en Cloudflare Pages y se conecta directamente a Supabase. La protección de datos se apoya en autenticación, Row Level Security y reglas de acceso por workspace.

## Stack

- JavaScript
- HTML y CSS
- PWA / Service Worker
- Supabase Auth
- PostgreSQL
- Row Level Security
- Supabase Edge Functions
- Cloudflare Pages
- Playwright para pruebas E2E preparadas

## Seguridad y privacidad

WebTrack 2 no busca conectarse a bancos ni leer credenciales financieras. La app está diseñada para guardar solo datos mínimos.

Decisiones aplicadas:

- No guardar números completos de tarjeta.
- No guardar CVV, PIN, OTP ni credenciales bancarias.
- Guardar solo alias y últimos 4 dígitos de tarjetas.
- Separar datos por usuario/workspace.
- Activar Row Level Security en las tablas de negocio.
- Mantener la llave `service_role` fuera del frontend.
- Usar una Edge Function para ejecutar la eliminación de cuenta desde servidor.
- Publicar headers de seguridad en Cloudflare Pages.
- Aplicar Content Security Policy.
- Restringir CORS en operaciones sensibles.
- Evitar cachear la configuración runtime de Supabase.

Alcance: es una PWA personal publicada como demo técnica. La seguridad se trabaja con controles razonables para ese contexto: autenticación, RLS, HTTPS, CSP, headers de seguridad y minimización de datos sensibles.

## Validación

El proyecto cuenta con pruebas y revisiones enfocadas en evitar regresiones básicas:

- Revisión de sintaxis del frontend.
- Smoke tests sobre piezas críticas.
- Pruebas E2E preparadas para una cuenta demo.
- Validación no destructiva del entorno publicado.
- Revisión de headers de seguridad.
- Validación de CORS para la Edge Function de eliminación de cuenta.

Las pruebas E2E autenticadas requieren una cuenta demo real y confirmada en Supabase.

## Qué muestra este proyecto

Este repositorio no pretende ser solo una lista de tecnologías. WebTrack 2 muestra el proceso de convertir una idea en una aplicación publicada:

- Definir alcance de MVP.
- Modelar datos.
- Tomar decisiones de arquitectura.
- Cuidar flujos de autenticación.
- Diseñar una interfaz usable en móvil y escritorio.
- Pensar en seguridad antes de publicar.
- Documentar operación, límites y siguientes pasos.

## Límites actuales

- El código fuente no está publicado.
- La demo debe usarse con datos de prueba, no con datos personales reales.
- El uso con varios usuarios externos requiere configurar SMTP propio en Supabase.
- El uso compartido de workspaces queda como fase futura.
- El proyecto está preparado para beta controlada, no para una operación financiera crítica.

## Derechos

Este repositorio se publica como evidencia profesional y caso de producto. El concepto, textos, capturas y materiales asociados no deben copiarse, redistribuirse ni reutilizarse como base de otro proyecto académico, portafolio o producto.
