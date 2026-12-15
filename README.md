# Análisis de Patrón de Interferencia Óptica

Script de MATLAB para calibrar y analizar patrones de interferencia óptica a partir de una imagen, midiendo la posición de los máximos (franjas brillantes) en milímetros.

## Descripción

Este código procesa una imagen de un patrón de interferencia (por ejemplo, de experimentos de Young, Michelson o difracción), calibra la escala espacial usando una graduación de referencia visible en la imagen y extrae el perfil de intensidad a lo largo de una línea trazada por el usuario. Finalmente, detecta los picos de intensidad y reporta su ubicación en milímetros.

## Requisitos

- **MATLAB** (probado en versiones recientes)
- **Image Processing Toolbox** (`imread`, `rgb2gray`, `imshow`, `improfile`)
- **Signal Processing Toolbox** (`findpeaks`)
- Imagen del patrón de interferencia con una graduación de referencia visible (por defecto `D140.jpeg`)

## Uso

1. Coloca la imagen del patrón (por ejemplo `D140.jpeg`) en el mismo directorio que el script.
2. Ejecuta el script en MATLAB:
   ```matlab
   analisis_interferencia
3. Calibración: en la Figura 1, haz clic en la marca inicial y en la marca a 10 mm de la graduación.
4. Perfil: traza una línea sobre el patrón de interferencia con improfile (doble clic para finalizar).
5. Resultados:

   - Figura 2: gráfica de Intensidad vs. Distancia (mm).

   - Consola: lista de máximos detectados con su intensidad y ubicación en mm.
