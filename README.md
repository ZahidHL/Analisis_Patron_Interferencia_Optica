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

<p align="center">
   <img src="images/D140.jpeg" alt="Perfil de intensidad" width="400">
</p>
   
2. Ejecuta el script en MATLAB:
   ```matlab
   interferencia_patron
   ```
3. **Calibración:** en la Figura 1, haz clic en la marca inicial y en la marca a 10 mm de la graduación.
4. **Perfil:** traza una línea sobre el patrón de interferencia con `improfile` (doble clic para finalizar).

<p align="center">
  <img src="images/grises.png" alt="Perfil de intensidad" width="400">
</p>
   
5. **Resultados:**
   - Figura 2: gráfica de Intensidad vs. Distancia (mm).
   - Consola: lista de máximos detectados con su intensidad y ubicación en mm.

<p align="center">
   <img src="images/figura.jpg" alt="Perfil de intensidad" width="400">
</p>

## Flujo del algoritmo

```
Imagen → Escala de grises → Calibración (2 clics) → Factor mm/píxel
       → Perfil de intensidad (improfile) → Conversión a mm
       → Detección de picos (findpeaks) → Reporte de máximos
```

## Parámetros ajustables

| Parámetro | Ubicación | Descripción |
|-----------|-----------|-------------|
| `'D140.jpeg'` | Línea 2 | Nombre/archivo de la imagen de entrada |
| `'MinPeakDistance', 35` | Llamada a `findpeaks` | Distancia mínima (en píxeles) entre picos; ajustar según el patrón |
| `10` (mm) | Cálculo de `factor_conversion` | Distancia real entre las marcas de calibración |

## Salidas

- **Figura 1:** imagen con la línea de perfil trazada.
- **Figura 2:** perfil de intensidad vs. distancia en mm.
- **Consola:** ubicación e intensidad de cada máximo detectado.

## Limitaciones y notas

- El `MinPeakDistance` es fijo (35 px); para patrones con franjas muy cercanas o muy separadas conviene ajustarlo.
- No se calcula automáticamente la separación promedio entre franjas (resultado habitual de interés); se puede añadir:
  ```matlab
  separacion_promedio = mean(diff(ubicacion_picos_mm));
  ```
- El ajuste de longitudes entre `distancia_mm` y `P` es un parche; podría reemplazarse por `linspace`.
- La precisión depende de la calidad de la calibración manual (2 clics).

## Estructura del repositorio

```
.
├── analisis_interferencia.m   % Script principal
├── D140.jpeg                  % Imagen de ejemplo (no incluida)
└── README.md
```

## Licencia

Uso académico / libre.
