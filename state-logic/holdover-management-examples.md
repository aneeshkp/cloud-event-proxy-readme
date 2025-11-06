# PTP Holdover Management - Detailed Examples

## Overview
This document provides detailed examples of how PTP holdover state is managed, including the complete logic flow from normal operation through holdover entry, management, and recovery.

## Holdover State Machine Flow

### Complete State Transition Diagram
```
LOCKED ──(sync loss)──> HOLDOVER ──(timeout)──> FREERUN
   ↑                        │                      │
   │                        │                      │
   └──(offset in range)─────┴──(offset in range)──┘
```

## 1. Entry into Holdover State

### Trigger Conditions
**File**: `/plugins/ptp_operator/metrics/ptp4lParse.go` (lines 114-138)

```go
// Example: PTP process loses synchronization reference
// Log message received: "ptp4l[1234]: [1234.567] HOLDOVER state detected"

if syncState != "" && syncState != ptpStats[master].LastSyncState() && syncState == ptp.HOLDOVER {
    log.Infof("HOLDOVER state detected for interface %s", master)

    // 1. Mark the master interface as faulty
    ptpStats[master].SetRole(types.FAULTY)

    // 2. Publish holdover event immediately
    p.PublishEvent(syncState, ptpStats[master].LastOffset(), masterResource, ptp.PtpStateChange)

    // 3. Start holdover timeout goroutine
    go handleHoldOverState(p, ptpOpts, configName, profileName,
        threshold.HoldOverTimeout, ptpStats[MasterClockType].Alias(), threshold.Close)
}
```

### Example Scenario: Network Disruption
```
Timeline: Network cable disconnected from PTP master interface

t=0ms:    Normal LOCKED operation (offset: +15ns)
t=100ms:  Last PTP sync packet received
t=2000ms: PTP daemon detects sync loss
t=2001ms: syncState = "HOLDOVER" parsed from log
t=2002ms: HandleHoldOverState() goroutine started
t=2003ms: CloudEvent published: type="PtpStateChange", state="HOLDOVER"
t=2004ms: Prometheus metric updated: openshift_ptp_clock_state=3
```

### Code Execution Trace
```go
// Step 1: Log parsing detects HOLDOVER
syncState := extractStateFromLog(logMessage) // Returns "HOLDOVER"

// Step 2: State comparison
lastState := ptpStats[master].LastSyncState() // Was "LOCKED"
if syncState != lastState && syncState == ptp.HOLDOVER {

    // Step 3: Role assignment
    ptpStats[master].SetRole(types.FAULTY)

    // Step 4: Event creation
    eventData := &types.EventData{
        Type:   ptp.PtpStateChange,
        State:  ptp.HOLDOVER,
        Offset: ptpStats[master].LastOffset(), // Last known good offset
    }

    // Step 5: Timeout management
    go handleHoldOverState(...)
}
```

## 2. Holdover Timeout Management

### Timeout Implementation
**File**: `/plugins/ptp_operator/metrics/ptp4lParse.go` (lines 142-174)

```go
func handleHoldOverState(ptpManager *PTPEventManager,
    ptpOpts *ptpConfig.PtpProcessOpts, configName,
    ptpProfileName string, holdoverTimeout int64,
    ptpIFace string, c chan struct{}) {

    log.Infof("Starting holdover timeout for %s, duration: %d seconds", ptpIFace, holdoverTimeout)

    select {
    case <-c:
        // Case 1: Early termination (sync recovered)
        log.Infof("Holdover timeout cancelled for %s", ptpIFace)
        return

    case <-time.After(time.Duration(holdoverTimeout) * time.Second):
        // Case 2: Timeout expired, force FREERUN
        log.Warnf("Holdover timeout expired for %s, transitioning to FREERUN", ptpIFace)

        mStats := ptpStats[MasterClockType]
        if mStats != nil && mStats.LastSyncState() == ptp.HOLDOVER {
            // Force transition to FREERUN
            ptpStats[MasterClockType].SetLastSyncState(ptp.FREERUN)

            // Get current offset (may be stale)
            ptpOffset := mStats.LastOffset()

            // Publish FREERUN event
            ptpManager.PublishEvent(ptp.FREERUN, ptpOffset, masterResource, ptp.PtpStateChange)

            // Update metrics
            ptpManager.UpdateSyncStateMetrics(ptp4lProcessName, ptpIFace, ptp.FREERUN)
        }
    }
}
```

