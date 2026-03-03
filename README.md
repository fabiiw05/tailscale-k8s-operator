# tailscale-k8s-operator


```
kubectl create ns tailscale
```


```
kubectl create secret generic operator-oauth \
  --from-literal=client_id=XXXXXXXXXXX\
  --from-literal=client_secret=xxxxxxxxxxxx -n tailscale
```


```
helm repo add tailscale https://pkgs.tailscale.com/helmcharts
helm repo update

helm show values tailscale/tailscale-operator > values.yaml
```



https://tailscale.com/docs/how-to/set-up-https-certificates
