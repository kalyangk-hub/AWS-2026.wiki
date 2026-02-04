# Identity and Access Management

IAM can contain Users and Groups. Groups cannot contain another groups, instead only allowed to have Users.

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
Medium
Medium
 +1
When to Use Principal
The Principal element is mandatory in certain types of policies but prohibited in others: 
Required in Resource-Based Policies: Policies attached directly to a resource (e.g., S3 bucket policies, KMS key policies, or IAM Role Trust Policies) must have a Principal to specify who can access that resource.
Prohibited in Identity-Based Policies: Policies you attach to a specific IAM User, Group, or Role cannot include the Principal element. In these cases, the principal is implicitly the entity the policy is attached to. 
Medium
Medium
 +3
Types of Principals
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
 +7
Key Technical Behaviors
Unique IDs: If you delete an IAM user or role mentioned in a resource policy, AWS replaces the ARN with a unique ID (e.g., AIDA... or AROA...) to prevent a new user with the same name from gaining unintended access.
Cross-Account Access: To allow an identity in Account A to access a resource in Account B, you must specify the principal in Account B's resource policy and grant permissions in Account A's identity policy.
No Partial Wildcards: You cannot use a wildcard to match part of a name (e.g., user/Alice* is invalid in a Principal field)