### Example: Holdover Timeout Scenario
```
Configuration: holdoverTimeout = 5 seconds

t=0:     Enter HOLDOVER state
t=1s:    Still in HOLDOVER, clock maintaining last known parameters
t=2s:    Still in HOLDOVER, offset drift may be occurring
t=3s:    Still in HOLDOVER, clock stability depends on oscillator quality
t=4s:    Still in HOLDOVER, approaching timeout
t=5s:    TIMEOUT! Automatic transition to FREERUN
t=5.1s:  CloudEvent published: type="PtpStateChange", state="FREERUN"
t=5.2s:  Prometheus metric updated: openshift_ptp_clock_state=2
```

## 3. Recovery from Holdover State

### Recovery Logic Implementation
**File**: `/plugins/ptp_operator/metrics/manager.go` (lines 469-481)

```go
case ptp.LOCKED:
    switch lastClockState {
    case ptp.HOLDOVER:
        // Recovery path: HOLDOVER -> LOCKED
        if isOffsetInRange(ptpOffset, threshold.MaxOffsetThreshold, threshold.MinOffsetThreshold) {
            log.Infof("Recovering from HOLDOVER to LOCKED for interface %s, offset: %dns",
                eventResourceName, ptpOffset)

            // Cancel the holdover timeout
            threshold.SafeClose()

            // Update internal state
            oStats.SetLastSyncState(clockState)

            // Publish recovery event
            p.PublishEvent(clockState, ptpOffset, eventResourceName, eventType)

            // Update metrics
            p.UpdateSyncStateMetrics(processName, iface, ptp.LOCKED)
        } else {
            log.Warnf("Cannot recover from HOLDOVER, offset %dns outside range [%d, %d]",
                ptpOffset, threshold.MinOffsetThreshold, threshold.MaxOffsetThreshold)
        }
    }
```

### Offset Validation Function
```go
func isOffsetInRange(offset, maxThreshold, minThreshold int64) bool {
    inRange := offset <= maxThreshold && offset >= minThreshold
    log.Debugf("Offset validation: %dns, range: [%d, %d], valid: %v",
        offset, minThreshold, maxThreshold, inRange)
    return inRange
}
```

### Example: Successful Recovery Scenario
```
Configuration:
- MaxOffsetThreshold = 100ns
- MinOffsetThreshold = -100ns

Timeline: Network restored, sync reference available

t=0:     In HOLDOVER state for 3 seconds
t=1ms:   PTP sync packets resume
t=50ms:  First offset measurement: +85ns (within range)
t=51ms:  State evaluation: LOCKED state requested
t=52ms:  Offset validation: 85ns <= 100ns && 85ns >= -100ns = true
t=53ms:  threshold.SafeClose() called - cancels timeout goroutine
t=54ms:  Internal state updated: HOLDOVER -> LOCKED
t=55ms:  CloudEvent published: type="PtpStateChange", state="LOCKED"
t=56ms:  Prometheus metric updated: openshift_ptp_clock_state=1
```

### Example: Failed Recovery Scenario
```
Configuration: Same thresholds as above

Timeline: Network restored but sync quality poor

t=0:     In HOLDOVER state
t=1ms:   PTP sync packets resume
t=50ms:  First offset measurement: +150ns (outside range)
t=51ms:  State evaluation: LOCKED state requested
t=52ms:  Offset validation: 150ns <= 100ns = false
t=53ms:  Recovery denied, remain in HOLDOVER
t=54ms:  No state change, no event published
t=55ms:  Continue waiting for better sync quality or timeout
```

## 4. Complete Holdover Lifecycle Example

### Real-World Scenario: Data Center Network Maintenance
```
Environment:
- PTP Grand Master: 192.168.1.100
- Local Interface: eth0
- Holdover Timeout: 10 seconds
- Offset Thresholds: ±50ns

Event Timeline:
```

#### Phase 1: Normal Operation
```go
// t=0: Normal LOCKED operation
State: LOCKED
Offset: +12ns
LastSyncPacket: t=0ms
Metrics: openshift_ptp_clock_state{process="ptp4l",iface="eth0"}=1
```

