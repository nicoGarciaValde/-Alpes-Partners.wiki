# Entrega 003 – Contextos Acotados (Context Maps)

## Resumen
En esta entrega se documentan los **Contextos Acotados (Bounded Contexts)** de Alpes Partners y sus relaciones, diferenciando la arquitectura **AS-IS (monolito)** frente al diseño **TO-BE (arquitectura distribuida basada en eventos y microservicios)**.

Los mapas fueron modelados en **Context Mapper (CML)** y complementados con diagramas de relaciones.

---

## 1) AS-IS (Arquitectura Monolítica)

### 1.1 Descripción
- El sistema actual se compone de un **único contexto monolítico** que concentra:
  - Gestión de Afiliados  
  - Gestión de Campañas  
  - Motor de Tracking  
  - Procesamiento de Pagos  
  - Reportes y Analítica  

Esto genera **alta dependencia** y **baja flexibilidad** en la evolución del negocio.

### 1.2 Context Map AS-IS
![Context Map AS-IS](https://github.com/nicoGarciaValde/-Alpes-Partners/tree/main/cml/diagramas)

### 1.3 Tabla de Contextos (AS-IS)
| Bounded Context | Rol Actual                 | Relación Interna |
|-----------------|----------------------------|------------------|
| Monolito        | Sistema centralizado       | Todas las funciones integradas en un solo dominio |
| Pasarelas Pago  | Externo, integración legacy| API síncrona     |
| ReportesLegacy  | Externo, batch ETL         | Integración diferida |

---

## 2) TO-BE (Arquitectura Distribuida)

### 2.1 Descripción
- La arquitectura futura se organiza en **múltiples bounded contexts independientes**, con integración mediante **eventos y contratos claros**.  
- Se busca **consistencia eventual**, **autonomía de equipos** y **escalabilidad del negocio**.

### 2.2 Context Map TO-BE
![Context Map TO-BE](https://github.com/nicoGarciaValde/-Alpes-Partners/tree/main/cml/diagramas)

### 2.3 Tabla de Contextos (TO-BE)
| Bounded Context         | Tipo de Subdominio | Relaciones principales |
|--------------------------|--------------------|------------------------|
| Gestión de Afiliados     | Core               | Publica eventos a Motor Comisiones y Notificaciones |
| Gestión de Campañas      | Core               | Se integra con Influencers, Tracking y Analytics |
| Gestión de Influencers   | Core               | Relación con Campañas y CRM |
| Motor de Tracking        | Core               | Publica eventos `ClickRastreado`, `ConversionRastreada` |
| Motor de Comisiones      | Supporting/Core    | Consume Tracking, emite `ComisionCalculada` a Pagos |
| Procesamiento de Pagos   | Supporting         | Consume Comisiones, emite `PagoProcesado` |
| Analytics/BI             | Supporting         | Consume de Tracking, Campañas, Comisiones y Pagos |
| Cumplimiento             | Supporting         | Consume Comisiones y Pagos para detectar violaciones |
| Comunicación/CRM         | Supporting/Generic | Consume eventos de Afiliados, Campañas, Pagos |

---

## 3) Relaciones Identificadas

### 3.1 Relaciones AS-IS
- **Monolito ↔ Pasarela Pago**: integración síncrona vía API legacy.  
- **Monolito ↔ ReportesLegacy**: batch ETL con latencia de horas.  

### 3.2 Relaciones TO-BE
| Origen                  | Destino                 | Relación / Patrón                  |
|--------------------------|-------------------------|-------------------------------------|
| Gestión de Afiliados     | Motor Comisiones        | Publicación de eventos (`Afiliado*`) |
| Motor de Tracking        | Motor Comisiones        | Publicación de conversiones (`ConversionRastreada`) |
| Motor Comisiones         | Procesamiento de Pagos  | Publicación `ComisionCalculada`     |
| Procesamiento de Pagos   | Cumplimiento / Notificaciones | Publicación `PagoProcesado` |
| Gestión de Campañas      | Influencers, Analytics  | Customer-Supplier + Published Language |
| Cumplimiento             | Motor Comisiones / Pagos| OHS (Open Host Service)             |
| Analytics/BI             | Campañas, Partners      | Published Language (insights)       |

---

## 4) Archivos relacionados
- [`contextmap-as-is.cml`](../blob/main/contextmap-as-is.cml)  
- [`contextmap-to-be.cml`](../blob/main/contextmap-to-be.cml)  

---

## Conclusiones
- El **AS-IS** muestra un fuerte acoplamiento y dependencia de integraciones batch/síncronas.  
- El **TO-BE** define una arquitectura **event-driven**, con separación de responsabilidades y **bounded contexts claros**.  
- La clasificación de dominios (Core, Supporting, Generic) guía las prioridades de diseño y evolución tecnológica.  
