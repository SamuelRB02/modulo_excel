Dashboard de Población Española por Edad, Sexo y Fecha

Descripción del proyecto:

Este proyecto realiza un análisis descriptivo de la población española a partir de un conjunto de datos estructurado por edad, sexo y fecha. El objetivo principal es transformar una base de datos demográfica en un archivo Excel más comprensible, visual e interactivo, permitiendo explorar la evolución temporal de la población y comparar distintos grupos de edad y sexo.

El trabajo incluye un proceso de limpieza y transformación de datos, creación de tablas auxiliares y tablas dinámicas, análisis descriptivo y desarrollo de un dashboard interactivo en Excel con indicadores clave, gráficos y filtros.

El dashboard permite responder preguntas como:

- ¿Cómo ha evolucionado la población española a lo largo del tiempo?
- ¿Qué diferencias existen entre hombres y mujeres?
- ¿Qué grupos de edad concentran mayor población?
- ¿Cómo cambia la población de una edad concreta según el sexo?
- ¿Qué peso tiene una edad o grupo concreto sobre el total de la población?

Objetivos del análisis

Los objetivos principales del proyecto son:

1. Limpiar y transformar los datos originales para facilitar su análisis.
2. Crear una estructura tabular adecuada para trabajar con tablas dinámicas.
3. Analizar la evolución de la población española por fecha, edad y sexo.
4. Construir KPIs demográficos claros y fáciles de interpretar.
5. Diseñar un dashboard limpio, visual e interactivo en Excel.
6. Documentar el análisis realizado y sus principales conclusiones.

Transformación y limpieza de datos:

La base original se encontraba en un formato ancho, con las fechas distribuidas en columnas. Para facilitar el análisis, se transformó a un formato largo o tabular, donde cada fila representa una combinación de:

- Edad
- Sexo
- Fecha
- Población

Durante el proceso de limpieza se realizaron las siguientes acciones:

- Conversión de la tabla original a formato analítico.
- Normalización de nombres de columnas.
- Separación clara de las variables principales: edad, sexo, fecha y población.
- Conversión de valores poblacionales a formato numérico.
- Creación de variables auxiliares para facilitar los análisis y gráficos.
- Preparación de hojas auxiliares para alimentar el dashboard.

Esta transformación permite trabajar correctamente con filtros, KPIs, gráficos y tablas dinámicas dentro de Excel.

Análisis descriptivo:

El análisis descriptivo se centra en estudiar la población española desde distintas perspectivas:

- **Evolución temporal:** permite observar cómo cambia la población a lo largo de los años.
- **Distribución por sexo:** compara la población masculina y femenina.
- **Análisis por edad:** permite seleccionar edades concretas y estudiar su evolución.
- **Grupos de edad:** facilita la interpretación demográfica agrupando edades en tramos.
- **Peso relativo:** calcula la importancia de una selección concreta sobre el total poblacional.

Los indicadores principales incluidos en el dashboard son:

- Población seleccionada.
- Variación frente al periodo anterior.
- Variación acumulada desde el primer periodo disponible.
- Peso de la selección sobre el total.
- Distribución de población por sexo.
- Distribución por grupos de edad.

Dashboard

El archivo Excel final contiene una hoja principal de Dashboard diseñada para consultar los datos de forma visual e interactiva.

El dashboard incluye:

- Panel de filtros por sexo, edad y fecha de referencia.
- Tarjetas KPI con los principales indicadores.
- Gráfico de evolución temporal de la población.
- Gráfico comparativo por sexo.
- Gráfico de distribución por grupos de edad.
- Tablas resumen que apoyan la interpretación de los gráficos.

El objetivo del dashboard es que cualquier usuario pueda explorar la información sin modificar la base original ni realizar cálculos manuales.

Estructura del proyecto:

```text
├── 56934.xlsx                         # Base de datos original
├── Dashboard_Poblacion_Espana_v2.xlsx # Excel final con datos limpios, tablas y dashboard
├── README.md                          # Documentación del proyecto
```

Dentro del Excel final se incluyen las siguientes hojas:

```text
├── Dashboard          # Panel visual principal con KPIs, gráficos y filtros
├── Datos_Limpios      # Base transformada en formato tabular
├── TD_KPIs            # Tabla auxiliar para indicadores principales
├── TD_Evolucion       # Tabla auxiliar para evolución temporal
├── TD_GruposEdad      # Tabla auxiliar para análisis por grupos de edad
├── TD_Sexo            # Tabla auxiliar para comparación por sexo
├── Dimensiones        # Listas auxiliares para filtros y validaciones
├── Informe_Analisis   # Explicación resumida del análisis realizado
```

Herramientas utilizadas:

El proyecto se ha desarrollado principalmente en Microsoft Excel, utilizando:

- Limpieza y transformación de datos.
- Tablas auxiliares.
- Tablas dinámicas / resúmenes dinámicos.
- Gráficos de líneas y barras.
- KPIs.
- Validaciones de datos para filtros.
- Formato condicional y diseño visual del dashboard.

No es necesario instalar librerías externas para consultar el resultado final. Solo se necesita abrir el archivo Excel.

Cómo usar el dashboard:

1. Abrir el archivo `Dashboard_Poblacion_Espana_v2.xlsx`.
2. Ir a la hoja `Dashboard`.
3. Usar los filtros disponibles para seleccionar:
   - Sexo.
   - Edad.
   - Fecha de referencia.
4. Revisar cómo cambian los KPIs, gráficos y tablas del panel.
5. Consultar las hojas auxiliares si se desea ver el origen de los cálculos.

Resultados y conclusiones:

A partir del análisis realizado se pueden extraer varias conclusiones generales:

- La población española muestra una evolución creciente en gran parte del periodo analizado.
- La distribución por sexo permite identificar diferencias entre población masculina y femenina según la edad.
- Los grupos de mayor edad ganan relevancia con el paso del tiempo, lo que refleja el proceso de envejecimiento demográfico.
- El análisis por edades concretas permite observar diferencias generacionales y cambios en la estructura de la población.
- El dashboard facilita la interpretación visual de los datos y permite realizar comparaciones sin necesidad de manipular directamente la base original.


Contribuciones:

Las contribuciones son bienvenidas. Algunas formas de colaborar serían:

- Proponer nuevos indicadores demográficos.
- Mejorar el diseño visual del dashboard.
- Añadir nuevas fuentes de datos.
- Crear análisis complementarios en Python, R o Power BI.

Autor:

- Samuel Rodríguez Barrero

