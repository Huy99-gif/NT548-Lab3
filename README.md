# NT548 - Bài tập thực hành 03

**Xây dựng hệ thống giám sát cho ứng dụng microservices trên Kubernetes với Prometheus, Grafana và Alertmanager**

Môn học: Công nghệ DevOps và Ứng dụng (NT548) - GVHD: ThS. Lê Anh Tuấn

## 1. Tổng quan

Hệ thống chạy hoàn toàn local trên cluster **kind** (3 node), dùng **Cilium** làm CNI và Ingress controller.

| Thành phần | Mô tả | Phiên bản |
|---|---|---|
| kind | Cluster Kubernetes local (1 control-plane, 2 worker) | v0.33.0 |
| Cilium | CNI + Ingress controller (`ingressClassName: cilium`) | chart 1.20.6 |
| kube-prometheus-stack | Prometheus, Alertmanager, Grafana, Node Exporter, kube-state-metrics | chart **96.9.1** (app v0.96.0) |
| cert-manager | Cấp chứng chỉ TLS (ClusterIssuer self-signed) | chart v1.22.0 |
| Ứng dụng mẫu | 3 service `frontend`, `backend`, `cache` (image podinfo 6.7.1, có `/metrics`) | 6.7.1 |

Nội dung chính:

1. Triển khai kube-prometheus-stack bằng Helm vào namespace `monitoring`.
2. cert-manager + ClusterIssuer self-signed + 3 Ingress TLS (Prometheus, Alertmanager, Grafana).
3. ServiceMonitor thu metrics từ ứng dụng (5 target UP).
4. 3 PrometheusRule (`AppDown`, `AppHighErrorRate`, `NodeCPUHigh`), Alertmanager gửi cảnh báo qua **Email** (token/mật khẩu nằm trong Kubernetes Secret).
5. 2 dashboard Grafana tự xây dựng (JSON), nạp qua ConfigMap.

> Về kênh cảnh báo: giảng viên đã đồng ý cho phép chỉ dùng Email (Slack bị chặn truy cập từ mạng của nhóm).

## 2. Cấu trúc thư mục

```
.
├── cluster/
│   ├── kind-config.yaml          # cấu hình cluster kind (tắt CNI mặc định, map cổng 8080/8443)
│   └── cilium-values.yaml        # values cho Cilium (bật Ingress controller)
├── app/
│   └── app.yaml                  # namespace demo + 3 Deployment/Service
├── monitoring/
│   ├── values.yaml               # values kube-prometheus-stack (không chứa mật khẩu)
│   ├── cluster-issuer.yaml       # ClusterIssuer self-signed
│   ├── ingress.yaml              # 3 Ingress TLS
│   ├── servicemonitor.yaml       # ServiceMonitor cho namespace demo
│   ├── prometheusrule.yaml       # 3 alert rule
│   └── alertmanagerconfig.yaml   # route + receiver Email (tham chiếu Secret)
├── dashboards/
│   ├── cluster-overview.json     # dashboard 1: CPU, RAM, số Pod, trạng thái Pod, biến namespace
│   ├── app-dashboard.json        # dashboard 2: request rate, error rate, latency, replicas
│   ├── cm-ns-overview.yaml       # ConfigMap nạp dashboard 1
│   └── cm-demo-app.yaml          # ConfigMap nạp dashboard 2
└── README.md
```

## 3. Yêu cầu môi trường

Phần cứng khuyến nghị: RAM từ 8 GB (nên cấp cho Docker 6-8 GB), 4 CPU, khoảng 20 GB ổ trống.

Công cụ cần cài (Windows, dùng PowerShell):

| Công cụ | Ghi chú |
|---|---|
| Docker Desktop | Phải đang chạy |
| kind | v0.33.0 |
| kubectl | v1.36 trở lên |
| Helm | v3 hoặc v4 (nhóm dùng v4.3.3) |
| Git | |

Kiểm tra nhanh:

```powershell
docker version
kind version
kubectl version --client
helm version
git --version
```

