---
copyright: Contributors to the Open Horizon project
years: 2020 - 2026
title: Installing an IBM Kubernetes Service edge cluster
description: Documentation for installing an IBM Cloud Kubernetes Service edge cluster
nav_order: 8
parent: Installing edge clusters
has_children: false
has_toc: false
---

# Installing an IBM Kubernetes Service edge cluster

[IBM Kubernetes Service (IKS)](https://{apidocs}/containers/csi/manageiks.html) is a managed Kubernetes service on IBM Cloud that you can use as an edge cluster. Edge cluster capability helps you manage and deploy workloads from a management hub cluster to remote instances of Kubernetes.

1. Create an IBM Kubernetes Service cluster on IBM Cloud. Follow the [IKS cluster creation guide](https://{apidocs}/containers/csi/manageiks.html) to create a new cluster in a resource group and VPC.

2. Install the [IBM Cloud CLI](https://{ibmcloud}/cli) and the **ks** plugin:

   ```bash
   ibmcloud plugin install ks
   ```

3. Set up kubectl to communicate with your IKS cluster:

   ```bash
   ibmcloud ks cluster config --cluster <cluster-name-or-ID>
   ```

4. Install the Kubernetes CLI (**kubectl**) on the admin host:

   ```bash
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   chmod +x kubectl
   sudo mv kubectl /usr/local/bin/kubectl
   ```

5. Choose the image registry type: remote image registry or edge cluster local registry. Image registry is the place that will hold the agent image and agent cronjob image.

   - [Setting variables to use a remote image registry](./setting_remote_image_registry.md)

6. Retrieve the image registry endpoint and configure Docker authentication:

   ```bash
   # Example: get ICR registry endpoint
   ibmcloud cr region
   ibmcloud cr namespace-get
   ```

7. Download the **agent-install.sh** script from the Cloud Sync Service (CSS) and make it executable:

   ```bash
   curl -u "$HZN_ORG_ID/$HZN_EXCHANGE_USER_AUTH" -k -o agent-install.sh $HZN_FSS_CSSURL/api/v1/objects/IBM/agent_files/agent-install.sh/data
   chmod +x agent-install.sh
   ```

8. Run **agent-install.sh** to install and configure the Open Horizon agent, and register your edge cluster with policy:

   ```bash
   ./agent-install.sh -D cluster -i 'css:'
   ```

   **Notes**:
   * To see all of the available flags, run: **./agent-install.sh -h**
   * If an error causes **agent-install.sh** to fail, correct the error and run **agent-install.sh** again. If that does not work, run **agent-uninstall.sh** before running **agent-install.sh** again.

9. Verify the agent is running in the agent namespace:

   ```bash
   kubectl get pods -n openhorizon-agent
   ```

10. Proceed to [Deploying services to your edge cluster](deploying_services_cluster.md) to set node policy so that edge services will be deployed to this edge cluster.

## What's next

* [Deploying services to your edge cluster](deploying_services_cluster.md)
* [Removing the agent from an edge cluster](removing_agent_from_cluster.md)