# PTP Configuration File Watcher - Detailed Analysis

## Overview
The PTP plugin implements a sophisticated file watcher system that monitors PTP configuration files in `/var/run/` directory and automatically responds to file creation, modification, and deletion events.

## File Watcher Architecture

### Core Components
```
File System Events → fsnotify.Watcher → Configuration Channel → Update Processor
```

## 1. File Watcher Implementation

### Files Monitored
**Location**: `/var/run/` directory
**Patterns** (defined in `ptp4lConfig.go:32-35`):
```go
ptpConfigFileRegEx        = regexp.MustCompile(`ptp4l.[0-9]*.config`)
ptpPhc2sysConfigFileRegEx = regexp.MustCompile(`phc2sys.[0-9]*.config`)
ptpSyncE4lConfigFileRegEx = regexp.MustCompile(`synce4l.[0-9]*.config`)
ptpChronydConfigFileRegEx = regexp.MustCompile(`chronyd.[0-9]*.config`)
```

### Example Files Watched:
- `ptp4l.0.config`
- `ptp4l.1.config`
- `phc2sys.0.config`
- `synce4l.0.config`
- `chronyd.0.config`

### Watcher Creation
**File**: `ptp4lConfig.go:227-280`
```go
func NewPtp4lConfigWatcher(dirToWatch string, updatedConfig chan<- *PtpConfigUpdate) (w *Watcher, err error) {
    fsWatcher, err := fsnotify.NewWatcher()
    if err != nil {
        log.Errorf("error setting for file change notifier %s", err)
    }

    w = &Watcher{
        fsWatcher: fsWatcher,
        close:     make(chan struct{}),
    }

    // Start watching goroutine
    go func() {
        defer w.fsWatcher.Close()

        // 1. Initialize: Send all existing configs on startup
        for _, ptpConfig := range readAllConfig(dirToWatch) {
            log.Infof("sending ptpconfig changes for %s", *ptpConfig.Name)
            updatedConfig <- ptpConfig
        }

        // 2. Watch for file system events
        for {
            select {
            case event, ok := <-w.fsWatcher.Events:
                // Handle Write and Remove events
            case fileErr, ok := <-w.fsWatcher.Errors:
                // Handle watcher errors
            }
        }
    }()

    err = w.fsWatcher.Add(dirToWatch)
    return w, err
}
```

## 2. Event Detection and Processing

### Write Events (File Creation/Modification)
**Lines**: `ptp4lConfig.go:250-256`
```go
if event.Op&fsnotify.Write == fsnotify.Write {
    if checkIfPtP4lConf(event.Name) || checkIfPhc2SysConf(event.Name) ||
       checkIfSyncE4lConf(event.Name) || checkIfChronydConf(event.Name) {
        if ptpConfig, configErr := readConfig(event.Name); configErr == nil {
            log.Infof("sending ptpconfig changes for %s", *ptpConfig.Name)
            updatedConfig <- ptpConfig
        }
    }
}
```

### Remove Events (File Deletion)
**Lines**: `ptp4lConfig.go:257-268`
```go
else if event.Op&fsnotify.Remove == fsnotify.Remove {
    if checkIfPtP4lConf(event.Name) || checkIfPhc2SysConf(event.Name) ||
       checkIfSyncE4lConf(event.Name) || checkIfChronydConf(event.Name) {
        fName := filename(event.Name)
        ptpConfig := &PtpConfigUpdate{
            Name:      &fName,
            Ptp4lConf: nil,
            Removed:   true,
        }
        log.Infof("config removed file:%s", event.Name)
        updatedConfig <- ptpConfig
    }
}
```

## 3. Configuration Update Structure

### PtpConfigUpdate Data Structure
**File**: `ptp4lConfig.go:54-60`
```go
type PtpConfigUpdate struct {
    Name      *string `json:"name,omitempty"`      // File name (e.g., "ptp4l.0.config")
    Ptp4lConf *string `json:"ptp4lConf,omitempty"` // Full config content
    Profile   *string `json:"profile,omitempty"`   // Profile name extracted from config
    Removed   bool    `json:"removed,omitempty"`   // True if file was deleted
}
```

