# Mock exam 2

**CKAD · 21 questions · Pass mark 75%**

Start each question on `student-node`. Run the SSH command shown, complete the task on that host and run `exit` to return. Use the default namespace unless another is specified.

## Topics

| Question | Topic | Weight | Host |
|---:|---|---:|---|
| [1](#question-1) | Shared volumes and multi-container Pods | 8% | cluster1-controlplane |
| [2](#question-2) | Environment variables and shell commands | 2% | cluster1-controlplane |
| [3](#question-3) | Jobs | 4% | cluster2-controlplane |
| [4](#question-4) | Pod annotations | 4% | cluster2-controlplane |
| [5](#question-5) | Scaling a Deployment | 2% | cluster2-controlplane |
| [6](#question-6) | Rolling updates, revision history and rollback | 8% | cluster3-controlplane |
| [7](#question-7) | Installing Headlamp with Helm | 8% | cluster1-controlplane |
| [8](#question-8) | Creating a Deployment | 1% | cluster3-controlplane |
| [9](#question-9) | Exposing a Pod | 1% | cluster3-controlplane |
| [10](#question-10) | Frontend and backend Services and database access | 8% | cluster3-controlplane |
| [11](#question-11) | Exposing a Deployment on a fixed NodePort | 8% | cluster3-controlplane |
| [12](#question-12) | ClusterIP and label-based ingress | 8% | cluster1-controlplane |
| [13](#question-13) | Root user and Linux capabilities | 4% | cluster1-controlplane |
| [14](#question-14) | Defining a custom resource | 8% | cluster3-controlplane |
| [15](#question-15) | Environment variables from two ConfigMaps | 2% | cluster1-controlplane |
| [16](#question-16) | Memory requests and limits | 4% | cluster2-controlplane |
| [17](#question-17) | Restricting a Role to one ConfigMap | 4% | cluster3-controlplane |
| [18](#question-18) | Image pull failures | 2% | cluster1-controlplane |
| [19](#question-19) | API resource discovery | 4% | cluster1-controlplane |
| [20](#question-20) | Manifest errors and CrashLoopBackOff | 8% | cluster3-controlplane |
| [21](#question-21) | Correcting a CRD API version | 2% | cluster2-controlplane |

## Application design and build

### Question 1

**Shared volumes and multi-container Pods · 8%**

`ssh cluster1-controlplane`

In the ckad-multi-containers namespace, create a ckad-neighbor-pod pod that matches the following requirements.

Pod has an emptyDir volume named my-vol.

The first container named main-container, runs nginx:1.16 image. This container mounts the my-vol volume at /usr/share/nginx/html path.

The second container is a co-located container named neighbor-container, and runs the busybox:1.28 image. This container mounts the volume my-vol at /var/log path.

Every 5 seconds, this container should write the current date along with greeting message Hi I am from neighbor container to index.html in the my-vol volume.

**Answer**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  namespace: ckad-multi-containers
  name: ckad-neighbor-pod
spec:
  containers:
    - image: nginx:1.16
      name: main-container
      resources: {}
      ports:
        - containerPort: 80
      volumeMounts:
        - name: my-vol
          mountPath: /usr/share/nginx/html
    - image: busybox:1.28
      command:
        - /bin/sh
        - -c
        - while true; do echo $(date -u) Hi I am from neighbor container >> /var/log/index.html; sleep 5;done
      name: neighbor-container
      resources: {}
      volumeMounts:
        - name: my-vol
          mountPath: /var/log
  volumes:
    - name: my-vol
      emptyDir: {}
EOF
```

```bash
kubectl exec -n ckad-multi-containers ckad-neighbor-pod -c main-container -- cat /usr/share/nginx/html/index.html
```

[Back to topics](#topics)

### Question 2

**Environment variables and shell commands · 2%**

`ssh cluster1-controlplane`

In the ckad-multi-containers namespace, create pod named dos-containers-pod which has 2 containers matching the below requirements:

The first container named alpha runs the nginx:1.17 image and has the ROLE=SERVER ENV variable configured.

The second container named beta, runs busybox:1.28 image. This container will print message Hello multi-containers (command needs to be run in shell).

NOTE: all containers should be in a running state to pass the validation.

**Answer**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: dos-containers-pod
  name: dos-containers-pod
  namespace: ckad-multi-containers
spec:
  containers:
  - image: nginx:1.17
    env:
    - name: ROLE
      value: SERVER
    name: alpha
    resources: {}
  - command:
    - /bin/sh
    - -c
    - echo Hello multi-containers; while true; do sleep 3600; done
    image: busybox:1.28
    name: beta
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
EOF
```

```bash
kubectl get pods -n ckad-multi-containers
kubectl logs -n ckad-multi-containers dos-containers-pod -c beta
kubectl exec -n ckad-multi-containers dos-containers-pod -c alpha -- printenv ROLE
```

[Back to topics](#topics)

### Question 3

**Jobs · 4%**

`ssh cluster2-controlplane`

In the ckad-job namespace, create a job called alpine-job that runs top command inside the container; use alpine image for this task.

**Answer**

```bash
kubectl create job alpine-job --image=alpine -n ckad-job -- top
kubectl get jobs,pods -n ckad-job
```

[Back to topics](#topics)

### Question 4

**Pod annotations · 4%**

`ssh cluster2-controlplane`

In the ckad-pod-design namespace, start a ckad-redis-wiipwlznjy pod running the redis image; the container should be named redis-custom-annotation.

Configure a custom annotation to that pod as shown here.

KKE: https://engineer.kodekloud.com/

**Answer**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: ckad-redis-wiipwlznjy
  name: ckad-redis-wiipwlznjy
  namespace: ckad-pod-design
  annotations:
    KKE: https://engineer.kodekloud.com/
spec:
  containers:
  - image: redis
    name: redis-custom-annotation
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
EOF
```

```bash
kubectl describe pod ckad-redis-wiipwlznjy -n ckad-pod-design
```

[Back to topics](#topics)

## Application deployment

### Question 5

**Scaling a Deployment · 2%**

`ssh cluster2-controlplane`

On cluster2, we are getting alerts for the resource consumption for the ultra-apd namespace. A limit is set for the ultra-apd namespace; if the limit is crossed, we will get the alerts.

After inspecting the namespace, the team found that the deployment scaled to 8, which is wrong.

The team wants you to decrease the deployment to 4.

**Answer**

```bash
kubectl get pods,deployments -n ultra-apd
kubectl scale deployment ultra-deploy-apd -n ultra-apd --replicas=4
kubectl get deployments -n ultra-apd
```

[Back to topics](#topics)

### Question 6

**Rolling updates, revision history and rollback · 8%**

`ssh cluster3-controlplane`

Create a new deployment called ocean-apd in the default namespace using the image kodekloud/webapp-color:v1.
Use the following specs for the deployment:

1. Replica count should be 2.

2. Set the Max Unavailable to 45% and Max Surge to 55%.

3. Create the deployment and ensure all the pods are ready.

4. After successful deployment, upgrade the deployment image to kodekloud/webapp-color:v2 and inspect the deployment rollout status.

5. Check the rolling history of the deployment and save the current revision count number to the /opt/ocean-revision-count.txt file.

6. Finally, perform a rollback and revert the deployment image to the older version.

**Answer**

```bash
kubectl apply -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: ocean-apd
  name: ocean-apd
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ocean-apd
  strategy:
   type: RollingUpdate
   rollingUpdate:
     maxUnavailable: 45%
     maxSurge: 55%
  template:
    metadata:
      labels:
        app: ocean-apd
    spec:
      containers:
      - image: kodekloud/webapp-color:v1
        name: webapp-color
EOF
```

```bash
kubectl rollout status deployment/ocean-apd
kubectl set image deployment/ocean-apd webapp-color=kodekloud/webapp-color:v2
kubectl rollout status deployment/ocean-apd
kubectl rollout history deployment/ocean-apd
kubectl get deployment ocean-apd -o go-template='{{index .metadata.annotations "deployment.kubernetes.io/revision"}}' > /opt/ocean-revision-count.txt
cat /opt/ocean-revision-count.txt
kubectl rollout undo deployment/ocean-apd
kubectl rollout status deployment/ocean-apd
kubectl describe deployment ocean-apd | grep -i image
```

With two replicas, 45% unavailable rounds down to zero and 55% surge rounds up to two. Save the revision before rolling back.

[Back to topics](#topics)

### Question 7

**Installing Headlamp with Helm · 8%**

`ssh cluster1-controlplane`

Install Headlamp using Helm.

1. Repository URL `https://kubernetes-sigs.github.io/headlamp/`
2. Repository name `headlamp`
3. Release name `kubernetes-dashboard`
4. Namespace `cd-tool-apd`

**Answer**

```bash
helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
helm repo update
helm search repo headlamp
helm upgrade --install kubernetes-dashboard headlamp/headlamp -n cd-tool-apd --create-namespace
helm list -n cd-tool-apd
kubectl get all -n cd-tool-apd
```

[Back to topics](#topics)

### Question 8

**Creating a Deployment · 1%**

`ssh cluster3-controlplane`

Create a deployment called space-20 using the redis image to the aerospace namespace.

**Answer**

```bash
kubectl create deployment space-20 --image=redis -n aerospace
kubectl get pods,deployments -n aerospace
```

[Back to topics](#topics)

## Services and networking

### Question 9

**Exposing a Pod · 1%**

`ssh cluster3-controlplane`

Create a pod with name pod21-ckad-svcn using the nginx:alpine image in the default namespace and also expose the pod using service pod21-ckad-svcn on port 80.

**Answer**

```bash
kubectl run pod21-ckad-svcn --image=nginx:alpine --expose --port=80
kubectl get pods,svc
```

[Back to topics](#topics)

### Question 10

**Frontend and backend Services and database access · 8%**

`ssh cluster3-controlplane`

Inspect the frontend, backend and database Pods already deployed in `app-ckad`. Create the following resources.

1. A Service named `frontend-ckad-svcn` exposing the frontend Pods outside the cluster on node port `31100`.
2. A Service named `backend-ckad-svcn` making the backend Pods accessible within the cluster.
3. A NetworkPolicy named `database-ckad-netpol` limiting access to the database Pods to backend Pods only.

**Answer**

```bash
kubectl get pods -n app-ckad -o wide --show-labels
kubectl describe pods -n app-ckad
kubectl get networkpolicy -n app-ckad
```

Check the labels and listening ports against the running application. The supplied solution uses port 80 for both Services.

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: frontend-ckad-svcn
  namespace: app-ckad
spec:
  selector:
    app: frontend
  type: NodePort
  ports:
  - name: http
    port: 80
    targetPort: 80
    nodePort: 31100
---
apiVersion: v1
kind: Service
metadata:
  name: backend-ckad-svcn
  namespace: app-ckad
spec:
  selector:
    app: backend
  ports:
  - name: http
    port: 80
    targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-ckad-netpol
  namespace: app-ckad
spec:
  podSelector:
    matchLabels:
      app: database
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend
EOF
```

```bash
kubectl get svc,endpointslice,networkpolicy -n app-ckad
```

[Back to topics](#topics)

### Question 11

**Exposing a Deployment on a fixed NodePort · 8%**

`ssh cluster3-controlplane`

In the default namespace, create a deployment named hr-web-app-ckad05-svcn using the image kodekloud/webapp-color with 2 replicas.

Expose the hr-web-app-ckad05-svcn with service named hr-web-app-service-ckad05-svcn on port 30082 on the nodes of the cluster.

**Answer**

```bash
kubectl create deployment hr-web-app-ckad05-svcn --image=kodekloud/webapp-color --replicas=2
```

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: hr-web-app-service-ckad05-svcn
spec:
  type: NodePort
  selector:
    app: hr-web-app-ckad05-svcn
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30082
EOF
```

```bash
kubectl rollout status deployment/hr-web-app-ckad05-svcn
kubectl get endpointslice -l kubernetes.io/service-name=hr-web-app-service-ckad05-svcn
kubectl get nodes -o wide
# Substitute a reachable node IP for NODE_IP
curl http://NODE_IP:30082
```

[Back to topics](#topics)

### Question 12

**ClusterIP and label-based ingress · 8%**

`ssh cluster1-controlplane`

In the `nginx-deployment` namespace, create a Deployment named `nginx-ckad11` using the `nginx` image with two replicas. Expose it through a ClusterIP Service named `nginx-ckad11-service` on port 80. Label both resources `app=nginx-ckad`.

Create and apply a NetworkPolicy named `ckad-allow` so that only Pods labelled `criteria: allow` can access the Deployment on port 80.

**Answer**

```bash
kubectl apply -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-ckad11
  namespace: nginx-deployment
  labels:
    app: nginx-ckad
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-ckad
  template:
    metadata:
      labels:
        app: nginx-ckad
    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-ckad11-service
  namespace: nginx-deployment
  labels:
    app: nginx-ckad
spec:
  type: ClusterIP
  selector:
    app: nginx-ckad
  ports:
    - name: http
      port: 80
      targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: ckad-allow
  namespace: nginx-deployment
spec:
  podSelector:
    matchLabels:
      app: nginx-ckad
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              criteria: allow
      ports:
        - protocol: TCP
          port: 80
EOF
```

```bash
kubectl rollout status deployment/nginx-ckad11 -n nginx-deployment
kubectl get deploy,svc,pods -n nginx-deployment -l app=nginx-ckad
kubectl describe networkpolicy ckad-allow -n nginx-deployment
```

The source selector matches Pods in the same namespace. Check for other ingress policies that may also grant access.

[Back to topics](#topics)

## Application environment, configuration and security

### Question 13

**Root user and Linux capabilities · 4%**

`ssh cluster1-controlplane`

Update pod ckad06-cap-aecs in the namespace ckad05-securityctx-aecs to run as root user and with the SYS_TIME and NET_ADMIN capabilities.

Note: Make only the necessary changes. Do not modify the name of the pod.

**Answer**

```bash
kubectl get pod ckad06-cap-aecs -n ckad05-securityctx-aecs -o yaml > pod.yaml
vi pod.yaml
```

Merge this fragment into the existing container. Preserve the other fields.

```yaml
securityContext:
  runAsUser: 0
  capabilities:
    add: [SYS_TIME, NET_ADMIN]
```

The following command deletes and recreates this lab Pod.

```bash
kubectl replace --force -f pod.yaml
kubectl wait -n ckad05-securityctx-aecs --for=condition=Ready pod/ckad06-cap-aecs --timeout=90s
kubectl exec -n ckad05-securityctx-aecs ckad06-cap-aecs -- id
```

[Back to topics](#topics)

### Question 14

**Defining a custom resource · 8%**

`ssh cluster3-controlplane`

Define a Kubernetes custom resource definition (CRD) for a new resource kind called Foo (plural form - foos) in the samplecontroller.example.com group.

This CRD should have a version of v1alpha1 with a schema that includes two properties as given below.

deploymentName (a string type) and replicas (an integer type with minimum value of 1 and maximum value of 5).

It should also include a status subresource which enables retrieving and updating the status of Foo object, including the availableReplicas property, which is an integer type.
The Foo resource should be namespace scoped.

Note: We have provided a template /root/foo-crd-aecs.yaml for your ease. There are few issues with it so please make sure to incorporate the above requirements before deploying on cluster.

**Answer**

Correct `/root/foo-crd-aecs.yaml` to match this definition.

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: foos.samplecontroller.example.com
spec:
  group: samplecontroller.example.com
  scope: Namespaced
  names:
    kind: Foo
    plural: foos
  versions:
  - name: v1alpha1
    served: true
    storage: true
    schema:
      # schema used for validation
      openAPIV3Schema:
        type: object
        properties:
          spec:
            # Spec for schema goes here !
            type: object
            properties:
              deploymentName:
                type: string
              replicas:
                type: integer
                minimum: 1
                maximum: 5
          status:
            type: object
            properties:
              availableReplicas:
                type: integer
    # subresources for the custom resource
    subresources:
      # enables the status subresource
```

```bash
kubectl apply -f /root/foo-crd-aecs.yaml
```

```bash
kubectl explain foo.spec
```

[Back to topics](#topics)

### Question 15

**Environment variables from two ConfigMaps · 2%**

`ssh cluster1-controlplane`

We created two ConfigMaps ( ckad02-config1-aecs and ckad02-config2-aecs ) and one Pod named ckad02-test-pod-aecs in the ckad02-mult-cm-cfg-aecs namespace.

Create two environment variables for the above pod with below specifications:

GREETINGS with the data from configmap ckad02-config1-aecs

WHO with the data from configmap ckad02-config2-aecs.

Note : Only make the necessary changes. Do not modify other fields of the pod.

**Answer**

```bash
kubectl get cm ckad02-config1-aecs ckad02-config2-aecs -n ckad02-mult-cm-cfg-aecs -o yaml
```

```bash
kubectl get pod ckad02-test-pod-aecs -n ckad02-mult-cm-cfg-aecs -o yaml > pod.yaml
vi pod.yaml
```

Merge this fragment into the existing container. Preserve the other fields.

```yaml
env:
- name: GREETINGS
  valueFrom:
    configMapKeyRef:
      name: ckad02-config1-aecs
      key: greetings.how
- name: WHO
  valueFrom:
    configMapKeyRef:
      name: ckad02-config2-aecs
      key: man
```

The following command deletes and recreates this lab Pod.

```bash
kubectl replace --force -f pod.yaml
kubectl wait -n ckad02-mult-cm-cfg-aecs --for=condition=Ready pod/ckad02-test-pod-aecs --timeout=90s
kubectl exec -n ckad02-mult-cm-cfg-aecs ckad02-test-pod-aecs -- printenv GREETINGS WHO
```

[Back to topics](#topics)

### Question 16

**Memory requests and limits · 4%**

`ssh cluster2-controlplane`

Create a Kubernetes Pod named ckad15-memory, with a container named ckad15-memory running the polinux/stress image, and configure it to use the following specifications:

Command: stress
Arguments: ["--vm", "1", "--vm-bytes", "10M", "--vm-hang", "1"]
Requested memory: 10Mi
Memory limit: 10Mi

**Answer**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: ckad15-memory
spec:
  containers:
  - name: ckad15-memory
    image: polinux/stress
    resources:
      requests:
        memory: "10Mi"
      limits:
        memory: "10Mi"
    command: ["stress"]
    args: ["--vm", "1", "--vm-bytes", "10M", "--vm-hang", "1"]
EOF
```

```bash
kubectl describe pod ckad15-memory
```

[Back to topics](#topics)

### Question 17

**Restricting a Role to one ConfigMap · 4%**

`ssh cluster3-controlplane`

Create a role configmap-updater in the ckad17-auth1 namespace granting the update and get permissions on configmaps resources but restricted to only the ckad17-config-map instance of the resource.

**Answer**

```bash
kubectl create role configmap-updater -n ckad17-auth1 --resource=configmaps --resource-name=ckad17-config-map --verb=update,get
kubectl get role configmap-updater -n ckad17-auth1 -o yaml
```

[Back to topics](#topics)

## Application observability and maintenance

### Question 18

**Image pull failures · 2%**

`ssh cluster1-controlplane`

A pod named ckad-simplepod-aom is deployed, but it is not in a running state. Inspect the reason and make required changes.

**Answer**

```bash
kubectl describe pod ckad-simplepod-aom
```

The events show an image pull failure. Correct the image on the affected container.

```bash
kubectl set image pod/ckad-simplepod-aom pods-simple-container=busybox
kubectl get pod ckad-simplepod-aom
```

[Back to topics](#topics)

### Question 19

**API resource discovery · 4%**

`ssh cluster1-controlplane`

Identify the kube api-resources that use api_version=storage.k8s.io/v1 using kubectl command line interface and store them in /root/api-version.txt, one resource per line (the lines of the default kubectl api-resources table or the -o name output are both accepted). Do not include resources from other API groups.

**Answer**

```bash
kubectl api-resources --sort-by=kind | awk '{for(i=1;i<=NF;i++) if($i=="storage.k8s.io/v1") print $0}' > /root/api-version.txt
cat /root/api-version.txt
```

[Back to topics](#topics)

### Question 20

**Manifest errors and CrashLoopBackOff · 8%**

`ssh cluster3-controlplane`

A manifest file is located at /root/ckad-aom.yaml, which can be used to create a multi-containers pod. There are issues with the manifest file, preventing resource creation. Identify the errors, fix them and create the resource in the default namespace.

**Answer**

```bash
kubectl create -f /root/ckad-aom.yaml
```

The API server cannot map a Pod to version `V1`. Change it to `v1` and retry.

```bash
vi /root/ckad-aom.yaml
kubectl create -f /root/ckad-aom.yaml
kubectl describe pod ckad-aom
kubectl logs ckad-aom --all-containers --prefix
```

The Nginx container enters `CrashLoopBackOff`. Mounting over `/var/log` hides its `nginx` directory. Change only the Nginx mount to `mountPath: /var/log/nginx`, then recreate the Pod.

```bash
vi /root/ckad-aom.yaml
kubectl replace --force -f /root/ckad-aom.yaml
kubectl wait --for=condition=Ready pod/ckad-aom --timeout=90s
```

[Back to topics](#topics)

### Question 21

**Correcting a CRD API version · 2%**

`ssh cluster2-controlplane`

The manifest file /root/resourcedefinition.yaml defines a CustomResourceDefinition for a mongodb resource (creating it extends the Kubernetes API with a new resource type).

The file has an error that prevents it from being created. Find and fix the error, then create the CRD.

**Answer**

```bash
kubectl create -f /root/resourcedefinition.yaml
kubectl api-resources | grep -i crd
vi /root/resourcedefinition.yaml
```

Replace `apiVersion: k8s.io/v1` with `apiVersion: apiextensions.k8s.io/v1`. Keep the remaining fields.

```bash
kubectl create -f /root/resourcedefinition.yaml
kubectl get crd mongodbs.mongodb.com
```

[Back to topics](#topics)
