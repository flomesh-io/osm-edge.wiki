

## **Sidecar驱动接口**

 一个sidecar驱动需要实现**Driver**接口，以便同OSM的Injector和Controller集成。

```
type Driver interface {
	Patch(ctx context.Context, pod *corev1.Pod) ([]*corev1.Secret, error)
	Start(ctx context.Context, port int, cert *certificate.Certificate) (ProxyServer, error)
}
```

### Patch

当一个POD被部署时，OSM Injector启动时注册的webhook将为这个POD做注入配置，例如为sidecar创建证书，设置Labels、Annotations、Metrics等；然后webhook调用**Patch**方法, 这个方法需实现：

- [ ] 1.注入初始化容器，为sidecar配置网络相关规则，例如网络流量的转发

- [ ] 2.注入sidecar容器，配置sidecar配置文件的挂载卷，健康检查等

这个方法所需要的信息被封装到**InjectorContext**上下文中:

```
type InjectorContext struct {
	context.Context

	MeshName                     string
	OsmNamespace                 string
	PodNamespace                 string
	PodOS                        string
	ProxyCommonName              certificate.CommonName
	ProxyUUID                    uuid.UUID
	Configurator                 configurator.Configurator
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

OSM Controller启动时调用这个**Start**方法，这个方法需实现：

- [ ] 1.一个sidecar proxy控制平面服务，将相关SMI的流量策略封装成sidecar需要的格式

- [ ] 2.方法返回一个**ProxyServer**对象，ProxyServer对象中方法被健康检查及DebugServer调用

这个方法所需要的信息被封装到**ControllerContext**上下文中:

```
type ControllerContext struct {
	context.Context

	OsmNamespace string
	Configurator configurator.Configurator
	MeshCatalog  catalog.MeshCataloger
	CertManager  certificate.Manager
	MsgBroker    *messaging.Broker
	CancelFunc   func()
	Stop         chan struct{}
}
```

#### **ProxyServer**

```
// ProxyServer is the return of Driver.Start, provides methods for Probes and Debugger
type ProxyServer interface {
	health.Probes
	ProxyDebugger
}

// ProxyDebugger is implemented by a sidecar driver to provide handlers for integrating with OSM DebuggerServer
type ProxyDebugger interface {
	GetDebugHandlers() map[string]http.Handler
}

// HealthProbes is to serve as an indication whether the given healthProbe has been rewritten
type HealthProbes struct {
	liveness, readiness, startup *HealthProbe
}

// HealthProbe is an API endpoint to indicate the current status of the server.
type HealthProbe struct {
	path      string
	port      int32
	http      bool
	timeout   time.Duration
	tcpSocket bool
}
```

### Context

调用**Patch**和**Start**方法是，**InjectorContext**和**ControllerContext**会被**context.WithCancel**封装为**context.Context**:

```
background := driver.InjectorContext{
...
}
ctx, cancel := context.WithCancel(&background)
defer cancel()
```

```
background := driver.ControllerContext{
...
}
ctx, cancel := context.WithCancel(&background)
defer cancel()
background.CancelFunc = cancel
```

在sidecar驱动的实现中，则通过**InjectorCtxKey**和**ControllerCtxKey**获取：

```
parentCtx := ctx.Value(&driver.InjectorCtxKey)
if parentCtx == nil {
	return nil, errors.New("missing Injector Context")
}
injCtx := parentCtx.(*driver.InjectorContext)
```

```
parentCtx := ctx.Value(&driver.ControllerCtxKey)
if parentCtx == nil {
	return nil, errors.New("missing Controller Context")
}
ctrlCtx := parentCtx.(*driver.ControllerContext)
```

### 参考实现

[pkg/sidecar/driver/types.go](https://github.com/flomesh-io/osm-edge/blob/main/pkg/sidecar/driver/types.go)

## **sidecar驱动适配**

### 全局变量说明

使用读写锁**driversMutex**，避免相同的sidecar驱动被重复加载；**engineDriver**保持当前正在被使用的sidecar驱动:

```
var (
	driversMutex sync.RWMutex
	drivers      = make(map[string]driver.Driver)
	engineDriver driver.Driver
)
```

### sidecar驱动注册

**Register**方法，完成驱动的注册，禁止相同的驱动多次注册

```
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

