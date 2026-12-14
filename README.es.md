# Security Log Lake & Traffic Insights en AWS

[Read the English version](README.md)

[![Python 3.10+ para generar registros en local](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](#empieza-aquí) [![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-blue)](LICENSE)

Security Log Lake es un flujo de datos sin servidores que analiza registros sintéticos de firewall, VPN y VPC Flow Logs. Genera los registros, los normaliza con AWS Lambda al cargarlos en S3, consulta los datos procesados con Amazon Athena y presenta los resultados en Power BI.

Dos ingenieros desarrollaron el proyecto para demostrar cómo se combinan la ingeniería de datos en la nube, el análisis de seguridad, Python, SQL y Power BI en un proyecto colaborativo con revisión de cambios.

**Estado: terminado y publicado.** El flujo publicado incluye generación de registros sintéticos, S3, Lambda, nueve consultas en Athena y tres páginas de Power BI. El particionado por fecha y Parquet quedan como mejoras futuras.

## Empieza aquí

Este proyecto resulta especialmente útil si quieres inspeccionar o reproducir:

- un flujo orientado a eventos S3 → Lambda → S3;
- normalización de registros según el esquema de cada fuente;
- análisis con SQL en Athena;
- un informe de Power BI basado en los CSV de Athena;
- una guía de despliegue, un diccionario de datos y documentación de las decisiones técnicas.

### Requisitos y limitaciones importantes

Para reproducir el proyecto necesitas:

- una cuenta AWS con acceso a S3, Lambda, Athena, IAM y CloudWatch;
- Python 3.10 o posterior para generar registros localmente;
- AWS CLI v2 configurado con tus credenciales;
- Power BI Desktop en Windows para abrir el informe.

Antes de reutilizar la configuración de AWS, sustituye los identificadores del despliegue original en estos dos archivos.

- `lambda/parser/s3-notification.json` — contiene el ARN original de la función Lambda;
- `athena/queries/01_create_tables.sql` — contiene el bucket original del proyecto en las cláusulas `LOCATION`.

La guía de despliegue usa la política administrada `AmazonS3FullAccess` para el entorno de laboratorio. En producción, limita el acceso de Lambda al bucket y a las operaciones que necesita.

Hay dos opciones para reproducir el proyecto.

- **Reproducir la ejecución publicada.** Usa los 90 CSV versionados en `ingestion/sample-logs/` para comparar tus resultados de Athena con los hallazgos publicados.
- **Generar una nueva ejecución con datos sintéticos.** Elimina localmente los CSV versionados y ejecuta `python ingestion/generate_logs.py`. El generador usa la fecha actual y una semilla aleatoria variable, así que los archivos, conteos y hallazgos serán distintos.

Consulta la [guía de despliegue en inglés](docs/setup.md) para ver los comandos completos.

## Inicio rápido

1. Clona el repositorio.

   ```bash
   git clone https://github.com/angel-wm/security-log-lake-aws.git
   cd security-log-lake-aws
   ```

2. Elige los datos de entrada.

   - Para reproducir la ejecución publicada, usa los 90 CSV versionados en `ingestion/sample-logs/`.
   - Para simular otro escenario, sustituye los CSV en tu copia local con los siguientes comandos.

     ```powershell
     Remove-Item ingestion/sample-logs/*.csv
     python ingestion/generate_logs.py
     ```

     El generador escribe 5.000 registros diarios por fuente durante 30 días. En total son 450.000 registros en 90 archivos.

3. Sigue la [guía de despliegue](docs/setup.md) para configurar S3, desplegar la función Lambda y activar la notificación de S3 antes de cargar los archivos seleccionados.

4. Ejecuta `athena/queries/01_create_tables.sql` y después Q1–Q9 desde `athena/queries/02_analytics.sql`.

5. Abre el [informe de Power BI](powerbi/security-log-lake.pbix) en Power BI Desktop. Por defecto se actualiza con los CSV públicos de GitHub. Para usar tus propios resultados de Athena, [indica una sola carpeta de origen](docs/setup.md#open-and-refresh-the-power-bi-report).

Si Lambda no procesa los archivos cargados o falla algún paso del despliegue, consulta la [sección de solución de problemas](docs/setup.md#10-troubleshooting).

## Arquitectura

Los datos recorren este flujo.

```text
Generador de registros sintéticos
        |
        v
S3 raw/<fuente>/
        |
        | s3:ObjectCreated:*
        v
AWS Lambda: security-log-lake-parser
        |
        | validar + normalizar + enriquecer
        v
S3 processed/<fuente>/
        |
        v
Tablas externas en Amazon Athena
        |
        | Resultados de Q1–Q9 en CSV
        v
Informe de Power BI
```

| Componente | Archivo | Función |
| --- | --- | --- |
| Datos sintéticos | [`ingestion/generate_logs.py`](ingestion/generate_logs.py) | Genera archivos CSV de firewall, VPN y VPC Flow Logs |
| Normalización | [`lambda/parser/handler.py`](lambda/parser/handler.py) | Detecta la fuente, revisa campos, normaliza valores, añade metadatos y escribe los CSV procesados |
| Notificación de S3 | [`lambda/parser/s3-notification.json`](lambda/parser/s3-notification.json) | Invoca Lambda cuando se crea un CSV bajo `raw/` |
| Esquema Athena | [`athena/queries/01_create_tables.sql`](athena/queries/01_create_tables.sql) | Define las tres tablas externas |
| Análisis | [`athena/queries/02_analytics.sql`](athena/queries/02_analytics.sql) | Contiene las nueve consultas de análisis |
| Datos del informe | [`powerbi/data/`](powerbi/data/) | Contiene los resultados de Athena que importa Power BI |

## Flujo de datos

### Generación de registros sintéticos

`ingestion/generate_logs.py` simula tres fuentes durante 30 días, con 5.000 registros diarios por fuente.

| Fuente | Campos de origen | Ejemplos de datos |
| --- | ---: | --- |
| Firewall | 15 | acciones, IPs, puertos, protocolo, bytes, severidad, política, países |
| VPN | 11 | autenticación, usuarios, puertas de enlace, duración, volumen transferido y motivo del fallo |
| VPC Flow | 12 | interfaces, IPs, puertos, números de protocolo, paquetes, bytes, acción de flujo |

El generador asigna una mayor probabilidad de bloqueo a un conjunto fijo de IP de origen. Cada ejecución conserva ese patrón y varía los registros individuales.

### Normalización en Lambda

La función Lambda usa Python 3.12.

1. Detecta la fuente (`firewall`, `vpn` o `vpc-flow`) según el prefijo de la clave del objeto en S3.
2. Busca campos ausentes o vacíos y registra los casos detectados.
3. Convierte las marcas de tiempo reconocidas a ISO 8601 y normaliza los valores de acción y estado.
4. Añade `_source`, `_processed_at` y `_has_issues`.
5. Escribe el CSV en el prefijo `processed/<fuente>/` correspondiente.

Las tablas de Athena declaran `_has_issues` como `BOOLEAN`. El CSV guarda los valores como `True` y `False`.

### Consultas de Athena

| Consulta | Qué muestra |
| --- | --- |
| Q1 | IP de origen con más bloqueos |
| Q2 | Tráfico permitido y bloqueado por hora |
| Q3 | IP de origen con mayor volumen de tráfico |
| Q4 | Fallos de autenticación VPN por usuario |
| Q5 | Duración y bytes de eventos VPN exitosos por usuario y puerta de enlace |
| Q6 | Tráfico VPC rechazado por puerto de destino |
| Q7 | Distribución de severidad de firewall por hora |
| Q8 | Países con más tráfico denegado |
| Q9 | Resumen ejecutivo diario |

Lambda convierte `DROP` en `DENY` para los registros de firewall. Por eso Q9 reporta `0` en la columna `dropped` para los datos publicados.

## Informe de Power BI

Las capturas corresponden al período del 22 de febrero al 23 de marzo de 2026. Puedes [descargar el informe](powerbi/security-log-lake.pbix) y explorar los datos importados en Power BI Desktop o consultar los [nueve CSV de resultados](powerbi/data/) directamente en GitHub.

### Vista ejecutiva

![Vista ejecutiva del informe](docs/screenshots/dashboard-executive.png)

La vista ejecutiva resume 150.000 eventos de firewall y 69.295 bloqueos. El selector de fechas afecta a los indicadores, la tendencia diaria y el gráfico por hora del día. Las cinco primeras IP y los cinco primeros países se ordenan según los bloqueos de todo el período.

### Análisis de red y amenazas

![Análisis de red y amenazas](docs/screenshots/dashboard-network.png)

La página de red muestra la severidad de los eventos de firewall por hora del día, las diez IP de origen con mayor volumen de tráfico y los cinco puertos de destino con más flujos rechazados en la VPC.

### Análisis de VPN

![Análisis de VPN](docs/screenshots/dashboard-vpn.png)

La página de VPN muestra los usuarios con actividad, los fallos de autenticación y los gigabytes transferidos. El selector de puerta de enlace cambia la tarjeta de transferencia. Los gráficos comparan los fallos de cada usuario con el promedio y el volumen entre las dos puertas de enlace.

Las [notas del modelo en inglés](docs/data-dictionary.md#53-report-pages-and-filters) describen las tablas de origen, cómo se calculan las clasificaciones y el alcance de los filtros.

## Hallazgos publicados

Los valores corresponden a los CSV de Athena guardados en `powerbi/data/` para la ejecución publicada. Cada nueva simulación genera resultados distintos.

| Métrica | Resultado publicado |
| --- | ---: |
| Eventos de firewall | 150.000 |
| Eventos de firewall bloqueados | 69.295 |
| Tasa de bloqueo global | 46,2 % |
| IP de origen más bloqueada | `91.108.4.12` con 9.586 bloqueos |
| País de origen con más denegaciones | México (`MX`) con 7.028 denegaciones |
| Puerto de destino con más flujos rechazados | `6379` con 7.648 rechazos |
| Fallos de autenticación de VPN | 29.878 |
| Usuario con más fallos de autenticación | `agarcia` con 5.097 fallos |
| IP de origen con mayor volumen | `91.108.4.12` con 9.606.409.766 bytes |

## Documentación

| Objetivo | Documento |
| --- | --- |
| Desplegar o reproducir el proyecto | [Guía de despliegue en inglés](docs/setup.md) |
| Consultar los esquemas, los resultados o las medidas DAX | [Diccionario de datos en inglés](docs/data-dictionary.md) |
| Revisar el comportamiento del generador | [Generador de registros](ingestion/generate_logs.py) |
| Revisar la validación y la normalización | [Función Lambda](lambda/parser/handler.py) |
| Revisar las tablas externas | [DDL de Athena](athena/queries/01_create_tables.sql) |
| Revisar las consultas de análisis | [Consultas de Athena](athena/queries/02_analytics.sql) |
| Ver el informe sin Power BI | [Capturas](docs/screenshots/) |
| Abrir o actualizar el informe | [Archivo de Power BI](powerbi/security-log-lake.pbix) · [Pasos para actualizarlo en inglés](docs/setup.md#open-and-refresh-the-power-bi-report) |

## Estructura del repositorio

```text
security-log-lake-aws/
├── ingestion/
│   ├── generate_logs.py
│   └── sample-logs/
├── lambda/
│   └── parser/
│       ├── handler.py
│       ├── requirements.txt
│       ├── trust-policy.json
│       └── s3-notification.json
├── athena/
│   └── queries/
│       ├── 01_create_tables.sql
│       └── 02_analytics.sql
├── powerbi/
│   ├── security-log-lake.pbix
│   └── data/
├── docs/
│   ├── setup.md
│   ├── data-dictionary.md
│   └── screenshots/
├── README.md
└── README.es.md
```

## Decisiones técnicas

- **Tablas externas de Athena.** Los CSV procesados permanecen en S3 y Athena los consulta allí.
- **Esquemas SQL versionados.** El repositorio define explícitamente las columnas y los tipos de cada fuente.
- **Archivos CSV.** Se pueden inspeccionar directamente e importar a Power BI. Parquet queda como optimización futura.
- **Normalización en Lambda.** La función unifica los valores de acción y estado antes de ejecutar las consultas.
- **Validación por fila.** `_has_issues` indica que el analizador detectó algún campo esperado ausente o vacío.
- **Configuración de despliegue.** Para reproducir el entorno, sustituye el bucket S3 y el ARN de Lambda originales. Para producción, limita los permisos de IAM a las operaciones necesarias.

## Equipo y flujo de trabajo

Ambos ingenieros colaboraron en todas las fases y aportaron experiencia en distintas áreas.

| Colaborador | Dominio principal |
| --- | --- |
| [flaviobox](https://github.com/flaviobox) | Python, SQL y análisis de datos |
| [angel-wm](https://github.com/angel-wm) | Infraestructura en la nube y seguridad |

Los colaboradores integraron los cambios de `dev-angel` y `dev-flavio` en `main` mediante solicitudes de integración en GitHub.

## Estado del proyecto

Implementado

- generación sintética de firewall, VPN y VPC Flow;
- arquitectura S3 raw/processed;
- normalización con Lambda y notificaciones de S3;
- tablas externas de Athena y consultas Q1–Q9;
- informe de Power BI de tres páginas;
- documentación de despliegue y diccionario de datos.

Optimizaciones futuras

- particionar tablas Athena por fecha;
- emitir Parquet mediante Lambda o Glue para cargas de mayor escala.

## Licencia

[MIT](LICENSE) — libre para usar, aprender y construir sobre este proyecto.
