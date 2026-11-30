# 5. Protocolo e informe de validación

## 5.1 Objetivo
Medir la capacidad del sistema para:
- (a) asignar un puntaje mayor a los pares del **mismo dedo** que a los de **dedos distintos**;
- (b) ubicar el dedo correcto en los primeros puestos de una **búsqueda 1:N**;

e identificar las condiciones en que falla.

## 5.2 Protocolo

| Paso | Detalle |
|---|---|
| Muestra | N personas × 2 fichas decadactilares tomadas por separado (A y B) |
| Digitalización | Ficha completa, 500 ppi, escala de grises, TIFF sin compresión |
| Anonimización | Código de persona (P01…); los nombres se guardan fuera del sistema |
| Recorte | Automático (`recortar`); se verifica visualmente el orden D1–D10 |
| Cotejos | Cada dedo de la ficha A contra los 10·N dedos de las fichas B (todas contra todas) |
| Métricas | Distribución de puntajes; tasa de detección (TPR) y de falsas coincidencias (FMR) según el umbral; acierto 1:N en los puestos 1, 3, 5 y 10 |
| Calidad | Porcentaje de la huella con coherencia > 0,6; análisis de los fallos según la calidad |
| Separación | Para fijar umbrales definitivos: 70 % de la muestra para calibrar y 30 % para probar |

Tamaños orientativos: piloto de 10 personas (funcionamiento y modos de falla); calibración de 100 personas
con 2 fichas cada una, más 200 latentes con autor conocido (umbral con margen de ±2 %).

## 5.3 Resultados del piloto (software v0.1.0, 30/11/2026)

**Muestra:** 10 personas × 2 fichas = 200 impresiones roladas → 100 pares del mismo dedo y 9.900 pares de dedos distintos.

### Puntajes

| | Mismo dedo (100) | Dedos distintos (9.900) |
|---|---|---|
| Puntaje: mínimo / mediana / máximo | 13,3 / 53,6 / 80,1 | 6,7 / 17,4 / 43,1 |
| Minucias coincidentes: mediana | 21 | 6 |

![Matriz de puntajes](img/validacion-piloto-matriz.png)
![Histograma](img/validacion-piloto-histograma.png)

### Umbral (1:1)

| Umbral | Mismo dedo detectado (TPR) | Falsas coincidencias | FMR |
|---|---|---|---|
| 30 | 79 % | 91 de 9.900 | 0,92 % |
| 35 | 72 % | 13 | 0,13 % |
| 40 | 68 % | 2 | 0,02 % |
| **44** | **66 %** | **0** | **0 %** |

Con 0 falsas coincidencias en 9.900 cotejos, la "regla del 3" da una FMR menor que 0,03 % (95 % de confianza).
Esta cifra debe tomarse con cautela: los cotejos no son independientes (10 personas) e incluyen dedos de la
misma persona.

### Búsqueda 1:N (100 consultas contra 100 candidatos)

| Dedo correcto en el puesto… | 1 | ≤ 3 | ≤ 5 | ≤ 10 |
|---|---|---|---|---|
| Todas las impresiones | **83 %** | 86 % | 86 % | 89 % |
| Ambas impresiones con calidad ≥ 40 % (69 pares) | **96 %** | | | |

### Análisis de los fallos
- 17 dedos no quedaron en el 1.er puesto; **7 corresponden a la persona P08**, cuyas fichas tienen la menor calidad
  promedio (33 %), seguida por P06 (37 %).
- En los fallos, la calidad de la peor impresión del par tuvo una mediana de 29 %; en los aciertos, de 55 %.
- Causa principal: **exceso de tinta y rolado desparejo**, que generan zonas empastadas sin minucias confiables.
- Causas secundarias: impresiones parciales o corridas, segunda falange incluida en el recorte, puntos singulares
  falsos en zonas de ruido (mitigado con el control de confiabilidad).

### Conclusiones
1. El sistema separa claramente los pares del mismo dedo de los de dedos distintos cuando la calidad es adecuada.
2. El umbral provisorio de **44 puntos** no produjo falsas coincidencias en el piloto, pero detecta solo dos de cada
   tres pares del mismo dedo. Como herramienta de búsqueda (lista de candidatos), el desempeño es mejor:
   83 % en el primer puesto.
3. La **calidad de la toma** es el factor determinante; el aviso de baja calidad debe tenerse en cuenta.
4. El piloto no alcanza para estimar tasas de error con validez estadística: se requiere la etapa de calibración
   (100 personas y latentes con autor conocido).

## 5.4 Historial de validaciones

| Fecha | Versión | Muestra | Acierto 1:N (1.er puesto) | Umbral sin falsos | Observaciones |
|---|---|---|---|---|---|
| 30/11/2026 | 0.1.0 | 10 personas × 2 fichas | 83 % (96 % con calidad ≥ 40 %) | 44 | Piloto inicial |
