# Tracker personal de autobuz cu ESP32-C3 și Java

## Arhitectura sistemului

Sistemul combină datele în timp real de la CTP Cluj (API REST și RabbitMQ) cu o aplicație Java și o placă **ESP32-C3 Super Mini**, comunicând prin MQTT.

```mermaid
flowchart LR
    L["CTP Cluj live<br/>(serverul cursului)"]
    R(("RabbitMQ<br/>control.aut.utcluj.ro:11156"))
    J["Aplicația Java<br/>(BusTrackerApp)"]
    B(("Broker MQTT<br/>control.aut.utcluj.ro:11188"))
    E["ESP32-C3 Super Mini<br/>(esp32_tracker.ino)"]

    L -- "exchange cluj.vehicles (fanout)" --> R
    R -- "coadă proprie -> poziții vehicule" --> J
    L -- "API REST: /api/lines, /api/line" --> J
    J -- "ssatr/<student>/config, status" --> B
    B -- "ssatr/<student>/config, status" --> E
    E -- "ssatr/<student>/boarded" --> B
    B -- "ssatr/<student>/boarded" --> J
```

## Cum funcționează sistemul

- **Aplicația Java (`aplicatie-java`):**
  - Preia lista de linii (`/api/lines`) și stațiile liniei selectate (`/api/line?route_id=N`) folosind header-ul `X-API-Key`.
  - Consumă mesajele JSON din exchange-ul `cluj.vehicles` printr-o coadă temporară proprie (nu prin coada comună `ctp.cluj.vehicles`), păstrează ultima poziție validă pentru fiecare `id` de vehicul și elimină datele incomplete sau expirate.
  - Calculează distanța Haversine (în metri) dintre cel mai apropiat vehicul activ al liniei și stația aleasă, precum și timpul estimat de sosire (ETA, în secunde), apoi publică starea pe MQTT.
- **ESP32-C3 Super Mini (`esp32_tracker`):**
  - Primește configurația și statusul prin MQTT, semnalizează proximitatea autobuzului prin LED și trimite confirmarea de urcare la apăsarea butonului `BOOT`.

## Mesajele MQTT (`ssatr/<student>/...`)

- **`ssatr/<student>/config`** (Java -> ESP32, retained) — linia și stația selectate:

```json
{
  "routeId": 29,
  "line": "35",
  "stopName": "Observatorului Sud",
  "headsign": "P-ta Garii Sos"
}
```

- **`ssatr/<student>/status`** (Java -> ESP32) — starea curentă a celui mai apropiat autobuz:

```json
{
  "line": "35",
  "stop": "Observatorului Sud",
  "boardedAck": false,
  "hasVehicle": true,
  "vehicleLabel": "906",
  "distanceM": 730,
  "etaSec": 125,
  "stale": false
}
```

- **`ssatr/<student>/boarded`** (ESP32 -> Java, la apăsarea butonului `BOOT`):

```json
{
  "event": "boarded",
  "line": "35",
  "stop": "Observatorului Sud",
  "distanceM": 730,
  "etaSec": 125,
  "uptimeMs": 1046233
}
```

## Organizarea pe ESP32-C3 (FreeRTOS)

- **`onBootButtonISR` + `g_bootQueue`:** rutină de întrerup