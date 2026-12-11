# DSC409 · P1 · Prototipo básico v1.0

**Detección automatizada de fallas en aerogeneradores con tres redes neuronales secuenciales: presencia, tipo y gravedad**

Doctorado en Sistemas Computacionales · Universidad del Sur (UNISUR) · Seminario de Redes Neuronales (DSC409) · Docente: Dr. Alejandro Concha

Integrantes: Pedro Cruz Rivas, Jose Eduardo Castillo Morales, Ileana Berenice Santiago García y Luz María Marquez Agundez.

## Qué hace el prototipo

Automatiza la revisión de un banco de imágenes con tres redes neuronales en secuencia:

| # | Red | Pregunta | Salida |
|---|---|---|---|
| 1 | Red 1 | ¿La imagen tiene falla? | sí / no |
| 2 | Red 2 | ¿Qué tipo de falla es? | grieta / erosión / impacto |
| 3 | Red 3 | ¿Qué tan grave es? | leve / moderada / grave |

## Contenido del repositorio

| # | Archivo o carpeta | Qué contiene |
|---|---|---|
| 1 | `notebooks/01_linea_base_v1.0.ipynb` | Notebook v1.0 ejecutable (Google Colab) |
| 2 | `requirements.txt` | Dependencias |
| 3 | `data/LEEME_datos.md` | Descripción de los datos sintéticos (el notebook los genera) |
| 4 | `docs/matriz_bibliografica.csv` | Matriz bibliográfica de 12 fuentes (se abre con Excel) |
| 5 | `docs/DSC409_P1_EquipoXX.docx` | Protocolo v1.0 |
| 6 | `splits/splits_v1.0.csv` | Particiones congeladas (70 / 15 / 15, agrupadas por fotografía) |
| 7 | `results/` | Resultados de validación de la ejecución v1.0 (3 semillas) |

## Cómo ejecutarlo en Google Colab

1. Abre https://colab.research.google.com
2. Ve a **Archivo → Subir notebook** y elige `notebooks/01_linea_base_v1.0.ipynb`
3. Ve a **Entorno de ejecución → Cambiar tipo de entorno de ejecución**, elige **T4 GPU** y presiona **Guardar**
4. Ve a **Entorno de ejecución → Ejecutar todas**

No hay que subir datos ni instalar nada: Colab ya trae todas las librerías y el notebook genera los datos.

En la primera celda de código puedes elegir el modo:

| # | Línea en la sección 1 | Para qué |
|---|---|---|
| 1 | `MODO_DEMO = True` | Demostración en vivo con 1 semilla (1 a 2 minutos con GPU) |
| 2 | `MODO_DEMO = False` | Resultados de la Tabla 4 del protocolo con 3 semillas (3 a 6 minutos con GPU) |

### Qué debe verse

1. **Sección 2:** `Recortes: 1200 | sin falla: 600 | con falla: 600 | fotografías: 300`, una tabla de 67, 67 y 66 recortes por tipo y gravedad, y 12 imágenes de ejemplo.
2. **Sección 3:** la tabla de particiones y la huella `SHA-256`. Debe ser la misma que aparece en este README.
3. **Sección 4:** `Red 1: 3 705 921 parámetros | Redes 2 y 3: 3 706 051 parámetros cada una`.
4. **Sección 5:** una línea por semilla con el F1 de cada red, el de extremo a extremo y el porcentaje de fallas no detectadas.
5. **Sección 6:** las filas de la Tabla 4, la matriz de confusión de 10 categorías y las curvas de pérdida.
6. **Sección 7:** el tiempo total y la descarga de `resultados_P1.zip`.

Al importar TensorFlow pueden aparecer líneas de aviso en rojo o gris (`oneDNN`, `absl`, `cuda`): son informativas, no errores. En GPU los valores pueden variar un poco respecto a la ejecución registrada, porque algunas operaciones de la GPU no son exactamente deterministas.

## Resultados de validación registrados (v1.0, 3 semillas)

| # | Métrica | Media ± desviación estándar |
|---|---|---|
| 1 | F1 de la red 1 (presencia de falla) | 0.942 ± 0.025 |
| 2 | F1 macro de la red 2 (tipo, sobre fallas reales) | 0.748 ± 0.032 |
| 3 | F1 macro de la red 3 (gravedad, sobre fallas reales) | 0.247 ± 0.071 |
| 4 | F1 macro de extremo a extremo (principal) | 0.220 ± 0.017 |
| 5 | Fallas no detectadas por la red 1 (%) | 11.4 ± 5.0 |
| 6 | Tiempo de entrenamiento por semilla (min, CPU) | 2.3 ± 0.5 |

Detalle por semilla en `results/metricas_por_semilla.csv`; el notebook ejecutado completo está en `results/01_linea_base_v1.0_ejecutado.ipynb`.

## Reglas del protocolo v1.0

1. Semilla de los datos y de la partición: 42. Semillas de entrenamiento: 0, 1 y 2.
2. La partición de **prueba no se usa en P1 ni en P2**; se reserva para P3.
3. Cualquier cambio al protocolo se registra en el Anexo C del documento.

## Registro de huellas

| # | Archivo | SHA-256 |
|---|---|---|
| 1 | `splits/splits_v1.0.csv` | 13e860378f9cd03eaa8aeae1e298ba6b6426d744be9010cf74baa4cf86a2d995 |

## Uso de IA generativa

El código base de este prototipo, incluido el generador de datos sintéticos, se generó con apoyo de un asistente de IA (Claude, de Anthropic) a partir del protocolo del equipo; el equipo lo revisó y ejecutó, y todas las métricas provienen de esa ejecución.
