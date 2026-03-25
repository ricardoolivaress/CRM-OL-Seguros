# Blueprint funcional — CRM para Asesores de Seguros en México (Fase 1 + Fase 2)

## 1) Definición funcional del producto (Fase 1)

### 1.1 Propuesta de valor del CRM
Un CRM especializado en seguros que centraliza **operación comercial, administrativa y financiera** de un asesor multirramo (GMM, Vida, Autos, Daños), con foco en:
- vender más,
- no perder renovaciones,
- cobrar a tiempo,
- controlar comisiones/bonos,
- reducir trabajo manual con automatizaciones e IA.

### 1.2 Objetivos de negocio
1. Tener visibilidad diaria de pipeline, cartera y flujo de ingresos.
2. Disminuir fugas por falta de seguimiento y renovaciones tardías.
3. Estandarizar operación para escalar de asesor individual a despacho.
4. Preparar base sólida para convertirlo en SaaS vertical.

### 1.3 Áreas funcionales y cómo se conectan
- **Comercial** genera prospectos y oportunidades.
- **Administrativo** convierte ventas en pólizas activas y mantiene operación (cobranza, renovaciones, trámites, siniestros).
- **Financiero** transforma producción y cobranza en comisiones y bonos.
- **Herramientas** conectan canales (correo, calendar, WhatsApp) y aceleran con IA.
- **Ramos** parametrizan reglas y campos específicos por tipo de seguro.

Relación macro:
Prospecto → Oportunidad → Cliente → Póliza → Cobranza/Renovación/Siniestro → Comisión/Bono → Dashboard.

### 1.4 Roles de usuario (actual y futuro)
- **Asesor**: gestión completa de su cartera.
- **Asistente operativo**: captura, seguimiento, trámites, cobranza.
- **Gerente comercial** (futuro): metas, pipeline del equipo, productividad.
- **Administrador del despacho** (futuro): configuración, catálogos, permisos, auditoría.
- **Director** (futuro): tablero ejecutivo y rentabilidad.

### 1.5 Reglas de diseño producto
- MVP enfocado en operación real diaria (no features “bonitas” sin uso).
- Todo dato debe generar una acción, alerta o decisión.
- Trazabilidad completa por cliente y póliza.
- Multi-ramo con base común + extensiones por ramo (evitar duplicar módulos).

---

## 2) Diseño funcional completo del CRM (Fase 2)

## 2.1 Módulo Comercial
### Submódulos
1. **Prospectos (Posibles clientes)**
   - Alta manual/importación.
   - Fuente de lead (referido, digital, campaña, alianza).
   - Perfilado inicial (ramo de interés, presupuesto estimado, urgencia).
2. **Pipeline de oportunidades**
   - Etapas sugeridas: Nuevo → Contactado → Perfilado → Cotización → Negociación → Ganado/Perdido.
   - Monto estimado y probabilidad.
   - Motivo de pérdida estandarizado.
3. **Seguimientos**
   - Tareas con fecha/hora, prioridad, canal (llamada, WhatsApp, correo).
   - Recordatorios automáticos.
4. **Actividades**
   - Bitácora por prospecto/cliente (llamadas, reuniones, notas, correos).
5. **Metas comerciales**
   - Metas por periodo (mensual/trimestral), por ramo y por asesor.
6. **Dashboard comercial**
   - Leads generados, tasa de avance, cierre, prima proyectada.
7. **Análisis de cartera comercial**
   - Distribución por ramo, canal, estatus.
8. **Dashboard de cartera**
   - Cartera activa, vencimientos próximos, concentración por cliente.

### KPI clave
- Tasa de conversión por etapa.
- Tiempo promedio de cierre.
- Prima proyectada vs meta.
- Actividades vencidas sin atender.

---

## 2.2 Módulo Administrativo
### Submódulos
1. **Clientes**
   - Datos personales/fiscales/contacto.
   - Relación titular-asegurados-beneficiarios.
2. **Pólizas**
   - Alta y administración de pólizas por ramo.
   - Vigencia, prima, periodicidad de pago, aseguradora, estatus.
3. **Cobranza**
   - Calendario de pagos.
   - Control de recibos: pendiente/pagado/vencido/parcial.
   - Alertas por atraso.
4. **Renovaciones**
   - Bandeja de pólizas por vencer (90/60/30/15 días).
   - Flujo de renovación y retención.
5. **Trámites administrativos**
   - Endosos, cambios de datos, aclaraciones, cancelaciones.
   - SLA y semáforo de tiempos.
6. **Cambios a póliza**
   - Historial de modificaciones con fecha, usuario y motivo.
7. **Siniestros**
   - Registro, estatus, documentación, seguimiento con aseguradora.

### KPI clave
- % renovaciones logradas.
- Cobranza vencida total.
- Tiempo promedio de resolución de trámites.
- Siniestros abiertos por antigüedad.

---

## 2.3 Módulo Financiero
### Submódulos
1. **Comisiones**
   - Cálculo por póliza/recibo (según configuración).
   - Estatus: proyectada, devengada, pagada, conciliada.
2. **Bonos**
   - Reglas por metas, campañas, aseguradora o ramo.
3. **Porcentajes configurables**
   - Por ramo, producto, aseguradora, vigencia nueva/renovación.
4. **Metas de bonos**
   - Tracking del avance hacia umbrales.
5. **Proyección de ingresos**
   - Basada en pipeline + cartera activa + renovaciones esperadas.
6. **Dashboard financiero**
   - Ingreso proyectado/real, comisiones pendientes, concentración de riesgo.

### KPI clave
- Comisión proyectada vs pagada.
- Días promedio de pago de comisión.
- Bono estimado del periodo.

---

