# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Phạm Nguyên Vũ — 2A202603436 |
| Cloud và cách triển khai | AWS CLI + CloudFormation, ECS Fargate |
| Tên lab và Region | `day16-2a202603436`, `us-east-1` |
| Release, provider và model | `v1`, `openai`, `gpt-4.1-mini` |
| Image digest | `sha256:92ee715ec8138e5d8299bcf8f5b3e5fc94e8e8554caa95a5c3e2f6e3b45d7534` |

## Deploy và kiểm chứng API

```text
Successfully created/updated stack - day16-2a202603436
Deployed v1 (sha256:92ee715ec8138e5d8299bcf8f5b3e5fc94e8e8554caa95a5c3e2f6e3b45d7534).
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "a1083cef7e844ad18875988de406392f", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước: sử dụng ECR để lưu trữ image, ECS để lên lịch dịch vụ, Fargate cung cấp compute và CloudWatch nhận log."}
```

## Đối chiếu log

CloudWatch ghi nhận `GET /healthz`, `GET /version` và `POST /chat` đều trả HTTP 200. Dòng dưới đây có cùng `request_id` và release với kết quả verify. Lượt gọi có một tool call và độ trễ 3698 ms.

```text
2026-11-30T10:30:44.201000+00:00 INFO: chat_ok request_id=a1083cef7e844ad18875988de406392f version=v1 latency_ms=3698 tool_calls=1
```

## Danh tính, đường request và secret

Tôi dùng danh tính IAM trên tài khoản AWS cá nhân để chạy AWS CLI và triển khai stack CloudFormation. Khi task khởi động, ECS dùng task execution role để kéo image từ ECR, ghi log vào CloudWatch và đọc secret của lab từ AWS Secrets Manager. ECS đưa giá trị secret vào container qua biến môi trường `LLM_API_KEY`.

Request từ máy tôi đi đến địa chỉ IPv4 công cộng của task Fargate qua cổng TCP 8080. Security group chỉ cho phép IPv4 được cấu hình qua `STUDENT_CIDR`. Container nhận request tại `/chat`, gọi API OpenAI qua HTTPS và trả kết quả cho client.

## Dọn tài nguyên

Lab `day16-2a202603436` ở `us-east-1`.

- Stack · `./aws/lab.sh destroy` đã hoàn tất. Bằng chứng từ terminal: `cleanup_ok lab=day16-2a202603436`.
- Secret LLM · `aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"`. AWS đã lên lịch xóa secret. Kết quả lệnh có `"DeletionDate": "2026-12-30T10:38:34.786000+00:00"`.

## Phần tự chọn hoặc lỗi còn gặp

Lần đầu chạy script trong WSL gặp lỗi `bash\r` do file Bash dùng xuống dòng CRLF. Sau khi chuyển các script sang LF, tôi tạo secret, deploy và kiểm chứng thành công.
