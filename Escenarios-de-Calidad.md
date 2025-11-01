# Escenarios de Calidad del Sistema de Gestión de Gastos

| Nº | Atributo de calidad | Estímulo | Fuente | Ambiente | Respuesta esperada | Medida de éxito | Prioridad |
|----|----------------------|-----------|----------|------------|--------------------|----------------|------------|
| 1 | **Rendimiento** | Registrar una transacción | Usuario autenticado | Normal (10k registros) | Operación guardada sin error | ≤ 2 s | Alta |
| 2 | **Rendimiento** | Consultar todas las transacciones | Usuario autenticado | Carga media | Lista mostrada completa | ≤ 3 s | Alta |
| 3 | **Disponibilidad** | Falla de conexión a MongoDB | Aplicación backend | Falla temporal BD | Mensaje de error sin caída | Reconexión < 30 s | Alta |
| 4 | **Seguridad** | Solicitud sin token válido | Cliente no autenticado | Producción | Rechazo con HTTP 401 | Ningún dato expuesto | Alta |
| 5 | **Seguridad** | Usuario intenta acceder a datos de otro usuario | Cliente autenticado | Producción | Rechazo con HTTP 403 | Datos aislados por ID | Alta |
| 6 | **Usabilidad** | Filtrar por categoría | Usuario | Web o móvil | Muestra lista filtrada y totales | ≤ 3 clics | Alta |
| 7 | **Usabilidad** | Crear nueva categoría | Usuario | Web | Interfaz clara con validación | Error < 1 % | Media |
| 8 | **Escalabilidad** | 100 usuarios simultáneos | Clientes autenticados | Servidor estándar | Sin degradación notable | Latencia < 3 s | Alta |
| 9 | **Confiabilidad** | Apagón inesperado del servidor | Hardware | Producción | Datos no corrompidos al reinicio | Integridad 100 % | Alta |
| 10 | **Interoperabilidad** | Integrar API REST con frontend React | Sistema externo | Desarrollo | Comunicación exitosa vía JSON | 100 % endpoints funcionales | Alta |
| 11 | **Auditabilidad** | Registrar cada transacción en log | Aplicación | Producción | Registro guardado con fecha y usuario | 100 % de operaciones logueadas | Media |
| 12 | **Recuperación ante fallos** | Reinicio del backend durante operación | Sistema | Producción | Reanudación automática tras reinicio | Reinicio < 60 s | Media |