## 2.4 Módulo de Herramientas
1. **Lector de PDFs con IA**
   - Extracción de datos clave de pólizas/recibos/condiciones.
   - Resumen y alertas (exclusiones, deducibles, fechas críticas).
2. **Integración Google Calendar**
   - Sincroniza seguimientos, citas, renovaciones.
3. **Integración correo**
   - Registro de interacciones y plantillas.
4. **Integración WhatsApp Business**
   - Envío de recordatorios y seguimiento comercial.
5. **Integración futura landing pages**
   - Captura automática de leads y asignación.

---

## 2.5 Módulo de Ramos (arquitectura funcional)
Base común + fichas especializadas:
- **Común**: cliente, póliza, vigencia, prima, aseguradora, pago, estatus.
- **GMM**: deducible, coaseguro, tabulador, red médica.
- **Vida**: suma asegurada, beneficiarios, temporalidad, cobertura adicional.
- **Autos**: tipo vehículo, placas, serie, cobertura, uso.
- **Daños**: tipo bien, ubicación de riesgo, suma asegurada, coberturas especiales.

**Decisión clave**: usar configuración por ramo (campos dinámicos controlados) para crecer sin rehacer base.

---

## 2.6 Flujos principales de negocio (end-to-end)

### Flujo A — Venta nueva
Lead → Perfilado → Cotización → Cierre → Alta cliente → Alta póliza → Programación de cobranza → Activación seguimiento postventa.

### Flujo B — Renovación
Póliza por vencer → Alerta automática → Contacto cliente → Nueva propuesta → Cierre renovación / cancelación → Actualización financiera.

### Flujo C — Cobranza
Recibo emitido → Recordatorio automático → Confirmación pago → Conciliación comisión.

### Flujo D — Siniestro
Reporte siniestro → Validación documentos → Seguimiento con aseguradora → Resolución → Cierre + retroalimentación comercial.

### Flujo E — Gestión de cartera
Monitoreo de riesgo: pólizas sin movimiento, pagos vencidos, clientes sin contacto > X días, oportunidades de cross-sell.

---

## 2.7 Vacíos detectados y mejora de estructura
Mejoras recomendadas a tu estructura original:
1. **Módulo de Configuración y Catálogos (nuevo)**
   - Aseguradoras, productos, causas de cancelación, motivos de pérdida, plantillas.
2. **Módulo de Usuarios, Roles y Permisos (nuevo)**
   - Necesario para escalar a despacho/SaaS.
3. **Centro de Notificaciones y Alertas (nuevo)**
   - Unifica recordatorios operativos y comerciales.
4. **Auditoría y Bitácora (nuevo, básico en MVP)**
   - Cambios críticos en pólizas/comisiones.

---

## 3) Propuesta de MVP correcta (operación real)

## 3.1 Qué sí entra al MVP (Fase de salida)
### Imprescindible
1. Autenticación + usuarios básicos (asesor y asistente).
2. Prospectos + pipeline + seguimientos + actividades.
3. Clientes + pólizas (con soporte mínimo para 4 ramos).
4. Renovaciones (bandeja y alertas).
5. Cobranza básica (pendiente/pagado/vencido).
6. Dashboard operativo unificado (comercial + cartera + cobranza).
7. Comisiones básicas por regla configurable simple.
8. Integración inicial con Google Calendar (solo eventos de seguimiento/renovación).

### Por qué
Con esto puedes operar día a día sin depender de hojas dispersas y ya obtienes retorno en control y productividad.

## 3.2 Fase 2 (post-MVP)
1. Siniestros completos con SLA.
2. Trámites administrativos completos con semáforo.
3. Bonos avanzados por metas complejas.
4. Integración correo bidireccional.
5. WhatsApp Business con plantillas y trazabilidad.
6. Dashboard financiero avanzado (proyecciones por escenario).

## 3.3 Fase 3 (escala/SaaS premium)
1. AI PDF Reader completo (extracción + clasificación + alertas inteligentes).
2. Cross-sell inteligente y scoring de cartera.
3. Multi-despacho/multi-tenant robusto.
4. Landing pages conectadas con scoring automático de leads.
5. Motor de automatizaciones avanzado tipo “if-this-then-that”.

---

## 4) Checklist de validación (cierre Fase 1 + Fase 2)

### Producto
- [ ] El objetivo principal del CRM está claro y medible.
- [ ] Roles iniciales y de crecimiento definidos.
- [ ] Flujos end-to-end documentados.

### Funcional
- [ ] Módulos principales y submódulos definidos.
- [ ] KPI por módulo definidos.
- [ ] Dependencias entre áreas identificadas.

### MVP
- [ ] Alcance MVP recortado a operación real.
- [ ] Backlog de Fase 2 y Fase 3 acordado.
- [ ] Riesgos críticos identificados.

---

## 5) Riesgos importantes (directo)
1. **Querer meter IA e integraciones complejas antes del core operativo** → retrasa salida y no resuelve dolores principales.
2. **Modelo de datos sin estandarizar catálogos** → inconsistencias y reportes poco confiables.
3. **No diseñar permisos desde temprano** → deuda técnica fuerte al pasar de asesor a despacho.
4. **Automatizaciones sin dueño operativo** → alertas ignoradas y “ruido”.

---

## 6) Siguiente paso exacto recomendado
Pasar a **Fase 3 (Diseño del MVP detallado + roadmap de construcción técnica)** con estos entregables inmediatos:
1. Lista priorizada de historias de usuario del MVP (must/should/could).
2. Matriz de dependencias por módulo (qué bloquea qué).
3. Definición de datos mínimos obligatorios por entidad para operar.
4. Plan de construcción en sprints (4 a 6 sprints).

> Regla de ejecución para continuar: no escribir código grande hasta cerrar este diseño de MVP detallado.
