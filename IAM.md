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

