Welcome to the com-stouffcapital-lab wiki!

helm bad cleanup:
https://github.com/jupyterhub/zero-to-jupyterhub-k8s/issues/425

kubectl delete clusterroles pre-puller-jupyterhub-1
kubectl  delete ClusterRoleBinding pre-puller-jupyterhub-1
kubectl delete RoleBinding pre-puller-jupyterhub-1
kubectl -n jupyterhub delete RoleBinding pre-puller-jupyterhub-1
kubectl delete serviceaccounts pre-puller-jupyterhub-1
kubectl -n jupyterhub  delete serviceaccounts pre-puller-jupyterhub-1
kubectl -n jupyterhub delete roles pre-puller-jupyterhub-1

+ job

helm install jupyterhub/jupyterhub --version=v0.5 --name=jupyterhub --namespace=jupyterhub -f config.yaml --timeout=10000
