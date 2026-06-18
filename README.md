# Báo cáo Lab 16 — Phương án CPU thay thế (LightGBM)
**Sinh viên:** DoanThiThuLinh — 2A202600964  
**Ngày thực hiện:** 18/06/2026  
**Region:** us-east-1  

---

## 1. Lý do dùng CPU thay GPU

Tài khoản AWS mới bị giới hạn quota GPU ở mức 0 vCPU cho dòng G/VT instances.
Yêu cầu tăng quota cho `g4dn.xlarge` bị từ chối do tài khoản Free Tier.
Vì vậy chuyển sang phương án CPU với instance `t3.micro` theo hướng dẫn Phần 7 của Lab.

---

## 2. Thay đổi cấu hình Terraform

| Tham số | Gốc (GPU) | Thay thế (CPU) |
|---|---|---|
| Instance type | `g4dn.xlarge` | `t3.micro` |
| AMI | Deep Learning Base OSS Nvidia Driver GPU AMI | Ubuntu 22.04 (`ami-0d7405d05f836d0d4`) |
| Volume size | 150 GB | 30 GB (Free Tier limit) |
| Model serving | vLLM + Docker (google/gemma-4-E2B-it) | LightGBM (Python) |

---

## 3. Kiến trúc triển khai

- **VPC:** 10.0.0.0/16 (2 public subnet, 2 private subnet)
- **Bastion Host:** t3.micro tại Public Subnet — dùng để truy cập CPU node
- **CPU Node (AI-Inference-Node):** t3.micro tại Private Subnet — chạy LightGBM
- **NAT Gateway:** Cho phép Private Subnet kết nối internet để cài packages
- **Application Load Balancer:** Nhận request port 80, forward vào port 8000

---

## 4. Kết quả Benchmark LightGBM trên t3.micro

- **Dataset:** 100,000 samples, 30 features (sklearn make_classification)
- **Framework:** LightGBM 4.6.0, scikit-learn 1.7.2, Python 3.10
- **Instance:** t3.micro, Ubuntu 22.04 LTS, us-east-1a

| Metric | Kết quả |
|---|---|
| Thời gian load data | 0.0 giây |
| Thời gian training | **2.41 giây** |
| Best iteration | 64 |
| AUC-ROC | **0.9488** |
| Accuracy | **87.48%** |
| F1-Score | 0.8773 |
| Precision | 0.8586 |
| Recall | 0.8968 |
| Inference latency (1 row) | **0.215 ms** |
| Inference throughput (1000 rows) | **2.251 ms** |

---

## 5. Chi phí AWS (us-east-1)

| Dịch vụ | Instance | Chi phí/giờ |
|---|---|---|
| EC2 — CPU Node | t3.micro | $0.00 (Free Tier) |
| EC2 — Bastion | t3.micro | $0.00 (Free Tier) |
| NAT Gateway | — | ~$0.045 |
| ALB | Application Load Balancer | ~$0.008 |
| EBS 30GB | gp3 | $0.00 (Free Tier) |
| **Tổng ước tính** | | **~$0.053/giờ** |

> **Ghi chú:** AWS Billing hiển thị $0.00 tại thời điểm chụp màn hình do phần lớn tài nguyên thuộc Free Tier (EC2 t3.micro, EBS 30GB). NAT Gateway và ALB phát sinh chi phí nhỏ (~$0.05-0.10) nhưng AWS Billing chưa cập nhật tại thời điểm ghi nhận.

---

## 6. Nhận xét và So sánh

**So sánh CPU vs GPU:**
- GPU `g4dn.xlarge`: phù hợp cho LLM inference (vLLM), chi phí ~$0.526/giờ, cần quota đặc biệt
- CPU `t3.micro`: phù hợp cho ML truyền thống (LightGBM), chi phí ~$0.00 (Free Tier), không cần quota

**Kết quả đạt được:**
- LightGBM đạt AUC-ROC **0.9488** — mô hình phân loại chất lượng cao
- Training time **2.41 giây** — rất nhanh ngay cả trên CPU nhỏ
- Inference latency **0.215ms/request** — đủ đáp ứng production workload

---

## 7. Kết luận

Phương án CPU + LightGBM là giải pháp hợp lệ khi không có quota GPU.
Quy trình đầy đủ đã được thực hiện: **Terraform IaC → Cloud instance → Training → Inference → Billing check**.
Toàn bộ tài nguyên đã được dọn dẹp bằng `terraform destroy` sau khi hoàn thành lab, tránh phát sinh chi phí thêm.
