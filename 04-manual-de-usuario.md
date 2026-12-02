# 4. Manual de usuario

## 4.1 Instalación
1. En el repositorio `comparador-huellas`, abrir **Releases** (columna derecha) y descargar
   `ComparadorHuellas-windows.zip` de la última versión.
   *Publicar una versión nueva:* **Releases → Draft a new release → Choose a tag** (escribir por ejemplo `v0.1.1`,
   *Create new tag*) **→ Publish release**. En unos minutos GitHub Actions compila y adjunta el ZIP.
2. Descomprimir en una carpeta local (por ejemplo `C:\ComparadorHuellas`).
3. Abrir `ComparadorHuellas.exe`. La primera vez Windows puede mostrar *"Windows protegió su PC"*:
   elegir **Más información → Ejecutar de todas formas** (el ejecutable no está firmado digitalmente).

## 4.2 Preparación de las imágenes

| Material | Cómo digitalizar | Nombre de archivo |
|---|---|---|
| Ficha decadactilar | Escáner, ficha **completa**, 500 ppi, escala de grises, TIFF o PNG | `P-3-A.tif` (persona 3, ficha A) |
| Dedo recortado | Lo genera el programa | `P03_D07_A.png` (persona 3, dedo 7, ficha A) |
| Latente | Fotografía perpendicular con testigo métrico, recortada; anotar la resolución real | libre |

Recomendaciones para la toma de fichas: **poca tinta y rolado parejo**. Las impresiones empastadas son la principal
causa de error del sistema (ver informe de validación). Verificación de la resolución: escanear una regla;
a 500 ppi, 1 cm equivale a unos 197 píxeles.

**No usar JPG con compresión, ni PDF, ni imágenes enviadas por WhatsApp.**

## 4.3 Pestaña *Cotejo 1:1*
1. **Huella 1 — dubitada / consulta**: *Cargar imagen…*. Antes de cargarla, ajustar *ppi* si no es 500.
2. **Huella 2 — indubitada / candidato**: ídem.
3. Debajo de cada huella se muestra la cantidad de minucias y la **calidad** (porcentaje de la huella con crestas
   nítidas). Por debajo del 40 % aparece **⚠ baja calidad**.
4. **Tipo fundamental**: debajo de cada huella aparece el tipo sugerido (por ejemplo *Presilla externa (E / 3)*) con su
   motivo. Confirmarlo o corregirlo en el selector. Si los tipos asignados no coinciden, se muestra un aviso en rojo.
5. Presionar **COTEJAR**.
6. Lectura del gráfico:

| Símbolo | Significado |
|---|---|
| Trazos verdes | Dirección de las crestas |
| ○ rojo con línea | Final de cresta y su dirección |
| □ azul con línea | Bifurcación y su dirección |
| ○/□ amarillo numerado | Minucia coincidente; el mismo número en ambas huellas |
| Línea amarilla | Correspondencia entre las dos huellas |
| ◯ magenta **N** | Núcleo |
| △ naranja **D** | Delta |

7. Casillas **Mostrar**: activar o desactivar cada capa. Barra superior: 🏠 vista inicial, ✥ desplazar, 🔍 zoom, 💾 guardar.
8. **Resultado**: puntaje (verde ≥ 45, amarillo 30–45, gris < 30, como referencia provisoria), minucias coincidentes,
   concordancia de orientación y de núcleo/delta, rotación.
9. **Informe**: completar referencia (causa o legajo), operador y observaciones, y luego **Exportar PDF…**.
   El PDF incluye el hash SHA-256 de ambos archivos, el tipo fundamental (y si lo asignó el perito), los parámetros,
   la figura y la tabla de minucias correspondientes.
10. **Ver etapas**: muestra segmentación, orientación, realce y esqueleto (útil para explicar el procedimiento).

## 4.4 Pestaña *Fichas decadactilares*
1. **Abrir ficha escaneada…**. Si el nombre sigue el formato `P-3-A`, el código y la ficha se completan solos.
2. Verificar que los 10 recortes estén en el orden correcto (fila superior D1–D5, inferior D6–D10).
   Si aparece un aviso en rojo, revisar la ficha.
3. Debajo de cada dedo aparece el **tipo fundamental sugerido**. Revisarlos y corregirlos: arriba se actualiza la
   **fórmula dactiloscópica** (letra en los pulgares, número en los demás dedos; `?` = sin clasificar).
4. **Guardar recortes en carpeta…** o **Agregar los 10 dedos a la base** (requiere tener una base abierta). La base
   registra si cada tipo fue confirmado o corregido por el perito.

## 4.5 Pestaña *Base y búsqueda 1:N*
1. **Nueva base…** crea un archivo `.db`; **Abrir base…** abre uno existente. La última base se abre sola al iniciar.
2. **Agregar imágenes…**: selección múltiple de recortes; con nombres `P03_D07_A.png`, el código, el dedo y la ficha se completan solos.
   Las calidades bajas aparecen en rojo.
3. **Asignar tipo fundamental…**: seleccionar uno o varios registros y elegir el tipo. En la tabla, los tipos
   sugeridos (no confirmados) aparecen en gris con la leyenda *(sugerido)*.
4. **Buscar huella en la base…**: elegir la imagen e indicar *Resolución*, *Tipo fundamental* del rastro y la cantidad de
   *Candidatos*. Con un tipo elegido solo se coteja contra ese tipo y contra los registros sin clasificar.
   Si hay dudas sobre el tipo del rastro, dejar *Todos (sin filtrar)*.
5. La tabla muestra los candidatos ordenados. **Doble clic** abre el par en *Cotejo 1:1*.
6. **Eliminar seleccionado** borra registros (pide confirmación).

> Respaldar periódicamente el archivo `.db`: contiene datos biométricos y debe guardarse como tal.

## 4.6 Pestaña *Evaluación*
1. Elegir la carpeta con los recortes (nombres `P01_D03_A.png`) y una carpeta de resultados.
2. **Ejecutar evaluación**. Con 200 huellas tarda unos 3 minutos en una PC de 2 núcleos.
3. Resultados: `resumen.txt`, `resultados.csv`, `matriz.png`, `histograma.png` y los cotejos más informativos.

## 4.7 Línea de comandos (opcional)
```bat
ComparadorHuellas.exe cotejar dubitada.png indubitada.png --pdf informe.pdf --ppi 1000
ComparadorHuellas.exe recortar carpeta_fichas carpeta_recortes
ComparadorHuellas.exe lote carpeta_recortes --salida resultados
ComparadorHuellas.exe base buscar huellas.db consulta.png --top 10
```

## 4.8 Problemas frecuentes

| Problema | Causa probable | Solución |
|---|---|---|
| Pocas minucias o puntaje bajo en el mismo dedo | Impresión empastada o borrosa | Revisar la calidad; volver a tomar la impresión |
| Recorte con dedos fuera de orden | Dedos superpuestos o faltantes en la ficha | Verificar el aviso; recortar manualmente si es necesario |
| Huellas de tamaño muy distinto | La resolución indicada no es la correcta | Indicar la resolución real (ppi) |
| Windows bloquea el `.exe` | Ejecutable sin firma | *Más información → Ejecutar de todas formas* |
