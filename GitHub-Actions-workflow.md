The [default GitHub Actions workflow] connects to AWS using [OIDC].
A job declares an [environment], which is associated with an AWS account using the [`AWS_ACCOUNT_ID` environment variable][binsley-environments].
An OIDC provider is configured in each AWS account to allow access from the associated environment, using the `GitHubActionRole` construct from [cdk-pipelines-github].
A job assumes the `GitHubActions` role in its associated AWS account via the OIDC provider, using [configure-aws-credentials] and [AssumeRoleWithWebIdentity].
The `GitHubActions` role is allowed to assume any [CDK role].

[AssumeRoleWithWebIdentity]: https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html
[binsley-environments]: /hertzsprung/binsley/tree/main/runbooks/github-environments.md
[cdk-pipelines-github]: /cdklabs/cdk-pipelines-github
[CDK role]: https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html#bootstrapping-contract
[configure-aws-credentials]: https://github.com/aws-actions/configure-aws-credentials?tab=readme-ov-file#OIDC
[default GitHub Actions workflow]: /hertzsprung/binsley/tree/main/.github/workflows/default.yaml
[environment]: https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment#about-environments
[OIDC]: https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services