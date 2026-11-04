# Manual de Integración Oficial: AlToke Pro (WMS Cloud) ↔ BetoGraf Almacenero POS

**Versión:** `v3.0.4.11 Enterprise`  
**Clasificación:** Documentación Técnica e Industrial de Producto  
**Fecha:** Noviembre 2026  
**Autor:** Equipo de Ingeniería y Arquitectura BetoGraf

---

## 1. Resumen Ejecutivo y Arquitectura del Sistema

La integración entre **AlToke Pro** (WMS Cloud PWA) y **BetoGraf Almacenero POS** (Punto de Venta Local para Windows) establece un ecosistema híbrido de alta disponibilidad:

- **BetoGraf Almacenero POS (Local-First):** Se encarga de las ventas de mostrador ultra-rápidas (<25 ms), emisión de boletas/facturas electrónicas DTE, arqueo de caja Z y control de caja LAN, funcionando 100% offline sin depender de la conexión a internet.
- **AlToke Pro (Cloud WMS):** Centraliza la administración de múltiples sucursales y bodegas en la nube, permitiendo a los operarios recepcionar mercadería, auditar estanterías con códigos QR y escanear productos directamente desde sus teléfonos móviles.
- **Canal de Sincronización Asíncrona (SQLite Outbox Pattern):** Los datos entre ambas plataformas se transmiten mediante una cola local transaccional protegida contra fallos de red. Si internet se interrumpe, las ventas y recepciones no se pierden; se sincronizan automáticamente en cuanto se restablece la comunicación.

```
┌────────────────────────────────────────────────────────┐
│                   ALTOKE PRO (CLOUD)                  │
│  - Progressive Web App (atp.betograf.cl)              │
│  - Base de Datos Cloud PostgreSQL con RLS             │
│  - API REST Segura de Alta Disponibilidad             │
└──────────────────────────┬─────────────────────────────┘
                           │
                 HTTPS / Supabase REST
              (Tokens JWT & Pairing Tokens)
                           │
┌──────────────────────────▼─────────────────────────────┐
│             BETOGRAF ALMACENERO POS (LOCAL)            │
│  - Worker en Background: AltokeSyncWorker              │
│  - Cola Local Outbox: AlTokeSyncQueue (SQLite WAL)    │
│  - Despacho Atómico en Ventas: CheckoutService         │
│  - Recepción Inbound y Asiento en Kardex PMP          │
└────────────────────────────────────────────────────────┘
```

---

## 2. Requisitos y Planes Comerciales Habilitados

Por políticas de producto, la integración entre AlToke Pro y BetoGraf Almacenero POS está habilitada exclusivamente para los siguientes niveles de suscripción:

| Plan Comercial | Soporte Integración | Activación | Conexión Multi-Sucursal |
| :--- | :---: | :---: | :---: |
| **Plan Básico / Mensual** | ❌ No disponible | — | Monogiro / Local Único |
| **Plan Pro Anual** | ✅ Incluido | Código de Parche Especial | Hasta 2 Sucursales |
| **Plan Pro Omnicanal** | ✅ Incluido | Código de Parche Especial | Hasta 5 Sucursales |
| **Plan Personalizado / Enterprise** | ✅ Ilimitado | Llave de Activación Individual | Sucursales Ilimitadas |

---

## 3. Protocolo de Vinculación Paso a Paso

