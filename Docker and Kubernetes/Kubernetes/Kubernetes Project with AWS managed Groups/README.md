# AWS EKS — Create EKS Cluster with Managed Node Groups

```plaintext
What we are building:

    EKS Control Plane (Master Node)
    managed by AWS automatically
            |
            v
    Managed Node Group (Worker Nodes)
    EC2 instances that run your pods
            |
            v
    kubectl (on your local machine or EC2)
    used to interact with the cluster
```

## PREREQUISITES

- AWS Account
- EC2 Amazon Linux 2023 instance (acts as your workstation)

---

## STEP 1: INSTALL REQUIRED TOOLS ON YOUR EC2 MACHINE

**Install AWS CLI**

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# verify
aws --version
```

**Configure AWS CLI**

```bash
aws configure
```

You will be prompted to enter:

```plaintext
AWS Access Key ID:     <your-access-key>
AWS Secret Access Key: <your-secret-key>
Default region name:   <your-region>
Default output format: json
```

**Install kubectl**

```bash
# Download the kubectl binary
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# Download and verify the SHA-256 checksum
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.35.3/2026-04-08/bin/linux/amd64/kubectl.sha256

openssl sha1 -sha256 kubectl

# Apply execute permissions
chmod +x ./kubectl

# Move to PATH
mkdir -p $HOME/bin && cp ./kubectl $HOME/bin/kubectl && export PATH=$HOME/bin:$PATH
echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc

# verify
kubectl version --client
```

**Install eksctl**

```bash
ARCH=amd64
PLATFORM=$(uname -s)_$ARCH

curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$PLATFORM.tar.gz"

# verify checksum
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_checksums.txt" | grep $PLATFORM | sha256sum --check

tar -xzf eksctl_$PLATFORM.tar.gz -C /tmp && rm eksctl_$PLATFORM.tar.gz
sudo install -m 0755 /tmp/eksctl /usr/local/bin && rm /tmp/eksctl
```

---

## STEP 2: CREATE IAM ROLE FOR EKS CONTROL PLANE

This role gives EKS permission to manage AWS resources on your behalf.

- Go to **IAM → Roles → Create Role**
- Select **AWS Service → EKS → EKS - Cluster**
- Attach the following policies:

```plaintext
AmazonEKSClusterPolicy
AmazonEKSBlockStoragePolicy
AmazonEKSComputePolicy
AmazonEKSLoadBalancingPolicy
AmazonEKSNetworkingPolicy
```

- Set the trust policy of the role to include `sts:TagSession` (required for EKS Auto Mode):

**IAM → Roles → eksClusterRole → Trust relationships tab → Edit trust policy**

Replace the Action field with the array version:

```json
"Action": [
  "sts:AssumeRole",
  "sts:TagSession"
]
```

The output will look like:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "eks.amazonaws.com"
      },
      "Action": [
        "sts:AssumeRole",
        "sts:TagSession"
      ]
    }
  ]
}
```

- Role name: `eksClusterRole`

---

## STEP 3: CREATE IAM ROLE FOR WORKER NODES

This role gives your worker nodes permission to interact with AWS services.

- Go to **IAM → Roles → Create Role**
- Select **AWS Service → EC2**
- Attach these 3 policies:

```plaintext
AmazonEKSWorkerNodePolicy
AmazonEKS_CNI_Policy
AmazonEC2ContainerRegistryReadOnly
```

- Role name: `eksNodeRole`

---

## STEP 4: CREATE EKS CLUSTER VIA CONSOLE

- Go to **EKS → Create Cluster**

```plaintext
Name:                 my-eks-cluster
Kubernetes version:   1.35 (latest available)
Cluster service role: eksClusterRole
```

Networking:

```plaintext
VPC:                    default VPC
Subnets:                at least 2 subnets in different AZs
Security groups:        leave as default
Cluster endpoint access: Public
```

- Click through remaining sections and click **Create**