### Configuration Parsing
**File**: `ptp4lConfig.go:297-317`
```go
func readConfig(path string) (*PtpConfigUpdate, error) {
    fName := filename(path)
    path = filepath.Clean(path)

    // Security check: Only read from /var/run/
    if !strings.HasPrefix(path, ptpConfigDir) {
        log.Errorf("reading ptpconfig %s from unknown path", path)
        return nil, fmt.Errorf("reading ptpconfig %s from unknown path", path)
    }

    // Read file content
    b, err := os.ReadFile(path)
    if err != nil {
        log.Errorf("error reading ptpconfig %s error %s", path, err)
        return nil, err
    }

    data := string(b)
    profile := GetPTPProfileName(data)  // Extract profile using regex

    ptpConfig := &PtpConfigUpdate{
        Name:      &fName,
        Ptp4lConf: &data,
        Profile:   &profile,
    }
    return ptpConfig, nil
}
```

## 4. Configuration Update Processing

### Update Channel Processing
**File**: `ptp_operator_plugin.go:377-619`
```go
func processPtp4lConfigFileUpdates() {
    fileModified := make(chan bool, 10)
    for {
        select {
        case ptpConfigEvent := <-notifyConfigDirUpdates:
            if ptpConfigEvent == nil || ptpConfigEvent.Name == nil {
                continue
            }
            log.Infof("updating ptp config changes for %s", *ptpConfigEvent.Name)

            switch ptpConfigEvent.Removed {
            case false: // File created or modified
                // Process configuration update
            case true:  // File deleted
                // Process configuration deletion
            }
        }
    }
}
```

## 5. File Creation/Modification Processing

### Complete Update Flow
**Lines**: `ptp_operator_plugin.go:389-529`

#### Step 1: Extract Configuration Data
```go
ptpConfigFileName := ptpTypes.ConfigName(*ptpConfigEvent.Name)
newInterfaces := ptpConfigEvent.GetAllInterface()  // Parse interface sections
allSections := ptpConfigEvent.GetAllSections()     // Parse all config sections
ptp4lConfig := eventManager.GetPTPConfig(ptpConfigFileName)
```

#### Step 2: Interface Change Detection
```go
// Check if interfaces have changed to avoid unnecessary updates
if eventManager.Ptp4lConfigInterfaces[ptpConfigFileName] != nil &&
    HasEqualInterface(newInterfaces, eventManager.Ptp4lConfigInterfaces[ptpConfigFileName].Interfaces) {
    log.Infof("skipped update, interface not changed in ptp4lconfig")
    continue
}
```

#### Step 3: Interface Role Determination
```go
for index, ptpInterface := range newInterfaces {
    role := ptpTypes.UNKNOWN

    if interfaceSection, exists := allSections[*ptpInterface]; exists {
        // Priority 1: Check serverOnly parameter (new)
        if serverOnlyValue, hasServerOnly := interfaceSection["serverOnly"]; hasServerOnly {
            if serverOnlyValue == "1" {
                role = ptpTypes.MASTER
            } else if serverOnlyValue == "0" {
                role = ptpTypes.SLAVE
            }
        }
        // Priority 2: Check masterOnly parameter (deprecated)
        else if masterOnlyValue, hasMasterOnly := interfaceSection["masterOnly"]; hasMasterOnly {
            if masterOnlyValue == "1" {
                role = ptpTypes.MASTER
            } else if masterOnlyValue == "0" {
                role = ptpTypes.SLAVE
            }
        }
        // Priority 3: Check global settings
        else {
            if globalSection, hasGlobal := allSections["global"]; hasGlobal {
                if globalClientOnly, hasGlobalClientOnly := globalSection["clientOnly"]; hasGlobalClientOnly && globalClientOnly == "1" {
                    role = ptpTypes.SLAVE
                } else if globalSlaveOnly, hasGlobalSlaveOnly := globalSection["slaveOnly"]; hasGlobalSlaveOnly && globalSlaveOnly == "1" {
                    role = ptpTypes.SLAVE
                } else {
                    role = ptpTypes.SLAVE  // Default for OC scenario
                }
            }
        }
    }

    // Create PTP interface object
    ptpIFace := &ptp4lconf.PTPInterface{
        Name:     *ptpInterface,
        PortID:   index + 1,
        PortName: fmt.Sprintf("port %d", index+1),
        Role:     role,
    }
    ptpInterfaces = append(ptpInterfaces, ptpIFace)

    // Update metrics immediately
    ptpMetrics.UpdateInterfaceRoleMetrics(ptp4lProcessName, *ptpInterface, role)
}
```

