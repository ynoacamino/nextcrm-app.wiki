# Resumen Ejecutivo - Plan de Pruebas Unitarias
## NextCRM - Módulos de Facturación

---

## Visión General

Este documento resume el plan de pruebas unitarias para tres módulos críticos del sistema de facturación:

| Módulo | Ubicación | Casos | Cobertura |
|--------|-----------|-------|-----------|
| **PDF Export** | `/api/invoices/[id]/pdf` | 12 | 90% |
| **Activity Log** | `Invoice_Activity` | 10 | 85% |
| **Admin Settings** | `/admin/invoices` | 20 | 90% |
| **TOTAL** | - | **42** | **88%** |

---

## Modulo 1: PDF Export

### Descripción
Endpoint GET que genera URLs presignadas para descargar PDFs de facturas desde MinIO/S3.

### Casos de Prueba

#### Autenticación & Autorización (5 tests)
- [ ] TC-PDF-001: Rechazar sin autenticación (401)
- [ ] TC-PDF-002: Rechazar token expirado (401)
- [ ] TC-PDF-003: Rechazar acceso a factura ajena (404)
- [ ] TC-PDF-004: Permitir manager a cualquier factura
- [ ] TC-PDF-005: Permitir admin a cualquier factura

#### Funcionalidad (3 tests)
- [ ] TC-PDF-006: 404 cuando factura no existe
- [ ] TC-PDF-007: 404 cuando PDF no generado (factura DRAFT)
- [ ] TC-PDF-008: Retornar redirect con URL presignada

#### Errores (2 tests)
- [ ] TC-PDF-009: Manejar error de MinIO
- [ ] TC-PDF-010: Manejar error de BD

#### Permisos Avanzados (2 tests)
- [ ] TC-PDF-011: Propietario puede acceder
- [ ] TC-PDF-012: Rechazar si estado no permite PDF

### Archivo de Pruebas
```
__tests__/invoices/pdf-export.test.ts
```

### Stack Tecnológico
- Jest
- NextJS API Routes
- Mocks: Prisma, MinIO, Auth

---

## Modulo 2: Activity Log

### Descripción
Sistema de auditoría que registra cada acción en facturas con actor, timestamp y metadatos.

### Casos de Prueba

#### Registro de Actividades (4 tests)
- [ ] TC-ACT-001: Registrar emisión de factura
- [ ] TC-ACT-002: Registrar actualización de campos
- [ ] TC-ACT-003: Registrar cancelación
- [ ] TC-ACT-004: Registrar pago agregado

#### Consultas y Auditoría (3 tests)
- [ ] TC-ACT-005: Obtener historial ordenado por fecha
- [ ] TC-ACT-006: Filtrar por tipo de acción
- [ ] TC-ACT-007: Verificar actor correcto

#### Integridad de Datos (3 tests)
- [ ] TC-ACT-008: Timestamp automático
- [ ] TC-ACT-009: Metadatos JSON válidos
- [ ] TC-ACT-010: Cascada onDelete con factura

### Archivo de Pruebas
```
__tests__/invoices/activity-log.test.ts
```

### Modelo de Datos
```typescript
Invoice_Activity {
  id        uuid
  invoiceId uuid (FK)
  actorId   uuid (FK -> Users)
  action    string ("issue", "send", "update", "cancel", "payment_added")
  meta      json
  createdAt datetime
}
```

---

## Modulo 3: Admin Settings

### Descripción
Panel administrativo para gestionar tasas fiscales, series de numeración, divisas y configuración global.

### Casos de Prueba

#### Tax Rates (6 tests)
- [ ] TC-ADMIN-001: Crear nueva tasa fiscal
- [ ] TC-ADMIN-002: Validar tasa duplicada (409)
- [ ] TC-ADMIN-003: Actualizar tasa fiscal
- [ ] TC-ADMIN-004: Desactivar tasa (soft delete)
- [ ] TC-ADMIN-005: Listar tasas activas
- [ ] TC-ADMIN-006: Establecer tasa por defecto

