Description|AWS Documentation|AWS Terraform|Azure Documentation|Azure Terraform|Kubernetes
-|-|-|-|-|-
Employee Authentication|[Directory Service](https://aws.amazon.com/directoryservice/)|[Directory Service](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/directory_service_directory)|[Azure Active Directory Domain as a Service](https://azure.microsoft.com/services/active-directory-ds/)|[Azure Active Directory Domain](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/domains)|[OpenID Connect](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#openid-connect-tokens)
Employee User, Group, Service Account Information|[IAM](https://aws.amazon.com/iam/)|[IAM User](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_user)|[Azure Active Directory](https://azure.microsoft.com/services/active-directory/)|[Azure Active Directory Provider](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs)|[Certificates](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#x509-client-certs)
Employee Authorization|[IAM](https://aws.amazon.com/iam/)|[IAM Role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role)|[Role Based Access Control](https://docs.microsoft.com/en-us/azure/role-based-access-control/overview)|[Role Definition](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_definition)|[Role Based Access Control](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
Application Customer sign-up, sign-in|[Cognito](https://aws.amazon.com/cognito/)|[Cognito](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cognito_identity_provider)|[Azure Active Directory B2C](https://azure.microsoft.com/services/active-directory-b2c/)|NA|NA
Level 0|[Organizations](https://aws.amazon.com/organizations/)|[Organizations](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/organizations_organization)|[Account](https://docs.microsoft.com/en-us/learn/modules/create-an-azure-account/)|NA|NA|NA
Level 1|[Organizational Units](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_ous.html)|[Organizational Units](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/organizations_organizational_unit)|[Management Groups](https://docs.microsoft.com/en-us/azure/governance/management-groups/)|[Management Groups](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/management_group)|NA
Level 2|[Account](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts.html)|[Organizations Account](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/organizations_account)|[Subscriptions](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/decision-guides/subscriptions/)|[Subscription](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subscription)|[Cluster](https://kubernetes.io/docs/concepts/architecture/)
Level 3|[Resource Group](https://docs.aws.amazon.com/ARG/latest/userguide/welcome.html)|[Resource Group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/resourcegroups_group)|[Resource Group](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/overview#resource-groups)|[Resource Group](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group)|[Namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
Policy for Quota, Limits, Security|[Organizations Policy](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies.html)|[Organizations Policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/organizations_policy)|[Azure Policy](https://azure.microsoft.com/services/azure-policy/)|[Azure Policy](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/policy_definition)|[Resource Quota, Limit Ranges, Pod Security Policy, etc.](https://kubernetes.io/docs/concepts/policy/)
Virtual Machines|[EC2 Instance](https://aws.amazon.com/ec2/)|[EC2 Instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)|[Virtual Machine](https://azure.microsoft.com/services/virtual-machines/)|[Virtual Machine](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine)|[Pod](https://kubernetes.io/docs/concepts/workloads/pods/)
Batch Jobs|[Batch](https://aws.amazon.com/batch/)|[Batch](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/batch_job_definition)|[Batch](https://azure.microsoft.com/services/batch/)|[Batch](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/batch_pool)|[Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
Virtual Machine Scaling|[Auto Scaling](https://aws.amazon.com/autoscaling/)|[Auto Scaling Group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/autoscaling_group)|[Virtual Machine Scale Sets](https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-overview)|[Virtual Machine Scale Set](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_scale_set)|[Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

Type|Description|AWS|Azure
-|-|-|-
Compute|Container Orchestration|https://aws.amazon.com/ecs/ https://aws.amazon.com/fargate/|https://azure.microsoft.com/services/container-instances/
Compute|Container Image Registry|https://aws.amazon.com/ecr/|https://azure.microsoft.com/services/container-registry/
Compute|Kubernetes Container Orchestration|https://aws.amazon.com/eks/|https://azure.microsoft.com/services/kubernetes-service/
Compute|Virtual Machine,Container Single Mesh Networking|https://aws.amazon.com/app-mesh/|https://docs.microsoft.com/en-us/azure/aks/servicemesh-osm-about
Compute|Serverless|https://aws.amazon.com/lambda/|https://azure.microsoft.com/services/functions/
Compute|Serverless Orchestration|https://aws.amazon.com/step-functions/|https://azure.microsoft.com/services/logic-apps/
Compute|Virtual Desktop|https://aws.amazon.com/workspaces|https://docs.microsoft.com/en-us/azure/virtual-desktop/
Application|Application Runtime as a Service|https://aws.amazon.com/elasticbeanstalk/|https://azure.microsoft.com/services/app-service
Application|Application API Gateway|https://aws.amazon.com/api-gateway/|https://azure.microsoft.com/services/api-management/
Application|Content Delivery Network for Audio, Video, etc.|https://aws.amazon.com/cloudfront/|https://azure.microsoft.com/services/cdn/
Network|Virtual Networking|https://aws.amazon.com/vpc/|https://azure.microsoft.com/services/virtual-network/
Network|Subnet|[Subnet](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Subnets.html)|https://docs.microsoft.com/en-us/azure/virtual-network/concepts-and-best-practices|
Network|Virtual NIC|[Elastic Network Interface](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html)|https://docs.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface
Network|Cross Premises Connectivity|[VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)|https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways
Network|Virtual WAN|https://aws.amazon.com/transit-gateway|https://docs.microsoft.com/en-us/azure/virtual-wan
Network|Direct Connection|https://aws.amazon.com/directconnect/|https://azure.microsoft.com/services/expressroute/
Network|L4 TCP/UDP/ICMP Load Balancer|[Network ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)|https://azure.microsoft.com/services/load-balancer/
Network|L7 HTTP/HTTPS Load Balancer|[Application ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)|https://azure.microsoft.com/services/application-gateway/
Network|Globally Load Balance using DNS|https://aws.amazon.com/route53/|https://azure.microsoft.com/services/dns/ https://azure.microsoft.com/services/traffic-manager/
Network|Globally Load Balance using Cloud Provider Network|https://aws.amazon.com/global-accelerator/|https://azure.microsoft.com/services/frontdoor/ https://docs.microsoft.com/en-us/azure/load-balancer/cross-region-overview
Storage|Block|https://aws.amazon.com/ebs/|https://azure.microsoft.com/services/storage/disks/
Storage|File|https://aws.amazon.com/efs/|https://azure.microsoft.com/services/storage/files/
Storage|Object|https://aws.amazon.com/s3/|https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction
Storage|Archive|https://aws.amazon.com/s3/storage-classes|https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blob-storage-tiers
Storage|Backup as a Service|https://aws.amazon.com/backup/|https://azure.microsoft.com/services/backup/
Storage|Access Cloud Storage from On Premise|https://aws.amazon.com/storagegateway/|https://azure.microsoft.com/services/storsimple/
Storage|Sync Data to and from different Cloud Storages and On Premise|https://aws.amazon.com/datasync/|https://docs.microsoft.com/en-us/azure/storage/files/storage-sync-files-planning