#### Phase 2: Network Disruption
```go
// t=2000ms: Network switch reboot begins
// t=2500ms: Last PTP packet received
// t=4000ms: PTP daemon timeout triggers

Log: "ptp4l[1234]: [4.000] port 1 (eth0): HOLDOVER"

// Code execution:
syncState = "HOLDOVER"
if syncState != ptpStats["eth0"].LastSyncState() { // "LOCKED" != "HOLDOVER"
    ptpStats["eth0"].SetRole(types.FAULTY)
    PublishEvent(HOLDOVER, +12ns, "eth0", PtpStateChange)
    go handleHoldOverState(..., 10, ...) // 10 second timeout
}

// Result:
State: HOLDOVER
LastKnownOffset: +12ns
TimeoutStarted: t=4000ms
TimeoutExpiry: t=14000ms
```

#### Phase 3: Holdover Management
```go
// t=4000ms to t=12000ms: Maintaining holdover
for t := 4000; t < 12000; t += 1000 {
    // Clock maintains last known frequency correction
    // No new sync packets received
    // Timeout goroutine waiting
    log.Debugf("Holdover active, elapsed: %dms", t-4000)
}
```

#### Phase 4: Network Recovery
```go
// t=12000ms: Network restored
// t=12100ms: First sync packet received

Log: "ptp4l[1234]: [12.100] port 1 (eth0): offset +45ns"

// Code execution in GenPTPEvent:
ptpOffset = 45  // Parsed from log
clockState = ptp.LOCKED
lastClockState = oStats.LastSyncState() // Returns HOLDOVER

switch clockState {
case ptp.LOCKED:
    switch lastClockState {
    case ptp.HOLDOVER:
        if isOffsetInRange(45, 50, -50) { // true
            threshold.SafeClose() // Cancel timeout at t=12101ms
            oStats.SetLastSyncState(ptp.LOCKED)
            PublishEvent(LOCKED, 45, "eth0", PtpStateChange)
        }
    }
}

// Result:
State: LOCKED
CurrentOffset: +45ns
TimeoutCancelled: t=12101ms
RecoveryTime: 8.1 seconds
```

## 5. Error Scenarios and Edge Cases

### Edge Case 1: Rapid State Oscillation
```go
// Prevent event spam during unstable sync
if lastClockState != ptp.FREERUN {
    if lastClockState != ptp.FREERUN { // Don't send duplicate FREERUN events
        p.PublishEvent(clockState, ptpOffset, eventResourceName, eventType)
    }
}
```

### Edge Case 2: Threshold Configuration Missing
```go
// Default threshold handling
if threshold.MaxOffsetThreshold == 0 {
    threshold.MaxOffsetThreshold = defaultMaxOffset // 100ns
}
if threshold.MinOffsetThreshold == 0 {
    threshold.MinOffsetThreshold = defaultMinOffset // -100ns
}
```

### Edge Case 3: Multiple Interface Coordination
```go
// Node-level state aggregation
func GetNodeSyncState() ptp.SyncState {
    // Priority: LOCKED > HOLDOVER > FREERUN
    if anyInterfaceLocked() {
        return ptp.LOCKED
    } else if anyInterfaceHoldover() {
        return ptp.HOLDOVER
    } else {
        return ptp.FREERUN
    }
}
```

## 6. Monitoring and Observability

### Key Metrics During Holdover
```prometheus
# State tracking
openshift_ptp_clock_state{process="ptp4l",node="worker-1",iface="eth0"} 3

# Offset monitoring (last known good)
openshift_ptp_offset_ns{process="ptp4l",node="worker-1",iface="eth0",from="master"} 12

# Process status
openshift_ptp_process_status{process="ptp4l",node="worker-1"} 1
```

### CloudEvents Generated
```json
{
  "specversion": "1.0",
  "type": "event.sync.ptp-status.ptp-state-change",
  "source": "/cluster/node/worker-1/ptp/eth0",
  "id": "uuid-12345",
  "time": "2023-01-01T12:00:04Z",
  "data": {
    "state": "HOLDOVER",
    "offset": 12,
    "process": "ptp4l",
    "interface": "eth0"
  }
}
```

This comprehensive example shows how the PTP holdover mechanism provides graceful degradation during sync loss and automatic recovery when sync is restored, with full observability throughout the process.