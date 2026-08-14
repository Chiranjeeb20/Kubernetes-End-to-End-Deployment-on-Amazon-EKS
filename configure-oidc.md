# commands to configure IAM OIDC provider 

```
export cluster_name=demo-cluster
```

```
$oidc_id = (aws eks describe-cluster --name $cluster_name --query "cluster.identity.oidc.issuer" --output text).Split('/')[4] 
```

## Check if there is an IAM OIDC provider configured already

- aws iam list-open-id-connect-providers --query "OpenIDConnectProviderList[?contains(Arn, '$oidc_id')].Arn" --output text 

If not, run the below command

```
eksctl utils associate-iam-oidc-provider --cluster $cluster_name --approve
```