# Integrar Uber Eats en el Zeku oficial

Instrucciones para la sesión de Claude que trabaja en el notebook, con acceso a:

- `C:\dev\zeku` → **Zeku oficial** (SaaS multi-restaurante, zeku.cl, Next.js en Vercel, proyecto `zeku`).
- `C:\dev\zeku-uber` → **app separada** (zeku-uber.vercel.app) que ya implementa la integración con Uber Eats y pasó las pruebas de Uber en sandbox.

**Objetivo:** que cada restaurante conecte su tienda de Uber Eats **desde dentro de Zeku** y que los pedidos, el menú y el estado de la tienda se manejen en Zeku. La primera entrega es un video para Uber del flujo de conexión con **Universal Sign-on Link (USL)**.

---

## 0. Reglas

1. **No romper producción.** Trabaja en una rama nueva (`uber-eats`). No publiques en zeku.cl ni hagas `vercel --prod` sin aprobación explícita del usuario.
2. **Primero estudia, después cambia.** Antes de escribir código, revisa cómo está hecho Zeku y **muéstrale un plan al usuario** (ver Fase 1).
3. **Sin claves en el código.** Las credenciales van en variables de entorno de Vercel. Nunca subas `.env*`.
4. **Usa la arquitectura de Zeku.** Base de datos, autenticación, modelos y estilo de UI del SaaS. zeku-uber usa Upstash Redis porque no tenía base de datos propia; en Zeku conviene usar la base de datos que ya existe.
5. **Revisa si Zeku ya tiene algo de Uber.** En el panel de Uber ya está registrada la Redirect URI `https://www.zeku.cl/api/uber/callback`, así que puede existir código previo en `app/api/uber/` o similar. Reutilízalo o reemplázalo, pero no lo dupliques.
6. Compila (`npm run build`) antes de dar algo por terminado.

---

## 1. Dónde está cada cosa en zeku-uber (para portar)

| Archivo en `C:\dev\zeku-uber` | Qué hace |
|---|---|
| `lib/uber.ts` | Cliente de la API: tokens, sandbox/producción, todos los endpoints y el login USL del comerciante |
| `lib/signature.ts` | Verificación de la firma `X-Uber-Signature` de los webhooks |
| `app/api/uber/webhook/route.ts` | Webhook: responde 200 vacío al instante y procesa después; deduplica; maneja todos los eventos |
| `app/api/uber/connect/route.ts` | Inicia el login USL del comerciante |
| `app/api/uber/callback/route.ts` | Recibe el `code`, lo canjea por token y lista las tiendas del comerciante |
| `app/api/uber/provision/route.ts` | Activa las tiendas elegidas (`POST pos_data`) |
| `app/conectar/page.tsx` | Pantalla "Conecta tu restaurante con Zeku" |
| `app/api/admin/*` | Acciones del panel: pedidos, tienda, menú, reportes y validación |
| `data/menu.json` | Menú de ejemplo en el formato de Uber |

---

## 2. Lo que Uber exige (ya probado en sandbox)

### 2.1 Entornos

| | Token | API |
|---|---|---|
| Sandbox (pruebas) | `https://sandbox-login.uber.com/oauth/v2/token` | `https://test-api.uber.com` |
| Producción | `https://auth.uber.com/oauth/v2/token` | `https://api.uber.com` |

- Se elige con `UBER_ENV` (`production` o vacío = sandbox). **Mezclar dominios da `unauthorized_client`.**
- Variables: `UBER_ENV`, `UBER_CLIENT_ID`, `UBER_CLIENT_SECRET`. Opcionales: `UBER_AUTHORIZE_PATH`, `UBER_AUTHORIZE_BASE`, `UBER_WEBHOOK_SIGNING_KEY`.

### 2.2 Token de la app (client_credentials)

- Pedirlo con **todos** los scopes juntos: `eats.store eats.order eats.store.status.write eats.report`. Un token solo con `eats.store` da 401 en los pedidos.
- Dura 30 días. Guardarlo en caché y, si una llamada da 401, pedir uno nuevo y reintentar una vez.

### 2.3 Login del comerciante con USL (obligatorio para producción)

- URL: `{AUTH}/oauth/v2/universal/authorize?client_id=…&response_type=code&scope=eats.pos_provisioning&redirect_uri=…&state=…`
  - `{AUTH}` = `https://sandbox-login.uber.com` en sandbox, `https://auth.uber.com` en producción.
- Canje: `POST {token}` con `grant_type=authorization_code`, `code`, `redirect_uri`, `client_id`, `client_secret`.
- `state` aleatorio, guardado 10 min y verificado en el callback.
- **El token del comerciante nunca va al navegador.** Se guarda en el servidor solo mientras elige sus tiendas (≈30 min).
- La `redirect_uri` debe coincidir **exactamente** con una registrada en el panel de Uber. Ojo con `www.zeku.cl` y `zeku.cl`.
- Con VPN activa, el login de sandbox puede fallar por DNS (`sandbox-auth.uber.com` no resuelve). Probar sin VPN.

### 2.4 Endpoints (todos usados y validados)