### 3.1. Obtención del Pairing Token en AlToke Pro
1. Inicie sesión en **[atp.betograf.cl](https://atp.betograf.cl)** con su cuenta de administrador.
2. Diríjase a su **Perfil de Usuario** en el menú de navegación (`/profile`).
3. Localice la tarjeta **Integración BetoGraf Almacenero POS** y presione el botón:
   `[⚡ Activar Integración con Almacenero]`.
4. En el diálogo emergente:
   - Seleccione la **Sucursal** que corresponda físicamente a este punto de venta o bodega.
   - Presione el botón **Generar Pairing Token**.
5. Presione el botón **Copiar Token**. El token generado tiene la siguiente estructura criptográfica:
   ```
   ATP-LINK-<PREFIJO_USUARIO>-<UUID_SUCURSAL>
   Ejemplo: ATP-LINK-c636-9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d
   ```

### 3.2. Configuración en BetoGraf Almacenero POS (PC de Caja)
1. Inicie **BetoGraf Almacen** en el equipo de caja o servidor local.
2. Ingrese con credenciales de Administrador al menú **Configuración** ⚙️.
3. En el menú lateral izquierdo, seleccione la pestaña **AlToke Pro WMS**.
4. **Activación de Licencia (Paso Único):**
   - Ingrese el código de activación proporcionado por el equipo de BetoGraf (formato: `ATP-ACT-XXXX-XXXX-XXXX-XXXX`).
   - Presione **Validar y Desbloquear Integración**. El sistema validará la firma digital HMAC SHA-256 localmente.
5. **Vinculación de Sucursal:**
   - En el campo **Pairing Token de AlToke Pro**, pegue el token obtenido en el paso 3.1.
   - Configure el intervalo de sincronización deseado (valor por defecto: `30` segundos).
   - Presione **Guardar Configuración y Vincular Sucursal**.
6. **Diagnóstico de Conexión:**
   - Presione **Probar Conexión con AlToke Pro**. La consola mostrará el estado de la comunicación y el identificador de la sucursal enlazada.

---

## 4. Funcionamiento de la Sincronización Bidireccional

### 4.1. Flujo Outbound: Ventas del POS ➡️ Stock de AlToke Pro
1. Un cliente realiza una compra en el POS (en efectivo, tarjeta o transferencia).
2. El servicio transaccional `CheckoutService` rebaja el stock local de la base de datos SQLite y emite el comprobante DTE.
3. Inmediatamente, la transacción registra un evento en la tabla `AlTokeSyncQueue` con estado `PENDING`.
4. El worker `AlTokeSyncWorker` lee los eventos pendientes en segundo plano y envía un payload a la API de AlToke Pro registrando un movimiento de inventario de tipo `OUT`.
5. Si el movimiento se procesa con éxito en la nube, el evento local se marca como `COMPLETED`. Si falla por desconexión de internet, se incrementa el contador de reintentos y se reintenta exponencialmente sin interferir con la caja.

### 4.2. Flujo Inbound: Recepciones WMS ➡️ Stock del POS
1. Un operario de bodega recibe un pallet o pedido de proveedor y escanea los productos con su teléfono en AlToke Pro, registrando un movimiento de tipo `IN`.
2. El worker de BetoGraf Almacenero consulta periódicamente los movimientos de tipo `IN` no procesados para esa sucursal en Supabase.
3. Al detectarlos:
   - Suma las unidades de stock de manera atómica en el inventario local de SQLite.
   - Genera el registro correspondiente en la tabla `MovimientosInventario` (Kardex local) con tipo `ENTRADA_ALTOKE`, manteniendo la valorización al costo PMP/FIFO impecable.
   - Asienta el movimiento en la nube para no duplicar la carga.

---

## 5. Matriz de Códigos de Error y Resolución

| Código de Error | Causa Probable | Solución Recomendada |
| :--- | :--- | :--- |
| `ERR_HMAC_INVALID` | El código de activación ingresado no coincide con el RUT o la firma criptográfica. | Verifique que el código comience con `ATP-ACT-` y que corresponda a su RUT de empresa. |
| `ERR_INVALID_TOKEN_FORMAT` | El Pairing Token no cumple la estructura esperada. | Vuelva a copiar el token directamente desde el panel de AlToke Pro. Debe comenzar con `ATP-LINK-`. |
| `ERR_STORE_NOT_FOUND` | La sucursal seleccionada en el token fue eliminada en AlToke Pro. | Genere un nuevo token seleccionando una sucursal activa en `/profile`. |
| `ERR_TIMEOUT_NETWORK` | Micro-corte temporal de internet en el local comercial. | No requiere acción manual; el sistema acumulará las ventas en la cola local y las sincronizará automáticamente. |

---

## 6. Soporte y Canales Oficiales

Para dudas de integración, generación de códigos de activación o soporte técnico avanzado:
- **Portal de Clientes:** [https://betograf.cl/soporte](https://betograf.cl/soporte)
- **Email Técnico:** `soporte@betograf.cl` / `contacto@betograf.cl`
- **WhatsApp Mesa de Ayuda:** [+56 9 3344 5244](https://wa.me/56933445244)