> ⚠️ Wait 10-15 minutes for cluster to become Active

**Verify cluster is active:**

```bash
aws eks describe-cluster \
  --name my-eks-cluster \
  --region <your-region> \
  --query 'cluster.status' \
  --output text
# Expected: ACTIVE
```

**Open port 443 on the cluster security group** so your EC2 workstation can reach the EKS API via kubectl:

```bash
# Step 1: get cluster security group ID
aws eks describe-cluster \
  --name my-eks-cluster \
  --region <your-region> \
  --query 'cluster.resourcesVpcConfig.clusterSecurityGroupId' \
  --output text

# Step 2: open port 443
aws ec2 authorize-security-group-ingress \
  --group-id <security-group-id-from-step1> \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0 \
  --region <your-region>

# Step 3: verify public access is enabled
aws eks describe-cluster \
  --name my-eks-cluster \
  --region <your-region> \
  --query 'cluster.resourcesVpcConfig.endpointPublicAccess' \
  --output text
# Expected: true
```

---

## STEP 5: CREATE MANAGED NODE GROUP VIA CONSOLE

- Go to **EKS → Clusters → my-eks-cluster → Compute → Add Node Group**

```plaintext
Name:          my_node_group
Node IAM role: eksNodeRole
```

Compute:

```plaintext
AMI type:      Amazon Linux 2023
Capacity type: On-Demand
Instance type: t3.medium
Disk size:     20 GB
```

Scaling:

```plaintext
Minimum size:  2
Maximum size:  2
Desired size:  2
```

Networking:

```plaintext
Subnets:       same subnets as cluster
SSH access:    Enable (optional)
SSH key pair:  select your key pair (optional)
```

- Click **Create**

> ⚠️ Can take up to 30-40 minutes for nodes to become Ready

**Check node group status:**

```bash
aws eks describe-nodegroup \
  --cluster-name my-eks-cluster \
  --nodegroup-name my_node_group \
  --region <your-region> \
  --query 'nodegroup.status' \
  --output text
```

---

## STEP 6: CONFIGURE KUBECTL

```bash
aws eks update-kubeconfig \
  --name my-eks-cluster \
  --region <your-region>

# verify
kubectl cluster-info
# Expected: Kubernetes control plane is running at https://xxxx.eks.amazonaws.com
```

---

## STEP 7: VERIFY WORKER NODES ARE RUNNING

```bash
kubectl get nodes --watch
```

Expected:

```plaintext
NAME                    STATUS   ROLES    AGE   VERSION
i-xxxxxxxxxxxx          Ready    <none>   2m    v1.35.x
i-xxxxxxxxxxxx          Ready    <none>   2m    v1.35.x
```

Press `Ctrl+C` once both nodes show `Ready`.

**Install core EKS add-ons** if not already present:

```bash
aws eks create-addon --cluster-name my-eks-cluster --addon-name coredns --region <your-region>
aws eks create-addon --cluster-name my-eks-cluster --addon-name kube-proxy --region <your-region>
aws eks create-addon --cluster-name my-eks-cluster --addon-name vpc-cni --region <your-region>
aws eks create-addon --cluster-name my-eks-cluster --addon-name metrics-server --region <your-region>

# verify
aws eks list-addons --cluster-name my-eks-cluster --region <your-region>

# watch pods come up
kubectl get pods -n kube-system --watch
```

Expected add-ons:

```json
{
    "addons": ["coredns", "kube-proxy", "metrics-server", "vpc-cni"]
}
```

Without these, pods can't talk to each other, DNS won't work, and you can't monitor resource usage.

---

## TROUBLESHOOTING: NODES NOT JOINING THE CLUSTER

If nodes show `NodeCreationFailure` or only 1 node appears, the `aws-auth` ConfigMap is likely missing.

**Check:**

```bash
kubectl describe configmap aws-auth -n kube-system
```

