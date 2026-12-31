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

## Technology stack

### Phone and on-device detection

| Technology | How SPDRHA uses it |
| --- | --- |
| React Native, TypeScript and Expo | Build the detector and map interfaces. TypeScript defines the shape of sensor readings, predictions and reports shared between components. |
| Expo Sensors and Expo Location | Collect three-axis acceleration and rotation readings. GPS adds coordinates, speed and location accuracy to reports. |
| TensorFlow Lite and `react-native-fast-tflite` | Load the bundled model and classify motion directly on the phone. The app normalizes each input using the training statistics in `normalization.json`. |
| Expo SQLite | Queue reports locally and track which ones the API has acknowledged. |
| Expo Crypto and AsyncStorage | Generate a random identifier, hash it with SHA-256 and store the hash for use across app launches. |
| Expo Application Services (EAS) | Build Android packages that include the native TensorFlow Lite runtime. |

### Model training and evaluation

The Python pipeline in [irads-backend/ml](irads-backend/ml) turns labelled
recordings into a model the phone can run. Each reading contributes eight
features covering three acceleration axes, three rotation axes and the magnitude
of each vector.

| Technology | How SPDRHA uses it |
| --- | --- |
| pandas and NumPy | Read sensor recordings, calculate features and arrange samples into fixed-length windows. |
| TensorFlow and Keras | Train a one-dimensional convolutional network to recognize motion patterns over time, then export it to TensorFlow Lite. |
| scikit-learn | Calculate class weights for training and produce a confusion matrix and per-class metrics to show which road conditions the model confuses. |

### Backend and infrastructure

| Technology | How SPDRHA uses it |
| --- | --- |
| Google Cloud Platform (GCP) | Hosts the backend that receives device reports and serves hazard queries. |
| FastAPI, Uvicorn and Pydantic | Uvicorn runs the Python API. FastAPI routes requests and Pydantic validates incoming report fields. |
| JWT and `python-jose` | Verify the bearer token attached to a device's upload request. |
| Redis | Count uploads per device over an hour to enforce the API's rate limit. |
| Apache Kafka and `aiokafka` | Pass accepted reports to a Python consumer so the API can respond before database processing finishes. |
| PostgreSQL, PostGIS and `asyncpg` | Store raw reports and confirmed hazards. The API and consumer use asynchronous SQL queries to find nearby matches and hazards along a route. |
| Docker Compose | Run the local backend dependencies together, including Kafka, ZooKeeper, PostgreSQL with PostGIS, and Redis. |

### Maps and routing

| Technology | How SPDRHA uses it |
| --- | --- |
| React Native Maps | Display the driver's position and hazard markers on the native map. |
| Leaflet, React Leaflet and OpenStreetMap | Render the web map with OpenStreetMap tiles, hazard markers and the selected route. |
| Photon | Turn a destination search into place suggestions with coordinates. |
| Open Source Routing Machine (OSRM) | Calculate a driving route to the selected destination. The app sends the route geometry to the backend to find hazards along the trip. |
