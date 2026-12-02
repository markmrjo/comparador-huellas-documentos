# 1. Narrativa funcional

**Proyecto:** Comparador de Huellas — comparador automático de huellas dactilares tipo AFIS
**Versión del documento:** 1.1 (corresponde al software v0.2.0)
**Fecha:** 30/11/2026
**Autor:** Marcos Nicolás Molina Rojo — Lic. en Criminalística, Sección Papiloscopía y Rastros

---

## 1.1 Propósito

El Comparador de Huellas es una aplicación de escritorio que asiste al perito papiloscópico en dos tareas:

1. **Cotejo 1:1**: comparar una huella dubitada con una indubitada y mostrar en forma gráfica las coincidencias
   (minucias, dirección de crestas, núcleo y delta) junto con un puntaje de similitud.
2. **Búsqueda 1:N**: buscar una huella en una base local de indubitadas y obtener una **lista de candidatos**
   ordenada por puntaje, del mismo modo en que lo hace un AFIS.

El sistema **no identifica**: propone y documenta. La conclusión (identificación, exclusión o inconclusión)
corresponde siempre al perito, mediante la metodología **ACE-V** (Análisis, Comparación, Evaluación y Verificación).

## 1.2 Contexto y problema

En la práctica, la comparación de huellas sin un AFIS requiere revisar manualmente fichas decadactilares, lo que
consume tiempo y depende por completo de la búsqueda visual. Los AFIS comerciales son costosos y no siempre están
disponibles para tareas de apoyo, capacitación o investigación. Este proyecto propone una herramienta:

- **local**: funciona en una PC con Windows, sin conexión a internet, y ningún dato biométrico sale del equipo;
- **transparente**: muestra qué minucias coincidieron, dónde y con qué dirección, para que el perito pueda verificarlo;
- **trazable**: cada informe registra el hash SHA-256 de los archivos, los parámetros y la versión del software;
- **validable**: incluye una herramienta de evaluación por lote para medir el desempeño con datos propios.

## 1.3 Usuarios

| Usuario | Descripción | Uso principal |
|---|---|---|
| Perito papiloscópico | Profesional que realiza cotejos y dictámenes | Cotejo 1:1, búsqueda 1:N, informes |
| Operador / auxiliar | Personal que digitaliza fichas | Escaneo y carga de fichas en la base |
| Responsable de validación | Perito que evalúa el desempeño del sistema | Evaluación por lote, umbrales |
| Docente / estudiante | Formación en dactiloscopía | Visualización de minucias, crestas y puntos singulares |

## 1.4 Escenarios de uso

### Escenario A — Cotejo de una huella dubitada contra una ficha
1. El perito abre la pestaña **Cotejo 1:1** y carga la huella dubitada (indicando su resolución, por ejemplo 1000 ppi
   para una fotografía de latente con testigo métrico) y la indubitada.
2. Presiona **COTEJAR**. El sistema alinea ambas impresiones y muestra:
   - la dirección de las crestas (trazos verdes);
   - las minucias: finales de cresta (círculo rojo) y bifurcaciones (cuadrado azul), cada una con su dirección;
   - el núcleo (N) y el delta (D);
   - las minucias coincidentes, en amarillo, numeradas y unidas entre ambas imágenes.
3. El panel de resultados informa el puntaje (0–100), la cantidad de minucias coincidentes, la concordancia de la
   orientación de crestas y de núcleo/delta, la rotación detectada y la calidad de cada impresión.
4. Si alguna impresión tiene baja calidad, el sistema lo advierte.
4 bis. El sistema sugiere el **tipo fundamental** de cada huella (Vucetich); el perito lo confirma o corrige. Si los tipos asignados no coinciden, se muestra un aviso.
5. El perito completa referencia, operador y observaciones, y exporta el **informe PDF**.
6. El perito realiza su propio análisis ACE-V; el informe automático es un antecedente de apoyo.

### Escenario B — Alta de fichas decadactilares en la base
1. El operador escanea la ficha **completa** a 500 ppi, en escala de grises.
2. En la pestaña **Fichas decadactilares** abre el archivo; el sistema detecta y ordena los 10 dedos (D1–D10),
   aunque la grilla esté corrida o inclinada.
3. Verifica visualmente el orden, asigna un **código de persona** (sin datos personales) y la ficha (A, B…).
   Revisa el **tipo fundamental** sugerido de cada dedo y la **fórmula dactiloscópica** resultante.
4. Presiona **Agregar los 10 dedos a la base**. Cada registro guarda la plantilla, la imagen y el hash de la ficha.

### Escenario C — Búsqueda 1:N
1. En **Base y búsqueda 1:N** el perito abre la base, indica opcionalmente el **tipo fundamental** del rastro (para buscar solo
   en ese tipo y en los registros sin clasificar) y presiona **Buscar huella en la base…**.
2. El sistema coteja la huella contra todos los registros y muestra los N mejores candidatos
   (puesto, código, dedo, ficha, puntaje, minucias coincidentes, orientación).
3. Con doble clic sobre un candidato, el par se abre en **Cotejo 1:1** para su revisión detallada e informe.

### Escenario D — Validación del sistema
1. El responsable reúne fichas de prueba (por ejemplo, 10 personas con 2 fichas cada una) y las recorta.
2. En **Evaluación** ejecuta el cotejo de todas contra todas.
3. El sistema genera la matriz de puntajes, el histograma (mismo dedo / dedos distintos), un umbral provisorio
   y el porcentaje de acierto de la búsqueda 1:N (dedo correcto en el puesto 1, 3, 5 y 10).

## 1.5 Qué hace el sistema por dentro (resumen funcional)

| Etapa | Descripción |
|---|---|
| Segmentación | Separa la huella del fondo |
| Campo de orientación | Calcula la dirección de las crestas en cada punto y su nitidez (coherencia) |
| Frecuencia de crestas | Estima la distancia entre crestas |
| Realce | Filtros de Gabor orientados según la dirección y frecuencia de las crestas |
| Esqueleto | Reduce cada cresta a una línea de 1 píxel |
| Minucias | Detecta finales y bifurcaciones (número de cruce), con dirección; descarta las de zonas empastadas y los fragmentos cortos |
| Puntos singulares | Detecta núcleo y delta mediante el índice de Poincaré, con un control de confiabilidad |
| Calidad | Porcentaje de la huella con crestas nítidas |
| Cotejo | Compara la geometría local de cada minucia con sus vecinas, alinea ambas huellas (rotación y desplazamiento), cuenta las minucias coincidentes y verifica la concordancia de la orientación de crestas y de núcleo/delta |

## 1.6 Alcance

**Incluido (v0.2.0):** cotejo 1:1, recorte de fichas, base local y búsqueda 1:N, informe PDF, evaluación por lote,
aviso de baja calidad, tipo fundamental (Vucetich) con sugerencia automática, fórmula dactiloscópica, filtro por tipo,
ejecutable de Windows.

**No incluido (versiones futuras):** marcado manual de minucias por el perito (para latentes de baja calidad),
impresiones palmares, formatos ANSI/NIST-ITL y WSQ, control de usuarios y registro de auditoría, comparación
con ajuste de distorsión no rígida, base con miles de fichas (indexación).

## 1.7 Limitaciones conocidas
- El puntaje es **orientativo**; el umbral debe fijarse con validación propia.
- Impresiones muy entintadas, corridas o parciales reducen fuertemente el desempeño (ver informe de validación).
- La validación actual es un **piloto** (10 personas), insuficiente para estimar tasas de error con validez estadística.
- No reemplaza al perito ni a un AFIS certificado.
