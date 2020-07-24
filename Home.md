## 新規プロジェクトの立ち上げ方

1. 新規プロジェクト管理用のGmailアカウント `newprojectexample@gmail.com` の作成
1. Gmailアカウントに２段階認証を設定
1. AWS Organizations にAWSルートアカウントでログインして組織 `newproject` を作成
1. 作成した組織にGmailアカウント `newprojectexample@gmail.com` を追加する
1. AWS に `newprojectexample@gmail.com` でルートサインインを試みてパスワードを忘れたからパスワードリセットする
1. AWSアカウントでMFA認証を設定
1. GitHubに `newprojectexample@gmail.com` でサインアップ
1. GitHubアカウントでMFA認証を設定
1. GitHubに組織 `newproject` を作成
1. `dashboard` など適当なプライベートリポジトリを作成してプロジェクト内のプロダクトとアカウントを管理する