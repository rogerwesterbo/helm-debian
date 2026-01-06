# helm-debian

Running debian in kubernetes via helm

## Install

`helm upgrade --install debian ./debian --namespace shell --create-namespace`

## Access the shell

Get pods:

`kubectl get pods -n shell`

Replace the id of the debian pod, and run:

`kubectl exec -it -n shell pods/debian-<id of pod> -- /bin/bash`

## FAQ

I install this helm chart in talos, and the pod is not created?!

Run this command:

`kubectl label ns shell pod-security.kubernetes.io/enforce=privileged`

Potentially run the install of helm chart again under [Install](#install)
