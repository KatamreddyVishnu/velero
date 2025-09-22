# 📌 Velero Backup & Restore on Amazon EKS

This guide explains how to install and configure Velero on Ubuntu 22.04 with an Amazon EKS cluster for cluster backup and restore.

# 🚀 Prerequisites

Ubuntu 22.04 machine

AWS CLI v2
 installed & configured

kubectl
 installed and configured for your EKS cluster

eksctl
 (optional, for managing EKS)

An existing EKS cluster (e.g., eksbackuprestore)

An S3 bucket (e.g., vishnu-15021-m)

# 🔹 Step 1: Install Velero CLI
```
sudo apt update
sudo apt install -y wget tar
wget https://github.com/vmware-tanzu/velero/releases/download/v1.16.2/velero-v1.16.2-linux-amd64.tar.gz
tar -xvzf velero-v1.16.2-linux-amd64.tar.gz
sudo mv velero-v1.16.2-linux-amd64/velero /usr/local/bin/
velero version
```

# 🔹 Step 2: Create IAM Policy for Velero

Create a file velero-policy.json:
```

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeVolumes",
                "ec2:DescribeSnapshots",
                "ec2:CreateTags",
                "ec2:CreateVolume",
                "ec2:CreateSnapshot",
                "ec2:DeleteSnapshot"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::vishnu-15021-m",
                "arn:aws:s3:::vishnu-15021-m/*"
            ]
        }
    ]
}
```

Apply the policy:
```

aws iam create-policy --policy-name VeleroPolicy --policy-document file://velero-policy.json
```

Attach this policy to your EKS worker node role or create a dedicated IAM user.

# 🔹 Step 3: Create AWS Credentials File
```
mkdir -p ~/velero-creds
nano ~/velero-creds/credentials-velero
```

Add:
```

[default]
aws_access_key_id = <YOUR_ACCESS_KEY>
aws_secret_access_key = <YOUR_SECRET_KEY>
```

#🔹 Step 4: Install Velero in the Cluster
```
velero install \
    --provider aws \
    --plugins velero/velero-plugin-for-aws:v1.10.1 \
    --bucket vishnu-15021-m \
    --backup-location-config region=us-east-1 \
    --snapshot-location-config region=us-east-1 \
    --secret-file ~/velero-creds/credentials-velero
```

Check Velero pod:
```
kubectl get pods -n velero
```
#🔹 Step 5: Backup & Restore Test
Deploy Nginx
```
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --port=80 --type=LoadBalancer
kubectl get all
```

# Take Backup
```
velero backup create nginx-backup --include-namespaces default
velero backup get
```

# Delete Resources
```
kubectl delete deployment nginx
kubectl delete svc nginx
```


# Restore from Backup
```
velero restore create --from-backup nginx-backup
kubectl get all
```


Your nginx app should be restored 🎉

# ✅ Summary

Installed Velero CLI on Ubuntu 22.04

Configured IAM policy & credentials

Installed Velero into EKS with S3 backend

Performed backup and restore of resources
