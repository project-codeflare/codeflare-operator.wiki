### CodeFlare Operator Installation

1. Pre-reqs:

1.1 Assumes you have an OpenShift Cluster

1.2 Assumes you have ODH installed in `odh` or `opendatahub` namespace. (Or you're using local integration and not ODH)

1.3 Assumes you've deployed the notebook image in your Open Data Hub namespace. 
For example: 
```
podman login -u kubeadmin -p $(oc whoami -t) $(oc registry info) --tls-verify=false
export ODH_NAMESPACE=odh
oc apply -f https://raw.githubusercontent.com/project-codeflare/codeflare-sdk/main/custom-nb-image/imagestream.yaml -n $ODH_NAMESPACE
```