# Cloud Event Proxy - Core Framework Analysis

## Overview
The cloud-event-proxy is a Go-based application designed for delivering infrastructure events to Cloud-Native Network Functions (CNFs), with a particular focus on telecommunications and 5G infrastructure.

## Architecture Components

### Main Entry Point
- **File**: `cmd/main.go`
- **Purpose**: Application initialization and main event loop
- **Key Functions**:
  - Command-line flag parsing
  - Metrics registration
  - Environment variable parsing
  - Transport host configuration
  - Event channel setup
  - Plugin loading

### Core Configuration Structure
```go
type SCConfiguration struct {
    EventInCh      chan *channel.DataChan
    EventOutCh     chan *channel.DataChan
    StatusCh       chan *channel.StatusChan
    CloseCh        chan struct{}
    APIPort        int
    APIPath        string
    PubSubAPI      *v1pubsub.API
    SubscriberAPI  *subscriberApi.API
    StorePath      string
    TransportHost  *TransportHost
    StorageType    storageClient.StorageTypeType
    K8sClient      *storageClient.Client
    RestAPI        *restapi.Server
}
```

## Package Structure

### pkg/common/
- **Purpose**: Shared utilities and configuration
- **Key Files**:
  - `common.go`: Common utilities and helper functions
  - Environment variable parsing
  - Event creation helpers
  - Health check utilities

### pkg/restclient/
- **File**: `client.go`
- **Purpose**: REST API client implementation
- **Features**:
  - Event publishing
  - Subscription management
  - Health check mechanisms
  - API versioning (v2)

### pkg/storage/
- **Purpose**: Data storage mechanisms
- **Implementation**: Kubernetes ConfigMap storage
- **Fallback**: Empty directory storage

### pkg/localmetrics/
- **Purpose**: Metrics collection and tracking
- **Integration**: Prometheus metrics

## Event Handling

### Channel-Based Processing
- **EventInCh**: Incoming events
- **EventOutCh**: Processed events
- **StatusCh**: Status tracking channels

### Processing Methods
- `ProcessOutChannel()`: Event distribution and acknowledgment
- `ProcessInChannel()`: Fallback processing when transport disabled

## Plugin System

### Plugin Loading
- **File**: `pkg/plugins/handler.go`
- **Method**: Dynamic plugin loading using Go's `plugin` package
- **Supported Plugins**: PTP and Mock plugins

### Plugin Interface
```go
func Start(
    wg *sync.WaitGroup,
    scConfig *common.SCConfiguration,
    fn func(e interface{}) error
) error
```

## Design Patterns

### Event-Driven Architecture
- Channel-based communication between components
- Asynchronous event processing
- Plugin-based extensibility

### Configuration Management
- Command-line flags
- Environment variables
- Flexible configuration struct
- Dynamic transport host configuration

## Technology Stack
- **Language**: Go
- **Event Framework**: CloudEvents SDK
- **Storage**: Kubernetes ConfigMap
- **Metrics**: Prometheus
- **Logging**: Logrus

## Key Features
- Dynamic plugin loading
- Flexible event routing
- Kubernetes-native design
- Comprehensive metrics tracking
- REST API for event management