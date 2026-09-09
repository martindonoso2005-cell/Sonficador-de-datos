# Sonificación de Datos: Terremotos de Mayor Magnitud en el Mundo
**Asignatura:** Taller de Interfaces (2026) | Universidad Adolfo Ibáñez  
**Estudiante:** Martín Donoso  
**Profesor:** Jorge Forero  
**Portafolio Web:** [Ver Sonificador Desplegado](https://martindonoso2005-cell.github.io/Sonficador-de-datos/)  

---

## 1. Descripción del Proyecto y Dataset
El proyecto consiste en la traducción y representación acústica de datos cuantitativos e históricos sobre los 27 terremotos más destructivos y de mayor magnitud registrados en la historia de la humanidad, permitiendo percibir la periodicidad y severidad sísmica a través del sonido.

* **Fuente de Datos:** Registros históricos recopilados desde Wikipedia y estructurados en formato tabular.
* **Archivo de Datos:** `terremotos_mayor_magnitud_twotone.csv` (27 eventos telúricos documentados).
* **Parámetros del Dataset:** Magnitud (desde 8.5 hasta 9.5 Mw), temporalidad (`dia`, `mes`, `anio`, `hora`), ubicación geográfica (`nombre`, `pais`, `lugar`, coordenadas) y consecuencias humanas (`muertes`).

---

## 2. Metodología y Matriz de Mapeo en TwoTone
Para la sonificación en **TwoTone**, se configuró una traducción directa de las columnas tabulares a parámetros musicales MIDI:

| Variable del Dataset | Tipo de Variable | Rango de Datos | Parámetro Musical Mapeado |
| :--- | :--- | :--- | :--- |
| **`anio` (Año del sismo)** | Cuantitativa temporal | 1700 – 2025 | **Línea de tiempo / Eje X:** Secuencia temporal de disparo del audio. |
| **`magnitud`** | Cuantitativa continua | 8.5 – 9.5 Mw | **Altura tonal (Pitch) y Dinámica:** Los eventos de mayor magnitud activan frecuencias más altas y con mayor presencia sonora. |
| **Instrumentación** | Polifónica | Multi-instrumental | Se integraron las capas instrumentales disponibles en TwoTone para dar cuerpo y relieve espectral a los registros. |

### Justificación Metodológica
El eje temporal cronológico evidencia los periodos de silencio y la posterior concentración de eventos de gran escala (como el terremoto de Valdivia de 1960 de magnitud 9.5, o los eventos de 2004, 2010 y 2011). Al asociar la magnitud al tono y a las pistas instrumentales, el oído identifica inmediatamente los sismos que liberaron mayor energía sísmica.

---

## 3. Interfaz Web y Reproductor
La experiencia interactiva está implementada de forma directa en la web:

* **Control de Reproducción:** Botones interactivos de Play y Pause para controlar el flujo de audio.
* **Visualizador de Audio:** Barra de desplazamiento en tiempo real sincronizada con la pista audible para facilitar el seguimiento visual del avance temporal de los datos.
* **Integración:** Construido de forma nativa en `index.html` para una carga ligera y fluida en GitHub Pages.

---

## 4. Estructura del Repositorio
A diferencia de estructuras anidadas, todos los recursos esenciales del proyecto residen en la raíz del repositorio:

```text
├── index.html                           # Estructura del sitio web y reproductor interactivo
├── audio.mp3                            # Renderizado sonoro exportado desde TwoTone
├── terremotos_mayor_magnitud_twotone.csv # Dataset con los 27 terremotos procesados
└── README.md                            # Documentación técnica del proyecto
