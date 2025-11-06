# Cloud Event Proxy - Architecture Diagrams

## Overview
This document provides comprehensive diagrams showing how all components of the cloud-event-proxy system interconnect and operate together.

## 1. Overall System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           CLOUD EVENT PROXY ARCHITECTURE                        │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  ┌─────────────────┐    ┌──────────────────┐    ┌─────────────────────────────┐ │
│  │   KUBERNETES    │    │   CORE FRAMEWORK │    │     EXTERNAL CONSUMERS      │ │
│  │                 │    │                  │    │                             │ │
│  │ ┌─────────────┐ │    │ ┌──────────────┐ │    │ ┌─────────────────────────┐ │ │
│  │ │ ConfigMaps  │─┼────┼─│ REST API     │─┼────┼─│ CloudEvents Subscribers │ │ │
│  │ └─────────────┘ │    │ │ (v2)         │ │    │ └─────────────────────────┘ │ │
│  │                 │    │ └──────────────┘ │    │                             │ │
│  │ ┌─────────────┐ │    │                  │    │ ┌─────────────────────────┐ │ │
│  │ │ PTP Configs │─┼────┼─┐ ┌────────────┐ │    │ │ Prometheus Scraping     │ │ │
│  │ │ /var/run/   │ │    │ │ │ Plugin     │ │    │ │ (Metrics Endpoint)      │ │ │
│  │ └─────────────┘ │    │ │ │ System     │ │    │ └─────────────────────────┘ │ │
│  └─────────────────┘    │ │ └────────────┘ │    └─────────────────────────────┘ │
│                         │ │                │                                    │
│                         │ │ ┌────────────┐ │                                    │
│                         │ │ │ Event      │ │                                    │
│                         │ │ │ Channels   │ │                                    │
│                         │ │ └────────────┘ │                                    │
│                         │ └────────────────┘                                    │
│                         └─────────────────────────────────────────────────────── │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 2. PTP Operator Plugin Internal Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          PTP OPERATOR PLUGIN ARCHITECTURE                       │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│ ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────────────────────┐ │
│ │ FILE WATCHER    │    │ EVENT MANAGER   │    │ METRICS SYSTEM                  │ │
│ │                 │    │                 │    │                                 │ │
│ │ /var/run/       │    │ ┌─────────────┐ │    │ ┌─────────────────────────────┐ │ │
│ │ ├─ ptp4l.*.conf │────┼─│Config       │─┼────┼─│ Prometheus Metrics Registry │ │ │
│ │ ├─ phc2sys.*    │    │ │Updates      │ │    │ │ • Interface Roles          │ │ │
│ │ ├─ synce4l.*    │    │ └─────────────┘ │    │ │ • Sync States             │ │ │
│ │ ├─ chronyd.*    │    │                 │    │ │ • Offset Values           │ │ │
│ │ └─ ts2phc.*     │    │ ┌─────────────┐ │    │ │ • Process Status          │ │ │
│ │                 │    │ │PTP Stats    │ │    │ │ • Thresholds              │ │ │
│ │ fsnotify Events │    │ │Storage      │ │    │ └─────────────────────────────┘ │ │
│ │ • Write         │    │ └─────────────┘ │    │                                 │ │
│ │ • Remove        │    │                 │    │ ┌─────────────────────────────┐ │ │
│ └─────────────────┘    │ ┌─────────────┐ │    │ │ CloudEvents Publisher       │ │ │
│                        │ │Event        │─┼────┼─│ • PtpStateChange           │ │ │
│ ┌─────────────────┐    │ │Publisher    │ │    │ │ • OsClockSyncStateChange   │ │ │
│ │ SOCKET LISTENER │────┼─│             │ │    │ │ • GnssStateChange          │ │ │
│ │                 │    │ └─────────────┘ │    │ │ • SynceStateChange         │ │ │
│ │ /cloud-native/  │    └─────────────────┘    │ └─────────────────────────────┘ │ │
│ │ events.sock     │                           └─────────────────────────────────┘ │
│ │                 │                                                               │ │
│ │ Log Processing: │                                                               │ │
│ │ • ptp4l logs    │                                                               │ │
│ │ • phc2sys logs  │                                                               │ │
│ │ • ts2phc logs   │                                                               │ │
│ │ • gnss logs     │                                                               │ │
│ └─────────────────┘                                                               │ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 3. Data Flow Diagram - Configuration Updates

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                       CONFIGURATION UPDATE DATA FLOW                            │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│    Kubernetes          File System          File Watcher       Event Manager   │
│                                                                                 │
│ ┌─────────────┐     ┌─────────────────┐   ┌───────────────┐   ┌─────────────────┐ │
│ │ ConfigMap   │────▶│ /var/run/       │──▶│ fsnotify      │──▶│ Config Update   │ │
│ │ Update      │     │ ptp4l.0.config  │   │ Write Event   │   │ Processing      │ │
│ └─────────────┘     └─────────────────┘   └───────────────┘   └─────────────────┘ │
│                                                  │                      │        │
│                                                  │                      ▼        │
│ ┌─────────────┐     ┌─────────────────┐   ┌───────────────┐   ┌─────────────────┐ │
│ │ ConfigMap   │────▶│ File Deleted    │──▶│ fsnotify      │──▶│ Config Delete   │ │
│ │ Delete      │     │ (File Removed)  │   │ Remove Event  │   │ Processing      │ │
│ └─────────────┘     └─────────────────┘   └───────────────┘   └─────────────────┘ │
│                                                                         │        │
│                                                                         ▼        │
│  Configuration Processing Details:                             ┌─────────────────┐ │
│                                                               │ Interface Role  │ │
│  • Parse config sections [global], [ens1f0], [ens1f1]       │ Determination   │ │
│  • Extract interface parameters (serverOnly, masterOnly)     │ • serverOnly    │ │
│  • Determine roles (MASTER/SLAVE/UNKNOWN)                   │ • masterOnly    │ │
│  • Update internal data structures                          │ • clientOnly    │ │
│  • Generate metrics updates                                 │ • Default: SLAVE │ │
│  • Publish configuration events                             └─────────────────┘ │
│                                                                         │        │
│                                                                         ▼        │
│                                                               ┌─────────────────┐ │
│                                                               │ Metrics &       │ │
│                                                               │ Events Update   │ │
│                                                               │ • Interface Role│ │
│                                                               │ • Thresholds    │ │
│                                                               │ • Process Status│ │
│                                                               │ • Cleanup       │ │
│                                                               └─────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 4. Data Flow Diagram - PTP State Processing

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           PTP STATE PROCESSING DATA FLOW                        │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  PTP Processes        Socket Communication    Log Parsing       State Machine   │
│                                                                                 │
│ ┌─────────────┐     ┌─────────────────────┐ ┌───────────────┐ ┌─────────────────┐ │
│ │ ptp4l       │────▶│ /cloud-native/      │▶│ ParsePTP4l()  │▶│ State Detection │ │
│ │ phc2sys     │     │ events.sock         │ │ • Clock Class │ │ • LOCKED        │ │
│ │ ts2phc      │     │                     │ │ • Port State  │ │ • FREERUN       │ │
│ │ gnss        │     │ Unix Socket         │ │ • Sync State  │ │ • HOLDOVER      │ │
│ │ synce4l     │     │ Stream              │ │ • Offset      │ │                 │ │
│ └─────────────┘     └─────────────────────┘ └───────────────┘ └─────────────────┘ │
│                                                     │                   │        │
│                                                     ▼                   ▼        │
│  Log Examples:                             ┌─────────────────┐ ┌─────────────────┐ │
│  • "port 1 (ens1f0): LOCKED"              │ Offset          │ │ State Transition│ │
│  • "offset +45ns"                         │ Validation      │ │ Logic           │ │
│  • "HOLDOVER state detected"              │ • Range Check   │ │                 │ │
│  • "clock class change 6"                 │ • Threshold     │ │ LOCKED ◄─────► │ │
│                                           │   Comparison    │ │         ▲      │ │
│                                           └─────────────────┘ │         │      │ │
│                                                     │         │    HOLDOVER    │ │
│                                                     ▼         │         │      │ │
│                                           ┌─────────────────┐ │         ▼      │ │
│                                           │ Event & Metrics │ │      FREERUN   │ │
│                                           │ Generation      │ │                 │ │
│                                           │ • CloudEvents   │ └─────────────────┘ │
│                                           │ • Prometheus    │                     │ │
│                                           │ • State Storage │                     │ │
│                                           └─────────────────┘                     │ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 5. Holdover State Management Flow

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         HOLDOVER STATE MANAGEMENT FLOW                          │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│    Normal Operation      Sync Loss           Holdover Management    Recovery    │
│                                                                                 │
│ ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐ ┌─────────────────┐ │
│ │ LOCKED State    │──▶│ Sync Reference  │──▶│ HOLDOVER Entry  │ │ Sync Restored   │ │
│ │                 │   │ Lost            │   │                 │ │                 │ │
│ │ • Offset: +15ns │   │ • Network Issue │   │ • Role: FAULTY  │ │ • Offset: +45ns │ │
│ │ • Stable Sync   │   │ • Cable Disc.   │   │ • Event Pub.    │ │ • Within Range  │ │
│ │ • Good Quality  │   │ • Switch Reboot │   │ • Start Timeout │ │ • Validation OK │ │
│ └─────────────────┘   └─────────────────┘   └─────────────────┘ └─────────────────┘ │
│          │                     │                      │                 │        │
│          │                     │                      ▼                 │        │
│          │                     │            ┌─────────────────┐         │        │
│          │                     │            │ Timeout         │         │        │
│          │                     │            │ Goroutine       │         │        │
│          │                     │            │                 │         │        │
│          │                     │            │ select {        │         │        │
│          │                     │            │  case <-timer:  │         │        │
│          │                     │            │   → FREERUN     │         │        │
│          │                     │            │  case <-close:  │         │        │
│          │                     │            │   → Cancel      │◄────────┘        │
│          │                     │            │ }               │                   │
│          │                     │            └─────────────────┘                   │
│          │                     │                      │                           │
│          │                     │                      ▼                           │
│          │                     │            ┌─────────────────┐                   │
│          │                     │            │ FREERUN State   │                   │
│          │                     │            │ • Timeout End   │                   │
│          │                     │            │ • No Sync Ref   │                   │
│          │                     │            │ • Event Pub.    │                   │
│          │                     │            │ • Free Running  │                   │
│          │                     │            └─────────────────┘                   │
│          │                     │                                                  │
│          └─────────────────────┼──────────────────────────────────────────────────┘
│                                │                                                  │
│ ┌─────────────────────────────────────────────────────────────────────────────┐ │
│ │                           RECOVERY PATH                                     │ │
│ │                                                                             │ │
│ │  From HOLDOVER or FREERUN → Offset Validation → State Transition → LOCKED  │ │
│ │                                                                             │ │
│ │  Conditions:                                                                │ │
│ │  • Offset within [MinThreshold, MaxThreshold]                              │ │
│ │  • Sync reference available                                                │ │
│ │  • Quality metrics acceptable                                              │ │
│ └─────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 6. Metrics and Events Integration

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                      METRICS AND EVENTS INTEGRATION                             │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  State Changes           Metrics System              Events System             │
│                                                                                 │
│ ┌─────────────────┐    ┌─────────────────────────┐  ┌─────────────────────────┐ │
│ │ LOCKED          │───▶│ openshift_ptp_clock_    │─▶│ PtpStateChange          │ │
│ │ • Interface     │    │ state = 1               │  │ • Type: LOCKED          │ │
│ │ • Process       │    │                         │  │ • Offset: +45ns         │ │
│ │ • Offset        │    │ openshift_ptp_offset_   │  │ • Interface: ens1f0     │ │
│ └─────────────────┘    │ ns = 45                 │  │ • Process: ptp4l        │ │
│                        └─────────────────────────┘  └─────────────────────────┘ │
│ ┌─────────────────┐    ┌─────────────────────────┐  ┌─────────────────────────┐ │
│ │ HOLDOVER        │───▶│ openshift_ptp_clock_    │─▶│ PtpStateChange          │ │
│ │ • Sync Lost     │    │ state = 3               │  │ • Type: HOLDOVER        │ │
│ │ • Maintain      │    │                         │  │ • LastOffset: +12ns     │ │
│ │ • Timeout       │    │ openshift_ptp_process_  │  │ • Interface: ens1f0     │ │
│ └─────────────────┘    │ status = 1              │  │ • Process: ptp4l        │ │
│                        └─────────────────────────┘  └─────────────────────────┘ │
│ ┌─────────────────┐    ┌─────────────────────────┐  ┌─────────────────────────┐ │
│ │ FREERUN         │───▶│ openshift_ptp_clock_    │─▶│ PtpStateChange          │ │
│ │ • No Sync       │    │ state = 2               │  │ • Type: FREERUN         │ │
│ │ • Independent   │    │                         │  │ • Offset: stale         │ │
│ │ • Drift         │    │ openshift_ptp_interface_│  │ • Interface: ens1f0     │ │
│ └─────────────────┘    │ role = SLAVE/MASTER     │  │ • Process: ptp4l        │ │
│                        └─────────────────────────┘  └─────────────────────────┘ │
│                                                                                 │
│ ┌─────────────────────────────────────────────────────────────────────────────┐ │
│ │                       ADDITIONAL METRICS                                   │ │
│ │                                                                             │ │
│ │ • openshift_ptp_max_offset_ns: Peak offset measurement                     │ │
│ │ • openshift_ptp_frequency_adjustment_ns: Clock frequency correction        │ │
│ │ • openshift_ptp_delay_ns: Network path delay                              │ │
│ │ • openshift_ptp_clock_class: Master clock quality (6-248)                 │ │
│ │ • openshift_ptp_process_restart_count: Process failure tracking           │ │
│ │ • openshift_ptp_ha_profile_status: High availability status               │ │
│ │ • openshift_ptp_nmea_status: GNSS receiver status                         │ │
│ │                                                                             │ │
│ │ Threshold Metrics:                                                          │ │
│ │ • HoldOverTimeout, MaxOffsetThreshold, MinOffsetThreshold                  │ │
│ └─────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 7. Complete System Integration Flow

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        COMPLETE SYSTEM INTEGRATION FLOW                         │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│ ┌─────────────────────────────────────────────────────────────────────────────┐ │
│ │                              INPUT SOURCES                                  │ │
│ │                                                                             │ │
│ │  Kubernetes ConfigMaps  ──┐    PTP Process Logs ──┐                        │ │
│ │  • PTP Configuration      │    • ptp4l messages    │                        │ │
│ │  • Interface Settings     │    • phc2sys status    │                        │ │
│ │  • Profile Parameters     │    • gnss updates      │                        │ │
│ │                           │    • synce4l events    │                        │ │
│ └─────────────────────────────────────────────────────────────────────────────┘ │
│                           │                        │                           │
│                           ▼                        ▼                           │
│ ┌─────────────────────────────────────────────────────────────────────────────┐ │
│ │                           PROCESSING LAYER                                  │ │
│ │                                                                             │ │
│ │  ┌─────────────────┐              ┌─────────────────────────────────────────┐ │ │
│ │  │ File Watcher    │              │ Socket Listener & Log Parser           │ │ │
│ │  │ • fsnotify      │              │ • Unix socket: /cloud-native/events    │ │ │
│ │  │ • Config Parse  │              │ • String-based parsing                 │ │ │
│ │  │ • Role Detect   │              │ • State extraction                     │ │ │
│ │  │ • Validation    │              │ • Offset parsing                       │ │ │
│ │  └─────────────────┘              └─────────────────────────────────────────┘ │ │
│ │           │                                         │                        │ │
│ │           ▼                                         ▼                        │ │
│ │  ┌─────────────────────────────────────────────────────────────────────────┐ │ │
│ │  │                      EVENT MANAGER                                      │ │ │
│ │  │                                                                         │ │ │
│ │  │  • Configuration Storage    • PTP Statistics Management                │ │ │
│ │  │  • Interface Tracking       • State Machine Logic                     │ │ │
│ │  │  • Profile Management       • Threshold Validation                    │ │ │
│ │  │  • Event Coordination       • Resource Lifecycle                      │ │ │
│ │  └─────────────────────────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────────────────────────┘ │
│                                          │                                     │
│                                          ▼                                     │
│ ┌─────────────────────────────────────────────────────────────────────────────┐ │
│ │                             OUTPUT LAYER                                    │ │
│ │                                                                             │ │
│ │  ┌─────────────────────┐              ┌───────────────────────────────────┐ │ │
│ │  │ Prometheus Metrics  │              │ CloudEvents Publishing            │ │ │
│ │  │ • 11 Core Metrics   │              │ • PtpStateChange                  │ │ │
│ │  │ • Interface Roles   │              │ • OsClockSyncStateChange          │ │ │
│ │  │ • Sync States       │              │ • GnssStateChange                 │ │ │
│ │  │ • Process Status    │              │ • SynceStateChange                │ │ │
│ │  │ • Offset Values     │              │ • PtpClockClassChange             │ │ │
│ │  │ • Thresholds        │              │ • O-RAN Compliant Format          │ │ │
│ │  └─────────────────────┘              └───────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────────────────────────┘ │
│                    │                                    │                     │
│                    ▼                                    ▼                     │
│ ┌─────────────────────────────────────────────────────────────────────────────┐ │
│ │                            CONSUMERS                                        │ │
│ │                                                                             │ │
│ │  Monitoring Systems          Event Subscribers           Applications       │ │
│ │  • Prometheus               • CNF Applications          • 5G RAN           │ │
│ │  • Grafana                  • Telco Workloads          • Industrial IoT    │ │
│ │  • AlertManager             • Time-sensitive Apps       • Edge Computing   │ │
│ └─────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 8. Error Handling and Recovery Flows

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                      ERROR HANDLING AND RECOVERY FLOWS                          │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  Configuration Errors      File System Errors      Network/Sync Errors         │
│                                                                                 │
│ ┌─────────────────┐       ┌─────────────────┐     ┌─────────────────────────────┐ │
│ │ Invalid Config  │       │ File Watcher    │     │ PTP Sync Loss               │ │
│ │ • Bad Profile   │──────▶│ Failures        │────▶│ • Network Issues            │ │
│ │ • Missing Param │       │ • fsnotify Error│     │ • Master Clock Failure      │ │
│ │ • Invalid Role  │       │ • Permission    │     │ • Interface Down            │ │
│ └─────────────────┘       │ • Path Security │     └─────────────────────────────┘ │
│          │                └─────────────────┘                      │            │
│          │                         │                               │            │
│          ▼                         ▼                               ▼            │
│ ┌─────────────────┐       ┌─────────────────┐     ┌─────────────────────────────┐ │
│ │ Fallback Logic  │       │ Error Recovery  │     │ State Machine Handling      │ │
│ │ • Default Values│       │ • Retry Logic   │     │ • HOLDOVER → Timeout        │ │
│ │ • Safe Configs  │       │ • Error Logging │     │ • Automatic FREERUN         │ │
│ │ • Validation    │       │ • Graceful Fail │     │ • Recovery Monitoring       │ │
│ └─────────────────┘       └─────────────────┘     └─────────────────────────────┘ │
│          │                         │                               │            │
│          └─────────────────────────┼───────────────────────────────┘            │
│                                    │                                            │
│                                    ▼                                            │
│                          ┌─────────────────┐                                    │
│                          │ System Health   │                                    │
│                          │ • Process Status│                                    │
│                          │ • Restart Count │                                    │
│                          │ • Error Metrics │                                    │
│                          │ • Event Logging │                                    │
│                          └─────────────────┘                                    │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## Key Design Principles

### 1. **Event-Driven Architecture**
- All components communicate through events and channels
- Asynchronous processing prevents blocking
- Real-time responsiveness to configuration and state changes

### 2. **Separation of Concerns**
- File watching separate from processing
- State management isolated from event generation
- Metrics collection independent of business logic

### 3. **Robust Error Handling**
- Graceful degradation during failures
- Comprehensive logging and monitoring
- Automatic recovery mechanisms

### 4. **Performance Optimization**
- Buffered channels prevent blocking
- Selective updates avoid unnecessary processing
- Efficient parsing and validation

### 5. **Security and Validation**
- Path validation for file access
- Configuration parameter validation
- Safe defaults for missing parameters

This architecture provides a comprehensive, scalable, and maintainable solution for PTP event processing in cloud-native environments.