#### Invoice Series (4 tests)
- [ ] TC-ADMIN-007: Crear nueva serie
- [ ] TC-ADMIN-008: Validar template de prefijo
- [ ] TC-ADMIN-009: Actualizar política de reset
- [ ] TC-ADMIN-010: Establecer serie por defecto

#### Global Settings (5 tests)
- [ ] TC-ADMIN-011: Obtener configuración actual
- [ ] TC-ADMIN-012: Actualizar moneda base
- [ ] TC-ADMIN-013: Validar código ISO 4217
- [ ] TC-ADMIN-014: Actualizar datos empresa
- [ ] TC-ADMIN-015: Actualizar días vencimiento

#### Validaciones (5 tests)
- [ ] TC-ADMIN-016: Rango tasa 0-100%
- [ ] TC-ADMIN-017: Validar permisos admin
- [ ] TC-ADMIN-018: Sincronizar cambios default
- [ ] TC-ADMIN-019: No eliminar serie en uso
- [ ] TC-ADMIN-020: Auditar cambios en settings

### Archivos de Pruebas
```
__tests__/invoices/admin-settings.test.ts
lib/__tests__/invoices/tax-rates.test.ts
lib/__tests__/invoices/series.test.ts
```

### Modelos de Datos
```typescript
Invoice_TaxRates {
  id, name, rate (0-100), isDefault, active, createdAt, updatedAt
}

Invoice_Series {
  id, name, prefixTemplate, resetPolicy (YEARLY|MONTHLY|NEVER),
  counter, currentYear, isDefault, active, createdAt, updatedAt
}

Invoice_Settings {
  id, baseCurrency, defaultSeriesId, defaultTaxRateId,
  defaultDueDays, bankName, bankAccount, iban, swift,
  company* (15 campos), footerText, updatedAt
}
```

---

## Cobertura de Codigo

### Objetivos por Módulo

| Métrica | PDF Export | Activity Log | Admin Settings | Global |
|---------|-----------|--------------|-----------------|--------|
| Line Coverage | 90% | 85% | 90% | 88% |
| Branch Coverage | 85% | 80% | 85% | 83% |
| Function Coverage | 100% | 95% | 100% | 98% |

### Exclusiones
```javascript
// Excluir de cobertura:
- *.test.ts
- node_modules/**
- fonts y assets
- archivos de configuración
```

---

## Stack Tecnologico

### Librerías
```json
{
  "jest": "^29.0.0",
  "ts-jest": "^29.0.0",
  "@testing-library/node": "^16.0.0",
  "@types/jest": "^29.0.0",
  "prisma": "^4.0.0",
  "decimal.js": "^10.0.0"
}
```

### Herramientas
- Jest: Framework de testing
- TypeScript: Type safety
- Prisma: ORM y mocking
- NextJS: API Routes testing

---

## Estructura de Carpetas

```
nextcrm-app/
├── __tests__/
│   ├── invoices/
│   │   ├── pdf-export.test.ts
│   │   ├── activity-log.test.ts
│   │   └── admin-settings.test.ts
│   └── lib/
│       └── invoices/
│           ├── permissions.test.ts
│           ├── storage.test.ts
│           ├── tax-rates.test.ts
│           └── series.test.ts
├── lib/
│   ├── invoices/
│   │   ├── permissions.ts
│   │   ├── storage.ts
│   │   ├── pdf/
│   │   │   └── render.ts
│   │   └── __tests__/
│   │       └── test-helpers.ts
│   └── minio.ts
├── actions/
│   └── invoices/
│       ├── create-invoice.ts
│       ├── issue-invoice.ts
│       ├── update-invoice.ts
│       ├── cancel-invoice.ts
│       ├── add-payment.ts
│       └── __tests__/
├── app/
│   └── api/
│       └── invoices/
│           └── [invoiceId]/
│               └── pdf/
│                   ├── route.ts
│                   └── __tests__/
├── PLAN_PRUEBAS_UNITARIAS.md (este documento)
├── GUIA_IMPLEMENTACION_PRUEBAS.md
└── jest.config.ts
```

---

## Checklist de Ejecucion

