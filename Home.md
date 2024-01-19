Welcome to the scylla-operator wiki!

pkg\client\scylla\informers\externalversions\scylla\v1alpha1\scyllaoperatorconfig.go

NewScyllaOperatorConfigInformer



# Controller
\pkg\controller\scyllaoperatorconfig\controller.go
func NewController(
	kubeClient kubernetes.Interface,
	scyllaClient scyllav1alpha1client.ScyllaV1alpha1Interface,
	scyllaOperatorConfigInformer scyllav1alpha1informers.ScyllaOperatorConfigInformer,
) (*Controller, error) {


# Operator 
pkg\cmd\operator\operator.go
run()

# sidecar
pkg/sidecar/probes.go

## Statistics
nodetool proxyhistograms

func NewScyllaClientForLocalhost() (*scyllaclient.Client, error) {