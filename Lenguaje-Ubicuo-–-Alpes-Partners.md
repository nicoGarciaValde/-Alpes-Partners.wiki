# Lenguaje Ubicuo – Alpes Partners

---

## 0. Convenciones
- **Nombres de eventos**: `SujetoAccionEnPasado` (p. ej., `ConversionRastreada`, `ComisionCalculada`).
- **Nombres de comandos**: `VerboSujeto` (p. ej., `RegistrarAfiliado`, `CalcularComision`).
- **Identificadores**: `id{Entidad}` (p. ej., `idAfiliado`, `idCampana`).
- **Trazabilidad**: todos los eventos incluyen `idEvento`, `timestamp`, `source`, `correlationId`.
- **Inmutabilidad**: los eventos son **inmutables**; cualquier corrección genera un **evento compensatorio**.

---

## 1) AS-IS (Monolito)

### 1.1 Actores
| Actor                 | Descripción breve                                   |
|----------------------|------------------------------------------------------|
| Marca                | Empresa anunciante que usa la plataforma             |
| Afiliado             | Publisher que dirige tráfico/conversiones            |
| Influencer           | Creador de contenido con audiencia                   |
| Embajador            | Cliente/Empleado que refiere                         |
| Operador de Pagos    | Tesorería/Finanzas que ejecuta pagos                 |
| Analista             | Consulta reportes/ETL batch                          |
| Soporte/Operaciones  | Resuelve disputas y tareas manuales                  |

### 1.2 Comandos (AS-IS)
| Comando                    | Contexto            | Intención                                                                 |
|---------------------------|---------------------|---------------------------------------------------------------------------|
| ConfigurarProgramaAfiliados | Monolito          | Crear/editar términos, cookie window, comisión base                       |
| RegistrarConversion         | Monolito          | Persistir conversión desde tags/píxel                                     |
| GenerarReporteBatch         | ReportesLegacy    | Ejecutar ETL y publicar reporte diferido                                  |
| EjecutarPagoManual          | PasarelaPagoExt   | Disparar pago a partner vía integración legacy                            |
| ResolverDisputa             | ProcesosManuales  | Registrar y resolver disputas de comisiones                               |

### 1.3 Eventos (AS-IS)
| Evento                    | Emisor             | Significado                                                           |
|--------------------------|--------------------|----------------------------------------------------------------------|
| ConversionRegistrada     | Monolito           | Se registró una conversión (batchable)                               |
| ComisionCalculadaBatch   | Monolito           | Cálculo por lote de comisiones                                       |
| ReporteGenerado          | ReportesLegacy     | Nuevo reporte disponible (no tiempo real)                             |
| PagoEjecutado            | PasarelaPagoExt    | Pago completado por integraciones heredadas                           |

### 1.4 Lecturas / Proyecciones (AS-IS)
| Proyección              | Fuente               | Uso                               |
|------------------------|----------------------|------------------------------------|
| ReporteRendimiento     | ETL → DWH            | KPIs diferidos para negocio        |
| ExtractoPagos          | Monolito + Pasarela  | Conciliación manual                |

### 1.5 Sistemas externos (AS-IS)
| Sistema/Proveedor        | Rol                             |
|-------------------------|----------------------------------|
| Pasarelas de Pago       | Ejecución de pagos               |
| Servicios de Tracking   | Recolección de clics/conversiones|
| Email/SMTP              | Comunicaciones puntuales         |

---

## 2) TO-BE (Arquitectura basada en eventos y microservicios)

> **Backbone**: Bus de eventos (Kafka/Equivalente). **Consistencia eventual**. **Autonomía por contexto**.

### 2.1 Actores
| Actor                 | Contexto principal            | Descripción breve                                  |
|----------------------|-------------------------------|-----------------------------------------------------|
| Marca                 | Gestión de Campañas/BC CRM    | Configura campañas, contratos, KPIs                 |
| Afiliado              | Gestión de Afiliados          | Se une a programas, recibe comisiones/pagos         |
| Influencer            | Gestión de Influencers        | Acepta briefings, publica contenido                  |
| Embajador             | Programas de Lealtad          | Refiere y recibe incentivos                         |
| Operador de Pagos     | Procesamiento de Pagos        | Supervisa lotes, conciliación                        |
| Analista              | Analytics/BI                  | Explora KPIs/insights en tiempo (casi) real          |
| Compliance Officer    | Cumplimiento                  | Monitorea fraude y reportes regulatorios             |
| Integrador B2B        | Pasarela API                  | Usa APIs públicas/privadas                           |

