# Reto_Santander_MA2003B

# Reto_Santander_MA2003B

Optimización de riesgo operacional en la red Santander mediante PCA y K-Means.

Proyecto del reto con Santander para la materia **Aplicación de métodos multivariados en ciencia de datos (MA2003B, Gpo 601)**. Se combinan estadísticas públicas de incidencia delictiva con eventos internos de riesgo operacional (2020–2025) para identificar en qué estados conviene intervenir contra el robo y el vandalismo en sucursales y cajeros.

## Objetivo

Identificar patrones en los eventos de riesgo operacional de la red para decidir **dónde y cómo intervenir**. No hay una variable objetivo que predecir: es un análisis no supervisado (reducción de dimensionalidad y segmentación), validado después contra las pérdidas reales del banco.

## Contenido del repositorio

| Archivo | Descripción |
| --- | --- |
| `Analisis_Santander_PCA_Clustering_Riesgo_operacional_2020_2025.ipynb` | Notebook con todo el análisis, de la carga de datos a la exportación de resultados |
| `LICENSE` | Licencia MIT |
| `README.md` | Este archivo |

Los datos **no se incluyen** en el repositorio (ver [Datos](#datos)).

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

## Resultados principales

**Idoneidad del PCA**

- Bartlett: χ² = 131.0, 45 g.l., p = 2.44 × 10⁻¹⁰ (se rechaza la identidad).
- KMO global ≈ 0.596, en el límite de lo aceptable. Con log(1+x) sube a 0.790.

**Componentes principales (3 componentes, 67.6% de la varianza)**

| Componente | Varianza | Interpretación |
| --- | --- | --- |
| PC1 | 37.1% | Entorno delictivo (robo a negocio, falsificación, fraude, daño a la propiedad) |
| PC2 | 19.5% | Riesgo físico directo sobre la red (vandalismo, robo y asalto, robo a institución bancaria) |
| PC3 | 11.0% | Fraude interno |

**Sensibilidad**

| Caso | n | Variables | KMO | PC1–3 |
| --- | --- | --- | --- | --- |
| Sin estado 33 (principal) | 32 | 10 | 0.596 | 67.6% |
| Con estado 33 | 33 | 11 | 0.596 | 64.7% |
| Sin estado 33 + log(1+x) | 32 | 10 | 0.790 | 74.2% |

**K-Means.** Coeficiente de silueta: k = 2: 0.326 · **k = 3: 0.361** · k = 4: 0.313 · k = 5: 0.279 · k = 6: 0.330. Se eligió k = 3.

| Grupo | Perfil | n | Estados |
| --- | --- | --- | --- |
| 1 | Alerta física y operativa (PC2 alto) | 7 | Guanajuato, Estado de México, Michoacán, Morelos, Querétaro, San Luis Potosí, Zacatecas |
| 2 | Entorno delictivo alto, sucursales contenidas | 6 | Aguascalientes, Baja California Sur, Colima, Chihuahua, Ciudad de México, Quintana Roo |
| 0 | Riesgo bajo o moderado | 19 | Resto de los estados |

**Validación financiera.** El puntaje PC2 se correlaciona con el costo real por punto físico (r ≈ 0.82). Los estados con mayor costo por punto son Morelos, Michoacán, San Luis Potosí, Estado de México y Querétaro.

**Recomendación.** Piloto en Morelos, Michoacán, San Luis Potosí, Estado de México, Querétaro y Ciudad de México (≈ 46% de la pérdida física nacional), junto con auditoría de fraude interno (PC3) y reducción del rezago contable (mediana de 107–112 días) a menos de 30 días.

## Datos

Los datos son internos y confidenciales, por lo que no se suben al repositorio. El notebook espera estos archivos en el mismo directorio (o los pide por `files.upload()` en Google Colab):

| Archivo | Hojas / contenido |
| --- | --- |
| `tabla_PCA_estados_2.xlsx` | `tabla_pca`: tasas SESNSP y variables `stdr_*` por estado · `detalle_santander`: registros, montos y puntos físicos por estado |
| `Base Eventos RO_Prácticas Tec 2026.xlsx` | Base transaccional de eventos de riesgo operacional (fechas de ocurrencia y contabilización, categoría y tipo de riesgo, estado, monto) |

Fuentes externas: incidencia delictiva del fuero común del SESNSP (2020–2025) y proyecciones de población de CONAPO.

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

