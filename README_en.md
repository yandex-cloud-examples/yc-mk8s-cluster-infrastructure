# Infrastructure for a Yandex Managed Service for Kubernetes® cluster

With [Terraform](https://www.terraform.io), you can quickly create cloud infrastructure in Yandex Cloud and manage it using configuration files. To create a [Managed Service for Kubernetes®](https://yandex.cloud/docs/managed-kubernetes) cluster, use the [k8s-cluster.tf](k8s-cluster.tf) configuration file located in this repository. Before applying the configuration, replace `<availability_zone>` with an available zone in `k8s-cluster.auto.tfvars`. Run `yc compute zone list` to see the available zones.
