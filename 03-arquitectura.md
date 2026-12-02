# 3. Arquitectura

## 3.1 Vista general

```mermaid
flowchart LR
    subgraph PC["PC del perito (sin internet)"]
        GUI["Interfaz PySide6<br/>gui/app.py"]
        CLI["Línea de comandos<br/>__main__.py"]
        MOTOR["Motor<br/>motor.py"]
        REC["Recorte de fichas<br/>recorte.py"]
        BASE["Base 1:N<br/>base.py"]
        INF["Informe PDF<br/>informe.py"]
        CLA["Tipo fundamental<br/>clasificacion.py"]
        LOTE["Evaluación<br/>lote.py"]
        GRAF["Gráficos<br/>graficos.py"]
        DB[("huellas.db<br/>SQLite")]
    end
    GUI --> MOTOR & REC & BASE & INF & LOTE & GRAF & CLA
    BASE --> CLA
    CLI --> MOTOR & REC & BASE & INF & LOTE
    BASE --> MOTOR
    BASE <--> DB
    INF --> GRAF
    LOTE --> MOTOR & GRAF
```

| Módulo | Responsabilidad |
|---|---|
| `motor.py` | Procesamiento de imagen y cotejo. Sin dependencias de interfaz |
| `clasificacion.py` | Tipo fundamental (Vucetich): símbolos, fórmula dactiloscópica y sugerencia automática |
| `graficos.py` | Figuras (matplotlib orientado a objetos): cotejo y etapas |
| `recorte.py` | Detección y recorte de los 10 dedos de una ficha |
| `base.py` | Base SQLite: alta, baja, listado, carga de plantillas, búsqueda 1:N |
| `informe.py` | Informe PDF (A4) con hash, parámetros, figura y tabla de minucias |
| `lote.py` | Evaluación todas contra todas, en paralelo (multiprocessing) |
| `gui/app.py` | Ventana principal, 4 pestañas, tareas en segundo plano |

Tecnologías: Python 3.12, NumPy, SciPy, OpenCV, scikit-image, matplotlib, Pillow, PySide6 (Qt 6),
PyInstaller y GitHub Actions.

## 3.2 Proceso de extracción

```mermaid
flowchart TD
    A[Imagen] --> B[Normalizar a 500 ppi]
    B --> C[Segmentación por varianza local]
    C --> D[Campo de orientación por gradientes<br/>+ coherencia]
    D --> E[Período de crestas por autocorrelación]
    E --> F[Realce con 16 filtros de Gabor orientados]
    F --> G[Binarización + esqueletización]
    G --> H[Minucias: número de cruce 1 = final, 3 = bifurcación]
    H --> I[Filtros: borde, coherencia < 0,45,<br/>ramas cortas, pares muy próximos]
    I --> J[Descriptor local: 6 vecinas<br/>distancia, ángulo relativo, dirección relativa]
    D --> K[Índice de Poincaré: +½ núcleo, −½ delta, +1 verticilo]
    K --> L[Confiabilidad: coherencia en anillo ≥ 0,45]
    L --> L2[Reglas: descartar dipolos núcleo-delta < 45 px;<br/>máx. 2 núcleos próximos; deltas ≤ núcleos, a 40–330 px del núcleo]
    D --> M[Calidad = % de la huella con coherencia > 0,6]
```

## 3.3 Proceso de cotejo

1. **Similitud local** de todos los pares de minucias (vectorizada): cuántas vecinas coinciden en distancia
   (±6 px + 10 %), ángulo relativo (±20°) y dirección relativa (±26°).
2. **Candidatos de alineación**:
   - transformada de Hough sobre pares con similitud ≥ 0,3, ponderada por la similitud (rotación en intervalos de 8°, traslación en intervalos de 12 px);
   - **anclaje en núcleo**: se superpone núcleo con núcleo y se busca la rotación (±40°) que maximiza la concordancia del campo de orientación.
