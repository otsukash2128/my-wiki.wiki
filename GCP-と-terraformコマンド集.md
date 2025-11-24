Welcome to the my-wiki wiki!

### Terraform 用サービスアカウントの作成
`gcloud iam service-accounts create terraform \
--display-name="terraform" \
--project=${PROJECT}`

### Terraform 用サービスアカウントに IAM ロールを付与
```
gcloud organizations add-iam-policy-binding ${ORGID} \
--member="serviceAccount:terraform@${PROJECT}.iam.gserviceaccount.com" \
--role="roles/storage.admin" && \

gcloud organizations add-iam-policy-binding ${ORGID} \
--member="serviceAccount:terraform@${PROJECT}.iam.gserviceaccount.com" \
--role="roles/orgpolicy.policyAdmin" 
```

### iamリスト一覧
```
gcloud iam service-accounts list
```

### iam権限確認
```
gcloud iam service-accounts get-iam-policy <サービスアカウント>
```


### Google Cloud での認証
```
gcloud auth application-default login
```

### サーバレスVPCアクセスの一覧
```
gcloud compute networks vpc-access connectors list --project=carbide-calling-458108-u7 --region=asia-northeast1
```

### VPC削除
```
gcloud compute networks vpc-access connectors delete [CONNECTOR_NAME] --region=asia-northeast1
```

***

### 初期化
`Terraform has been successfully initialized!` と表示されれば成功
```
terraform init
```

### ドライラン
```
terraform plan
```

### 適用
```
terraform apply -auto-approve
```

### 作成したリソースの削除(確認)
```
terraform plan -destroy
```

### 作成したリソースの削除
```
terraform destroy -auto-approve
```