# Identity and Access Management

<img width="1106" height="550" alt="image" src="https://github.com/user-attachments/assets/1a1ab548-6630-49a6-8eec-07812d5dc5f7" />


IAM can contain Users and Groups. Groups cannot contain another groups, instead only allowed to have Users.


<img width="1106" height="550" alt="image" src="https://github.com/user-attachments/assets/a674dae2-86c9-49e8-abde-f19d5e4aa1a5" />

## User Groups
<img width="1148" height="608" alt="image" src="https://github.com/user-attachments/assets/c2ec2c1b-ccf8-4900-85f6-03e414fce079" />


## IAM Permissions
* Users or Groups can be assigned JSON documents called **Policies**
* These policies define the **permissions** of the users
* In AWS, you apply the **least privilege principle**, don't give more permissions than a user needs.

## IAM Policy structure
<img width="1106" height="562" alt="image" src="https://github.com/user-attachments/assets/bb40eebb-03ba-44f1-8d28-86d84e5e4cec" />



Element | Description | Required?
-- | -- | --
Sid | An optional statement identifier for a specific statement. Useful for reference and debugging [1]. | No
Effect | Determines whether the statement **Allow**s or **Deny**s access to a resource. This is crucial for overriding permissions [1, 2]. | Yes
Principal | The entity (user, service, or AWS account) that is allowed or denied access. This is used in resource-based policies (like S3 bucket policies) but generally not in identity-based policies [2]. | No (in identity policies)
Action | Specifies the specific AWS operations (e.g., ec2:RunInstances, s3:GetObject) that are allowed or denied [1, 2]. | Yes
Resource | Identifies the AWS resources the action applies to. Resources are specified using an Amazon Resource Name (ARN) [1, 2]. You can use a wildcard (*) to indicate all resources. | Yes
Condition | Optional advanced logic that defines when a policy is in effect (e.g., "allow access only if the request comes from a specific IP address" or "during a specific time of day") [1, 2].

## Principal

In AWS IAM, the Principal element defines "who" or "what" is allowed or denied access. It is the "actor" in an AWS request. 

### When to Use Principal
The Principal element is mandatory in certain types of policies but prohibited in others: 
Required in Resource-Based Policies: Policies attached directly to a resource (e.g., S3 bucket policies, KMS key policies, or IAM Role Trust Policies) must have a Principal to specify who can access that resource.
Prohibited in Identity-Based Policies: Policies you attach to a specific IAM User, Group, or Role cannot include the Principal element. In these cases, the principal is implicitly the entity the policy is attached to. 

### Types of Principals
You can define several types of entities in the Principal block: 
AWS Accounts: Grants access to an entire account. This allows the administrator of that account to further delegate permissions to their own users.
Example: "Principal": { "AWS": "arn:aws:iam::123456789012:root" }
IAM Users or Roles: Grants access to a specific identity.
Example: "Principal": { "AWS": "arn:aws:iam::123456789012:user/Alice" }
AWS Services: Used in trust policies to allow a service (like EC2 or Lambda) to perform actions on your behalf.
Example: "Principal": { "Service": "lambda.amazonaws.com" }
Federated Users: Allows identities from external providers (like Google, GitHub, or OIDC providers) to access AWS.
Example: "Principal": { "Federated": "arn:aws:iam::123456789012:oidc-provider/accounts.google.com" }
Wildcard (Anonymous): "Principal": "*" or "Principal": { "AWS": "*" } grants access to anyone. Warning: This can make your resource public and is highly discouraged for write permissions. 
AWS re:Post
AWS re:Post

### Key Technical Behaviors
Unique IDs: If you delete an IAM user or role mentioned in a resource policy, AWS replaces the ARN with a unique ID (e.g., AIDA... or AROA...) to prevent a new user with the same name from gaining unintended access.
Cross-Account Access: To allow an identity in Account A to access a resource in Account B, you must specify the principal in Account B's resource policy and grant permissions in Account A's identity policy.
No Partial Wildcards: You cannot use a wildcard to match part of a name (e.g., user/Alice* is invalid in a Principal field)