3. Para cada candidato: **emparejamiento** voraz (≤ 12 px, ≤ 20°, similitud local ≥ 0,15),
   **refinamiento** por mínimos cuadrados (Kabsch) y nuevo emparejamiento.
4. **Puntaje** del mejor candidato:

   - evidencia = 1 − e^(−n/20), donde n es la cantidad de minucias coincidentes;
   - fracción = n / max(√(n₁·n₂), 30), donde n₁ y n₂ son las minucias en la zona común;
   - orientación normalizada = clip((concordancia − 0,6) / 0,4, 0, 1);
   - modulador = 0,8 + 0,12·orientación + 0,08·núcleo/delta (sin núcleo/delta: 0,8 + 0,2·orientación);
   - **puntaje = 100 · (0,7·evidencia + 0,3·fracción) · modulador**.

   Las minucias determinan el puntaje; la orientación y el núcleo/delta solo lo modulan. Así, dos dibujos
   parecidos de dedos distintos no suman por sí solos.

## 3.4 Tipo fundamental (Vucetich)

| Tipo | Pulgar | Otros dedos | Regla de la sugerencia automática |
|---|---|---|---|
| Arco | A | 1 | Sin núcleo ni delta en una impresión amplia y nítida |
| Presilla interna | I | 2 | 1 núcleo y 1 delta a la **derecha** del observador |
| Presilla externa | E | 3 | 1 núcleo y 1 delta a la **izquierda** del observador |
| Verticilo | V | 4 | 2 núcleos o 2 deltas |
| Cicatriz / no clasificable | X | X | Solo manual |
| Amputación | 0 | 0 | Solo manual |
| Indeterminado | ? | ? | Datos insuficientes (por ejemplo, núcleo sin delta visible) |

La sugerencia depende de la detección de puntos singulares y **no** reemplaza la clasificación del perito.
Fórmula dactiloscópica: mano derecha (D1–D5) / mano izquierda (D6–D10). Ejemplo: `V 2 3 2 2 / I 2 2 3 1`.
Filtro 1:N: se cotejan los registros del tipo indicado y los que no tienen tipo, para no perder candidatos por falta de clasificación.

## 3.5 Modelo de datos (SQLite)

```mermaid
erDiagram
    REGISTROS {
        int id PK
        text codigo "código de persona (sin datos personales)"
        int dedo "1..10"
        text ficha "A, B, ..."
        text archivo "archivo de origen"
        text sha256 "hash del archivo de origen"
        text fecha
        real calidad
        int n_minucias
        blob plantilla "npz: minucias, singulares, orientación, coherencia, máscara"
        blob imagen "PNG procesado a 500 ppi"
        text tipo "tipo fundamental: A, I, E, V, X, 0 o vacío"
        text tipo_origen "perito o sugerido"
    }
    INFO {
        text clave PK
        text valor
    }
```

## 3.6 Decisiones de diseño

| Decisión | Motivo |
|---|---|
| Aplicación de escritorio local | Datos biométricos sensibles; uso en oficinas sin conexión |
| Algoritmos clásicos (sin redes neuronales) | Transparencia, explicabilidad ante el tribunal, sin datos de entrenamiento |
| SQLite en un archivo | Sin servidor, fácil de respaldar y de entregar como anexo |
| Hash SHA-256 | Cadena de custodia digital |
| matplotlib orientado a objetos | El mismo gráfico sirve para la interfaz, la imagen y el PDF |
| Pruebas con huellas sintéticas | El repositorio no contiene datos reales |

## 3.7 Compilación y versiones
- Cada push a `main` ejecuta las pruebas y genera `ComparadorHuellas-windows.zip` (GitHub Actions, Windows).
- Una etiqueta `vX.Y.Z` publica además una *Release* con el ejecutable.
- Versionado semántico: MAYOR (cambia el formato de la base o los puntajes de forma incompatible),
  MENOR (nuevas funciones), PARCHE (correcciones).
