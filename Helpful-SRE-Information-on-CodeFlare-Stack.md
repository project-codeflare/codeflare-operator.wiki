# Table of Contents
* [Replacing Images in MCAD operator or InstaScale operators](https://github.com/project-codeflare/codeflare-operator/wiki/Helpful-SRE-Information-on-CodeFlare-Stack#replacing-images-in-mcad-operator-or-instascale-operators)
* [Changing resources for MCAD operator or InstaScale operator - NOTE, ODH 2.0.0+ only!](https://github.com/project-codeflare/codeflare-operator/wiki/Helpful-SRE-Information-on-CodeFlare-Stack#changing-resources-for-mcad-operator-or-instascale-operator---note-odh-200-only)
* [CodeFlare Cleanup steps](https://github.com/project-codeflare/codeflare-operator/wiki/Helpful-SRE-Information-on-CodeFlare-Stack#codeflare-cleanup-steps)
* [Installation of CodeFlare with ODH 2.0.0](https://github.com/project-codeflare/codeflare-operator/wiki/Helpful-SRE-Information-on-CodeFlare-Stack#installation-of-codeflare-with-odh-200)
* [Testing the CodeFlare components from the ODH](https://github.com/project-codeflare/codeflare-operator/wiki/Helpful-SRE-Information-on-CodeFlare-Stack#testing-the-codeflare-components-from-the-odh)

# Replacing Images in MCAD operator or InstaScale operators
Method to replace existing MCAD or InstaScale images. (NOTE: Even though this replaces the images, that doesn't mean the newer or older images work or are tested with the installed CodeFlare stack...)
```
kubectl edit mcads mcad
```
or
```
kubectl edit instascales instascale
```
and under spec: add something like this for MCAD:
```
spec:
  controllerImage: quay.io/project-codeflare/mcad-controller:main-v1.30.0
```
or for InstaScale:
```
spec:
  controllerImage: quay.io/project-codeflare/instascale-controller:v0.0.4
```
# Changing resources for MCAD operator or InstaScale operator - NOTE, ODH 2.0.0+ only!
Edit the CR for either mcads or instascale like this:
```
kubectl edit mcads mcad
```
or
```
kubectl edit instascales instascale
```
And then add this under the spec section:
```
  controllerResources:
    limits:
      cpu: "1"
      memory: 1G
    requests:
      cpu: "1"
      memory: 1G
```
# CodeFlare Cleanup steps
To completely clean up all the CodeFlare components after an install, follow these steps:

1.  No appwrappers should be left running:
    ```bash
    kubectl get appwrappers -A
    ```
     If any are left, you'd want to delete them
    
2. Remove the notebook and notebook pvc:
   ```bash
   kubectl delete notebook jupyter-nb-kube-3aadmin -n opendatahub
   kubectl delete pvc jupyterhub-nb-kube-3aadmin-pvc -n opendatahub
   ```
3. Remove the codeflare-stack kfdef
    ``` bash
    kubectl delete kfdef codeflare-stack -n opendatahub
    ```

4. Remove the CodeFlare Operator csv and subscription:
   ```bash
   kubectl delete sub codeflare-operator -n openshift-operators
   kubectl delete csv codeflare-operator.v0.0.6 -n openshift-operators
   ```

5. Remove the CodeFlare CRDs
   ```bash
   kubectl delete crd instascales.codeflare.codeflare.dev mcads.codeflare.codeflare.dev schedulingspecs.mcad.ibm.com queuejobs.mcad.ibm.com
   ```

# Installation of CodeFlare with ODH 2.0.0

1. Install the "Fast" channel of the ODH operator (gets 2.0.0)

2. Install GA CodeFlare operator (gets v0.0.6)

3. Apply the following dsc:
```
kubectl apply -f - <<EOF
apiVersion: datasciencecluster.opendatahub.io/v1alpha1
kind: DataScienceCluster
metadata:
  name: default
spec:
  components:
    dashboard:
      enabled: true
    datasciencepipelines:
      enabled: false
    distributedWorkloads:
      enabled: true
    kserve:
      enabled: false
    modelmeshserving:
      enabled: false
    workbenches:
      enabled: true
EOF
```

4. find the route for the dashboard oc get route -n opendatahub

5. Open up the dashboard, Click on: Data Science Projects --> Launch Jupyter --> Codeflare Notebook --> Start Server

6. In a Terminal, clone the codeflare-sdk git clone https://github.com/project-codeflare/codeflare-sdk.git

All the same from this point... (edited) 

# Testing the CodeFlare components from the ODH
This item is if you wanted to run the ODH automated tests against Codeflare.  
Note:  You need to have the following components installed before you run the tests
- ODH operator (Right now, ODH 1.8.0)
- CodeFlare Operator (Right now, CodeFlare 0.1.0)
- ODH kfdef applied:  
```
oc apply -f https://raw.githubusercontent.com/opendatahub-io/odh-manifests/master/kfdef/odh-core.yaml -n opendatahub
```
- CodeFlare kfdef applied:  Note, it could be either one of the two, depending on what you're intending to test:
```
oc apply -f https://raw.githubusercontent.com/opendatahub-io/distributed-workloads/main/codeflare-stack-kfdef.yaml -n opendatahub
or
oc apply -f https://raw.githubusercontent.com/opendatahub-io/odh-manifests/master/kfdef/codeflare-stack-kfdef.yaml -n opendatahub
```