**If missing, create it** (replace `<your-account-id>` with output of `aws sts get-caller-identity --query Account --output text`):

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: aws-auth
  namespace: kube-system
data:
  mapRoles: |
    - rolearn: arn:aws:iam::<your-account-id>:role/eksNodeRole
      username: system:node:{{EC2PrivateDNSName}}
      groups:
        - system:bootstrappers
        - system:nodes
EOF
```

**Then delete and recreate the node group** so new nodes register with the ConfigMap in place:

```bash
# delete
aws eks delete-nodegroup \
  --cluster-name my-eks-cluster \
  --nodegroup-name my_node_group \
  --region <your-region>

# poll until ResourceNotFoundException (means fully deleted)
aws eks describe-nodegroup \
  --cluster-name my-eks-cluster \
  --nodegroup-name my_node_group \
  --region <your-region> \
  --query 'nodegroup.status'
```

Then recreate via console with the same settings.

**If a ghost node persists:**

```bash
kubectl delete node <ghost-instance-id>
kubectl get nodes
```

> **Note:** EKS registers nodes using the EC2 instance ID as the node name. If the instance IDs in kubectl differ from the console, verify by cross-referencing the `INTERNAL-IP`:
> ```bash
> kubectl get nodes -o wide
> ```
> If the IPs match your running EC2 instances, the nodes are correct regardless of name.

---

## STEP 8: DEPLOY A TEST APPLICATION (OPTIONAL)

```bash
# deploy nginx
kubectl create deployment nginx-test --image=nginx
kubectl get pods

# expose via NodePort
kubectl expose deployment nginx-test --port=80 --type=NodePort
kubectl get service nginx-test
```

The output will show a NodePort (e.g. `80:31220/TCP`).

Open that port on the worker node security group:

```bash
# How to get the worker node instance ID
kubectl get nodes

# get worker node security group
aws ec2 describe-instances \
  --instance-ids <worker-node-instance-id> \
  --region <your-region> \
  --query 'Reservations[].Instances[].SecurityGroups'

# open the NodePort
aws ec2 authorize-security-group-ingress \
  --group-id <sg-id> \
  --protocol tcp \
  --port <node-port> \
  --cidr 0.0.0.0/0 \
  --region <your-region>
```

Access the app:

```plaintext
http://<node-public-ip>:<node-port>
```

**Cleanup:**

```bash
kubectl delete deployment nginx-test
kubectl delete service nginx-test
```

---

## STEP 9: CLEANUP (TO AVOID AWS CHARGES)

Delete in this exact order:

```bash
# 1. delete all kubernetes resources
kubectl delete all --all -A

# 2. delete node group via console
# EKS → Clusters → my-eks-cluster → Compute → select node group → Delete
# Wait for full deletion before proceeding

# 3. delete cluster via console
# EKS → Clusters → my-eks-cluster → Delete

# 4. verify deletion
aws eks list-clusters --region <your-region>

# 5. delete IAM roles (optional)
aws iam delete-role --role-name eksClusterRole
aws iam delete-role --role-name eksNodeRole
```

> ⚠️ Always delete the Node Group BEFORE the cluster — otherwise EC2 instances may remain running and incur charges.

---

## SUMMARY

```plaintext
SEQUENCE OF EVENTS:
1. Install tools (AWS CLI, kubectl, eksctl)
2. Create IAM role for EKS Control Plane (eksClusterRole)
3. Create IAM role for Worker Nodes (eksNodeRole)
4. Create EKS Cluster via Console
5. Create Managed Node Group via Console
6. Configure kubectl to connect to cluster
7. Verify worker nodes are running
8. Install core add-ons (coredns, kube-proxy, vpc-cni, metrics-server)
9. Deploy applications
10. Cleanup when done

CONNECTIONS:
kubectl (your EC2 workstation)
    ↓ connects to
EKS Control Plane (Master Node)
    ↓ manages
Managed Node Group (Worker Nodes)
    ↓ runs
Your Pods
```