### Fase 1: Setup (Semana 1)
- [ ] Configurar Jest y TypeScript
- [ ] Crear jest.config.ts
- [ ] Crear jest.setup.ts
- [ ] Crear test-helpers.ts
- [ ] Documentar estándares

### Fase 2: PDF Export (Semanas 2-3)
- [ ] Crear archivo pdf-export.test.ts
- [ ] Implementar 12 casos de prueba
- [ ] Lograr 90%+ cobertura
- [ ] Revisión de permisos
- [ ] Validar con CI/CD

### Fase 3: Activity Log (Semanas 4-5)
- [ ] Crear archivo activity-log.test.ts
- [ ] Implementar 10 casos de prueba
- [ ] Lograr 85%+ cobertura
- [ ] Probar cascada de eliminación
- [ ] Integración con acciones

### Fase 4: Admin Settings (Semanas 6-8)
- [ ] Crear admin-settings.test.ts
- [ ] Crear tax-rates.test.ts
- [ ] Crear series.test.ts
- [ ] Implementar 20 casos de prueba
- [ ] Lograr 90%+ cobertura
- [ ] Probar transacciones

### Fase 5: Refinamiento (Semana 9)
- [ ] Integración entre módulos
- [ ] Performance testing
- [ ] Documentación final
- [ ] Cierre y Sign-off

---

## Ejecucion de Pruebas

### Comandos Básicos
```bash
# Ejecutar todas las pruebas
npm test

# Modo watch para desarrollo
npm test -- --watch

# Módulo específico
npm test -- __tests__/invoices/pdf-export.test.ts

# Con cobertura
npm test -- --coverage

# Verbose
npm test -- --verbose

# Solo casos específicos
npm test -- --testNamePattern="TC-PDF-001"
```

### CI/CD Integration
```yaml
name: Unit Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm test -- --coverage
      - run: npm test -- --coverage --maxWorkers=1 # DB tests
      - uses: codecov/codecov-action@v3
```

---

## 📈 Métricas y Reportes

### Comando de Cobertura
```bash
npm test -- --coverage
# Genera: coverage/lcov-report/index.html
```

### Salida Esperada
```
File                        | % Stmts | % Branch | % Funcs | % Lines |
----------------------------|---------|----------|---------|---------|
All files                   |   88.5  |   83.2   |   98.1  |   88.7  |
 app/api/invoices/[id]/pdf  |   91.2  |   87.5   |  100    |   91.0  |
 lib/invoices/              |   89.3  |   84.1   |   97.5  |   89.5  |
 actions/invoices/          |   86.0  |   80.0   |   97.0  |   86.2  |
```

---

## Seguridad y Validacion

### Aspectos Clave
- Validación de autenticación
- Control de autorización por rol
- Inyección SQL prevention (Prisma)
- Validación de entrada
- Manejo de errores
- Integridad referencial

### Tests de Seguridad
- [ ] Verificar no se exponen datos sensibles
- [ ] Validar hashmaps no contienen secretos
- [ ] Comprobar no hay hardcoded credentials
- [ ] Auditar logs sensibles

---

## Contacto y Soporte

### Documentación Completa
- [Plan Detallado](./PLAN_PRUEBAS_UNITARIAS.md)
- [Guía de Implementación](./GUIA_IMPLEMENTACION_PRUEBAS.md)

### Referencias
- [Jest Documentation](https://jestjs.io/)
- [Prisma Testing Guide](https://www.prisma.io/docs/guides/testing)
- [NextJS Testing](https://nextjs.org/docs/testing)

---

## Historial de Versiones

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 2026-05-28 | Documento inicial - 42 casos de prueba |

---

##  Aprobación

| Rol | Nombre | Fecha | Firma |
|-----|--------|-------|-------|
| QA Lead | _________ | ______ | _____ |
| Dev Lead | _________ | ______ | _____ |
| PM | _________ | ______ | _____ |

---

## Referencias Normativas

- ISO/IEC/IEEE 29119-3 (Software Testing)
- ISTQB Foundation Level Guidelines
- Google Testing Best Practices
- Jest Testing Patterns

---

**Documento de carácter normativo para pruebas de software - Confidencial**
