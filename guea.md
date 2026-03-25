# Revisión del estado de los requisitos del proyecto base

## Criterio utilizado

La revisión se basa en los requisitos que pudieron trazarse directamente desde el repositorio y sus README históricos. La tabla utiliza la clasificación solicitada: `Implementado`, `Parcialmente implementado` o `No implementado`.

| ID | Requisito (HU) | Estado actual | Evidencia | Comentario |
| --- | --- | --- | --- | --- |
| HU001 | Simular un préstamo y registrar la solicitud | `Implementado` | `src/public/js/loanSimulator.js`, `src/routes/loanRequests.js`, `src/views/simulator.ejs` | El usuario puede definir monto y plazo, revisar cuota, CAE y amortización, y registrar una solicitud en PostgreSQL. |
| HU002 | Monitorear el estado de una solicitud de préstamo | `Implementado` | `db/init/001_hu002.sql`, `src/routes/loanStatus.js`, `src/views/requests.ejs`, `src/views/request_detail.ejs` | Existen endpoints para listado, estado, timeline y cambio de estado, además de un worker de notificaciones y vistas de seguimiento. |
| HU003 | Gestionar aprobación, contrato, firma digital y préstamos activos | `Parcialmente implementado` | `src/views/contract.ejs`, `src/views/my_loans.ejs`, `src/routes/loanStatus.js`, `src/utils/installments.js` | El flujo funcional existe, pero la firma es simulada, el desembolso también se modela como evento y la aprobación no tiene separación explícita de roles. |
| HU004 | Registro e inicio de sesión del solicitante | `Parcialmente implementado` | `src/routes/index.js`, `src/routes/applicants.js`, `src/views/register.ejs`, `src/views/login.ejs` | Hay registro, hash de contraseña y una vista de “Mi Cuenta”, pero no existe una sesión robusta del lado servidor ni control de acceso real. |
| HU005 | Pago de cuotas del préstamo (registro, mora, actualización de saldo) | `Parcialmente implementado` | `src/routes/payments.js`, `src/utils/installments.js`, `src/views/my_loans.ejs` | El flujo de pago y registro de cuotas existe. Falta: cálculo automático de mora por atrasos, validaciones de recargos y pruebas end-to-end. |
| HU006 | Consultar historial de pagos y comprobante simple | `Implementado` | `src/routes/payments.js`, `src/views/payment_result.ejs`, `src/views/my_loans.ejs` (tabla de historial) | El historial de pagos está integrado en "Mis Préstamos Activos" mostrando cuotas pagadas, pendientes y fecha. El comprobante simple existe en `payment_result.ejs`. Falta: vista separada del historial, comprobante descargable. |

## Observación importante

No se encontró evidencia local suficiente de una `HU005` dentro del repositorio actual ni dentro de los README históricos revisados. Si esa HU forma parte del backlog original en la wiki o en el tablero del proyecto 2025-2, conviene agregarla manualmente a esta tabla con su estado, evidencia y comentario correspondiente.

## Síntesis de la revisión

- Requisitos completamente implementados y visibles en el repositorio: `HU001` y `HU002`.
- Requisitos con implementación funcional, pero todavía incompleta o dependiente de simulaciones: `HU003`, `HU004` y `HU006`.
- Requisito no trazable con la evidencia local revisada: `HU005` o equivalente, si existió en el backlog original.