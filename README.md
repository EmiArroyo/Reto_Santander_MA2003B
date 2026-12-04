# Reto Santander

Optimización de riesgo operacional en la red Santander mediante PCA y K-Means.

Proyecto del reto con Santander para la materia **Aplicación de métodos multivariados en ciencia de datos (MA2003B, Gpo 601)**. Se combinan estadísticas públicas de incidencia delictiva con eventos internos de riesgo operacional (2020–2025) para identificar en qué estados conviene intervenir contra el robo y el vandalismo en sucursales y cajeros.

## Objetivo

Identificar patrones en los eventos de riesgo operacional de la red para decidir **dónde y cómo intervenir**. No hay una variable objetivo que predecir: es un análisis no supervisado (reducción de dimensionalidad y segmentación), validado después contra las pérdidas reales del banco.

## Metodología

El notebook sigue este orden:

1. **Carga y exploración.** 33 observaciones: 32 estados y la fila "Sin estado" (clave 33). 7 tasas de delito del SESNSP por 100 mil habitantes y 4 variables internas de Santander (`stdr_*`), normalizadas por sucursales o puntos físicos.
2. **Decisión sobre el estado 33.** Concentra cerca del 98% de los registros internos y es el único con `stdr_fraude_externo` distinto de cero, así que esa columna funciona casi como una dummy. Se excluyen la fila y la columna: el análisis principal queda en **32 estados × 10 variables**.
3. **Pruebas de idoneidad.** Matriz de correlación, esfericidad de Bartlett y KMO.
4. **PCA.** Variables estandarizadas (z-score), 3 componentes seleccionados con Kaiser, scree plot y varianza acumulada.
5. **Sensibilidad.** Comparación con el estado 33 incluido y con transformación log(1+x).
6. **K-Means** sobre PC1–PC3, con el número de grupos elegido por coeficiente de silueta (k = 2 a 6).
7. **Severidad económica por grupo**, con las columnas `_monto` de la hoja `detalle_santander`.
8. **Valoración financiera de PC2** con la base de eventos de riesgo operacional (tipos `2.3 Robo` y `5.2 Terrorismo y actos vandálicos`, 2020–2025): matriz frecuencia vs. severidad, validación PC2 vs. costo por punto físico, evolución anual y desfase contable.
9. **Exportación** de resultados a Excel.

## Requisitos

- Python 3.9 o superior
- `numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn`, `openpyxl`
- `jupyter` (o Google Colab)

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn openpyxl jupyter
```

## Cómo ejecutarlo

**En Google Colab:** abre el notebook, ejecuta las celdas en orden y sube los dos archivos de datos cuando se te pida.

**En local:**

```bash
git clone https://github.com/EmiArroyo/Reto_Santander_MA2003B.git
cd Reto_Santander_MA2003B
# coloca aquí los archivos de datos
jupyter notebook Analisis_Santander_PCA_Clustering_Riesgo_operacional_2020_2025.ipynb
```

K-Means usa `n_init = 20` y `random_state = 0`, así que los resultados son reproducibles.

**Salida:** `Resultados_Financieros_PC2_Santander_2020_2025.xlsx`, con las hojas `Resumen_Subrubros_PC2`, `Resumen_Por_Cluster`, `Estados_PC2_vs_Costos` y `Evolucion_Anual_2020_2025`.

## Datos

Los datos son internos y confidenciales, por lo que no se suben al repositorio. El notebook espera estos archivos en el mismo directorio (o los pide por `files.upload()` en Google Colab):

| Archivo | Hojas / contenido |
| --- | --- |
| `tabla_PCA_estados_2.xlsx` | `tabla_pca`: tasas SESNSP y variables `stdr_*` por estado · `detalle_santander`: registros, montos y puntos físicos por estado |
| `Base Eventos RO_Prácticas Tec 2026.xlsx` | Base transaccional de eventos de riesgo operacional (fechas de ocurrencia y contabilización, categoría y tipo de riesgo, estado, monto) |

Fuentes externas: incidencia delictiva del fuero común del SESNSP (2020–2025) y proyecciones de población de CONAPO.

## Limitaciones

- Solo 32 observaciones para 10 variables: el PCA y el clustering son exploratorios.
- Cerca del 98% de los registros internos no tiene estado y quedó fuera del análisis geográfico. El modelo no cubre riesgos digitales ni cibernéticos.
- Las tasas del SESNSP dependen de las denuncias, así que hay subregistro (cifra negra).
- Morelos tiene mucha influencia sobre PC2 y los centroides.
- Los siniestros tardan una mediana de 107–112 días en contabilizarse, por lo que los cortes recientes pueden subestimar la pérdida.
- La silueta (0.361) indica una separación moderada entre grupos.

## Equipo

- Elisa Jiménez Calderón
- Daniela Grajales Anguiano
- Jesús Emilio Arroyo Camarena
- Patricio Hernández Campozano
- Sheyla Tamara Llumiquinga Vega
- Fátima Sofía Sacoto Idrovo

## Licencia

Distribuido bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE).

