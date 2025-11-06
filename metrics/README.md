# PTP Metrics Implementation Analysis

## Overview
The PTP plugin implements a comprehensive Prometheus metrics system for tracking PTP synchronization states, offsets, and process information.

## Metrics Definition

### File Location
- **File**: `/plugins/ptp_operator/metrics/registry.go`
- **Lines**: 19-133 (metric descriptors)
- **Registration**: Lines 148-171

### Metric Types Used

#### GaugeVec Metrics
- `openshift_ptp_offset_ns`: PTP offset in nanoseconds
- `openshift_ptp_max_offset_ns`: Maximum PTP offset
- `openshift_ptp_frequency_adjustment_ns`: Frequency adjustment
- `openshift_ptp_delay_ns`: Network delay measurements
- `openshift_ptp_clock_state`: Synchronization state
- `openshift_ptp_nmea_status`: NMEA status
- `openshift_ptp_interface_role`: Interface role (Master/Slave)
- `openshift_ptp_clock_class`: PTP clock class
- `openshift_ptp_process_status`: Process status
- `openshift_ptp_ha_profile_status`: High Availability profile status

#### CounterVec Metrics
- `openshift_ptp_process_restart_count`: Process restart counter

## Metrics Registration

### Registration Function
```go
func RegisterMetrics(nodeName string) {
    once.Do(func() {
        // Remove default collectors for performance
        prometheus.Unregister(prometheus.NewProcessCollector(prometheus.ProcessCollectorOpts{}))
        prometheus.Unregister(prometheus.NewGoCollector())

        // Register PTP-specific metrics
        prometheus.MustRegister(
            OffsetFromMaster,
            MaxOffsetFromMaster,
            FrequencyAdjustment,
            DelayFromMaster,
            SyncState,
            NmeaStatus,
            InterfaceRole,
            ClockClassMetrics,
            ProcessStatus,
            ProcessRestartCount,
            PtpHaProfileStatus,
        )
        ptpNodeName = nodeName
    })
}
```

## Metric Labels and Dimensions

### Common Labels
- `process`: Name of PTP process (ptp4l, phc2sys, ts2phc, etc.)
- `node`: Node name
- `iface`: Interface name

### Specific Labels
#### Offset Metrics
- `from`: Offset source (master, phc, sys)

#### Clock Class Metrics
- `config`: Configuration name

#### SyncE Quality Level Metrics
- `network_option`: Network configuration option
- `device`: Device identifier
- `profile`: SyncE profile

## Metric Update Functions

### Core PTP Metrics Update
**Function**: `UpdatePTPMetrics()` (lines 174-186)
```go
func UpdatePTPMetrics(process, iface, from string, ptpOffset, maxPtpOffset, frequencyAdjustment, delay float64) {
    OffsetFromMaster.With(prometheus.Labels{
        "process": process, "node": ptpNodeName, "iface": iface, "from": from}).Set(ptpOffset)
    MaxOffsetFromMaster.With(prometheus.Labels{
        "process": process, "node": ptpNodeName, "iface": iface, "from": from}).Set(maxPtpOffset)
    FrequencyAdjustment.With(prometheus.Labels{
        "process": process, "node": ptpNodeName, "iface": iface}).Set(frequencyAdjustment)
    DelayFromMaster.With(prometheus.Labels{
        "process": process, "node": ptpNodeName, "iface": iface}).Set(delay)
}
```

### Sync State Metrics Update
**Function**: `UpdateSyncStateMetrics()` (lines 219-235)
```go
func UpdateSyncStateMetrics(process, iface, state string) {
    var clockState float64
    switch state {
    case ptp.LOCKED:
        clockState = float64(types.LOCKED)
    case ptp.FREERUN:
        clockState = float64(types.FREERUN)
    case ptp.HOLDOVER:
        clockState = float64(types.HOLDOVER)
    }
    SyncState.With(prometheus.Labels{
        "process": process, "node": ptpNodeName, "iface": iface}).Set(clockState)
}
```

### Process Status Update
**Function**: `UpdateProcessStatusMetrics()` (lines 271-278)
```go
func UpdateProcessStatusMetrics(process string, ptpProcessStatus int64, restartCount int64) {
    ProcessStatus.With(prometheus.Labels{
        "process": process, "node": ptpNodeName}).Set(float64(ptpProcessStatus))
    ProcessRestartCount.With(prometheus.Labels{
        "process": process, "node": ptpNodeName}).Add(float64(restartCount))
}
```

## State Mapping

### Synchronization States
- `LOCKED` = 1
- `FREERUN` = 2
- `HOLDOVER` = 3

### Process Status Values
- Process running = 1
- Process stopped = 0
- Process error = -1

## Metric Naming Convention

### Namespace Structure
- **Namespace**: `openshift`
- **Subsystem**: `ptp`
- **Pattern**: `openshift_ptp_<metric_name>`

### Unit Conventions
- `_ns`: Nanoseconds
- `_count`: Counter values
- `_status`: Status indicators
- `_state`: State values

## Performance Optimizations

### Registration Optimizations
- Single registration using `sync.Once`
- Removal of default Go collectors
- Efficient label handling

### Update Patterns
- Direct metric updates without buffering
- Minimal label allocation
- State-based conditional updates

## Integration with Events

### Event-Driven Updates
- Metrics updated in response to PTP events
- Synchronized with event publishing
- State change correlation

### Example Event-Metric Flow
```go
// Event triggers metric update
p.PublishEvent(clockState, ptpOffset, eventResourceName, eventType)
UpdateSyncStateMetrics(process, iface, clockState)
```

## Monitoring Capabilities

### Observable Metrics
- Time synchronization accuracy
- Process health and restarts
- Interface roles and states
- Network delays and adjustments
- Clock class changes
- GNSS and SyncE status

### Alerting Potential
- High offset values
- Process failures
- State transition failures
- Excessive restart counts