### sidecar驱动适配

#### Patch

```
// Patch is an adapter method for driver.Patch
func Patch(ctx context.Context, pod *corev1.Pod) ([]*corev1.Secret, error) {
	driversMutex.RLock()
	defer driversMutex.RUnlock()
	if engineDriver == nil {
		return nil, errors.New("sidecar: unknown driver (forgotten init?)")
	}
	return engineDriver.Patch(ctx, pod)
}
```

#### Start

```
// Start is an adapter method for driver.Start
func Start(ctx context.Context, port int, cert *certificate.Certificate) (driver.ProxyServer, error) {
	driversMutex.RLock()
	defer driversMutex.RUnlock()
	if engineDriver == nil {
		return nil, errors.New("sidecar: unknown driver (forgotten init?)")
	}
	return engineDriver.Start(ctx, port, cert)
}
```

### sidecar驱动启用

```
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

### 参考实现

[pkg/sidecar/adapter.go](https://github.com/flomesh-io/osm-edge/blob/main/pkg/sidecar/adapter.go)

## sidecar驱动实现

### [Envoy](https://github.com/flomesh-io/osm-edge/tree/main/pkg/sidecar/providers/envoy/driver)

### [Pipy](https://github.com/flomesh-io/osm-edge/tree/main/pkg/sidecar/providers/pipy/driver)

## sidecar驱动使用

### import

```
import (
	...
	_ "github.com/openservicemesh/osm/pkg/sidecar/providers/envoy/driver"
	_ "github.com/openservicemesh/osm/pkg/sidecar/providers/pipy/driver"
	...
)
```

引用时，即完成sidecar驱动的自动注册

```
const (
	driverName = `pipy`
)

var (
	driverMutex sync.RWMutex
)