**Tiendas e integración**
- `GET /v1/eats/stores`: con el token de la app, y con el del comerciante para listar sus tiendas.
- `GET /v1/delivery/stores` y `GET /v1/delivery/store/{id}`
- `GET /v1/eats/stores/{id}`: detalle de la tienda.
- `GET /v1/eats/stores/{id}/pos_data`: token de la app.
- `POST /v1/eats/stores/{id}/pos_data`: **token del comerciante** (`eats.pos_provisioning`). Body `{ "is_order_manager": true, "integrator_store_id": "<id en Zeku>" }`. `pos_integration_enabled` está obsoleto.
- `PATCH /v1/eats/stores/{id}/pos_data`: token de la app (`eats.store`). Body opcional `{ integration_enabled, is_order_manager, integrator_store_id, store_configuration_data }`.
- `DELETE /v1/eats/stores/{id}/pos_data`: desconecta la tienda y Uber envía `store.deprovisioned`. **No usarlo si el login USL no funciona**, porque sin login no se puede volver a activar.

**Menú**
- `PUT /v2/eats/stores/{id}/menus`: reemplaza el menú completo (`menus`, `categories`, `items`, `modifier_groups`).
  - Precios en la unidad mínima de la moneda: en CLP, `5990` = $5.990.
  - `service_availability` define cuándo la tienda vende. Un horario mal puesto deja la tienda "cerrada" o sin productos.
- `POST /v2/eats/stores/{id}/menus/items/{itemId}`:
  - Precio: `{ "price_info": { "price": 5990 } }`
  - Agotado: `{ "suspension_info": { "suspension": { "suspend_until": <unix segundos>, "reason": "Agotado" } } }`
  - Disponible: `{ "suspension_info": { "suspension": { "suspend_until": 0 } } }`

**Estado de la tienda**
- `GET /v1/eats/store/{id}/status`
- `POST /v1/eats/store/{id}/status` con `{ "status": "ONLINE" }` o `{ "status": "PAUSED", "paused_until": "<ISO>", "reason": "…" }`

**Pedidos**
- `GET /v2/eats/order/{id}`: detalle (carro, cliente, total).
- Aceptar: `POST /v1/eats/orders/{id}/accept_pos_order` con `{ "reason": "accepted", "pickup_time": <unix segundos, opcional> }`
- Rechazar (**endpoint exigido por Uber**): `POST /v1/delivery/order/{id}/deny` con `{ "deny_reason": { "type": "STORE_CLOSED", "info": "…" } }`
  - Tipos: `ITEM_ISSUE`, `KITCHEN_CLOSED`, `CUSTOMER_CALLED_TO_CANCEL`, `RESTAURANT_TOO_BUSY`, `STORE_CLOSED`, `CAPACITY`, `OTHER`.
  - Rechazar no cancela al instante: el cliente sigue viendo "recibido" hasta que Uber lo cancela.
- Listo para retiro: `POST /v1/delivery/order/{id}/ready` con `{}`
- Cancelar uno aceptado: `POST /v1/eats/orders/{id}/cancel` con `{ "reason": "OUT_OF_ITEMS", "details": "…" }`
  - Motivos: `OUT_OF_ITEMS`, `KITCHEN_CLOSED`, `CUSTOMER_CALLED_TO_CANCEL`, `RESTAURANT_TOO_BUSY`, `CANNOT_COMPLETE_CUSTOMER_NOTE`, `OTHER`.

**Reportes**
- `POST /v1/eats/report` con `{ report_type, store_uuids, start_date, end_date }`. El resultado llega por el webhook `eats.report.success`.

### 2.5 Webhooks (una sola URL principal por app de Uber)

- **Firma:** `X-Uber-Signature` = HMAC-SHA256 del body crudo en hex minúscula, con el **client secret** como clave. Si no coincide, responder 401.
- **Responder `200` con cuerpo vacío de inmediato** y procesar después (`after()` de `next/server`). Si no recibe 200, Uber reintenta hasta 7 veces.
- **Deduplicar** por `event_id` o `webhook_meta.webhook_msg_uuid`.

| Evento | Qué hacer |
|---|---|
| `orders.notification` | El ID del pedido viene en `meta.resource_id`. `GET order` y crear el pedido en Zeku como **nuevo**. Se acepta o rechaza desde Zeku, o con aceptación automática si el restaurante la activa |
| `orders.cancel` | Marcar el pedido como cancelado |
| `delivery.state_changed` | Estado del repartidor (solo en producción; el sandbox no tiene repartidores) |
| `store.provisioned` | `store_id` viene arriba. `GET pos_data` y detalle de la tienda, y marcar el restaurante como conectado. **Si `perform_refresh_menu` es true, subir el menú (`PUT menus`)** |
| `store.deprovisioned` | Marcar el restaurante como desconectado de Uber |
| `store.menu_refresh_request` | `GET` de la tienda y subir el menú vigente de Zeku (`PUT menus`) |
| `store.status.changed` | Requiere el scope `eats.store.status.notification` (**ya habilitado** en la app de prueba). El ID de la tienda **no siempre viene en `store_id`**: buscarlo también en `meta.resource_id`, `resource_href` (`/stores/{uuid}`) u otros campos. Sincronizar con `GET status` |
| `eats.report.success` | Guardar los links del reporte |
| Cualquier otro | Responder 200 igual |

