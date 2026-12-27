# Static Cycle Website

## GitHub Actions CI/CD

The workflow in `.github/workflows/actions.yaml` builds the Apache Docker image and
smoke-tests the site's HTML pages on pushes and pull requests. A push to
`master` that passes CI also publishes the image to Amazon ECR and deploys it to
Amazon EKS. Images are tagged with the commit SHA; `latest` is also updated.

### One-time setup

1. Create the ECR repository `static-website-repo` in `us-east-2`.
2. Configure GitHub Actions OIDC as an identity provider in AWS. Create an IAM
   role trusted by this repository's `master` branch and grant it permission to
   push images to that ECR repository and call `eks:DescribeCluster`.
   The role must also be authorized by the cluster's Kubernetes access/RBAC
   configuration to manage Deployments, Services, and Helm release Secrets in
   the `default` namespace.
3. Add the repository Actions secret `AWS_ROLE_ARN` with that IAM role's ARN.
4. Add the repository Actions variable `EKS_CLUSTER_NAME` with the target EKS
   cluster name. The workflow currently uses AWS region `us-east-2`.
5. Ensure the EKS worker nodes can pull images from the ECR repository.

The workflow runs `helm upgrade --install` using the chart in
`helm/static-cycle-website/`. The chart creates or updates the Deployment and a
`ClusterIP` Service (cluster-internal); use your cluster's existing ingress or
load-balancer setup to expose it externally.
The ECR repository and EKS cluster must already exist; the workflow only deploys
the website workload and Service. Customize replica count and service settings
in `helm/static-cycle-website/values.yaml`.