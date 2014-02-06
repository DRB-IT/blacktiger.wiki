This endpoint serves general information about the system.

#### GET /system/information
Returns general information about the system. Only `Admin` users has access to this endpoint.

**Example**
```javascript
{
    cores: 24,
    load: {
        disk: 25.0,
        memory: 22.0,
        cpu: 0.3,
        net: 4.9
    },
    averageCpuLoad: {
        oneMinute: 0.1,
        fiveMinutes: 0.3,
        tenMinutes: 2.0
    }
}
```