## Explanation - Version 2 
**AWS resource-based policies** and **IAM permissions policies** (more precisely called **identity-based policies**) are two primary ways to grant permissions in AWS Identity and Access Management (**IAM**). They serve similar goals—controlling access—but differ in attachment, focus, and ideal use cases.

### Key Differences

| Aspect                  | Identity-Based Policies (IAM Permissions Policies)                          | Resource-Based Policies                                      |
|-------------------------|-----------------------------------------------------------------------------|--------------------------------------------------------------|
| **Attached to**        | IAM identities: users, groups, or roles                                     | AWS resources (e.g., S3 buckets, SQS queues, Lambda functions, SNS topics, etc.) |
| **Controls**           | What the identity (principal) **can do** — permissions for the user/role    | Who (principals) **can access** the resource and what actions they can perform on it |
| **Policy location**    | Managed in IAM console/service                                              | Attached directly to the resource (often in the resource's console, e.g., S3 bucket policy) |
| **Principal element**  | Specifies actions, resources, conditions (no explicit "Principal" for who gets the permission—it's implicit from attachment) | Explicitly includes a **Principal** element (AWS accounts, users, roles, services, or even "*" for public) |
| **Cross-account access**| Requires assuming a role in the target account (common pattern)           | Directly grants access to principals in other accounts without role assumption |
| **Cross-account simplicity** | User assumes role → temporarily gives up their own permissions for role's | User keeps working in their own account with original credentials |
| **Supported by**       | All IAM-integrated services                                                 | Only specific services (see AWS docs for list: S3, Lambda, SQS, SNS, API Gateway resource policies, etc.) |
| **Policy type**        | Can be AWS managed, customer managed, or inline                            | Always inline (attached directly; no managed resource policies) |
| **Evaluation**         | Permissions are the **union** when both types apply (allow if either permits) | Same evaluation logic; explicit denies override allows |

### When to Use Each

- **Use identity-based policies** (most common/default choice):
  - Managing permissions for your users, groups, or roles in the same account.
  - Applying consistent permissions across many resources (e.g., "Developers can read/write most S3 buckets").
  - Following least privilege within your account.
  - When the service doesn't support resource-based policies (e.g., EC2, DynamoDB in many cases).
  - Scalable for large teams/organizations.

- **Use resource-based policies**:
  - Granting cross-account access without roles (e.g., allowing Account B to read from your S3 bucket).
  - Allowing AWS services to access your resource (e.g., CloudFront accessing S3 origin via OAI/OAC, Lambda invoked by EventBridge).
  - Making a resource public (carefully!) or restricting based on source IP/VPC.
  - Enforcing access controls at the resource level (e.g., "Only this specific role from another account can invoke this Lambda").
  - When you want the resource owner to fully control who accesses it, independent of caller-side IAM policies.

### Important Notes on Evaluation Logic
- AWS evaluates **both** types together for a request.
- An action is allowed if **at least one** policy (identity- or resource-based) explicitly allows it and no explicit deny exists.
- Explicit denies always win.
- Resource-based policies are especially powerful for delegation and cross-account scenarios.

### Quick Examples

**Identity-based (attached to a role):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```
→ The role can read from `my-bucket`.

**Resource-based (S3 bucket policy):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::222222222222:root"},
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```
→ Account 222222222222 can read from the bucket (even without any identity-based permission in their account).

For official details, check the AWS IAM documentation on [identity-based vs resource-based policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_identity-vs-resource.html). This is the clearest canonical source.

Which one are you trying to set up right now—cross-account access, service integration, or something else? I can help refine an example! 🚀

# IAM Roles
* Some AWS services will need to perform actions on your behalf
* These are like user, but **intended to be used by AWS Service**s (unlike physical person)
* Example of scenarions:
When EC2 needs permissions to access some AWS service, it uses EC2 Instance Roles, likewise Lambda Function Roles, CloudFormation Roles etc.,