func init() {
	driverMutex.Lock()
	defer driverMutex.Unlock()

	if !sidecar.Exists(driverName) {
		sidecar.Register(driverName, new(PipySidecarDriver))
	}
}
```

### Init

```
cfg := configurator.NewConfigurator(...)
err = sidecar.InitDriver(cfg.GetSidecarClass())
if err != nil {
    events.GenericEventRecorder().FatalEvent(err, events.InitializationError, "Error creating sidecar driver")
}
```

### Patch

```
func (wh *mutatingWebhook) createPatch(pod *corev1.Pod, req *admissionv1.AdmissionRequest, proxyUUID uuid.UUID) ([]byte, error) {
	...

	background := driver.InjectorContext{
		MeshName:                     wh.meshName,
		OsmNamespace:                 wh.osmNamespace,
		PodNamespace:                 namespace,
		PodOS:                        podOS,
		ProxyCommonName:              cn,
		ProxyUUID:                    proxyUUID,
		Configurator:                 wh.configurator,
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

	secrets, err := sidecar.Patch(ctx, pod)
	if err != nil {
		return nil, err
	}

	if len(secrets) > 0 {
		...
	}

	return json.Marshal(makePatches(req, pod))
}
```

### Start

```
func main() {
	...

	background := driver.ControllerContext{
		OsmNamespace: osmNamespace,
		Configurator: cfg,
		MeshCatalog:  meshCatalog,
		CertManager:  certManager,
		MsgBroker:    msgBroker,
		Stop:         stop,
	}
	ctx, cancel := context.WithCancel(&background)
	defer cancel()
	background.CancelFunc = cancel

	// Create and start the sidecar proxy service
	proxyServer, err := sidecar.Start(ctx, constants.ProxyServerPort, proxyServiceCert)
	if err != nil {
		events.GenericEventRecorder().FatalEvent(err, events.InitializationError, "Error initializing proxy control server")
	}

	...
	// Health/Liveness probes
	funcProbes := []health.Probes{proxyServer, smi.HealthChecker{DiscoveryClient: clientset.Discovery()}}
	...

	// Create DebugServer and start its config event listener.
	// Listener takes care to start and stop the debug server as appropriate
	proxyRegistry, ok := proxyServer.(sidecar.ProxyRegistry)
	if !ok {
		log.Warn().Msgf("Warn %s not implemented sidecar.ProxyRegistry interface", reflect.TypeOf(proxyServer).String())
	}
	debugConfig := debugger.NewDebugConfig(certDebugger, proxyServer, meshCatalog, proxyRegistry, kubeConfig, kubeClient, cfg, k8sClient, msgBroker)
	go debugConfig.StartDebugServerConfigListener(stop)

	...
}
```

### ProxyDebugger

**GetDebugHandlers**方法返回的**map[string]http.Handler**，增加**/debug**前缀后被注册

```
// GetHandlers implements DebugConfig interface and returns the rest of URLs and the handling functions.
func (ds DebugConfig) GetHandlers() map[string]http.Handler {
	handlers := map[string]http.Handler{
		"/debug/certs":         ds.getCertHandler(),
		"/debug/proxy":         ds.getProxies(),
		"/debug/policies":      ds.getSMIPoliciesHandler(),
		"/debug/config":        ds.getOSMConfigHandler(),
		"/debug/namespaces":    ds.getMonitoredNamespacesHandler(),
		"/debug/feature-flags": ds.getFeatureFlags(),

		// Pprof handlers
		"/debug/pprof/":        http.HandlerFunc(pprof.Index),
		"/debug/pprof/cmdline": http.HandlerFunc(pprof.Cmdline),
		"/debug/pprof/profile": http.HandlerFunc(pprof.Profile),
		"/debug/pprof/symbol":  http.HandlerFunc(pprof.Symbol),
		"/debug/pprof/trace":   http.HandlerFunc(pprof.Trace),
	}

	if ds.proxyDebugger != nil {
		proxyDebugHandlers := ds.proxyDebugger.GetDebugHandlers()
		if len(proxyDebugHandlers) > 0 {
			for path, handler := range proxyDebugHandlers {
				if len(path) > 0 && handler != nil {
					if strings.HasPrefix(path, "/") {
						handlers["/debug"+path] = handler
					} else {
						handlers["/debug/"+path] = handler
					}
				}
			}
		}
	}

	// provides an index of the available /debug endpoints
	handlers["/debug"] = ds.getDebugIndex(handlers)

	return handlers
}
```

### 参考实现

[pkg/injector/patch.go](https://github.com/flomesh-io/osm-edge/blob/main/pkg/injector/patch.go)

[cmd/osm-injector/osm-injector.go](https://github.com/flomesh-io/osm-edge/blob/main/cmd/osm-injector/osm-injector.go)

[cmd/osm-controller/osm-controller.go](https://github.com/flomesh-io/osm-edge/blob/main/cmd/osm-controller/osm-controller.go)

## OSM API调整

**SidecarSpec**增加**SidecarClass**和**SidecarDriverSpec**；**SidecarClass**指明默认使用的sidecar驱动

```
// SidecarDriverSpec is the type to represent OSM's sidecar driver define.
type SidecarDriverSpec struct {
	...

	// SidecarClass defines the class used for the proxy sidecar.
	SidecarClass string `json:"sidecarClass,omitempty"`

	// SidecarDrivers defines the sidecar supported.
	SidecarDrivers []SidecarDriverSpec `json:"sidecarDrivers,omitempty"`
}
```

### 参考实现

[pkg/apis/config/v1alpha1/mesh_config.go](https://github.com/flomesh-io/osm-edge/blob/main/pkg/apis/config/v1alpha1/mesh_config.go)

[pkg/apis/config/v1alpha2/mesh_config.go](https://github.com/flomesh-io/osm-edge/blob/main/pkg/apis/config/v1alpha2/mesh_config.go)

## Helm Charts调整

### values.yaml

```
  # -- The class of the OSM Sidecar
  sidecarClass: pipy
  sidecarDrivers:
    - sidecarName: pipy
      # -- Sidecar image for Linux workloads
      sidecarImage: flomesh/pipy:latest
      # -- Sidecar image for Windows workloads
      sidecarWindowsImage: flomesh/pipy-windows-nightly:latest
    - sidecarName: envoy
      # -- Sidecar image for Linux workloads
      sidecarImage: envoyproxy/envoy:v1.19.3
      # -- Sidecar image for Windows workloads
      sidecarWindowsImage: envoyproxy/envoy-windows:latest
```

### preset-mesh-config.yaml

```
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