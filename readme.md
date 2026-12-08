# bgp-calico-metallb

## Create clusters
```zsh
kind create cluster --config frr-cluster.yaml
kind create cluster --config bgp-1.yaml
kind create cluster --config bgp-2.yaml
```

## On the frr cluster
No need to install Calico.
Install frr router with kubectl apply -f https://raw.githubusercontent.com/metallb/frr-k8s/main/config/all-in-one/frr-k8s.yaml

To allow the bgp from the bgp clusters to the FRR router apply the following files:
To allow all cluster use [frrconfiguration_automatic.yaml](frrconfiguration_automatic.yaml)
Only specify allowed clusters [frrconfiguration.yaml](frrconfiguration.yaml)

To get the ip addressen run the following commands:
```bash
ROUTER_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' frr-router-control-plane)
BGP1_CP_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' bgp-1-control-plane)
BGP1_WK_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' bgp-1-worker)
BGP2_CP_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' bgp-2-control-plane)
BGP2_WK_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' bgp-2-worker)
```

## On the bgp clusters
You wil see some pods on pending because there is no CNI.
Install Calico:
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/v3_projectcalico_org.yaml
```yaml
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  # Configures Calico networking.
spec:
  calicoNetwork:
    bgp: Enabled
    ipPools:
      - blockSize: 26
      # Ip range for pods must be different for both clusters
        cidr: 10.242.0.0/16
        encapsulation: None
        natOutgoing: Enabled
        nodeSelector: all()
```

Now set the bgp:
```yaml
apiVersion: projectcalico.org/v3
kind: BGPConfiguration
metadata:
  name: default
spec:
  logSeverityScreen: Info
  nodeToNodeMeshEnabled: true
  # Set for bgp1 65001
  asNumber: 65002
```

Now install MetalLB. Metallb is responsible to give BGP addresses to svc type loadbalancer.
Change in the kube-proxy configmap the following:
```yaml
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: "ipvs"
ipvs:
  strictARP: true
```
```bash
kubectl get configmap kube-proxy -n kube-system -o yaml | \
sed -e "s/strictARP: false/strictARP: true/" | \
kubectl apply -f - -n kube-system
```

Use the native installation of metallb:
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.16.2/config/manifests/metallb-native.yaml
We don't need the speaker deamonset so curl the config and remove the speaker daemonset.
Create ip pools:
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: bgp-pool-1
  namespace: metallb-system
spec:
  addresses:
    - 172.18.251.10-172.18.251.50
```
and for bgp2:
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: bgp-pool-2
  namespace: metallb-system
spec:
  addresses:
    - 172.18.252.10-172.18.252.50
```

Now if you create a service with type loadbalancer you will see that it get a external ip from the ippool.

### Block IP CIDR BGP advertising
```yaml
apiVersion: projectcalico.org/v3
kind: BGPFilter
metadata:
  name: frr-router-filter
spec:
  exportV4:
    - action: Accept
      matchOperator: In
      cidr: 172.18.251.0/24
    - action: Reject
```

Usefull commands:
kubectl --context kind-frr-router exec -n frr-k8s-system ds/frr-k8s-daemon -c frr -- vtysh -c "show bgp summary"
kubectl --context kind-frr-router exec -n frr-k8s-system ds/frr-k8s-daemon -c frr -- vtysh -c "show bgp ipv4 unicast neighbors 172.18.0.3 
kubectl --context kind-bgp-1 exec -n calico-system ds/calico-node -- birdcl show route
