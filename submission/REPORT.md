# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | LÊ DANH GIANG - 2A202603912 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh`, CloudFormation + ECR + ECS Fargate + CloudWatch) |
| Tên lab và Region | `day16-2a202603912` · `ap-southeast-2` |
| Release, provider và model | `v1`, `gemini`, `gemini-3.1-flash-lite` |
| Image digest | `sha256:e4909f76ede83eb7938ed169c5f9c487e5d3d01f03e9338605392fd62795c3aa` |

## Deploy và kiểm chứng API

- **Lệnh tạo secret & triển khai:**
  ```bash
  export AWS_PROFILE=day16
  export AWS_REGION=ap-southeast-2
  export LAB_NAME=day16-2a202603912
  export STUDENT_CIDR="58.186.66.25/32"
  export AWS_LLM_SECRET_ARN="$(./aws/lab.sh create-secret)"
  ./aws/lab.sh deploy v1
  ```
- **Xác nhận tạo secret & deploy thành công:**
  ```text
  AWS_LLM_SECRET_ARN=arn:aws:secretsmanager:ap-southeast-2:<AWS_ACCOUNT_ID>:secret:day16/day16-2a202603912/llm-api-key/gemini-0e3wKV
  Successfully created/updated stack - day16-2a202603912
  Deployed v1 (sha256:e4909f76ede83eb7938ed169c5f9c487e5d3d01f03e9338605392fd62795c3aa). Run aws/lab.sh endpoint to get the task URL.
  ```
- **Bằng chứng dịch vụ ECS Fargate đang chạy trên cloud:**
  ```json
  {
      "serviceName": "chatbot",
      "status": "ACTIVE",
      "runningCount": 1,
      "desiredCount": 1,
      "taskDefinition": "arn:aws:ecs:ap-southeast-2:<AWS_ACCOUNT_ID>:task-definition/day16-2a202603912:1"
  }
  {
      "lastStatus": "RUNNING",
      "healthStatus": "HEALTHY",
      "taskDefinitionArn": "arn:aws:ecs:ap-southeast-2:<AWS_ACCOUNT_ID>:task-definition/day16-2a202603912:1"
  }
  ```
- **Kết quả kiểm chứng API (`./aws/lab.sh verify`):**
  ```text
  DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "a65029a4c78c4af4b51b1cc0a439aa0f", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên AWS (sử dụng ECS/Fargate) bao gồm:\n\n1.  **Lưu trữ hình ảnh (ECR):** Đẩy Docker image của chatbot lên Amazon Elastic Container Registry (ECR).\n2.  **Lên lịch dịch vụ (ECS):** Cấu hình Amazon ECS để điều phối và chạy các container.\n3.  **Tính toán (Fargate):** Sử dụng AWS Fargate để cung cấp tài nguyên tính toán (compute) mà không cần quản lý máy chủ.\n4.  **Giám sát (CloudWatch):** Theo dõi log của chatbot thông qua Amazon CloudWatch để xử lý sự cố."}
  ```

## Đối chiếu log

- **Lệnh đọc log CloudWatch (`LogGroup: /ecs/day16-2a202603912`):** `./aws/lab.sh logs`
- **Dòng log khớp `request_id`:**
  ```text
  2026-11-30T12:56:54.816000+00:00 ecs/chatbot/1241899f511b45c08be7de2e78aa6184 INFO:     chat_ok request_id=a65029a4c78c4af4b51b1cc0a439aa0f version=v1 latency_ms=3931 tool_calls=1
  2026-11-30T12:56:54.816000+00:00 ecs/chatbot/1241899f511b45c08be7de2e78aa6184 INFO:     58.186.66.25:63276 - "POST /chat HTTP/1.1" 200 OK
  ```