#### Step 4: Configuration Storage and Metrics Update
```go
// Create updated configuration
ptp4lConfig = &ptp4lconf.PTP4lConfig{
    Name:       string(ptpConfigFileName),
    Profile:    *ptpConfigEvent.Profile,
    Interfaces: ptpInterfaces,
    Sections:   allSections,
}

// Add to event manager
eventManager.AddPTPConfig(ptpConfigFileName, ptp4lConfig)

// Update threshold metrics
for key, np := range eventManager.PtpConfigMapUpdates.EventThreshold {
    ptpMetrics.Threshold.With(prometheus.Labels{
        "threshold": "MinOffsetThreshold", "node": eventManager.NodeName(), "profile": key}).Set(float64(np.MinOffsetThreshold))
    ptpMetrics.Threshold.With(prometheus.Labels{
        "threshold": "MaxOffsetThreshold", "node": eventManager.NodeName(), "profile": key}).Set(float64(np.MaxOffsetThreshold))
    ptpMetrics.Threshold.With(prometheus.Labels{
        "threshold": "HoldOverTimeout", "node": eventManager.NodeName(), "profile": key}).Set(float64(np.HoldOverTimeout))
}
```

## 6. File Deletion Processing

### Complete Deletion Flow
**Lines**: `ptp_operator_plugin.go:530-619`

#### Step 1: Configuration Cleanup Preparation
```go
case true: // File deleted
    eventManager.PtpConfigMapUpdates.FileWatcherUpdateInProgress(true)
    ptpConfigFileName := ptpTypes.ConfigName(*ptpConfigEvent.Name)
    ptp4lConfig := eventManager.GetPTPConfig(ptpConfigFileName)
    ptpStats := eventManager.GetStats(ptpConfigFileName)

    // Mark stats as deleted to prevent new creation
    ptpStats.SetConfigAsDeleted(true)
```

#### Step 2: Profile-Specific Cleanup
```go
// Clear HA profile if this was the HA profile
if eventManager.PtpConfigMapUpdates.HAProfile == ptp4lConfig.Profile {
    eventManager.PtpConfigMapUpdates.HAProfile = ""
}

// Clear TBC profiles
if eventManager.GetProfileType(ptp4lConfig.Profile) != ptp4lconf.NONE {
    eventManager.PtpConfigMapUpdates.TBCProfiles = []string{}
}
```

#### Step 3: Interface Metrics Cleanup
```go
if ptpConfig, ok := eventManager.Ptp4lConfigInterfaces[ptpConfigFileName]; ok {
    // Clean up HA metrics
    ptpMetrics.DeletePTPHAMetrics(ptpConfig.Profile)

    for _, ptpInterface := range ptpConfig.Interfaces {
        // Remove interface role metrics
        ptpMetrics.DeleteInterfaceRoleMetrics(ptp4lProcessName, ptpInterface.Name)

        // Clean up T-BC specific sync state metrics
        if eventManager.GetProfileType(ptpConfig.Profile) == ptp4lconf.TBC {
            ptpMetrics.SyncState.Delete(prometheus.Labels{
                "process": ts2PhcProcessName, "node": eventManager.NodeName(), "iface": ptpInterface.Name})
            ptpMetrics.SyncState.Delete(prometheus.Labels{
                "process": ptp4lProcessName, "node": eventManager.NodeName(), "iface": ptpInterface.Name})
        }
    }
}
```

