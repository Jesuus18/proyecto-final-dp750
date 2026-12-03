# Observatorio de precios de carburantes

Proyecto final de DP-750. Jesús Martínez.

Módulo de Big Data. Tajamar, curso 2026-27.

<div style="page-break-after: always"></div>

## Descripción

### Caso de uso

El precio de un mismo carburante cambia bastante de una gasolinera a otra y de un día para otro.

### Objetivo

Saber dónde sale más barato repostar en la provincia de Madrid, qué marcas son más caras y cómo evolucionan los precios.

La solución descarga los precios de cada día de la [API de precios de carburantes](https://sedeaplicaciones.minetur.gob.es/ServiciosRESTCarburantes/PreciosCarburantes/help) del Ministerio, los limpia y valida en Databricks con una arquitectura Medallion y deja tres tablas de consulta. Un job ejecuta el proceso completo y se detiene si los datos no superan las pruebas.

## Arquitectura

![Diagrama de arquitectura](images/arquitectura.png)

1. `01_bronze` pide a la API los precios de cada día, guarda el JSON original en un volumen y lo carga en Bronze.
2. `02_silver` limpia los textos y los precios, aplica las reglas de calidad y actualiza Silver con `MERGE`.
3. `05_pruebas` comprueba los datos de Silver antes de continuar.
4. `04_gold` calcula las tablas de consulta.
5. Unity Catalog organiza las capas, controla quién puede leer cada una y registra el linaje.

## Tecnologías

- Databricks Free Edition con cómputo Serverless.
- Python, PySpark y SQL.
- Delta Lake: `MERGE`, historial y versiones anteriores.
- Unity Catalog: catálogo, esquemas, volumen, permisos, vista y linaje.
- Lakeflow Jobs.
- Git y GitHub.

Usamos Serverless porque los notebooks combinan Python y SQL, no hay que configurar un clúster y es el cómputo para notebooks que ofrece Free Edition. Un SQL Warehouse solo ejecuta celdas SQL.

## Bloques DP-750

| Bloque | Qué se ha hecho |
| --- | --- |
| A. Entorno y Unity Catalog | Catálogo `gasolineras`, un esquema por capa, volumen para los ficheros y elección del cómputo |
| B. Seguridad y gobierno | Permisos por grupo, vista según el grupo, descripciones y linaje |
| C. Ingesta, limpieza y transformación | Carga desde la API, limpieza, conversión de tipos y tablas Gold |
| D. Delta Lake e ingesta incremental | `MERGE`, segunda carga, historial y versiones anteriores |
| E. Calidad y control de errores | Reglas con tabla de rechazados y seis pruebas registradas |
| F. Orquestación | Job con cuatro tareas, parámetros, reintento y programación |

## Instalación y configuración

Necesitamos un workspace de Databricks con Unity Catalog y permiso para crear catálogos, grupos y jobs. La API es pública y no usa claves.

1. En Databricks, creamos el catálogo con `create catalog if not exists gasolineras`.
2. Importamos `notebooks/01_bronze.ipynb` y lo conectamos a Serverless.
3. Pulsamos Run all. Las casillas Desde y Hasta indican las fechas que se cargan. Por defecto, del 19-11-2026 al 25-11-2026.
4. Importamos `notebooks/02_silver.ipynb` y lo ejecutamos con las mismas fechas.
5. Para cargar otro día, repetimos los dos notebooks con esa fecha. En `notebooks/03_incremental.ipynb` indicamos la fecha y comprobamos los cambios.
6. Ejecutamos `notebooks/05_pruebas.ipynb` con las mismas fechas y después `notebooks/04_gold.ipynb` para recalcular las tablas Gold.
7. Para automatizarlo, creamos un job con las tareas y parámetros del apartado Job.
8. Para los permisos, creamos el grupo `analistas` en Settings, Identity and access, y ejecutamos `notebooks/06_gobierno.ipynb`.

## Datos y modelo

La fuente es el servicio REST de precios de carburantes del Ministerio, filtrado por la provincia de Madrid (código 28):

| Uso | Ruta del servicio |
| --- | --- |
| Días anteriores | `/EstacionesTerrestresHist/FiltroProvincia/{dd-mm-aaaa}/28` |
| Día en curso | `/EstacionesTerrestres/FiltroProvincia/28` |

Los datos llegan con espacios sobrantes, precios como texto con coma decimal, una columna por combustible y rótulos distintos para una misma marca.

| Tabla | Una fila por | Columnas principales |
| --- | --- | --- |
| `bronze.precios_raw` | Estación y día | Las 41 columnas de la API como texto, `fecha_precios`, `fichero_origen`, `fecha_carga` |
| `silver.precios` | Día, estación y combustible | `fecha_precios`, `estacion_id`, `combustible`, `precio`, `marca`, `rotulo`, `municipio`, `direccion`, `latitud`, `longitud` |
| `silver.precios_rechazados` | Dato que no cumple una regla | `estacion_texto`, `combustible`, `precio_texto`, `motivo` |
| `silver.calidad_pruebas` | Prueba y ejecución | `prueba`, `fallos`, `superada`, `desde`, `hasta` |
| `gold.precio_municipio_dia` | Día, municipio y combustible | `estaciones`, `precio_medio`, `precio_minimo`, `precio_maximo` |
| `gold.comparativa_marcas` | Día, marca y combustible | `estaciones`, `precio_medio`, `media_provincia`, `diferencia` |
| `gold.evolucion_estacion` | Día, estación y combustible | `precio`, `fecha_anterior`, `precio_anterior`, `variacion` |
| `gold.precios_consulta` | Vista según el grupo | `fecha_precios`, `estacion_id`, `marca`, `municipio`, `combustible`, `precio` |

## Ejecución y resultados

Las cifras corresponden a las ejecuciones de cada apartado. El día en curso cambia a lo largo de la jornada.

### Organización en Unity Catalog

El catálogo `gasolineras` tiene un esquema por capa. En `bronze` están la tabla `precios_raw` y el volumen `raw`, donde se guardan los ficheros JSON originales. En `silver` están los precios limpios y los rechazados, y en `gold` las tres tablas de consumo.

![Catálogo gasolineras con las tablas de las tres capas](images/23-catalogo-tres-capas.png)

### Bronze

El código está en [01_bronze.ipynb](notebooks/01_bronze.ipynb).

Descargamos un fichero JSON por cada día. La API devuelve entre 893 y 896 estaciones por fecha.

![Descarga de los siete días](images/02-bronze-descarga.png)

La tabla guarda una fila por estación y día, con la fecha de los precios, el fichero de origen y la hora de carga. En cada fecha hay tantas filas como estaciones distintas, así que no hay duplicados.

![Filas y estaciones por fecha](images/03-bronze-recuento.png)

En Bronze no limpiamos nada. Los precios llegan como texto con coma decimal y una misma marca aparece con rótulos distintos, como `REPSOL` y `REPSOL NASSICA 365`.

![Muestra de la tabla Bronze](images/04-bronze-muestra.png)

### Silver

El código está en [02_silver.ipynb](notebooks/02_silver.ipynb).

Partimos de la tabla Bronze, quitamos los espacios sobrantes, renombramos las columnas, convertimos los precios a número y dejamos una fila por día, estación y combustible. Agrupamos las variantes de REPSOL, BP, SHELL y GALP, y CEPSA pasa a MOEVE, su nombre actual.

| Regla | Válido |
| --- | --- |
| Identificador de estación | Número, obligatorio |
| Precio | Número |
| Gasolinas, gasóleos y diésel | Entre 0,80 y 3,00 € |
| Hidrógeno | Entre 1 y 25 € |
| Resto de combustibles | Entre 0,30 y 5,00 € |
| Duplicados | Una sola fila por día, estación y combustible |

Los válidos se cargan con `MERGE` en `silver.precios`, que inserta lo nuevo, actualiza lo que ha cambiado y borra los precios que dejan de publicarse en las fechas cargadas. Los que no cumplen una regla van a `silver.precios_rechazados` con el motivo.

Para comprobar las reglas añadimos filas de prueba propias, marcadas con el origen `prueba` y sin guardarlas en Bronze: un precio de 0,001 €, un precio con el texto "gratis", una estación sin identificador y una estación real repetida.

Se leen 23.187 precios: 23.180 son válidos y 7 se rechazan. La tabla Silver tiene esas mismas 23.180 filas.

![Recuento de precios leídos, válidos y rechazados](images/06-silver-recuento.png)

Los 7 rechazados son de las pruebas y aparecen los cuatro motivos. Los duplicados son 4 porque la estación repetida tiene cuatro combustibles. Ningún precio real de estas fechas incumple las reglas.

![Rechazados por motivo](images/07-silver-rechazados.png)

Hay 17 combustibles. La captura muestra los 15 con más filas, con su precio mínimo y máximo.

![Filas, mínimo y máximo por combustible](images/08-silver-combustibles.png)

Al unificar las marcas, los 67 rótulos distintos de BP quedan en una sola.

![Estaciones y rótulos por marca](images/09-silver-marcas.png)

### Segunda carga

El código de las comprobaciones está en [03_incremental.ipynb](notebooks/03_incremental.ipynb).

Cargamos más días con los mismos notebooks de Bronze y Silver. El histórico de la API solo llega hasta el día anterior, así que `01_bronze` pide el día actual al servicio de precios en vigor, que se actualiza cada media hora.

| Carga | Precios leídos | Insertados | Actualizados |
| --- | --- | --- | --- |
| Inicial, del 19 al 25 de noviembre | 23.180 | 23.180 | 0 |
| Día 26 | 3.309 | 3.309 | 0 |
| Día 26 repetido | 3.309 | 0 | 0 |
| Día 27 | 3.309 | 3.309 | 0 |
| Día 27, más de media hora después | 3.313 | 4 | 221 |

La repetición del día 26 no cambia nada. En la segunda carga del día 27, el `MERGE` actualiza 221 precios e inserta 4.

![Historial de las operaciones MERGE](images/14-incremental-historial.png)

Después de todas las cargas, ninguna fecha tiene duplicados.

![Filas, estaciones y duplicados por fecha](images/15-incremental-sin-duplicados.png)

Respecto al día 26, el día 27 tiene 885 precios más bajos, 342 más altos, 2.082 iguales y 4 nuevos.

![Comparación del día 27 con el 26](images/16-incremental-cambios.png)

Delta conserva las versiones anteriores. Con `version as of` consultamos los 23.180 precios que había tras la carga inicial. Ahora hay 29.802.

![Filas en la primera versión y en la actual](images/17-incremental-versiones.png)

### Gold

El código está en [04_gold.ipynb](notebooks/04_gold.ipynb).

Creamos tres tablas a partir de `silver.precios`.

| Tabla | Una fila por | Pregunta |
| --- | --- | --- |
| `precio_municipio_dia` | Día, municipio y combustible | ¿Dónde está más barato repostar? |
| `comparativa_marcas` | Día, marca y combustible | ¿Qué marcas son más caras que la media? |
| `evolucion_estacion` | Día, estación y combustible | ¿Cuánto ha subido o bajado cada gasolinera? |

Cada tabla se calcula entera con `create or replace table`, porque son pequeñas y así coinciden con Silver. La comparación solo incluye las marcas con 5 o más estaciones que venden ese combustible ese día.

La tabla de evolución tiene las mismas 29.802 filas que Silver, y los precios sumados por municipio dan la misma cifra.

![Comprobaciones de las tablas Gold](images/18-gold-comprobaciones.png)

Los resultados del día 27 corresponden a los precios en vigor a las 11:33.

En gasolina 95 E5, la media más baja es la de Serranillos del Valle, 1,297 €, con una sola estación. Fuenlabrada, con 25 estaciones, tiene una media de 1,349 €.

![Municipios con la gasolina 95 más barata](images/19-gold-municipios.png)

La media de la provincia es 1,508 €. T9 está 0,229 € por debajo y REPSOL 0,097 € por encima.

![Marcas frente a la media de la provincia](images/20-gold-marcas.png)

Del 19 al 27 de noviembre, el precio medio del gasóleo A baja de 1,815 € a 1,745 € y el de la gasolina 95 E5 de 1,578 € a 1,508 €.

![Evolución del precio medio por combustible](images/22-gold-grafico-evolucion.png)

### Job

La definición está en [gasolineras_diario.json](jobs/gasolineras_diario.json), con el usuario sustituido por `<usuario>`.

El job `gasolineras_diario` ejecuta los notebooks en este orden. Cada tarea solo empieza si la anterior termina bien.

| Tarea | Notebook |
| --- | --- |
| `bronze` | `01_bronze` |
| `silver` | `02_silver` |
| `pruebas` | `05_pruebas` |
| `gold` | `04_gold` |

Los parámetros `desde` y `hasta` toman el día en que se lanza el job, y `datos_prueba` vale `no`.

![Parámetros resueltos en una ejecución](images/26-job-parametros.png)

La tarea `bronze` tiene un reintento pasado un minuto. El job está programado cada día a las 08:00, hora de Madrid, y lo dejamos en pausa para no consumir recursos.

![Programación diaria en pausa](images/30-job-programacion.png)

#### Pruebas automáticas

[05_pruebas.ipynb](notebooks/05_pruebas.ipynb) comprueba en las fechas cargadas que:

- Hay datos de todas las fechas.
- Cada fecha tiene al menos 800 estaciones.
- Hay una sola fila por fecha, estación y combustible.
- No hay nulos en la clave ni en el precio.
- Los precios están dentro del rango.
- Todas las estaciones de Bronze llegan a Silver.

Los resultados se guardan en `silver.calidad_pruebas`. Si alguna prueba falla, la tarea termina con error y Gold no se calcula.

#### Un fallo real y su corrección

En mi primera ejecución del job, la tarea `silver` falló y no se ejecutaron `pruebas` ni `gold`.

![Ejecución con la tarea silver fallida](images/24-job-fallo-grafo.png)

![Error de la comprobación de Silver](images/25-job-fallo-error.png)

En la nueva carga del día 27 llegaron 3.312 precios, pero la tabla Silver tenía 3.313. Un precio había dejado de publicarse y el `MERGE` insertaba y actualizaba, pero no borraba. Añadimos esta condición, que solo afecta a las fechas que se están cargando:

```sql
when not matched by source and destino.fecha_precios between :desde and :hasta then delete
```

Con **Repair run** repetimos las tareas pendientes con los mismos datos de Bronze. El `MERGE` borra una fila.

![Resultado del MERGE con una fila borrada](images/28-merge-borrado.png)

Las seis pruebas se superan y la ejecución termina correctamente.

![Las seis pruebas superadas](images/29-pruebas-superadas.png)

![Ejecución reparada con las cuatro tareas correctas](images/27-job-reparado.png)

### Gobierno y permisos

El código está en [06_gobierno.ipynb](notebooks/06_gobierno.ipynb).

Las siete tablas tienen una descripción en Unity Catalog.

![Tablas con propietario y descripción](images/31-gobierno-descripciones.png)

| Quién | Qué puede leer |
| --- | --- |
| Cualquier usuario de la cuenta (`account users`) | La vista `gold.precios_consulta`, con gasolina 95 E5 y gasóleo A |
| Grupo `analistas` | Todo el esquema `gold`, y en la vista todos los combustibles |
| Propietario | Todo, incluidas Bronze y Silver |

![Permisos concedidos a cada grupo](images/32-gobierno-permisos.png)

La vista usa `is_account_group_member` para decidir qué filas ve quien consulta. Con una sola cuenta, comprobamos el efecto consultándola antes y después de entrar en el grupo. Fuera de `analistas` devuelve 2 combustibles y 15.483 precios.

![Vista consultada fuera del grupo](images/33-vista-sin-grupo.png)

Dentro del grupo devuelve 17 combustibles y 29.801 precios.

![Vista consultada dentro del grupo](images/34-vista-con-grupo.png)

Unity Catalog registra el linaje desde el volumen hasta la tabla Gold.

![Linaje del volumen a Bronze, Silver y Gold](images/35-linaje.png)

## Código principal

El código completo está en la carpeta `notebooks`.

### Una fila por combustible y marcas unificadas

```python
estaciones = entrada.select(
    "fecha_precios",
    F.trim("IDEESS").alias("estacion_texto"),
    F.upper(F.trim(F.col("Rótulo"))).alias("rotulo"),
    F.trim("Municipio").alias("municipio"),
    F.trim("Localidad").alias("localidad"),
    F.trim(F.col("Dirección")).alias("direccion"),
    F.trim(F.col("`C.P.`")).alias("codigo_postal"),
    F.expr("try_cast(replace(Latitud, ',', '.') as double)").alias("latitud"),
    F.expr("try_cast(replace(`Longitud (WGS84)`, ',', '.') as double)").alias("longitud"),
    "fichero_origen",
    *columnas_precio,
)

fijas = [c for c in estaciones.columns if c not in columnas_precio]
grandes = r"^(REPSOL|BP|SHELL|GALP)\b"

precios = (estaciones
           .unpivot(fijas, columnas_precio, "combustible", "precio_texto")
           .withColumn("precio_texto", F.trim("precio_texto"))
           .filter(F.col("precio_texto") != "")
           .withColumn("combustible", F.expr("substring(combustible, 8)"))
           .withColumn("marca", F.when(F.col("rotulo").rlike(r"^(CEPSA|MOEVE)\b"), "MOEVE")
                       .when(F.col("rotulo").rlike(grandes), F.regexp_extract("rotulo", grandes, 1))
                       .otherwise(F.col("rotulo")))
           .withColumn("estacion_id", F.expr("try_cast(estacion_texto as int)"))
           .withColumn("precio", F.expr("try_cast(replace(precio_texto, ',', '.') as decimal(6,3))")))
```

### Reglas de calidad

```python
carburante = F.col("combustible").rlike("^(Gasolina|Gasoleo|Diésel)")
minimo = F.when(carburante, 0.8).when(F.col("combustible") == "Hidrogeno", 1.0).otherwise(0.3)
maximo = F.when(carburante, 3.0).when(F.col("combustible") == "Hidrogeno", 25.0).otherwise(5.0)

revisados = precios.withColumn(
    "motivo",
    F.when(F.col("estacion_id").isNull(), "sin identificador de estación")
    .when(F.col("precio").isNull(), "precio no numérico")
    .when(~F.col("precio").between(minimo, maximo), "precio fuera de rango"))

# Entre las filas correctas repetidas nos quedamos con la primera; la real va antes que la de prueba
ventana = Window.partitionBy("fecha_precios", "estacion_id", "combustible", "motivo").orderBy("fichero_origen")
revisados = (revisados
             .withColumn("orden", F.row_number().over(ventana))
             .withColumn("motivo", F.when(F.col("motivo").isNull() & (F.col("orden") > 1), "duplicado")
                         .otherwise(F.col("motivo")))
             .withColumn("fecha_proceso", F.current_timestamp()))

validos = revisados.filter(F.col("motivo").isNull()).select(
    "fecha_precios", "estacion_id", "combustible", "precio", "marca", "rotulo", "municipio",
    "localidad", "direccion", "codigo_postal", "latitud", "longitud", "fichero_origen", "fecha_proceso")

rechazados = revisados.filter(F.col("motivo").isNotNull()).select(
    "fecha_precios", "estacion_texto", "rotulo", "combustible", "precio_texto", "motivo",
    "fichero_origen", "fecha_proceso")

validos.createOrReplaceTempView("precios_nuevos")
```

### Carga incremental con MERGE

```python
resultado = spark.sql("""
merge into gasolineras.silver.precios as destino
using precios_nuevos as origen
on destino.fecha_precios = origen.fecha_precios
    and destino.estacion_id = origen.estacion_id
    and destino.combustible = origen.combustible
when matched and (destino.precio <> origen.precio or destino.marca <> origen.marca) then update set *
when not matched then insert *
when not matched by source and destino.fecha_precios between :desde and :hasta then delete""",
                      args={"desde": desde, "hasta": hasta})
display(resultado)
```

### Variación de precios por estación

```sql
create or replace table gasolineras.gold.evolucion_estacion
comment 'Precio de cada estación y combustible y su variación respecto a la fecha anterior'
as
select fecha_precios, estacion_id, marca, municipio, direccion, combustible, precio,
    lag(fecha_precios) over anterior as fecha_anterior,
    lag(precio) over anterior as precio_anterior,
    precio - lag(precio) over anterior as variacion
from gasolineras.silver.precios
window anterior as (partition by estacion_id, combustible order by fecha_precios)
```

### Vista según el grupo

```sql
create or replace view gasolineras.gold.precios_consulta
comment 'Precios para consulta general. El grupo analistas ve todos los combustibles'
as
select fecha_precios, estacion_id, marca, municipio, combustible, precio
from gasolineras.gold.evolucion_estacion
where is_account_group_member('analistas')
    or combustible in ('Gasolina 95 E5', 'Gasoleo A')
```

## Problemas y soluciones

| Problema | Solución |
| --- | --- |
| Al conectar un notebook a un SQL Warehouse, la celda de Python falla | Lo conectamos a Serverless |
| El histórico de la API responde con un error 400 si se pide el día actual | Ese día se pide al servicio de precios en vigor |
| Los precios y los textos llegan sin limpiar | Reglas de limpieza y calidad en Silver |
| Un precio que dejaba de publicarse se quedaba en Silver y el job fallaba | El `MERGE` borra lo que ya no llega en las fechas cargadas. Ver [Un fallo real y su corrección](#un-fallo-real-y-su-corrección) |

![Error al ejecutar Python en un SQL Warehouse](images/10-incidencia-computo.png)

## Conclusiones

### Lo que más me ha llamado la atención

Que el fallo del job lo detectara una comprobación sencilla. Pensaba que con el `MERGE` bastaba para tener los datos al día, pero solo insertaba y actualizaba, y un precio que dejó de publicarse se quedaba en la tabla. Al contar las filas no cuadraba, el job se paró y Gold no se calculó con datos mal.

### Lo que mejoraría con más tiempo

Cargaría las gasolineras de toda España y mediría si optimizar las tablas mejora las consultas. También haría un panel y un aviso cuando falle el job.
