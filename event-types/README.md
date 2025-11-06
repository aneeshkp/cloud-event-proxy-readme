# PTP Event Types and Patterns Analysis

## Overview
The PTP plugin implements a comprehensive event system using the CloudEvents SDK to track and publish various PTP-related state changes and notifications.

## Event Type Definitions

### Location
- **File**: `/vendor/github.com/redhat-cne/sdk-go/pkg/event/ptp/types.go`
- **Implementation**: `/plugins/ptp_operator/metrics/metrics.go`

### Core Event Types

#### Primary PTP Events
- `GnssStateChange`: GNSS synchronization state change notifications
- `OsClockSyncStateChange`: OS clock synchronization state notifications
- `PtpClockClassChange`: PTP clock class change notifications
- `PtpStateChange`: PTP synchronization state change notifications
- `SynceClockQualityChange`: SyncE clock quality change notifications
- `SynceStateChange`: SyncE synchronization state change notifications
- `SynceStateChangeExtended`: Enhanced SyncE synchronization state changes
- `SyncStateChange`: Overall synchronization state change notifications

## Event Creation and Publishing

### Event Generation Location
- **Primary File**: `/plugins/ptp_operator/metrics/metrics.go`
- **Method**: `GenPTPEvent` in `PTPEventManager`
- **Framework**: CloudEvents SDK v2

### Event Data Structure
Events use the CloudEvents specification with the following components:
- **Event Type**: Specific event classification
- **Event Source**: Origin of the event
- **Event Data**: Payload containing state information
- **Metadata**: Additional context and timing information

### Example Event Creation
```go
// Clock class change event
p.PublishClockClassEvent(clockClass, masterResource, ptp.PtpClockClassChange)

// State change event
p.PublishEvent(syncState, ptpStats[master].LastOffset(), masterResource, ptp.PtpStateChange)
```

## Event Naming Conventions

### Event Source Patterns
- Prefix: `event.sync.`
- Domain-specific naming:
  - `ptp-status`: PTP-related status events
  - `gnss-status`: GNSS synchronization events
  - `synce-status`: SyncE synchronization events

### Event Type Patterns
- Descriptive suffixes:
  - `ptp-state-change`: PTP state transitions
  - `gnss-state-change`: GNSS state transitions
  - `clock-class-change`: Clock class modifications

## Event Trigger Conditions

### Process Status Changes
- Process start/stop events
- Process restart notifications
- Process failure detection

### Offset Threshold Violations
- Maximum offset exceeded
- Minimum offset breached
- Offset state transitions

### Synchronization State Transitions
- LOCKED to FREERUN transitions
- FREERUN to HOLDOVER transitions
- HOLDOVER to LOCKED transitions

### Clock Class Modifications
- Master clock class changes
- Boundary clock updates
- Ordinary clock transitions

### Interface State Changes
- Master/Slave role changes
- Interface failure notifications
- Interface recovery events

## Event Payload Content

### Synchronization States
- `FREERUN`: Clock running freely without synchronization
- `LOCKED`: Clock synchronized and locked to reference
- `HOLDOVER`: Clock maintaining previous synchronization state

### Offset Measurements
- Current offset values
- Maximum offset recorded
- Offset source identification

### Interface Information
- Interface aliases and names
- Role assignments (Master/Slave)
- Interface-specific states

### Process Information
- Process names and identifiers
- Process status indicators
- Restart count tracking

### Clock Metrics
- Clock class values
- Frequency adjustments
- Delay measurements

## CloudEvents Implementation

### SDK Integration
- **Library**: `github.com/cloudevents/sdk-go/v2`
- **Protocol**: HTTP transport
- **Serialization**: JSON format

### Event Context
- **Spec Version**: CloudEvents 1.0
- **Event ID**: Unique identifier per event
- **Event Time**: Timestamp of event occurrence
- **Content Type**: application/json

### O-RAN Compliance
- References to O-RAN specifications (sections 7.2.x)
- Standardized event formats
- Interoperability considerations

## Event Categories by Source

### PTP Process Events
- **Source**: ptp4l, phc2sys, ts2phc
- **Types**: State changes, offset updates, clock class changes
- **Frequency**: Based on process log output

### GNSS Events
- **Source**: GNSS receivers
- **Types**: Satellite lock status, position updates
- **Frequency**: Periodic based on GNSS status

### SyncE Events
- **Source**: synce4l process
- **Types**: Quality level changes, state transitions
- **Frequency**: Network condition dependent

### System Events
- **Source**: System clock, chronyd
- **Types**: OS clock synchronization, system time updates
- **Frequency**: System-dependent

## Event Context Awareness

### Profile Type Support
- **GM (Grand Master)**: Primary clock source events
- **BC (Boundary Clock)**: Intermediate clock events
- **OC (Ordinary Clock)**: End device clock events

### High Availability Support
- **HA Configurations**: Redundant clock source events
- **Failover Events**: Primary to secondary transitions
- **Recovery Events**: Return to primary source

### Multi-Interface Support
- **Dual NIC**: Events from multiple interfaces
- **Role Differentiation**: Master/Slave role events
- **Interface-Specific**: Per-interface state tracking

## Event Flow Architecture

### Event Generation Process
1. Log message received from PTP process
2. Message parsed and validated
3. State change detected
4. Event created with CloudEvents format
5. Event published to subscribers
6. Metrics updated correspondingly

### Event Distribution
- **Local Processing**: Immediate metric updates
- **Remote Publishing**: CloudEvents transmission
- **Subscription Management**: Targeted event delivery

## Performance Considerations

### Event Frequency
- State-change driven (not periodic)
- Threshold-based event generation
- Duplicate event prevention

### Resource Efficiency
- Minimal event payload
- Efficient serialization
- Optimized transport protocol