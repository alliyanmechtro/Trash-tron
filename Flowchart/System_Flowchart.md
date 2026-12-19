# Trashtron – System Flowchart

The following flowchart explains the basic operation of the Trashtron smart waste segregation system.

```mermaid
flowchart TD
    A([Start]) --> B[Power ON]
    B --> C[ESP32 Initialization]
    C --> D[Wait for Waste]
    D --> E[Sensor Detection]
    E --> F[Send Readings to ESP32]
    F --> G{Waste Classification}
    G -->|Wet| H[Direct to Wet Waste Bin]
    G -->|Dry| I[Direct to Dry Waste Bin]
    H --> J[Wait for Next Waste]
    I --> J
    J --> D
```

## Explanation

1. The system starts when power is supplied.
2. ESP32 initializes the connected components.
3. The system waits for waste input.
4. Sensors detect relevant waste characteristics.
5. ESP32 processes the sensor readings.
6. The system classifies the waste.
7. Waste is directed into the wet or dry collection compartment.
8. The system repeats the process.

*Note: This represents the proposed system workflow. Actual classification logic will depend on the implemented sensors.*
