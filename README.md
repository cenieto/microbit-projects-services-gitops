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

Los títulos de Grafana no admiten negrita, así que «El tiempo en el huerto» y «El tiempo ahora» están en el bloque de texto de arriba. Temperatura, presión y humedad van en un solo bloque para que sigan en la misma línea en el móvil.

## Batería

Es una batería de litio 18650. Rojo: menos de 3,5 V. Amarillo: de 3,5 a 3,7 V. Verde: 3,7 V o más. Se cambia en `thresholds` del bloque *Batería*.

## Límites

- ThingSpeak devuelve como mucho 8000 medidas por consulta: unas 44 horas con una medida cada 20 s, o unos 83 días con una cada 15 minutos. En un periodo más largo solo se ven las más recientes.
- **Provisional**: las gráficas usan `created_at`, la hora a la que ThingSpeak recibió la medida, porque `field1` llega con valor 0. Para volver a la hora de la medida, en las tres gráficas cambia la columna `Hora`: selector `field1` y tipo `timestamp_epoch_s`.
