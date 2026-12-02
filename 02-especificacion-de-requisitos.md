# 2. Especificación de requisitos

Prioridad: **A** = imprescindible, **M** = importante, **B** = deseable. Estado según la versión 0.2.0.

## 2.1 Requisitos funcionales

| ID | Requisito | Prioridad | Estado v0.1.0 |
|---|---|---|---|
| RF-01 | Cargar imágenes de huellas en PNG, TIFF, BMP o JPG | A | ✅ |
| RF-02 | Indicar la resolución de la imagen (ppi) y normalizarla a 500 ppi | A | ✅ |
| RF-03 | Extraer minucias (finales de cresta y bifurcaciones) con posición y dirección | A | ✅ |
| RF-04 | Calcular y mostrar la dirección de las crestas | A | ✅ |
| RF-05 | Detectar y mostrar núcleo(s) y delta(s) | A | ✅ |
| RF-06 | Cotejar dos huellas (1:1) y obtener un puntaje de 0 a 100 | A | ✅ |
| RF-07 | Mostrar las minucias coincidentes numeradas y unidas entre ambas huellas | A | ✅ |
| RF-08 | Activar o desactivar capas: crestas, minucias, núcleo/delta, líneas de correspondencia | M | ✅ |
| RF-09 | Zoom y desplazamiento sobre las imágenes | M | ✅ |
| RF-10 | Medir la calidad de cada impresión y advertir cuando es baja | A | ✅ |
| RF-11 | Exportar un informe PDF con datos del caso, hash SHA-256, parámetros, resultados, figura y tabla de minucias | A | ✅ |
| RF-12 | Recortar automáticamente los 10 dedos de una ficha decadactilar escaneada | A | ✅ |
| RF-13 | Mantener una base local de indubitadas (alta, listado, baja) | A | ✅ |
| RF-14 | Buscar una huella en la base (1:N) y listar los N mejores candidatos | A | ✅ |
| RF-15 | Abrir un candidato de la búsqueda en la pantalla de cotejo 1:1 | M | ✅ |
| RF-16 | Evaluación por lote: matriz, histograma, umbral provisorio y acierto 1:N | M | ✅ |
| RF-17 | Ver las etapas de procesamiento (segmentación, orientación, realce, esqueleto) | B | ✅ |
| RF-18 | Uso por línea de comandos | B | ✅ |
| RF-23 | Asignar el tipo fundamental (Vucetich: A/I/E/V, X, 0, indeterminado) a dubitados e indubitados | A | ✅ v0.2.0 |
| RF-24 | Sugerir automáticamente el tipo fundamental y registrar si lo asignó el perito o fue sugerido | M | ✅ v0.2.0 |
| RF-25 | Mostrar la fórmula dactiloscópica de cada ficha (letra en pulgares, número en los demás dedos) | M | ✅ v0.2.0 |
| RF-26 | Filtrar la búsqueda 1:N por tipo fundamental, incluyendo siempre los registros sin clasificar | M | ✅ v0.2.0 |
| RF-27 | Avisar en el cotejo cuando los tipos fundamentales asignados no coinciden | M | ✅ v0.2.0 |
| RF-19 | Marcado y edición manual de minucias por el perito | A | ⏳ v0.3 |
| RF-20 | Registro de auditoría (quién, qué y cuándo) | M | ⏳ |
| RF-21 | Importación y exportación ANSI/NIST-ITL y WSQ | B | ⏳ |
| RF-22 | Impresiones palmares | B | ⏳ |

## 2.2 Requisitos no funcionales

| ID | Requisito | Prioridad | Estado |
|---|---|---|---|
| RNF-01 | **Funcionamiento local, sin conexión a internet**; ningún dato biométrico sale del equipo | A | ✅ |
| RNF-02 | Ejecutable para Windows 10/11 sin instalar Python | A | ✅ (GitHub Actions) |
| RNF-03 | Interfaz en español | A | ✅ |
| RNF-04 | La interfaz no se bloquea durante procesos largos (hilos en segundo plano) | M | ✅ |
| RNF-05 | Cotejo 1:1 en menos de 1 s, excluida la extracción (≈0,04 s medido) | M | ✅ |
| RNF-06 | Búsqueda en una base de 1.000 huellas en menos de 1 minuto | M | ✅ (≈40 s estimado) |
| RNF-07 | Trazabilidad: hash SHA-256 de los archivos de origen en la base y en los informes | A | ✅ |
| RNF-08 | Aviso permanente: el puntaje no es una identificación; decide el perito | A | ✅ |
| RNF-09 | El repositorio no contiene datos biométricos reales; las pruebas usan huellas sintéticas | A | ✅ |
| RNF-10 | Pruebas automáticas en cada cambio (integración continua) | M | ✅ |
| RNF-11 | Código abierto a auditoría por peritos de parte (parámetros documentados) | M | ✅ |

## 2.3 Restricciones
- Imágenes a 500 ppi (o con la resolución real indicada); fichas escaneadas en escala de grises.
- Las personas se identifican con **códigos**; los datos personales se guardan fuera del sistema.
- Base de datos de un único archivo `.db` por proyecto.

## 2.4 Criterios de aceptación de la versión
- Todas las pruebas automáticas pasan.
- El ejecutable de Windows se compila y genera un informe PDF en la prueba de arranque.
- En la evaluación piloto el dedo correcto aparece en el 1.er puesto en al menos el 80 % de los casos
  (resultado obtenido: 83 %).
