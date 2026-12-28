# microbit-projects-services-gitops

Panel de Grafana de la [estación meteorológica](https://github.com/cenieto/microbit-projects). Grafana Cloud lo lee de este repositorio con Git Sync.

micro:bit → `estacion-thingspeak` → ThingSpeak (guarda las medidas) → Grafana Cloud (las muestra)

- `grafana/estacion-meteorologica.json`: el panel.

| Campo | Medida | Unidad |
|---|---|---|
| `field1` | Hora de la medida | timestamp Unix, en segundos |
| `field2` | Temperatura | °C |
| `field3` | Presión | hPa (el panel la divide entre 1013,25 y la muestra en atm) |
| `field4` | Humedad | % |
| `field5` | Batería | V |

## 1. Fuente de datos Infinity

Git Sync no guarda las fuentes de datos: esto se hace a mano, una sola vez.

1. En Grafana: **Connections > Data sources > Add new data source > Infinity**. Si no aparece, instala antes el plugin en **Connections > Add new connection**.
2. **Main**: ponle el nombre `thingspeak-microbit-meteo`.
3. **URL, Headers & Params > Base URL**: `https://api.thingspeak.com/channels/ID_DEL_CANAL`, con el número de tu canal y sin `/` al final.
4. Solo si el canal es privado, en **Authentication** elige **API Key Value pair**:
   - **Key**: `api_key`
   - **Value**: la *Read API Key* de ThingSpeak (pestaña *API Keys* del canal). Nunca la de escritura.
   - **Add to**: `Query Param`
   - **Allowed hosts**: `https://api.thingspeak.com`
5. **Health check**: actívalo con la URL `https://api.thingspeak.com/channels/ID_DEL_CANAL/feeds.json?results=1`.
6. **Save & test**.

El panel busca la fuente por su UID (`bg8jvxudgn8qoe`, el final de la dirección de su página en Grafana). Si la borras y la creas de nuevo, tendrá otro: cámbialo en todo el fichero del panel. No escribas claves en este repositorio.

## 2. Git Sync

1. En GitHub, crea un *fine-grained personal access token* solo para este repositorio, con estos permisos: Administration (lectura), Contents, Pull requests y Webhooks (lectura y escritura).
2. En Grafana: **Administration > General > Provisioning > GitHub**. Pega la URL del repositorio y el token.
3. Rama `main`, carpeta `grafana/`.

## 3. Compartir el panel

**Share > Share externally > Anyone with the link**. Los paneles públicos no admiten variables de Grafana: no añadas ninguna. Las fechas usan `${__timeFrom}` y `${__timeTo}`, que calcula Infinity en el servidor, en UTC.

## Carteles

«El tiempo en el huerto» es un bloque de texto en HTML, arriba del todo; el tamaño de la letra se cambia en `font-size`.

## Medidas actuales

El primer bloque enseña la última medida que ha llegado a ThingSpeak en los últimos 60 minutos (`minutes=60`). Si no ha llegado ninguna, sale vacío. La presión lleva la unidad en el nombre, para que los números quepan más grandes en el móvil. Temperatura, presión y humedad van en un solo bloque para que sigan en la misma línea en el móvil.

## Escalas de las gráficas

| Gráfica | Mínimo | Máximo |
|---|---|---|
| Temperatura | -10 °C | 50 °C |
| Presión | 0,88 atm (892 hPa) | 1,04 atm (1054 hPa) |
| Humedad | 0 % | 100 % |

El sensor da la presión del sitio, no la que se da en los partes del tiempo (a nivel del mar): baja unas 0,012 atm por cada 100 m de altitud. La escala vale hasta unos 800 m. Más arriba, baja el mínimo en `min` de la gráfica *Presión*.

Las horas de todo el panel son las de Madrid (`timezone`).

## Gráficas suaves

El sensor manda números enteros, y sin suavizar las gráficas suben y bajan a escalones. Cada gráfica enseña la media móvil centrada del 5 % de los puntos que se ven (en 24 horas, algo más de una hora) y une los puntos con una curva. Los picos cortos salen más bajos que en la realidad. Las medidas de ThingSpeak no cambian, y el bloque de los últimos valores no se suaviza. Se cambia en `windowSize` de cada gráfica.

## Batería

Es una batería de litio 18650. Rojo: menos de 3,5 V. Amarillo: de 3,5 a 3,7 V. Verde: 3,7 V o más. Se cambia en `thresholds` del bloque *Batería*.

## Límites

- ThingSpeak devuelve como mucho 8000 medidas por consulta: unas 44 horas con una medida cada 20 s, o unos 83 días con una cada 15 minutos. En un periodo más largo solo se ven las más recientes.
- Las gráficas usan `field1`, la hora de la medida. Las medidas sin hora (`field1` vacío o 0) no salen en las gráficas, aunque sí cuentan en los últimos valores.
