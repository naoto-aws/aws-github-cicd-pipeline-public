# aws-github-cicd-pipeline

## プロジェクト概要
このプロジェクトは、GitHubとAWSを連携させたCI/CDパイプラインを構築するためのテンプレートです。CloudFormationを使用して、インフラストラクチャをコードとして管理し、CodePipelineとCodeBuildを活用して自動デプロイを実現します。

---

## 🌐 ブログ記事
このプロジェクトの詳細な解説記事を以下のブログで公開しています。ぜひご覧ください：

[https://nao-navi.com/aws-github-cicd-pipeline/]

---

## 📂 命名規則
リソースの命名規則は以下の形式に従います：
```
<プロジェクト名>-<環境名>-<リソースタイプ>-<役割/目的>-<識別子>
```
- **プロジェクト名**: このプロジェクトではデフォルトで`agcp`を使用。
- **環境名**: `dev`（開発環境）または`prd`（本番環境）。
- **リソースタイプ**: `vpc`, `subnet`, `iam`など、リソースの種類を表します。
- **役割/目的**: リソースの具体的な役割を記述します。
- **識別子**: リソースを一意に識別するための値。

例:
```
agcp-dev-vpc-main
agcp-prd-subnet-public-1a
```

---

## 📂 プロジェクト構成
以下は、プロジェクトのディレクトリ構成と各ファイル/フォルダの役割についての説明です。

```
aws-github-cicd-pipeline/
├── cloudformation/                # CloudFormationテンプレート関連
│   ├── cicd-templates/            # CI/CDパイプラインの設定テンプレート
│   │   ├── buildspec.yaml         # CodeBuildのビルドスクリプト
│   │   ├── codebuild.yaml         # CodeBuildプロジェクトの設定
│   │   ├── iam-roles.yaml         # 必要なIAMロールの定義
│   │   ├── pipeline.yaml          # CodePipelineの設定
│   │   └── root-stack.yaml        # CI/CD全体を統合するルートテンプレート
│   ├── templates/                 # アプリケーションインフラのテンプレート
│   │   ├── root-stack.yaml        # アプリケーション全体のルートテンプレート
│   │   ├── subnet.yaml            # サブネットの設定
│   │   └── vpc.yaml               # VPCの設定
│   └── parameters/                # 環境ごとのパラメータファイル
│       ├── dev/                   # 開発環境用
│       │   └── parameter-dev.json
│       └── prd/                   # 本番環境用
│           └── parameter-prd.json
└── README.md                      # プロジェクトの説明ファイル
```

---

## 📝 各ファイルの説明

### `cloudformation/cicd-templates/`
- **`buildspec.yaml`**    : CodeBuildで実行されるビルドスクリプト。CloudFormationテンプレートのパッケージングやデプロイを行います。
- **`codebuild.yaml`**    : CodeBuildプロジェクトの設定を定義します。
- **`iam-roles.yaml`**    : CI/CDパイプラインで必要なIAMロールを定義します。
- **`pipeline.yaml`**     : CodePipelineの設定を定義します。
- **`root-stack.yaml`**   : CI/CD全体を統合するCloudFormationテンプレートです。

### `cloudformation/templates/`
- **`root-stack.yaml`**   : アプリケーション全体のインフラを統合するテンプレートです。
- **`subnet.yaml`**       : サブネットを作成するテンプレートです。
- **`vpc.yaml`**          : VPCを作成するテンプレートです。

### `cloudformation/parameters/`
- **`parameter-dev.json`**: 開発環境用のパラメータファイル。
- **`parameter-prd.json`**: 本番環境用のパラメータファイル。


---

## 📚 参考資料
- [AWS CloudFormation ドキュメント](https://docs.aws.amazon.com/cloudformation/index.html)
- [AWS CodePipeline ドキュメント](https://docs.aws.amazon.com/codepipeline/index.html)
- [AWS CodeBuild ドキュメント](https://docs.aws.amazon.com/codebuild/index.html)