### 2.2 Comandos (TO-BE)
| Comando                         | Contexto                 | Idempotente | Descripción                                                                 |
|---------------------------------|--------------------------|-------------|-----------------------------------------------------------------------------|
| RegistrarAfiliado               | Gestión de Afiliados     | Sí          | Alta de afiliado y perfil                                                   |
| ActivarAfiliado                 | Gestión de Afiliados     | Sí          | Marca afiliado como activo                                                  |
| ConfigurarCampana               | Gestión de Campañas      | Sí          | Objetivos, presupuesto, canales, ventanas                                   |
| PublicarContenido               | Gestión de Influencers   | No          | Publicación con metadatos/briefing                                          |
| RegistrarEventoTracking         | Motor de Tracking        | Sí          | Ingesta de clic/conversión/venta                                            |
| CalcularComision                | Motor de Comisiones      | Sí          | Cálculo puntual/por lote                                                    |
| ProgramarPago                   | Procesamiento de Pagos   | Sí          | Crear instrucción/lote de pago                                              |
| ConfirmarPago                   | Procesamiento de Pagos   | Sí          | Confirmar/reconciliar pago                                                   |
| DispararNotificacion            | Notificaciones            | Sí          | Enviar mensaje según preferencia/canal                                      |
| VerificarCumplimiento           | Cumplimiento              | Sí          | Ejecutar reglas y scoring de riesgo                                         |

### 2.3 Eventos (TO-BE)
| Evento                         | Emisor                  | Consumidores típicos                           | Desencadena                                                    |
|-------------------------------|-------------------------|-----------------------------------------------|----------------------------------------------------------------|
| AfiliadoRegistrado            | Gestión Afiliados       | Notificaciones, Analytics, CRM                 | Bienvenida, métricas de adquisición                            |
| AfiliadoActivado              | Gestión Afiliados       | Campañas, Notificaciones, Analytics            | Inclusión en targeting                                         |
| InfluencerVerificado          | Gestión Influencers     | Campañas, Analytics                            | Habilitación en workflows                                     |
| CampanaCreada                 | Gestión Campañas        | Contenido, Notificaciones, Analytics           | Preparación de activos, briefing                               |
| CampanaActivada               | Gestión Campañas        | Tracking, Analytics                            | Inicio de medición                                              |
| ClickRastreado                | Motor Tracking          | Analytics, Comisiones                          | Sesión/atribución preliminar                                   |
| ConversionRastreada           | Motor Tracking          | Comisiones, Analytics, Notificaciones          | Cálculo de comisión, actualización de KPIs                     |
| ComisionCalculada             | Motor Comisiones        | Pagos, Analytics, Cumplimiento                 | Programación de pagos                                           |
| PagoProcesado                 | Procesamiento Pagos     | Cumplimiento, Notificaciones, Analytics        | Notificación de pago, reconciliación                           |
| ViolacionDetectada            | Cumplimiento            | Comisiones, Pagos, Notificaciones              | Congelar pago/ajuste, alerta                                   |
| InsightGenerado               | Analytics               | Campañas, Afiliados/Influencers                | Recomendaciones de optimización                                |

### 2.4 Lecturas / Proyecciones (TO-BE)
| Read Model / Proyección       | Origen (eventos)                             | Uso                                                                 |
|-------------------------------|----------------------------------------------|---------------------------------------------------------------------|
| DashboardRendimiento          | `Campana*`, `*Rastreada`, `Comision*`, `Pago*` | KPIs de conversión, ROI y revenue atribuible                        |
| ReporteAtribucion             | `ClickRastreado`, `ConversionRastreada`      | Trayectorias y modelos de atribución (data exploratoria)            |
| ExtractoComisionesPartner     | `ComisionCalculada`, `PagoProcesado`         | Balance de comisiones y estado de pago por partner                  |
| ColaNotificacionesPendientes  | `*Activado`, `*Procesado`, `*Detectada`      | Orquestación de envíos por canal/preferencias                       |
| PanelCumplimiento             | `ViolacionDetectada`, `PagoProcesado`        | Seguimiento de casos, auditoría y decisiones                        |

### 2.5 Sistemas externos (TO-BE)
| Sistema/Proveedor       | Interacción                       | Contrato/Patrón                         |
|-------------------------|-----------------------------------|-----------------------------------------|
| Pasarelas de Pago       | API síncrona + evento confirmación | **Outbox → Bus** + Webhook/API          |
| Antifraude              | API/Evento                        | **Open-Host Service** / **Published Language** |
| Email/SMS/Push          | API                               | Adaptadores por canal                   |
| eCommerce/CRMs          | API/ETL → API/Eventos             | API GW + Transformación                 |

---

## 3) Contratos de comandos/eventos (ejemplos)

### 3.1 Comando `CalcularComision`
```json
{
  "commandName": "CalcularComision",
  "idCalculo": "cc-2025-000123",
  "idPartner": "af-98765",
  "idConversion": "cv-33331",
  "modelo": "CPA|CPL|CPC|REVSHARE",
  "montoBase": 129.99,
  "moneda": "USD",
  "timestamp": "2025-08-17T14:20:35Z",
  "correlationId": "corr-01H..."
}