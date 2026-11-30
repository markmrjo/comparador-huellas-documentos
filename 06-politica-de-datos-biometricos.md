# 6. Política de datos biométricos

Las impresiones dactilares son **datos sensibles** según la Ley 25.326 de Protección de los Datos Personales.
Esta política fija cómo se tratan dentro del proyecto. Debe complementarse con las normas internas del organismo
donde se use el sistema.

## 6.1 Principios
1. **Localidad**: el software procesa todo en la PC; no envía datos a internet ni a servicios externos.
2. **Minimización**: el sistema solo guarda la imagen de la huella, su plantilla, un código y el hash del archivo de origen.
3. **Seudonimización**: las personas se identifican con **códigos** (P01, P02…). La tabla que vincula códigos y
   personas se guarda **fuera** del sistema, bajo custodia del responsable.
4. **Separación**: los repositorios de código y de documentación **no contienen datos biométricos reales**.
5. **Finalidad**: los datos de prueba se usan solo para validar el sistema; los datos de causas, según la autorización judicial correspondiente.

## 6.2 Dónde está cada dato

| Dato | Ubicación | Protección |
|---|---|---|
| Fichas escaneadas originales | Carpeta local del perito | Acceso restringido; respaldo cifrado |
| Base de huellas (`.db`) | Carpeta local | Acceso restringido; respaldo cifrado |
| Informes PDF | Expediente o legajo | Según las normas del organismo |
| Tabla código ↔ persona | Fuera del sistema (papel o archivo protegido) | Custodia del responsable |
| Código fuente y documentación | GitHub (repositorios **privados**) | Sin datos biométricos |

## 6.3 Reglas para el repositorio
- El `.gitignore` bloquea imágenes, bases `.db`, PDF y ZIP. **No forzar** su inclusión.
- Las capturas de la interfaz para la documentación se hacen con **huellas sintéticas**.
- Los nombres de archivo de ejemplo no deben incluir nombres ni iniciales de personas.
- Las pruebas automáticas usan el generador `tests/sinteticas.py`.

## 6.4 Datos de prueba de personas voluntarias
- Obtener el **consentimiento informado** por escrito (finalidad: validación de un software; conservación; posibilidad de retiro).
- Usar solo códigos en los archivos.
- Al terminar la validación, conservar los resultados agregados y eliminar las imágenes si no hay motivo para guardarlas.

## 6.5 Incidentes
Ante una pérdida o una exposición de datos (por ejemplo, la subida accidental de una imagen al repositorio):
eliminar el archivo y su historial (y, si el repositorio fue público, considerar los datos comprometidos),
registrar el incidente e informar al responsable de datos del organismo.