- **Đối chiếu các trường:**
  - `request_id`: `a65029a4c78c4af4b51b1cc0a439aa0f` (khớp 100% giữa phản hồi `DAY16_SMOKE` ở CP2 và log CloudWatch ở CP3)
  - `version` (release): `v1`
  - `latency_ms`: `3931`
  - `tool_calls`: `1` (agent đã gọi tool `lookup_lab_topic` trước khi trả lời)

## Danh tính, đường request và secret

- **Danh tính triển khai vs danh tính runtime:**
  - **Danh tính deploy:** IAM User cá nhân `day16-2a202603912` (gắn policy `AdministratorAccess`, dùng qua profile CLI `day16`) thực hiện tạo secret, push image lên ECR và triển khai stack CloudFormation (`VPC`, `ECS`, `ECR`, `CloudWatch`, `IAM`).
  - **Danh tính runtime:** ECS **Task Execution Role** do CloudFormation tạo riêng cho lab với quyền tối thiểu: kéo image từ đúng ECR repository của stack (`day16-2a202603912`), ghi log vào log group `/ecs/day16-2a202603912`, và đọc đúng ARN secret chứa LLM API key (`secretsmanager:GetSecretValue` giới hạn trên ARN `AWS_LLM_SECRET_ARN`). Container ứng dụng chỉ gọi HTTPS ra ngoài nên không cần ECS Task Role riêng.
- **Đường đi của request:**
  - Máy học viên (`58.186.66.25/32`) → Internet → Public IPv4 của Fargate task trên cổng TCP `8080` (`http://16.176.162.123:8080`, được Security Group lọc chỉ mở cổng `8080` cho `STUDENT_CIDR`) → FastAPI (`/healthz`, `/version`, `/chat`) trong container → LangChain agent gọi HTTPS outbound tới Gemini API và trả response về client.
- **Cách runtime nhận secret:**
  - Học viên tự tạo secret trong AWS Secrets Manager bằng `./aws/lab.sh create-secret` từ `.env` (`day16/day16-2a202603912/llm-api-key/gemini`).
  - Khi Fargate khởi động task, ECS dùng Task Execution Role đọc giá trị từ secret theo `AWS_LLM_SECRET_ARN` và inject vào biến môi trường `LLM_API_KEY` của container thông qua mục `Secrets` trong Task Definition; giá trị key không nằm trong Docker image và không bị ghi ra CloudWatch logs.

## Dọn tài nguyên

- **Lệnh thu hồi đã chạy (`LAB_NAME=day16-2a202603912`, `AWS_REGION=ap-southeast-2`):**
  ```bash
  ./aws/lab.sh destroy
  aws secretsmanager delete-secret --region ap-southeast-2 \
    --secret-id "arn:aws:secretsmanager:ap-southeast-2:<AWS_ACCOUNT_ID>:secret:day16/day16-2a202603912/llm-api-key/gemini-0e3wKV"
  ```
- **Bằng chứng thu hồi stack CloudFormation (`ECS`, `ECR`, `CloudWatch`, `VPC`):**
  ```text
  cleanup_ok lab=day16-2a202603912
  ```
- **Bằng chứng xóa secret tự tạo trong AWS Secrets Manager:**
  ```json
  {
      "ARN": "arn:aws:secretsmanager:ap-southeast-2:<AWS_ACCOUNT_ID>:secret:day16/day16-2a202603912/llm-api-key/gemini-0e3wKV",
      "Name": "day16/day16-2a202603912/llm-api-key/gemini",
      "DeletionDate": "2026-12-30T19:59:38.549000+07:00"
  }
  ```

## Phần tự chọn hoặc lỗi còn gặp

- **Ghi chú môi trường tài khoản AWS Free Plan:** Tài khoản AWS Free Plan chỉ mở dịch vụ tại region `ap-southeast-2` (bị SCP `p-vz3vfgei` từ chối ở `us-east-1`), nên toàn bộ lượt chạy từ CP0 đến CP4 được thực hiện nhất quán tại `ap-southeast-2` (Sydney).
- **L4 tự chọn:** Không thực hiện phần tự chọn `v1 → v2 → v1`.
