# Staging area for docs
Please don't use the wiki to actually document things. This is really just a staging area for things that should be properly documented.

## AWS

**IAM service roles**: The service role is how we get IAM credentials into a service. This is what makes it so you don't have to set AWS_ACCESS_KEY_ID et al in your container that's running in fargate. In terraform, the way you do this is to define a policy document and attach it to a role:
```
data "aws_iam_policy_document" "default" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = [<service name>]
    }
  }
}
resource "aws_iam_role" "default" {
  name               = "some-role"
  assume_role_policy = data.aws_iam_policy_document.default.json
}
```
The `<service name>` in the policy document is the name of an AWS service. Sadly, there's no list anywhere that has all these. Your best bet will be to google for something like "ecs service role" or "lambda service role". The one we use the most is the `ecs-tasks.amazonaws.com` service. If you look at the docs you may also see mentioned the `ecs.amazonaws.com` service. This is only used for EC2-based ECS containers, of which we have none and likely won't.

The easiest way to think about this is to say that you are allowing some AWS service to assume a given role. When you run the service it will have this role's credentials set in the environment and thus have access to whatever that role has access to.

**Fargate task and execution roles**: A fargate container must have an execution role; it may have a task role. The execution role is what allows the service to start up the container. The service name (see above section on service roles) for both roles is `ecs-tasks.amazonaws.com`. The execution role at minimum must have the permissions defined in the following policy: `arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy`. The easiest way to do this in terrform would be something like this:
```
data "aws_iam_policy" "default" {
  arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}
resource "aws_iam_role_policy_attachment" "default" {
  role       = aws_iam_role.myrole.name
  policy_arn = data.aws_iam_policy.default.arn
}
```
The only other permissions I've needed to attach to the execution role are any permissions to read any SSM secrets passed into the container's environment variables. This can be done by attaching a policy statement like:
```
data "aws_iam_policy_document" "default" {
  statement {
    actions = ["ssm:GetParameters"]
    resources = [
      aws_ssm_parameter.default_1.arn,
      aws_ssm_parameter.default_2.arn,
    ]
  }
}
```
The task role is optional. While the execution role is used for starting the container, the task role is what the container itself will run under. If your containerized application needs any specific permissions to access AWS services like S3, Elasticache, etc. this the role you should attach those permissions to.