#### Step 4: State Transition and Event Generation
```go
// Publish FREERUN events for affected clocks
if s, found := ptpStats[ClockRealTime]; found {
    ptpMetrics.DeletedPTPMetrics(s.OffsetSource(), phc2sysProcessName, ClockRealTime)
    eventManager.PublishEvent(ptp.FREERUN, ptpMetrics.FreeRunOffsetValue, ClockRealTime, ptp.OsClockSyncStateChange)
}

if s, found := ptpStats[MasterClockType]; found {
    masterResource := fmt.Sprintf("%s/%s", s.Alias(), MasterClockType)
    eventManager.PublishEvent(ptp.FREERUN, ptpMetrics.FreeRunOffsetValue, masterResource, ptp.PtpStateChange)
}
```

#### Step 5: Final Cleanup
```go
// Remove from event manager
eventManager.DeleteStatsConfig(ptpConfigFileName)
eventManager.DeletePTPConfig(ptpConfigFileName)

// Clean up process metrics
ptpMetrics.DeleteProcessStatusMetricsForConfig(eventManager.NodeName(), string(ptpConfigFileName),
    ptp4lProcessName, phc2sysProcessName, syncE4lProcessName)
```

## 7. Real-World Example Scenarios

### Scenario 1: New PTP Configuration Added
```
Timeline:
t=0ms:    Kubernetes creates ConfigMap
t=100ms:  PTP Operator writes /var/run/ptp4l.1.config
t=101ms:  fsnotify.Write event triggered
t=102ms:  readConfig() reads file content
t=103ms:  Profile extracted: "TBC-profile"
t=104ms:  Interfaces parsed: ["ens1f0", "ens1f1"]
t=105ms:  PtpConfigUpdate sent to channel
t=106ms:  processPtp4lConfigFileUpdates() receives update
t=107ms:  Interface roles determined: ens1f0=MASTER, ens1f1=SLAVE
t=108ms:  Metrics updated: openshift_ptp_interface_role
t=109ms:  Configuration stored in eventManager
```

### Scenario 2: Configuration File Modified
```
Before:
  [global]
  clientOnly 1

  [ens1f0]
  # Interface as slave

After:
  [global]
  clientOnly 0

  [ens1f0]
  serverOnly 1

Timeline:
t=0ms:    File modification detected
t=1ms:    New config parsed: ens1f0 role changes SLAVE → MASTER
t=2ms:    Interface role metric updated
t=3ms:    Configuration updated in memory
t=4ms:    Threshold metrics refreshed
```

### Scenario 3: Configuration File Deleted
```
Timeline:
t=0ms:    Kubernetes deletes ConfigMap
t=50ms:   PTP Operator removes /var/run/ptp4l.1.config
t=51ms:   fsnotify.Remove event triggered
t=52ms:   PtpConfigUpdate with Removed=true sent
t=53ms:   processPtp4lConfigFileUpdates() processes deletion
t=54ms:   Interface metrics deleted
t=55ms:   FREERUN events published for affected clocks
t=56ms:   Configuration removed from memory
t=57ms:   Process metrics cleaned up
```

## 8. Error Handling and Edge Cases

### Security Validation
```go
// Only allow reading from /var/run/ directory
if !strings.HasPrefix(path, ptpConfigDir) {
    log.Errorf("reading ptpconfig %s from unknown path", path)
    return nil, fmt.Errorf("reading ptpconfig %s from unknown path", path)
}
```

### Concurrent Update Protection
```go
// Prevent simultaneous config updates during deletion
eventManager.PtpConfigMapUpdates.FileWatcherUpdateInProgress(true)
```

### Interface Change Detection
```go
// Skip unnecessary updates if interfaces haven't changed
if HasEqualInterface(newInterfaces, existingInterfaces) {
    log.Infof("skipped update, interface not changed in ptp4lconfig")
    continue
}
```

## 9. Performance Considerations

### Buffered Channels
```go
fileModified := make(chan bool, 10) // Prevent blocking
```

### Efficient File Reading
```go
// Read entire file once, parse multiple times
data := string(b)
profile := GetPTPProfileName(data)
interfaces := ptpConfigEvent.GetAllInterface()
sections := ptpConfigEvent.GetAllSections()
```

### Selective Metric Updates
```go
// Only update metrics that actually changed
if role != existingRole {
    ptpMetrics.UpdateInterfaceRoleMetrics(process, interface, role)
}
```

This file watcher system provides comprehensive, real-time configuration management for PTP services with robust error handling, security validation, and efficient resource management.