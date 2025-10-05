# Calculator Demo for CodeArtifact

CodeArtifactにアップロードするPythonパッケージのデモプロジェクトです。

## 使用方法

```python
from calculator import Calculator

calc = Calculator()
print(calc.add(2, 3))      # 5
print(calc.subtract(5, 2)) # 3
print(calc.multiply(3, 4)) # 12
print(calc.divide(8, 2))   # 4.0
```

## CodeBuild環境変数

- `DOMAIN_NAME`: CodeArtifactドメイン名
- `REPOSITORY_NAME`: CodeArtifactリポジトリ名

## CodeBuild IAM権限

CodeBuildのサービスロールに以下の権限が必要です：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "codeartifact:GetAuthorizationToken",
                "codeartifact:GetRepositoryEndpoint",
                "codeartifact:ReadFromRepository",
                "codeartifact:PublishPackageVersion"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "sts:GetServiceBearerToken",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "sts:AWSServiceName": "codeartifact.amazonaws.com"
                }
            }
        }
    ]
}
```