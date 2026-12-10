# 🛡️ Certificación de Calidad, Rendimiento y Seguridad
### AlToke Pro WMS Cloud — Versión 3.0.4.11 Enterprise Oficial

---

<div align="center">
  <h2>¿Por qué AlToke Pro es el Sistema de Gestión de Bodegas (WMS) más ágil, seguro y confiable para tu empresa?</h2>
  <p>
    En la logística moderna y el retail, <b>un quiebre de stock no detectado o una discrepancia física cuesta dinero real</b>. 
    A diferencia de los sistemas ERP tradicionales que son pesados, costosos de implementar y difíciles de usar para los operarios, 
    <b>AlToke Pro</b> fue concebido como un WMS Cloud de clase industrial que combina 
    <b>agilidad móvil instantánea, auditorías guiadas por QR, blindaje multi-tenant con PostgreSQL RLS y sincronización nativa con BetoGraf Almacenero POS</b>.
  </p>
</div>

---

## 🏛️ Los 7 Pilares de Excelencia Certificados

```
  ┌────────────────────────────────────────────────────────────────────────┐
  │                                                                        │
  │   ⚡ 1. Agilidad PWA Móvil Instantánea (Cero instalación obligatoria)   │
  │   🛡️ 2. Aislamiento Multi-Tenant con PostgreSQL Row Level Security      │
  │   📷 3. Escaneo Continuo Inteligente (html5-qrcode en cámara trasera)   │
  │   🏷️ 4. Auditoría Asistida por Códigos QR de Ubicación (Pasillo/Rack)   │
  │   🔄 5. Integración Híbrida POS-WMS con Protocolo SQLite Outbox         │
  │   📊 6. Kardex PMP y Mapeo en Tiempo Real de Discrepancias Físicas      │
  │   📴 7. Resiliencia Offline-First para Bodegas Subterráneas             │
  │                                                                        │
  └────────────────────────────────────────────────────────────────────────┘
```

---

### 1. ⚡ Agilidad PWA Móvil Instantánea

Los inventarios y auditorías no se hacen detrás de un escritorio; se hacen en los pasillos de bodega y en las estanterías:
- **Tecnología Progressive Web App (PWA):** No requiere descargas pesadas de 500 MB ni complejas configuraciones de red. Cualquier trabajador con un smartphone Android, iPhone, tablet o computador puede ingresar a `atp.betograf.cl` e instalar la app en su pantalla de inicio en 3 segundos.
- **Peso Ultra-Ligero:** La aplicación móvil APK v3.0.0 pesa tan solo **4.77 MB**, comparada con soluciones corporativas que superan los 250 MB.
- **Rendimiento Edge con Next.js 14:** Carga instantánea de interfaces gracias a renderizado optimizado y caché distribuida.

---

### 2. 🛡️ Aislamiento Multi-Tenant con PostgreSQL Row Level Security (RLS)

La privacidad de los datos de inventario, costos de adquisición y márgenes comerciales es absoluta:
- **Políticas RLS en Base de Datos:** Cada consulta ejecutada contra Supabase PostgreSQL está filtrada a nivel de kernel mediante `auth.uid() = user_id`. Ninguna sucursal ni usuario puede acceder jamás a registros ajenos, incluso si intentara manipular peticiones HTTP.
- **Tokens Criptográficos JWT:** Autenticación de grado industrial mediante tokens firmados criptográficamente con rotación periódica.
- **Auditoría Transaccional:** Cada movimiento de inventario (`inventory_movements`) registra timestamp exacto, usuario responsable, tipo de operación (`IN` / `OUT`) y sucursal.

---

### 3. 📷 Escaneo Continuo de Alta Precisión

- **Aceleración por Hardware:** Uso directo de la API `MediaDevices` del navegador y la biblioteca `html5-qrcode` configurada en modo `environment` (cámara trasera) para captura instantánea de códigos de barras (EAN-13, EAN-8, CODE-128, UPC).
- **Modo Ráfaga:** Permite escanear producto tras producto sin necesidad de tocar la pantalla entre lecturas, emitiendo una confirmación sonora y háptica tras cada registro exitoso.
- **Compatibilidad con Lectores USB:** Admite pistolas láser y lectores inalámbricos industriales en modo emulación de teclado para puestos fijos de recepción de carga.

---

### 4. 🏷️ Auditorías de Pasillo y Estantería con Códigos QR

- **Etiquetado Dinámico:** Generación de códigos QR únicos para cada ubicación física dentro de las bodegas.
- **Conteo Ciego y Guiado:** Al escanear el QR de una estantería, el operario visualiza únicamente los productos asignados a esa ubicación, facilitando la detección de mercadería mal posicionada o faltante.
- **Cálculo de Discrepancias en Vivo:** Compara al instante el conteo físico ingresado versus el stock registrado en el sistema.

---

### 5. 🔄 Integración Híbrida POS-WMS Certificada con BetoGraf Almacenero POS

- **Lo mejor de ambos mundos:** Rapidez local para la venta en caja y potencia cloud para el control de inventario en bodega.
- **Arquitectura Outbox Concurrente:** La comunicación entre las cajas y la nube está desacoplada mediante colas transaccionales en SQLite WAL con reintentos exponenciales.
- **Firma Criptográfica HMAC:** Códigos de activación unívocos basados en el RUT del cliente y secretos SHA-256 que impiden el uso no autorizado.

---

### 6. 📊 Kardex PMP, Trazabilidad de Lotes y Mapeo en Tiempo Real

- **Valorización Contable Precisa:** Cálculo del Precio Medio Ponderado (PMP) en cada recepción de mercadería, asegurando que los reportes de rentabilidad reflejen fielmente el costo real del inventario.
- **Control Opcional de Lotes y Vencimientos FIFO:** Trazabilidad opcional de N° de lote y fecha de caducidad en ingresos, ajustes, auditorías y exportaciones Excel/CSV homologadas sin marcadores residuales.
- **Certificación E2E Top-Tier:** Flujos completos de categorías/subcategorías jerárquicas, catálogo consolidado O(1), auditorías ciegas y por ubicación, e importación/exportación validados al **100% (23/23 pruebas aprobadas)**.
- **Alertas Predictivas:** Notificaciones automáticas ante quiebres de stock inminentes y productos con stock crítico bajo el umbral mínimo parametrizado.

---

### 7. 📴 Resiliencia Offline-First para Bodegas Subterráneas

- **Service Worker Network-First con Fallback Local:** Los operarios pueden continuar registrando movimientos dentro de cámaras frigoríficas, subterráneos o bodegas sin señal telefónica.
- **Sincronización Transaccional Automática:** Al volver a detectar conectividad Wi-Fi o datos móviles, la aplicación sincroniza la cola de movimientos acumulados sin perder un solo registro.

---

<div align="center">
  <p style="color: #64748b; font-size: 13px;">
    Certificación de Software e Ingeniería &bull; BetoGraf Tech Solutions &bull; Versión 3.0.4.11 Enterprise
  </p>
</div>

