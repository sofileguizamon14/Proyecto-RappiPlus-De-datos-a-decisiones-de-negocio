# Proyecto Final: RappiPlus – De datos a decisiones de negocio

## Objetivo del proyecto

Analizar el desempeño comercial y el comportamiento de los usuarios de RappiPlus, un servicio de suscripción dentro del ecosistema de Rappi, para identificar oportunidades de mejora y proporcionar información útil para la toma de decisiones.

El proyecto integra diferentes técnicas de análisis de datos para responder preguntas clave:

- ¿Los datos tienen la calidad necesaria para realizar análisis confiables?
- ¿El negocio está generando ingresos y ganancias?
- ¿En qué etapa del proceso de compra se pierden usuarios?
- ¿Los usuarios regresan y mantienen su actividad?
- ¿Los cambios realizados en el proceso de compra generan un impacto?
- ¿Cómo comunicar los resultados mediante un dashboard?

## Fuentes de datos

El proyecto utiliza diferentes fuentes de información:

| Dataset / Tabla | Descripción |
|---|---|
| `rappiplus_orders_raw.csv` | Pedidos realizados por los usuarios, productos, cantidades, precios y descuentos. |
| `rappiplus_catalog.csv` | Catálogo de productos y costos unitarios. |
| `rappiplus_marketing_spend.csv` | Inversión en marketing por país, canal y campaña. |
| `events` | Eventos registrados durante el recorrido de compra de los usuarios. |
| `users` | Información de registro y características de los usuarios. |
| `user_activity` | Actividad de los usuarios después del registro. |
| `experiment_checkout_ui.csv` | Datos del experimento A/B sobre el proceso de checkout. |

## Etapas del proyecto

### 1. Preparación y calidad de datos con Python

Evaluación de la calidad de los datasets para garantizar que la información fuera confiable antes de realizar los análisis.

Actividades:
- Revisión de estructura, tipos de datos y valores nulos.
- Identificación y eliminación de registros duplicados.
- Detección y tratamiento de valores atípicos.
- Validación de cantidades, precios y montos.
- Tratamiento de valores faltantes en variables categóricas.
- Generación de datasets limpios para las siguientes etapas.

**Resultados de limpieza:**
- Pedidos: se partió de 25.050 registros y se eliminaron duplicados y registros con cantidades atípicas.
- Se identificaron 10 registros con cantidades extremadamente elevadas.
- Se obtuvo un dataset final de 24.940 registros de pedidos.
- Los valores faltantes de canal en marketing se conservaron mediante la categoría `desconocido`, evitando perder esos registros.

### 2. Análisis de rentabilidad del negocio con Python

Evaluación del desempeño económico de RappiPlus mediante la integración de pedidos y catálogo de productos.

Actividades:
- Cálculo de ingresos (Revenue).
- Obtención de costos a partir del costo unitario del catálogo y las cantidades vendidas.
- Cálculo de ganancias (Profit).
- Análisis de indicadores de desempeño del negocio.
- Evaluación de resultados por segmentos relevantes.

Esta etapa permite relacionar las ventas con los costos asociados para comprender mejor el desempeño económico del servicio.

### 3. Análisis del funnel de conversión con SQL

Análisis del recorrido de los usuarios dentro de la plataforma para identificar las etapas con mayor abandono.

Actividades:
- Consulta de eventos mediante SQL.
- Identificación de usuarios por etapa del proceso.
- Construcción del funnel de conversión.
- Cálculo de usuarios que avanzan y abandonan cada etapa.
- Identificación de oportunidades de mejora en el proceso de compra.

**Resultados del funnel:**

| Evento | Usuarios |
|---|---:|
| first_visit | 7.796 |
| select_item | 7.582 |
| add_to_cart | 7.634 |
| begin_checkout | 7.208 |
| add_payment_info | 6.250 |
| purchase | 6.240 |

Se identificaron 401 usuarios que no llegaron a la etapa de selección de producto.

### 4. Análisis de retención por cohortes con SQL

Evaluación del comportamiento de los usuarios después de su registro para comprender su nivel de actividad a lo largo del tiempo.

Actividades:
- Consulta de las tablas `users` y `user_activity`.
- Agrupación de usuarios por cohortes.
- Análisis de actividad en diferentes periodos.
- Cálculo de usuarios activos e inactivos.
- Interpretación de patrones de retención.

**Datos analizados:**
- 8.000 usuarios registrados.
- 32.000 registros de actividad.
- 13.315 registros con actividad.
- 18.685 registros sin actividad.

### 5. Evaluación de impacto mediante experimentación A/B con Python

Análisis de un experimento para evaluar si una nueva versión de la interfaz de checkout mejora la conversión.

Actividades:
- Validación de los grupos de control y tratamiento.
- Cálculo de tasas de conversión.
- Comparación de resultados entre variantes.
- Formulación de hipótesis.
- Aplicación de pruebas estadísticas para evaluar diferencias.
- Interpretación de resultados y elaboración de recomendaciones.

**Resultados descriptivos del experimento:**

| Grupo | Usuarios | Conversiones | Tasa de conversión |
|---|---:|---:|---:|
| Control | 4.965 | 779 | 15,69 % |
| Tratamiento | 5.035 | 820 | 16,29 % |

La variante de tratamiento presentó una tasa de conversión descriptivamente superior. La conclusión sobre la existencia de un efecto estadísticamente significativo debe basarse en los resultados de la prueba estadística.

### 6. Construcción del dashboard y comunicación de resultados

Integración de los resultados del análisis en un dashboard desarrollado en Power BI.

Actividades:
- Preparación de los datasets limpios.
- Integración de información de pedidos y catálogo.
- Construcción de indicadores clave de desempeño.
- Visualización de ingresos, costos y ganancias.
- Presentación de métricas de conversión y comportamiento comercial.
- Diseño de visualizaciones para facilitar la interpretación de los resultados.

El dashboard permite comunicar los principales indicadores del negocio y facilitar el análisis de su desempeño.

## Herramientas y tecnologías

- **Python:** limpieza, preparación y análisis de datos.
- **Pandas y NumPy:** manipulación y transformación de datos.
- **Matplotlib y Seaborn:** visualización exploratoria.
- **SQL:** consultas, análisis de funnel y retención.
- **Jupyter Notebook:** desarrollo y documentación del análisis.
- **Power BI:** construcción del dashboard e indicadores de negocio.
- **Estadística:** formulación de hipótesis y evaluación de experimentos A/B.

## Cómo ejecutar el proyecto

1. Descargar los datasets desde las fuentes proporcionadas en el proyecto.
2. Abrir los notebooks correspondientes a cada etapa.
3. Ejecutar el proceso de limpieza y preparación con Python.
4. Realizar los análisis de rentabilidad utilizando los datasets preparados.
5. Conectarse a la base de datos para ejecutar las consultas SQL de funnel y retención.
6. Analizar el experimento A/B con Python.
7. Importar los archivos limpios necesarios en Power BI.
8. Consultar el dashboard y revisar los indicadores obtenidos.

## Resultado del proyecto

Desarrollo de un análisis integral del negocio RappiPlus, desde la validación de la calidad de los datos hasta la comunicación de resultados mediante un dashboard interactivo.

El proyecto permitió aplicar habilidades de limpieza y transformación de datos, análisis de indicadores comerciales, consultas SQL, análisis de comportamiento de usuarios, retención por cohortes, experimentación estadística y visualización de información para apoyar decisiones de negocio.