Các lệnh dưới đây chạy trong PowerShell, tại thư mục gốc của repo (dấu `` ` `` là ký tự xuống dòng của PowerShell).

## 4. Hướng dẫn cài đặt

### Bước 0: Chuẩn bị hostname

Mở PowerShell **bằng quyền Administrator** và thêm hostname vào file hosts:

```powershell
Add-Content C:\Windows\System32\drivers\etc\hosts "127.0.0.1 grafana.local prometheus.local alertmanager.local"
```

### Bước 1: Tạo cluster kind (không CNI mặc định)

```powershell
kind create cluster --name lab03 --config cluster\kind-config.yaml
kubectl get nodes     # lúc này các node ở trạng thái NotReady, chưa có CNI
```

### Bước 2: Cài Cilium (CNI + Ingress controller)

```powershell
helm repo add cilium https://helm.cilium.io
helm repo update
helm install cilium cilium/cilium --version 1.20.6 -n kube-system -f cluster\cilium-values.yaml

kubectl -n kube-system get pods -w      # chờ các pod cilium Running
kubectl get nodes                       # 3 node Ready
kubectl get ingressclass                # có class "cilium"
kubectl -n kube-system get svc cilium-ingress   # NodePort 80:30080, 443:30443
```

### Bước 3: Triển khai ứng dụng microservices mẫu

```powershell
kubectl apply -f app\app.yaml
kubectl -n demo get pods,svc
```

Kiểm tra endpoint metrics (HTTP request, status, latency):

```powershell
kubectl -n demo port-forward svc/frontend 9898:80
# mở terminal khác:
curl.exe -s http://localhost:9898/ | Out-Null
curl.exe -s http://localhost:9898/metrics | Select-String "http_request"
```

### Bước 4 (Câu 1): Cài kube-prometheus-stack

Tạo namespace và Secret mật khẩu Grafana (**không** lưu trong repo):

```powershell
kubectl create namespace monitoring
kubectl -n monitoring create secret generic grafana-admin `
  --from-literal=admin-user=admin `
  --from-literal=admin-password='<GRAFANA_PASSWORD>'
```

Cài chart:

```powershell
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install kps prometheus-community/kube-prometheus-stack `
  --version 96.9.1 -n monitoring -f monitoring\values.yaml

kubectl -n monitoring get pods -w
helm list -n monitoring
```

`monitoring\values.yaml` không chứa token/mật khẩu. Prometheus chỉ chọn ServiceMonitor/PrometheusRule có label `release: kps`.

### Bước 5 (Câu 2): cert-manager, ClusterIssuer và Ingress TLS

```powershell
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager `
  --version v1.22.0 -n cert-manager --create-namespace `
  --set crds.enabled=true

kubectl -n cert-manager get pods          # chờ 3 pod Running

kubectl apply -f monitoring\cluster-issuer.yaml
kubectl get clusterissuer                 # READY = True

kubectl apply -f monitoring\ingress.yaml
kubectl -n monitoring get ingress
kubectl -n monitoring get certificate     # 3 certificate READY = True
```

### Bước 6 (Câu 3): ServiceMonitor

```powershell
kubectl apply -f monitoring\servicemonitor.yaml
kubectl -n monitoring get servicemonitor
```

### Bước 7 (Câu 4): PrometheusRule và Alertmanager (Email)

Tạo Gmail App Password (bật xác thực 2 bước, vào https://myaccount.google.com/apppasswords), rồi lưu vào Secret:

```powershell
kubectl -n monitoring create secret generic alertmanager-secrets `
  --from-literal=smtp-password='<APP_PASSWORD>'
```

Mở `monitoring\alertmanagerconfig.yaml` và thay `EMAIL_NHAN@gmail.com`, `EMAIL_GUI@gmail.com` bằng email của bạn. Sau đó:

```powershell
kubectl apply -f monitoring\prometheusrule.yaml
kubectl apply -f monitoring\alertmanagerconfig.yaml
kubectl -n monitoring get prometheusrule lab03-alerts
kubectl -n monitoring get alertmanagerconfig
```

Lưu ý: `monitoring\values.yaml` đã cấu hình `alertmanagerConfigSelector` (label `release: kps`) và `alertmanagerConfigMatcherStrategy: None` để Alertmanager nhận `AlertmanagerConfig` và gửi được alert của namespace `demo`. Nếu sửa `values.yaml`, chạy lại:

```powershell
helm upgrade kps prometheus-community/kube-prometheus-stack `
  --version 96.9.1 -n monitoring -f monitoring\values.yaml
```

### Bước 8 (Câu 5): Dashboard Grafana qua ConfigMap

```powershell
kubectl apply -f dashboards\cm-ns-overview.yaml
kubectl apply -f dashboards\cm-demo-app.yaml
kubectl -n monitoring get configmap dashboard-ns-overview dashboard-demo-app --show-labels
```

Sidecar của Grafana tự nạp các ConfigMap có label `grafana_dashboard=1` trong khoảng 30-60 giây.

Nếu cần tạo lại ConfigMap từ file JSON:

```powershell
kubectl create configmap dashboard-ns-overview -n monitoring `
  --from-file=cluster-overview.json=dashboards\cluster-overview.json `
  --dry-run=client -o yaml | kubectl label --local -f - grafana_dashboard=1 -o yaml |
  Out-File -Encoding ascii dashboards\cm-ns-overview.yaml

kubectl create configmap dashboard-demo-app -n monitoring `
  --from-file=app-dashboard.json=dashboards\app-dashboard.json `
  --dry-run=client -o yaml | kubectl label --local -f - grafana_dashboard=1 -o yaml |
  Out-File -Encoding ascii dashboards\cm-demo-app.yaml
```

## 5. Truy cập giao diện

| Giao diện | URL |
|---|---|
| Grafana | https://grafana.local:8443 (user `admin`, mật khẩu trong Secret `grafana-admin`) |
| Prometheus | https://prometheus.local:8443 |
| Alertmanager | https://alertmanager.local:8443 |

Chứng chỉ là self-signed nên trình duyệt sẽ cảnh báo, chọn **Advanced → Proceed**.

## 6. Cách kiểm tra kết quả

**Câu 1:** `kubectl -n monitoring get pods` (Prometheus, Alertmanager, Grafana, 3 node-exporter, kube-state-metrics, operator đều Running) và `helm list -n monitoring` (chart `kube-prometheus-stack-96.9.1`).

**Câu 2:** `kubectl -n monitoring get ingress,certificate`; truy cập 3 URL ở mục 5 qua HTTPS.

**Câu 3:** Prometheus → Status → Target health: nhóm `serviceMonitor/monitoring/demo-apps/0` có 5/5 target UP. Hoặc chạy query `up{namespace="demo"}`.

**Câu 4:**

1. Prometheus → Alerts: thấy nhóm `lab03.app` (`AppDown`, `AppHighErrorRate`) và `lab03.node` (`NodeCPUHigh`).
2. Gây lỗi `AppDown`:
   ```powershell
   kubectl -n demo scale deploy cache --replicas=0
   ```
   Sau khoảng 1-2 phút, `AppDown` chuyển Pending → Firing; Alertmanager hiện alert và email `[FIRING:1] AppDown` được gửi về hộp thư.
3. Khôi phục để nhận email `[RESOLVED]`:
   ```powershell
   kubectl -n demo scale deploy cache --replicas=1
   ```
4. Gây lỗi `AppHighErrorRate` bằng cách tạo request 5xx:
   ```powershell
   kubectl -n demo run load --rm -i --restart=Never --image=curlimages/curl -- sh -c 'for i in $(seq 1 600); do curl -s frontend/ >/dev/null; curl -s frontend/status/500 >/dev/null; curl -s backend/status/500 >/dev/null; sleep 0.5; done'
   ```

**Câu 5:** Grafana → Dashboards, tìm `Lab03`:

- `Lab03 - Namespace Overview`: CPU, RAM, số Pod, trạng thái Pod; đổi biến **Namespace** để lọc.
- `Lab03 - Demo App`: Request rate, Error rate, Latency p95, Available replicas (chạy lệnh tạo tải ở Câu 4 để có dữ liệu error rate).

## 7. Dọn dẹp

```powershell
kind delete cluster --name lab03
```

Nếu đã sửa file hosts, xóa dòng `127.0.0.1 grafana.local prometheus.local alertmanager.local` (cần quyền Administrator).

## 8. Lưu ý bảo mật

- Repo **không chứa** token hay mật khẩu. Mật khẩu Grafana và mật khẩu SMTP được tạo bằng `kubectl create secret` và tham chiếu qua `existingSecret` / `secretKeyRef`.
- Khi làm lại, thay `<GRAFANA_PASSWORD>`, `<APP_PASSWORD>` và hai địa chỉ email trong `alertmanagerconfig.yaml` bằng giá trị của bạn.
- Không commit file chứa Secret hoặc kubeconfig (đã được chặn trong `.gitignore`).

## 9. Xử lý sự cố thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| `kubectl apply` báo `path ... does not exist` | Kiểm tra đang đứng đúng thư mục gốc repo và tên file đúng |
| Pod Grafana lỗi, thiếu Secret | Tạo Secret `grafana-admin` trước khi `helm install` |
| `helm install` cert-manager hoặc apply ClusterIssuer lỗi webhook | Chờ vài chục giây cho pod `cert-manager-webhook` Running rồi chạy lại |
| `curl -I` tới Prometheus/Alertmanager trả 405 | Bình thường, HEAD không được hỗ trợ; dùng GET (`/-/healthy`) |
| Không có email khi alert Firing | Xem log: `kubectl -n monitoring logs alertmanager-kps-kube-prometheus-stack-alertmanager-0 -c alertmanager --tail=30`; kiểm tra thư mục Spam và App Password |
| Panel Error rate trống | Chưa có request 5xx, chạy lệnh tạo tải ở mục 6 (Câu 4) |
| Email `NodeClockNotSynchronising` | Alert có sẵn của chart (lệch đồng hồ node trên Docker Desktop), không thuộc rule của nhóm |
