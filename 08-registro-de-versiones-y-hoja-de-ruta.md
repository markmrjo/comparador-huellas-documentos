# 8. Registro de versiones y hoja de ruta

## 8.1 Versiones del software

| Versión | Fecha | Cambios principales |
|---|---|---|
| 0.2.0 | 02/12/2026 | Tipo fundamental (Vucetich) para dubitados e indubitados: sugerencia automática, fórmula dactiloscópica, filtro por tipo en la búsqueda 1:N, tipo en el informe |
| 0.1.2 | 02/12/2026 | Depuración de núcleos y deltas falsos con reglas dactiloscópicas (dipolos, cantidad y distancia) |
| 0.1.1 | 01/12/2026 | Corrección: la aplicación se cerraba al cargar una imagen (actualización de la interfaz desde un hilo secundario). Prueba automática de la interfaz |
| 0.1.0 | 30/11/2026 | Primera versión: motor de cotejo, interfaz de escritorio, recorte de fichas, base 1:N, informe PDF, evaluación por lote, ejecutable de Windows. Validación piloto con 10 personas |

El detalle técnico está en `CHANGELOG.md`, en el repositorio del software.

## 8.2 Versiones de esta documentación

| Versión | Fecha | Cambios |
|---|---|---|
| 1.1 | 02/12/2026 | Tipo fundamental: requisitos RF-23 a RF-27, arquitectura, manual, validación de la sugerencia, glosario |
| 1.0 | 30/11/2026 | Documentación inicial: narrativa funcional, requisitos, arquitectura, manual, validación, política de datos, glosario |

## 8.3 Hoja de ruta

| Versión | Objetivo | Contenido previsto |
|---|---|---|
| ~~0.2~~ | **Clasificación** ✅ | Tipo fundamental, fórmula dactiloscópica y filtro por tipo (publicado en 0.2.0) |
| 0.3 | **Latentes** | Edición manual: agregar, borrar y mover minucias; marcar núcleo y delta; pintar zonas a excluir (empastes, cicatrices, verrugas). Herramienta *Preparar latente* (invertir, rotar, escala por testigo métrico o por distancia entre crestas, espejo). Búsqueda con las minucias editadas |
| 0.4 | **Calibración** | Validación con 100 personas y 200 latentes; umbrales calibrados; curva DET en la pestaña *Evaluación* |
| 0.5 | **Trazabilidad** | Registro de auditoría (usuario, acción, fecha, hash); informe de búsqueda 1:N en PDF; firma del informe |
| 0.6 | **Escala** | Indexación para bases grandes (el filtro por tipo fundamental ya existe desde 0.2.0); importación por lotes |
| 1.0 | **Versión estable** | Manual definitivo, informe de validación completo, instalador firmado |
