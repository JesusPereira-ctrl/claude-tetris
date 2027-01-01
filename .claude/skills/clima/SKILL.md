---
name: clima
description: Consulta el clima actual y el pronóstico de Futrono, Chile, por defecto (o de una ciudad que indique el usuario). Usar siempre que el usuario pregunte por el clima, el tiempo, la temperatura, si va a llover, si necesita paraguas o el pronóstico, en español o en inglés, aunque no nombre la skill.
---

# Clima

Los datos salen de [wttr.in](https://wttr.in), que no necesita clave de API.

## Consultar

Sin ciudad, consulta siempre Futrono, Chile. No uses la ubicación por IP:

```bash
curl -sS --max-time 20 "https://wttr.in/Futrono,Chile?format=j1&lang=es"
```

Si el usuario indica una ciudad, ponla en la ruta, con `+` en lugar de espacios y sin tildes (`Ciudad+de+Mexico`):

```bash
curl -sS --max-time 20 "https://wttr.in/Ciudad+de+Mexico?format=j1&lang=es"
```

En PowerShell usa `curl.exe`, porque `curl` es un alias de `Invoke-WebRequest`.

## Leer la respuesta

| Dato | Campo JSON |
|---|---|
| Localidad más cercana | `nearest_area[0].areaName[0].value`, `region`, `country` |
| Temperatura y sensación (°C) | `current_condition[0].temp_C`, `FeelsLikeC` |
| Estado del cielo | `current_condition[0].lang_es[0].value` |
| Humedad (%) | `current_condition[0].humidity` |
| Viento (km/h) | `current_condition[0].windspeedKmph` |
| Mínima y máxima | `weather[n].mintempC`, `maxtempC` |
| Probabilidad de lluvia (%) | `weather[n].hourly[].chanceofrain` |

`weather[0]` es hoy, `weather[1]` mañana y `weather[2]` pasado mañana.

## Responder

Responde en español con este formato:

```
Clima en <lugar>, <país>
Ahora: <temp> °C (sensación <sensación> °C), <estado>
Humedad <h> % · Viento <v> km/h

Hoy: <mín>–<máx> °C, lluvia <p> %
Mañana: <mín>–<máx> °C, lluvia <p> %
Pasado mañana: <mín>–<máx> °C, lluvia <p> %
```

La probabilidad de lluvia de cada día es el valor más alto de `hourly`.

- Como lugar, muestra la ciudad consultada (por defecto, Futrono, Chile). `nearest_area` puede devolver el nombre de una localidad cercana.
- Si la petición falla o no devuelve JSON, dilo y muestra el error. No inventes datos del clima.
