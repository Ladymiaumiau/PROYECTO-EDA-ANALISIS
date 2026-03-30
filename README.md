# PROYECTO-EDA-ANALISIS
ANALIZAMOS UNAS BASES DE DATOS DE UNA CAMPAÑA DE UN BANCO PORTUGUES QUE HACE LLAMADAS A LOS CLIENTES.

Objetivo del proyecto
El objetivo de este proyecto es aplicar los conocimientos del módulo Python for Data para realizar un análisis exploratorio de datos (EDA) utilizando Python, Pandas, Matplotlib y Seaborn. El análisis se centra en dos datasets relacionados con campañas de marketing de un banco portugués y en información adicional de clientes.

📁 Datos utilizados
• 	banca_portuguesa.csv
• 	banca_portuguesa2.csv
• 	customer-details.xlsx (3 hojas con información demográfica y de comportamiento)

🔧 Proceso realizado:

1. Preparación del entorno
• 	Instalación de Anaconda.
• 	Importación de NumPy, Pandas, Matplotlib y Seaborn.

3. Carga de datos
• 	Carga de los dos datasets principales.
• 	Carga del archivo Excel con las tres hojas de clientes.

5. Limpieza y transformación
• 	Eliminación de valores nulos en banca_portuguesa2.
• 	Corrección de tipos de datos (especialmente fechas y columnas numéricas).
• 	Creación de columnas limpias como  y  para asegurar que Pandas las interprete correctamente en los gráficos.

7. Análisis de outliers
• 	Creación de un boxplot del dataset banca_portuguesa2 para identificar valores atípicos.
• 	Revisión de estos outliers para decidir si transformarlos o interpretarlos adecuadamente.

9. Unión de datasets
• 	Realización de un merge entre los dos DataFrames utilizando Pandas.
• 	Obtención de un dataset final combinado para análisis más completos.

11. Estadísticas descriptivas
• 	Cálculo de estadísticas básicas del dataset fusionado: medias, medianas, desviaciones, mínimos, máximos, etc.

13. Visualización
Creación de varios gráficos para responder preguntas sobre la campaña:
• 	Histogramas de:
- job
- age
- duration_clean
- campaign_clean
- NumWebVisitsMonth
-Interpretación de patrones observados en cada gráfico.

📌 Conclusiones principales:
• 	La limpieza permitió corregir problemas de formato que impedían visualizar correctamente los datos.
• 	El boxplot reveló outliers importantes en banca_portuguesa2, útiles para entender la variabilidad de la campaña.
• 	El merge permitió combinar información de campañas y datos demográficos.
• 	Los histogramas mostraron patrones claros sobre edad, duración de llamadas, número de contactos y comportamiento web de los clientes.
• 	El análisis ofrece una visión general del comportamiento de los clientes y del rendimiento de la campaña.
