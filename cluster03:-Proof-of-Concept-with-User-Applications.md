# cluster03: Proof-of-Concept with User Applications

After having successfully implemented a K8s-based storage cluster for inter-cluster NFS shares with [Rook-NFS](https://github.com/pagong/k8s-ha-nfs/wiki/cluster02:-Longhorn-and-various-NFS-providers#rook-for-nfs-rook-nfs), I naturally wanted to use these 3 volumes in a separate K8s cluster dedicated to user applications.

But first of all I had to implement three instances of the [nfs-client](https://github.com/kubernetes-incubator/external-storage/tree/master/nfs-client) from the K8s incubator. 
This time I did not use the helm chart version of [nfs-client-provisioner](https://github.com/helm/charts/tree/master/stable/nfs-client-provisioner). 
I made three copies of the `nfs-client` deploy directory and adapted the YAML files [appropriately](https://github.com/pagong/k8s-ha-nfs/tree/master/k8s-clusters/cluster03/deploy/01-extstor-nfs-client).

![](https://github.com/pagong/k8s-ha-nfs/blob/master/images/Cluster03-D.svg)

After these preparations, I could start deploying some _stateful_ user applications via helm charts to my application cluster.
I've used [metalLB](https://github.com/google/metallb) again, to get externally accessible IP addresses for each of the 3 helm apps.

## DokuWiki
[DokuWiki](https://github.com/helm/charts/tree/master/stable/dokuwiki) uses two PVs: one for the `Apache` web server and another one for `DokuWiki` itself.

## Ghost
The [Ghost](https://github.com/helm/charts/tree/master/stable/ghost) CMS has an additional dependency on a database app: `MariaDB`. 
That's why three PVs are needed for the `Ghost` app: two PVs for `MariaDB` and one PV for `Ghost` itself.

## NextCloud
I did not have success so far, in installing [NextCloud](https://github.com/helm/charts/tree/master/stable/nextcloud) via the stable helm chart.  :-(
