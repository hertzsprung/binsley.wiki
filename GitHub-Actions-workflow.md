The [default GitHub Actions workflow] connects to AWS using [OIDC].
A job declares an [environment], which is associated with an AWS account using the [`AWS_ACCOUNT_ID` environment variable][binsley-environments].
An OIDC provider is configured in each AWS account to allow access from the associated environment, using the `GitHubActionRole` construct from [cdk-pipelines-github].

[binsley-environments]: /hertzsprung/binsley/tree/main/runbooks/github-environments.md
[cdk-pipelines-github]: /cdklabs/cdk-pipelines-github
[default GitHub Actions workflow]: /hertzsprung/binsley/tree/main/.github/workflows/default.yaml
[environment]: https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment#about-environments
[OIDC]: https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services