# SPDRHA

SPDRHA helps drivers see where they may encounter potholes and speed breakers
before they reach them. The Android detector in the repository root uses
phone sensors to report bumps automatically, so drivers can contribute
without stopping to place a pin. The separate map app in `irads-mobile/`
shows hazards near the driver or along a selected route.

## Architecture

SPDRHA runs motion detection on the phone. Its backend is deployed on
**Google Cloud Platform (GCP)**, where it combines reports from different
devices and serves hazard locations to the map app.

```mermaid
flowchart TD
    subgraph Phone["Android detector (root app)"]
        IMU[Accelerometer and gyroscope] --> Model[TensorFlow Lite]
        Model -->|Pothole or speed breaker| Filter[Check GPS and cooldown]
        GPS[Location] --> Filter
        Filter --> Queue[(SQLite queue)]
    end
    subgraph Server["Backend on Google Cloud Platform (GCP)"]
        API[FastAPI] <-->|Rate limits| Redis[(Redis)]
        API -->|New reports| Kafka[Kafka]
        Kafka --> Worker[Python consumer]
        Worker -->|Save raw reports and apply confirmation rules| DB[(PostgreSQL + PostGIS)]
        DB -->|Confirmed hazards| API
    end
    Queue -->|Authenticated upload| API
    API -->|Nearby and route results| Map["Map app (irads-mobile)"]
```

## How a bump becomes a map marker

1. **Detect motion.** The phone samples acceleration and rotation about
   30 times per second. TensorFlow Lite classifies 20 readings at a time
   as `NORMAL`, `POTHOLE`, or `SPEED_BREAKER`. Each window overlaps the
   previous one by 10 readings so a bump can span a window boundary.
2. **Filter and upload.** The detector skips normal motion and detections
   without GPS. A two-second cooldown limits repeat reports from one bump.
   Each SQLite save triggers an upload of pending reports. The phone sends
   event details such as location, time, speed, and model confidence while
   keeping the full sensor window on the device.
3. **Decide what appears on the map.** FastAPI authenticates and rate-limits
   uploads, then publishes them to Kafka. A consumer stores each raw report.
   Reports with a model confidence of **70% or higher** qualify for the map.
4. **Combine repeat sightings.** PostGIS finds the nearest active hazard of
   the same type within **15 metres**. A match updates its report count and
   average confidence. Otherwise, the consumer creates a new marker.

For example, two qualifying pothole reports 8 metres apart produce one
marker. A speed breaker at the same spot gets its own marker. The map app
can query these markers by distance from the driver or from a route.
