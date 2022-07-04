# Proposal

This proposal is to provide abstractions for OSM Proxy Control Plane component, for it to break hard-coded dependencies on current envoy-based implementation, move current envoy-based implementation as a reference implementation, and pave the way for future integration of 3rd party sidecar proxy services.

## Background

OSM [Sidecar Proxy Control Plane](https://release-v1-1.docs.openservicemesh.io/docs/overview/osm_components/#1-proxy-control-plane) is one of the core components and plays a key part in operating the service mesh. This component implements **the interfaces required by specific sidecar proxy** and provides **continuous configuration updates to sidecar proxies**. OSM current implementation of this key component is solely based on [Envoy’s go-control-plane xDS v3 API](https://github.com/envoyproxy/go-control-plane), thus having a **strong dependency** or **tight-coupling** on Envody (vendor-specific protocol and/or sidecar).

And this is the key focus of this proposal is to provide:

* Provide an abstraction (**Sidecar Driver** _Interface_)
* Re-factor existing implementation to implement the abstraction and break the coupling.
* Open doors to 3rd parties for easy integration of sidecar


### Architecture Diagram
![Architecture Diagram](https://user-images.githubusercontent.com/95846930/175471277-30c65994-af30-4eef-ab15-f9ac1f9ace64.png)

The Proxy Control plane component will be responsible for the life cycle management of sidecar drivers and communicating with drivers using the **Sidecar Driver** interface.

Vendors wishing to extend or provide a sidecar will implement the abstraction and provide configuration updates to their respective sidecar implementations in format/manners which suit their sidecar-specific needs.

### Sidecar Driver Lifecycle and Proxy Control Plane Interaction

![Sidecar Driver Lifecycle](https://user-images.githubusercontent.com/95846930/175821540-9b7326ac-41e4-4f8e-b23d-bc6b0a5bb7c8.png)

## Sidecar Driver Interface

A Sidecar Driver needs to implement the **Driver** interface to integrate with the OSM _Injector_ and _Controller_.

```go
// Driver is an interface that must be implemented by a sidecar driver.
// Patch method is invoked by osm-injector and Start method is invoked by osm-controller
type Driver interface {
	Patch(ctx context.Context) error
	Start(ctx context.Context) (health.Probes, error)
}
```

**Start** returns Sidecar driver `HealthProbes`

```go
// HealthProbes is to serve as an indication how to probe the sidecar driver's health status
type HealthProbes struct {
	liveness, readiness, startup *HealthProbe
}

// HealthProbe is an API endpoint to indicate the current status of the sidecar driver.
type HealthProbe struct {
	path      string
	port      int32
	http      bool
	timeout   time.Duration
	tcpSocket bool
}
```

### Patch

When a Pod gets deployed, OSM _Injector_ registered webhook will inject configurations for this Pod, such as creating certificates for Sidecar and setting Labels, Annotations, Metrics, etc. Webhook will invoke the **Patch** method, which needs to implement:

- [ ] 1. Inject the container and configure network rules for Sidecar, such as forwarding network traffic etc.

- [ ] 2. Inject the Sidecar container, configure volumes to be attached to Sidecar configuration files, and perform health checks

The information needed for this method is encapsulated in the **InjectorContext** struct:

```go
type InjectorContext struct {
	context.Context

	Pod                          *corev1.Pod
	MeshName                     string
	OsmNamespace                 string
	PodNamespace                 string
	PodOS                        string
	ProxyCommonName              certificate.CommonName
	ProxyUUID                    uuid.UUID
	Configurator                 configurator.Configurator
	KubeClient                   kubernetes.Interface
	BootstrapCertificate         *certificate.Certificate
	ContainerPullPolicy          corev1.PullPolicy
	InboundPortExclusionList     []int
	OutboundPortExclusionList    []int
	OutboundIPRangeInclusionList []string
	OutboundIPRangeExclusionList []string
	OriginalHealthProbes         HealthProbes

	DryRun bool
}
```

### Start

OSM Controller on start will invoke **Start** method, which need to implement:

- [ ] 1. A Sidecar proxy controls plane services and encapsulates SMI traffic policies into vendor's sidecard specific format

- [ ] 2. Return `HealthProbes` instance

The information needed for this method is encapsulated in the **ControllerContext** struct:

```go
type ControllerContext struct {
	context.Context

	ProxyServerPort  uint32
	ProxyServiceCert *certificate.Certificate
	OsmNamespace     string
	KubeConfig       *rest.Config
	Configurator     configurator.Configurator
	MeshCatalog      catalog.MeshCataloger
	CertManager      certificate.Manager
	MsgBroker        *messaging.Broker
	DebugHandlers    map[string]http.Handler
	CancelFunc       func()
	Stop             chan struct {
	}
}
```

### Context

When the **Patch** and **Start** methods are invoked, **context.WithCancel** encapsulates **InjectorContext** and **ControllerContext** as **context.context**:

```go
background := driver.InjectorContext{
...
}
ctx, cancel := context.WithCancel(&background)
defer cancel()
```

```go
background := driver.ControllerContext{
...
}
ctx, cancel := context.WithCancel(&background)
defer cancel()
background.CancelFunc = cancel
```

在sidecar驱动的实现中，通过**InjectorCtxKey**和**ControllerCtxKey**获取：

Sidecar driver implementation can access `InjectorCtxKey` and `ControllerCtxKey` via:

```go
parentCtx := ctx.Value(&driver.InjectorCtxKey)
if parentCtx == nil {
	return nil, errors.New("missing Injector Context")
}
injCtx := parentCtx.(*driver.InjectorContext)
```

```go
parentCtx := ctx.Value(&driver.ControllerCtxKey)
if parentCtx == nil {
	return nil, errors.New("missing Controller Context")
}
ctrlCtx := parentCtx.(*driver.ControllerContext)
```

### Reference implementation

[pkg/sidecar/driver/types.go](https://github.com/flomesh-io/osm-edge/blob/main/pkg/sidecar/driver/types.go)

## Sidecar Driver Adaptor**

### Variables declaration

- The map object **drivers** acts as an object container for sidecar drivers
- Read/write lock **driversMutex** to ensure thread-safe operation on `drivers` object
- **engineDriver** Keep information of currently in use Sidecar driver

```go
var (
	driversMutex sync.RWMutex
	drivers      = make(map[string]driver.Driver)
	engineDriver driver.Driver
)
```

### Sidecar Driver Registration

**Register** method is used to register implemented driver.

**Note:** Multiple invocations of `Register` method will panic, so its responsibility of Driver implementors to ensure driver is registered only once.

```go
// Register makes a sidecar driver available by the provided name.
// If Register is called twice with the same name or if driver is nil,
// it panics.
func Register(name string, driver driver.Driver) {
	driversMutex.Lock()
	defer driversMutex.Unlock()
	if driver == nil {
		panic("sidecar: Register driver is nil")
	}
	if _, dup := drivers[name]; dup {
		panic("sidecar: Register called twice for driver " + name)
	}
	drivers[name] = driver
}
```

### Sidecar Driver Adaptor

#### Patch

```go
// Patch is an adapter method for InjectorDriver.Patch
func Patch(ctx context.Context) error {
	driversMutex.RLock()
	defer driversMutex.RUnlock()
	if engineDriver == nil {
		return errors.New("sidecar: unknown driver (forgot to init?)")
	}
	return engineDriver.Patch(ctx)
}
```

#### Start

```go
// Start is an adapter method for ControllerDriver.Start
func Start(ctx context.Context) (health.Probes, error) {
	driversMutex.RLock()
	defer driversMutex.RUnlock()
	if engineDriver == nil {
		return nil, errors.New("sidecar: unknown driver (forgot to init?)")
	}
	return engineDriver.Start(ctx)
}
```

### sidecar Driver Initialization

```go
// InitDriver is to serve as an indication of the using sidecar driver
func InitDriver(driverName string) error {
	driversMutex.Lock()
	defer driversMutex.Unlock()
	registeredDriver, ok := drivers[driverName]
	if !ok {
		return fmt.Errorf("sidecar: unknown driver %q (forgotten import?)", driverName)
	}
	engineDriver = registeredDriver
	return nil
}
```

### Reference Implementation

[pkg/sidecar/adapter.go](https://github.com/flomesh-io/osm-edge/blob/main/pkg/sidecar/adapter.go)

## Sidecar Driver Implementations

### [Envoy Driver](https://github.com/flomesh-io/osm-edge/tree/main/pkg/sidecar/providers/envoy/driver)

### [Pipy Driver](https://github.com/flomesh-io/osm-edge/tree/main/pkg/sidecar/providers/pipy/driver)

### `Driver` Integration with `DebugServer`

In the **Start** method of the driver, you can use **ControllerContext**.**DebugHandlers** to enrich **DebugServer** debugging

```go
// EnvoySidecarDriver is the envoy sidecar driver
type EnvoySidecarDriver struct {
	ctx *driver.ControllerContext
}

// Start is the implement for ControllerDriver.Start
func (sd EnvoySidecarDriver) Start(ctx context.Context) (health.Probes, error) {
	parentCtx := ctx.Value(&driver.ControllerCtxKey)
	if parentCtx == nil {
		return nil, errors.New("missing Controller Context")
	}
	ctrlCtx := parentCtx.(*driver.ControllerContext)
	...

	ctrlCtx.DebugHandlers["/debug/proxy"] = sd.getProxies(proxyRegistry)
	ctrlCtx.DebugHandlers["/debug/xds"] = sd.getXDSHandler(xdsServer)

	...
}
```

## Using Sidecar Driver

### Register

```go
import (
	...
	_ "github.com/openservicemesh/osm/pkg/sidecar/providers/envoy/driver"
	_ "github.com/openservicemesh/osm/pkg/sidecar/providers/pipy/driver"
	...
)
```

Driver implementation should use `init` method for registration purposes.

```go
const (
	driverName = `pipy`
)

func init() {
	sidecar.Register(driverName, new(PipySidecarDriver))
}
```

### Installation

Install respective sidecar driver registered under **sidecarClass** of `MeshConfig`

```go
cfg := configurator.NewConfigurator(...)
err = sidecar.InstallDriver(cfg.GetSidecarClass())
if err != nil {
    events.GenericEventRecorder().FatalEvent(err, events.InitializationError, "Error creating sidecar driver")
}
```

### Patch

```go
func (wh *mutatingWebhook) createPatch(pod *corev1.Pod, req *admissionv1.AdmissionRequest, proxyUUID uuid.UUID) ([]byte, error) {
	...

	background := driver.InjectorContext{
		Pod:                          pod,
		MeshName:                     wh.meshName,
		OsmNamespace:                 wh.osmNamespace,
		PodNamespace:                 namespace,
		PodOS:                        podOS,
		ProxyCommonName:              cn,
		ProxyUUID:                    proxyUUID,
		Configurator:                 wh.configurator,
		KubeClient:                   wh.kubeClient,
		BootstrapCertificate:         bootstrapCertificate,
		ContainerPullPolicy:          wh.osmContainerPullPolicy,
		InboundPortExclusionList:     inboundPortExclusionList,
		OutboundPortExclusionList:    outboundPortExclusionList,
		OutboundIPRangeInclusionList: outboundIPRangeInclusionList,
		OutboundIPRangeExclusionList: outboundIPRangeExclusionList,
		OriginalHealthProbes:         originalHealthProbes,
		DryRun:                       req.DryRun != nil && *req.DryRun,
	}
	ctx, cancel := context.WithCancel(&background)
	defer cancel()

	if err = sidecar.Patch(ctx); err != nil {
		return nil, err
	}

	return json.Marshal(makePatches(req, pod))
}
```

### Start

```go
func main() {
	...

	background := driver.ControllerContext{
		ProxyServerPort:  cfg.GetProxyServerPort(),
		ProxyServiceCert: proxyServiceCert,
		OsmNamespace:     osmNamespace,
		KubeConfig:       kubeConfig,
		Configurator:     cfg,
		MeshCatalog:      meshCatalog,
		CertManager:      certManager,
		MsgBroker:        msgBroker,
		DebugHandlers:    make(map[string]http.Handler),
		Stop:             stop,
	}
	ctx, cancel := context.WithCancel(&background)
	defer cancel()
	background.CancelFunc = cancel

	// Create and start the sidecar proxy service
	healthProbes, err := sidecar.Start(ctx)
	if err != nil {
		events.GenericEventRecorder().FatalEvent(err, events.InitializationError, "Error initializing proxy control server")
	}

	...
	// Health/Liveness probes
	funcProbes := []health.Probes{healthProbes, smi.HealthChecker{DiscoveryClient: clientset.Discovery()}}
	...

	// Create DebugServer and start its config event listener.
	// Listener takes care to start and stop the debug server as appropriate
	debugConfig := debugger.NewDebugConfig(certDebugger, meshCatalog, kubeConfig, kubeClient, cfg, k8sClient, msgBroker)
	go debugConfig.StartDebugServerConfigListener(background.DebugHandlers, stop)

	...
}
```

### Reference Implementation

[pkg/injector/patch.go](https://github.com/flomesh-io/osm-edge/blob/main/pkg/injector/patch.go)

[cmd/osm-injector/osm-injector.go](https://github.com/flomesh-io/osm-edge/blob/main/cmd/osm-injector/osm-injector.go)

[cmd/osm-controller/osm-controller.go](https://github.com/flomesh-io/osm-edge/blob/main/cmd/osm-controller/osm-controller.go)

## Changes to OSM API

Addition of **SidecarClass** and **SidecarDriverSpec** in `SidecarSpec`.

**SidecarClass** Specifies the default sidecar driver

```go
// SidecarDriverSpec is the type to represent OSM's sidecar driver define.
type SidecarDriverSpec struct {
	...

	// SidecarClass defines the class used for the proxy sidecar.
	SidecarClass string `json:"sidecarClass,omitempty"`

	// SidecarImage defines the container image used for the proxy sidecar.
	SidecarImage string `json:"sidecarImage,omitempty"`

	// SidecarWindowsImage defines the windows container image used for the proxy sidecar.
	SidecarWindowsImage string `json:"SidecarImageWindowsImage,omitempty"`

	// InitContainerImage defines the container image used for the init container injected to meshed pods.
	InitContainerImage string `json:"initContainerImage,omitempty"`

	// SidecarDrivers defines the sidecar supported.
	SidecarDrivers []SidecarDriverSpec `json:"sidecarDrivers,omitempty"`

	...
}

type SidecarDriverSpec struct {
	// SidecarName defines the name of the sidecar driver.
	SidecarName string `json:"sidecarName,omitempty"`

	// SidecarImage defines the container image used for the proxy sidecar.
	SidecarImage string `json:"sidecarImage,omitempty"`

	// SidecarWindowsImage defines the windows container image used for the proxy sidecar.
	SidecarWindowsImage string `json:"SidecarImageWindowsImage,omitempty"`

	// InitContainerImage defines the container image used for the init container injected to meshed pods.
	InitContainerImage string `json:"initContainerImage,omitempty"`

	// ProxyServerPort is the port on which the Discovery Service listens for new connections from Sidecars
	ProxyServerPort uint32 `json:"proxyServerPort"`

	// SidecarDisabledMTLS defines whether mTLS is disabled.
	SidecarDisabledMTLS bool `json:"sidecarDisabledMTLS"`
}
```

### Reference Implementation

[pkg/apis/config/v1alpha1/mesh_config.go](https://github.com/flomesh-io/osm-edge/blob/main/pkg/apis/config/v1alpha1/mesh_config.go)

[pkg/apis/config/v1alpha2/mesh_config.go](https://github.com/flomesh-io/osm-edge/blob/main/pkg/apis/config/v1alpha2/mesh_config.go)

## Changes to Helm Charts

### values.yaml

```yaml
osm:
  ...
  # -- The class of the OSM Sidecar Driver
  sidecarClass: pipy
  # -- Sidecar image for Linux workloads
  sidecarImage: flomesh/pipy-nightly:latest
  # -- Sidecar drivers supported by osm
  sidecarDrivers:
    - sidecarName: pipy
      # -- Sidecar image for Linux workloads
      sidecarImage: flomesh/pipy-nightly:latest
      # -- Remote destination port on which the Discovery Service listens for new connections from Sidecars.
      proxyServerPort: 6060
    - sidecarName: envoy
      # -- Sidecar image for Linux workloads
      sidecarImage: envoyproxy/envoy:v1.19.3
      # -- Sidecar image for Windows workloads
      sidecarWindowsImage: envoyproxy/envoy-windows:latest
      # -- Remote destination port on which the Discovery Service listens for new connections from Sidecars.
      proxyServerPort: 15128
   ...
```

* Configurations settings of `sidecarImage` , `sidecarWindowsImage` under `osm` takes precedence over values defined under `osm.sidecarDrivers` with same keys.
* Only if these settigns are missing under `osm` then values under `osm.sidecarDrivers` will be choosen.

Reference implementation as below:

```go
// GetSidecarImage returns the sidecar image
func (c *client) GetSidecarImage() string {
	image := c.getMeshConfig().Spec.Sidecar.SidecarImage
	if len(image) == 0 {
		sidecarClass := c.getMeshConfig().Spec.Sidecar.SidecarClass
		sidecarDrivers := c.getMeshConfig().Spec.Sidecar.SidecarDrivers
		for _, sidecarDriver := range sidecarDrivers {
			if strings.EqualFold(strings.ToLower(sidecarClass), strings.ToLower(sidecarDriver.SidecarName)) {
				image = sidecarDriver.SidecarImage
				break
			}
		}
	}
	if len(image) == 0 {
		image = os.Getenv("OSM_DEFAULT_SIDECAR_IMAGE")
	}
	return image
}
```

### preset-mesh-config.yaml

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: preset-mesh-config
  namespace: {{ include "osm.namespace" . }}
data:
  preset-mesh-config.json: |
    {
      "sidecar": {
        "enablePrivilegedInitContainer": {{.Values.osm.enablePrivilegedInitContainer | mustToJson}},
        "logLevel": {{.Values.osm.sidecarLogLevel | mustToJson}},
        "maxDataPlaneConnections": {{.Values.osm.maxDataPlaneConnections | mustToJson}},
        "configResyncInterval": {{.Values.osm.configResyncInterval | mustToJson}},
        "sidecarClass": {{.Values.osm.sidecarClass | mustToJson }},
        "sidecarDrivers": {{.Values.osm.sidecarDrivers | mustToJson }}
      },
      ...
    }
```