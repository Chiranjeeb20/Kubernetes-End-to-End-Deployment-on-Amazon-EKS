# AWS EKS 


## Understanding Kubernetes Fundamentals

### 1 EKS vs. Self-Managed Kubernetes: Pros and Cons

1. EKS (Amazon Elastic Kubernetes Service)
Pros:

    Managed Control Plane: EKS takes care of managing the Kubernetes control plane components, such as the API server, controller manager, and etcd. AWS handles upgrades, patches, and ensures high availability of the control plane.

    Automated Updates: EKS automatically updates the Kubernetes version, eliminating the need for manual intervention and ensuring that the cluster stays up-to-date with the latest features and security patches.

    Scalability: EKS can automatically scale the Kubernetes control plane based on demand, ensuring the cluster remains responsive as the workload increases.

    AWS Integration: EKS seamlessly integrates with various AWS services, such as AWS IAM for authentication and authorization, Amazon VPC for networking, and AWS Load Balancers for service exposure.

    Security and Compliance: EKS is designed to meet various security standards and compliance requirements, providing a secure and compliant environment for running containerized workloads.

    Monitoring and Logging: EKS integrates with AWS CloudWatch for monitoring cluster health and performance metrics, making it easier to track and troubleshoot issues.

    Ecosystem and Community: Being a managed service, EKS benefits from continuous improvement, support, and contributions from the broader Kubernetes community.

Cons:

    Cost: EKS is a managed service, and this convenience comes at a cost. Running an EKS cluster may be more expensive compared to self-managed Kubernetes, especially for large-scale deployments.

    Less Control: While EKS provides a great deal of automation, it also means that you have less control over the underlying infrastructure and some Kubernetes configurations.

### Self-Managed Kubernetes on EC2 Instances
Pros:

    Cost-Effective: Self-managed Kubernetes allows you to take advantage of EC2 spot instances and reserved instances, potentially reducing the overall cost of running Kubernetes clusters.

    Flexibility: With self-managed Kubernetes, you have full control over the cluster's configuration and infrastructure, enabling customization and optimization for specific use cases.

    EKS-Compatible: Self-managed Kubernetes on AWS can still leverage various AWS services and features, enabling integration with existing AWS resources.

    Experimental Features: Self-managed Kubernetes allows you to experiment with the latest Kubernetes features and versions before they are officially supported by EKS.

Cons:

    Complexity: Setting up and managing a self-managed Kubernetes cluster can be complex and time-consuming, especially for those new to Kubernetes or AWS.

    Maintenance Overhead: Self-managed clusters require manual management of Kubernetes control plane updates, patches, and high availability.

    Scaling Challenges: Scaling the control plane of a self-managed cluster can be challenging, and it requires careful planning to ensure high availability during scaling events.

    Security and Compliance: Self-managed clusters may require additional effort to implement best practices for security and compliance compared to EKS, which comes with some built-in security features.

    Lack of Automation: Self-managed Kubernetes requires more manual intervention and scripting for certain operations, which can increase the risk of human error.

## Setting up AWS Environment for EKS

## 2.1 Creating an AWS Account and Setting up IAM Users

Creating an AWS account is the first step to access and utilize AWS services, including Amazon Elastic Kubernetes Service (EKS).

1. **Create an AWS Account**:
  
2. **Access AWS Management Console**:
   
3. **Set up Multi-Factor Authentication (MFA)**
 
4. **Create IAM Users**:

5. **Access Keys (for Programmatic Access)**:

## 2.2 Configuring the AWS CLI and kubectl

With IAM users set up, we can now configure the AWS CLI and kubectl on our local machine to interact with AWS services and EKS clusters:

1. **Installing the AWS CLI**
  
2. **Configuring AWS CLI Credentials**

3. **Installing kubectl**
 
4. **Configuring kubectl for EKS**

## 2.3 Preparing Networking and Security Groups for EKS

Before launching an EKS cluster, we need to prepare the networking and security groups to ensure proper communication and security within the cluster:

1. **Creating an Amazon VPC (Virtual Private Cloud)**

2. **Configuring Security Groups**

2.1 **Create a Security Group**


2.2 **Inbound Rules**

2.3 **Outbound Rules**

2.4 **Security Group IDs**

2.5 **Attach Security Group to EKS Worker Nodes**

Configuring Security Groups ensures that only the necessary traffic is allowed to and from our EKS worker nodes, enhancing the security of your EKS cluster.

3. **Setting Up Internet Gateway (IGW)**

An **Internet Gateway (IGW)** is a horizontally scaled, redundant, and highly available AWS resource that allows communication between your VPC and the internet. To enable EKS worker nodes to access the internet for tasks like pulling container images, you need to set up an Internet Gateway in your VPC. Here's how to do it:

1. **Create an Internet Gateway**

2. **Attach Internet Gateway to VPC**

3. **Update Route Tables**

By setting up an Internet Gateway and updating the Route Tables, we provide internet access to our EKS worker nodes, enabling them to interact with external resources like container registries and external services.

4. **Configuring IAM Policies**

**Identity and Access Management (IAM)** is a service in AWS that allows you to manage access to AWS resources securely. IAM policies define permissions that specify what actions are allowed or denied on specific AWS resources. For your EKS cluster, you'll need to configure IAM policies to grant necessary permissions to your worker nodes and other resources.

4.1 **Create a Custom IAM Policy**

4.2 **Attach the IAM Policy to IAM Roles**

4.3 **Update EKS Worker Node Launch Configuration**

By configuring IAM policies and associating them with IAM roles, we grant specific permissions to our EKS worker nodes, ensuring they can interact with AWS resources as needed while maintaining security and access control.

By completing these steps, our AWS environment is ready to host an Amazon EKS cluster. We can proceed with creating an EKS cluster using the AWS Management Console or AWS CLI.