---

## 3. Estado actual con Uber

- App de prueba (sandbox): Client ID `x03di8iggTCZ15tF3tLCiGJuWsfdBXX8`, nombre "Zeku pos pruebas".
- Tienda de prueba: `6a67c08d-e824-417a-9115-94c5defc5adc` ("Zeku Test Store"), **ya integrada** con esa app.
- En el panel de Uber, la app de prueba apunta a:
  - Webhook: `https://zeku-uber.vercel.app/api/uber/webhook`
  - Redirect URIs: `https://zeku-uber.vercel.app/api/uber/callback` y `https://www.zeku.cl/api/uber/callback`
- **Lo que pidió Uber (plazo: miércoles 2 de diciembre):**
  1. Production Application ID (crear la app de producción en developer.uber.com).
  2. Datos de la empresa, qué hace, comercios de Uber con los que trabaja, y qué APIs se usarán y para qué.
  3. **Login USL implementado para la autenticación del comerciante.**
  4. **Video del flujo completo de conexión.**
- Con eso Uber escala internamente y habilita los scopes del Client ID de producción.

---

## 4. Plan de trabajo

### Fase 1: estudiar Zeku (sin cambiar nada)

Revisa y **resume para el usuario**:
- Stack: versión de Next.js, App Router o Pages, base de datos y ORM, autenticación, cómo se despliega (Vercel con Git o `vercel --prod` desde el notebook).
- Si el código del notebook es el mismo que está publicado en zeku.cl.
- Modelos: restaurante o local, usuarios y roles, productos y categorías, pedidos y sus estados.
- Si ya existe código de Uber.
- Propón cómo mapear cada cosa:
  - Restaurante de Zeku ↔ `uber_store_id`, más el estado de la conexión.
  - Pedidos de Uber como pedidos de Zeku con origen "uber" e `uber_order_id`.
  - Productos de Zeku ↔ ítems del menú de Uber (IDs estables).
  - Dónde guardar el token de la app, el `state` de OAuth y la sesión temporal del comerciante.

**Espera la aprobación del usuario antes de seguir.**

### Fase 2A: conexión con Uber Eats dentro de Zeku (prioridad para el video del miércoles)

- En la configuración del restaurante, agregar el botón **"Conectar con Uber Eats"**, visible solo para usuarios con permiso.
- Rutas: `/api/uber/connect` (USL), `/api/uber/callback` y la selección y activación de tiendas (`POST pos_data` con `integrator_store_id` = ID del restaurante en Zeku). Guardar la relación restaurante ↔ tienda de Uber.
- Mostrar el estado: "Conectado a Uber Eats: <nombre de la tienda>", y un botón para desconectar.
- **El webhook sigue en zeku-uber por ahora.** Así no se pierden pedidos mientras Zeku todavía no los maneja.
- Probar en **sandbox**:
  - Variables en el entorno de preview: `UBER_CLIENT_ID` y `UBER_CLIENT_SECRET` de la app de prueba, `UBER_ENV` vacío.
  - La `redirect_uri` del deploy de prueba debe estar registrada en Uber, o probar en el dominio `www.zeku.cl` si el usuario lo aprueba.

### Fase 2B: pedidos, menú y estado dentro de Zeku

- Webhook en Zeku con todo lo de la sección 2.5.
- Los pedidos de Uber aparecen en la pantalla de pedidos de Zeku, con: Aceptar (tiempo de preparación), Rechazar (motivo), Listo para retiro y Cancelar (motivo).
- Sincronizar el menú desde los productos de Zeku (`PUT menus`) y marcar productos agotados (`POST items`).
- Abrir y pausar la tienda desde Zeku.
- Cuando esté probado: cambiar en el panel de Uber la URL del webhook a la de Zeku. Hay una sola URL por app, así que zeku-uber deja de recibir avisos desde ese momento.

### Fase 3: producción (solo con aprobación del usuario)

- Uber entrega el Client ID de producción con sus scopes.
- En Vercel (proyecto `zeku`): `UBER_ENV=production` y las credenciales de producción.
- En la app de producción de Uber: el webhook y la Redirect URI de zeku.cl.
- Partir con un restaurante piloto. Uber pide al menos 3 días con 98% de pedidos procesados bien antes de sumar más locales.

---

## 5. Errores que ya pasaron (no repetir)

- Dominios de producción con credenciales de sandbox → `unauthorized_client`.
- Token sin `eats.order` → 401 al leer pedidos.
- Poner el Client ID en lugar del Store ID.
- Menú con horario 11:00–23:00 → la tienda aparecía cerrada en la mañana.
- `DELETE pos_data` antes de confirmar que el login USL funciona → la tienda quedó sin integración.
- Webhook que respondía con contenido o lento → Uber pide 200 vacío y rápido.
- `store.status.changed` sin `store_id` en el lugar esperado → no se identificaba la tienda.
