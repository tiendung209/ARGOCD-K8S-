Thư mục này chứa toàn bộ tài liệu và file cấu hình manifest triển khai ứng dụng `mini-webapp` lên Kubernetes theo mô hình GitOps.

## 1. Cấu Trúc Thư Mục
* `deployment.yaml`: Khai báo 2 bản sao (replicas) ứng dụng Nginx demo.
* `service.yaml`: Dịch vụ nội bộ ClusterIP kết nối tới các Pods.
* `ingress.yaml`: Cấu hình định tuyến tên miền `exam.local` vào Service.
* `argocd-application.yaml`: Khai báo ArgoCD Application cho luồng GitOps.
* `report.txt`: Báo cáo lý thuyết và các kịch bản xử lý lỗi.

