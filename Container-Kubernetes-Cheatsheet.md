# Container / Kubernetes 入門 Cheatsheet

> 適合原本熟悉 Azure / AWS Web App、即將接觸 container 與 Kubernetes 的全端工程師。  
> 文件中的後端部署範例統一使用 Python Flask，幫助你把 container 與 Kubernetes 概念對應到熟悉的 API 開發情境。

---

## 0. 先記住這六句

1. **Image** 是可攜帶的應用程式模板，裡面包含 Flask code、Python runtime、套件與啟動方式。
2. **Container** 是 image 真正跑起來的實例；你可以在本機 Docker Desktop 跑，不必先有雲端。
3. **Dockerfile** 是建立 image 的步驟說明書，不是直接在 terminal 一行行執行的 shell 指令。
4. **Deployment** 負責讓 API Pods 活著、維持數量、升版與退版。
5. **Service** 負責給那些 Pods 一個穩定的內部入口，但它自己不會啟動 API。
6. **Ingress** 負責從外部 domain/path 將 HTTP/HTTPS request 導向正確的 Service；實際接流量還需要 Ingress Controller。

---

## 1. 我需要先知道的大圖

### 1.1 三種部署方式

| 部署方式 | 白話比喻 | 你的 Flask API 會怎麼上線 | 你負責的範圍 |
|---|---|---|---|
| Azure/AWS Web App 類平台 | 把程式交給代管櫃台，平台準備房間 | 上傳 code，選 Python runtime，設環境變數與 startup command | Flask code 與平台設定 |
| Container 部署 | 你先把程式與執行環境裝進標準貨箱 | 做出包含 Python + Flask + dependencies 的 image，平台跑它 | Dockerfile、image、app 設定 |
| Kubernetes 部署 | 貨櫃港的調度中心管理很多貨箱 | 宣告我要幾份 API、入口、網址路由與設定，K8s 維持它 | 多個 K8s 資源與運行規則 |

### 1.2 最核心 mental model

```text
Docker 解決：這個 Flask app 如何被一致地打包與啟動？
Kubernetes 解決：很多 container 要如何穩定運行、接流量、擴展與退版？
```

### 1.3 由本機到正式環境的旅程

```mermaid
flowchart LR
    A["你寫 Flask API<br/>app.py"] --> B["Dockerfile<br/>定義 Python/套件/啟動"]
    B --> C["docker build<br/>產生 image"]
    C --> D["docker run<br/>本機 container 測試"]
    C --> E["push image<br/>Registry: ACR / ECR 等"]
    E --> F["雲端服務或 Kubernetes<br/>拉 image 啟動 container"]
    F --> G["HTTPS endpoint / Domain"]
    G --> H["使用者或前端呼叫 API"]
```

**關鍵釐清：**你推到雲端的是 **image**，不是正在你電腦上執行的 container。

---

## 2. Container 基礎

## 2.1 Container 是什麼

### 這是什麼

Container 是由 image 啟動出來、正在運行中的隔離環境。裡面會有：

- Python runtime
- Flask / gunicorn 套件
- 你的 `app.py`
- 啟動中的 API process
- container 自己看到的檔案系統與 port

### 為什麼需要它

你的 Flask API 不只依賴程式碼，也依賴 Python 版本、pip 套件與啟動方式。Container 讓這組執行條件在本機、CI/CD 與雲端比較一致。

### 和以前 Web App 部署的差異

| Web App 習慣 | Container 習慣 |
|---|---|
| Azure / AWS 平台準備 Python runtime | 你在 image 裡指定 Python runtime |
| 可能在 portal 設 startup command | Dockerfile 內寫啟動指令 |
| 平台以 app 為中心 | 你先產出 image，再讓平台跑 container |

### 簡單實作

```bash
docker run --rm -p 5000:5000 flask-docker-demo
```

意思是：

- 用 `flask-docker-demo` image 啟動一個 container。
- 將你電腦的 `localhost:5000` 接到 container 裡的 `5000`。
- `--rm` 表示停止後自動移除這個測試用 container。

---

## 2.2 Image 是什麼

### 這是什麼

Image 是 container 的模板；container 是 image 被啟動後的執行實例。

```text
Image     = 打包好的 Flask API 模板
Container = 此刻正在跑的 Flask API 實例
```

### 為什麼需要它

雲端或 Kubernetes 不需要重新猜測如何安裝你的 app，而是直接拉同一個經過測試的 image 來執行。

### 簡單實作

```bash
docker build -t flask-docker-demo:1.0.0 .
docker images
docker run --rm -p 5000:5000 flask-docker-demo:1.0.0
```

---

## 2.3 Dockerfile 是什麼

### 這是什麼

Dockerfile 是「製作 Flask image 的食譜」。它告訴 Docker：

- 使用哪個 Python 版本
- 專案檔案放進 image 裡的哪裡
- 安裝哪些 pip 套件
- container 啟動時跑什麼指令

### Flask 專案範例

你的本機資料夾：

```text
my-flask-api/
├── app.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

#### `app.py`

```python
import os
from flask import Flask, jsonify

app = Flask(__name__)


@app.get("/health")
def health():
    return jsonify(status="ok", environment=os.getenv("APP_ENV", "local"))


@app.get("/api/products")
def products():
    return jsonify(products=[{"id": 1, "name": "Coffee"}])
```

#### `requirements.txt`

```txt
Flask==3.1.1
gunicorn==23.0.0
```

套件版本依公司環境與安全更新政策可能不同。

#### `Dockerfile`

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

#### `.dockerignore`

```text
__pycache__/
.venv/
.git/
.env
```

不要把本機 virtual environment、git 內容或含密碼的 `.env` 打進 image。

### 逐行解釋：特別是你問過的三行

| Dockerfile 行 | Docker 做的事 | 為什麼做 |
|---|---|---|
| `FROM python:3.12-slim` | 從已有 Python 的基礎 image 開始 | Container 裡要有 Python 才能跑 Flask |
| `WORKDIR /app` | 在 image/container 的檔案系統中建立或切到 `/app` | 統一放專案檔案；**不會**在你本機專案裡新增 `app/` |
| `COPY requirements.txt .` | 將本機建置內容中的 `requirements.txt` 複製到 container 端目前目錄 `/app` | 下一步才能執行 `pip install`；獨立複製也有利於快取 |
| `RUN pip install ...` | 在建立 image 的過程中安裝套件 | Image 要內建 Flask 與 gunicorn |
| `COPY . .` | 將本機建置內容中的專案檔案複製到 container 端目前目錄 `/app` | Container 裡需要你的 Flask source code |
| `EXPOSE 5000` | 記錄 app 預期監聽 container 內的 port | 是說明，不等於公開到你的電腦或網路 |
| `CMD [...]` | 每次 container 啟動時執行 gunicorn | 真的把 Flask API 跑起來 |

### `/app` 到底在哪裡？

`/app` 不是你本機這裡的新資料夾：

```text
你的本機：
my-flask-api/
├── app.py
├── requirements.txt
└── Dockerfile
```

Docker 建立 image 後，image/container 裡會有自己的檔案系統：

```text
container 裡：
/
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── usr/
└── ...
```

你可以把它記成：

```text
WORKDIR /app = 幫 container 準備一個放 Flask 專案的工作資料夾
```

### 為什麼先 `COPY requirements.txt`，再 `COPY . .`？

Docker 建 image 時會快取前面的步驟。你通常常改 `app.py`，但不一定改 `requirements.txt`。

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

這樣只改 API 程式碼時，Docker 通常可以沿用已安裝 dependencies 的快取，不必每次重新 `pip install`。

### 簡單實作

在 `my-flask-api/` 目錄執行：

```bash
docker build -t flask-docker-demo:1.0.0 .
docker run --rm -p 5000:5000 -e APP_ENV=local flask-docker-demo:1.0.0
```

瀏覽器或 API client 呼叫：

```text
http://localhost:5000/health
http://localhost:5000/api/products
```

預期 `/health` 回傳：

```json
{"environment": "local", "status": "ok"}
```

---

## 2.4 Port：你的電腦和 container 的 port 不是同一個

```bash
docker run --rm -p 8080:5000 flask-docker-demo:1.0.0
```

| 部分 | 意義 |
|---|---|
| `8080` | 你本機要打開的 port |
| `5000` | Flask/gunicorn 在 container 裡監聽的 port |

因此你呼叫：

```text
http://localhost:8080/health
```

flow：

```mermaid
flowchart LR
    U["Browser / Postman<br/>localhost:8080/health"] --> H["你的電腦 port 8080"]
    H --> C["Container port 5000<br/>gunicorn + Flask"]
    C --> R["JSON response"]
```

**易混淆點：**`EXPOSE 5000` 不會自動開放本機 port；本機測試要靠 `docker run -p ...`。

---

## 2.5 Docker Compose 是什麼

### 這是什麼

Docker Compose 用一份 YAML 在本機一次啟動多個 container。例如你的 Flask API 需要 PostgreSQL。

### 為什麼需要它

開發全端功能時，你不想每天手動啟動 API、DB、Redis。Compose 讓本機環境可以一個指令起來。

### 簡單實作：Flask API + PostgreSQL

```yaml
services:
  api:
    build: .
    ports:
      - "5000:5000"
    environment:
      APP_ENV: local
      DATABASE_URL: postgresql://app:password@db:5432/appdb
    depends_on:
      - db

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: password
      POSTGRES_DB: appdb
    ports:
      - "5432:5432"
```

```bash
docker compose up --build
docker compose down
```

這裡 API 使用 `db:5432` 連資料庫，因為 Compose network 裡可以用 service name `db` 找到 DB container。

---

## 2.6 Container 與 VM 的差異

| 比較 | Container | Virtual Machine |
|---|---|---|
| 打包內容 | App、runtime、dependencies | 完整作業系統與 app |
| 啟動速度 | 通常較快 | 通常較慢 |
| 常見用途 | API、worker、CI/CD、Kubernetes | 完整 server、特殊 OS 需求 |
| 你的 Flask 例子 | `flask-docker-demo` container | 建一台 VM 再安裝 Python/Flask |

---

## 2.7 Container 常用指令

| 指令 | 用途 | 你的使用時機 |
|---|---|---|
| `docker build -t flask-api:dev .` | 建 image | 改好 Dockerfile 或 app 後 |
| `docker run --rm -p 5000:5000 flask-api:dev` | 本機啟動 API container | 確認 endpoint 可以回應 |
| `docker ps` | 查看正在執行的 container | 不知道 API 是否還在占 port |
| `docker logs <name-or-id>` | 看 API log | Flask 啟動失敗或 request error |
| `docker stop <name-or-id>` | 停掉執行中的 container | 關掉 CPU/memory/port 使用 |
| `docker ps -a` | 查看包含已停止的 containers | 想清理測試紀錄 |
| `docker rm <name-or-id>` | 移除已停止的 container | 測試結束清理 |
| `docker compose up --build` | 啟動本機 API + DB | 做整合開發 |
| `docker compose down` | 停止並移除 Compose containers/network | 結束本機開發 |

---

## 3. Image 從本機到雲端：和你熟悉的 Azure 對上

### 3.1 一般流程

```mermaid
flowchart LR
    A["本機 Flask code"] --> B["docker build<br/>flask-api:1.0.0"]
    B --> C["本機 docker run<br/>測試 /health"]
    B --> D["Push image<br/>Azure Container Registry"]
    D --> E["Azure App Service for Containers<br/>或 Azure Container Apps<br/>或 AKS"]
    E --> F["HTTPS URL / Domain"]
```

### 3.2 Azure App Service for Containers vs Azure Container Apps

| 問題 | App Service for Containers | Azure Container Apps |
|---|---|---|
| 最簡單理解 | 傳統 Web App 的 container 版 | 不用管理 Kubernetes 的 cloud-native container 平台 |
| 典型使用 | 一個網站或一個 HTTP API | API、workers、jobs、多個小服務、事件驅動 |
| Flask 單一 API | 很自然 | 也可行，但未必必要 |
| Queue worker 依訊息量擴縮 | 不是主要模型 | 是重要使用情境，可使用 event-driven scaling |
| 是否給 HTTPS endpoint | 可 | 對外開啟 ingress 的 app 可 |

**你問過的判斷：**

- 只有一個 Flask CRUD API：App Service for Containers 通常已足夠。
- Flask API 將圖片任務送到 Service Bus，worker 希望 queue 有訊息時才自動擴展：Container Apps 的價值開始明顯。
- 公司如果使用 AKS / Container Apps / App Service 的既定平台：**依公司環境可能不同**，優先理解團隊標準流程。

### 3.3 Event-driven 例子

```mermaid
flowchart LR
    U["使用者上傳圖片"] --> A["Flask API container"]
    A --> Q["Service Bus Queue"]
    Q --> W["image-worker container<br/>有工作時擴展"]
    W --> S["儲存縮圖"]
```

App Service 裡的程式同樣可以讀寫 queue；主要差別是 Container Apps 更直接支援依 queue/event 工作量擴展 worker。設定與支援來源依 Azure 服務版本、scale rule 與公司架構可能不同。

---

## 4. Kubernetes 基礎

## 4.1 Kubernetes 是什麼

### 這是什麼

Kubernetes（K8s）是管理 containerized applications 的平台。你不用手動說「到某台機器執行這個 container」，而是宣告：

```text
我的 Flask API 應該永遠有 2 份在跑；
外部從 api.example.com 進來；
設定與密碼從指定資源提供；
新版失敗時可以退回。
```

Kubernetes 會努力維持這個狀態。

### 和 Web App 不同

Web App 常把許多事情包在一個服務裡；Kubernetes 把責任拆成不同物件：

```text
Deployment：app 是否活著、幾份、哪個 image
Service：Pod 的固定內部入口
Ingress：外部 URL 如何導流
ConfigMap / Secret：設定從哪裡來
```

---

## 4.2 Cluster、Node、Pod

| 概念 | 這是什麼 | Flask 例子 | 簡單實作 |
|---|---|---|---|
| Cluster | 整個 Kubernetes 環境 | 公司 dev 或 prod K8s 環境 | `kubectl cluster-info` |
| Node | 提供 CPU/RAM 的機器 | Flask Pod 最後會跑在某台 node 上 | `kubectl get nodes` |
| Pod | K8s 最小運行單位，通常包一個主要 container | 一個 Pod 裡跑一份 Flask API container | `kubectl get pods` |

**注意：**Pod 通常可被替換，不要假設 Pod 名稱、IP 或本地檔案會永久存在。

---

## 4.3 Deployment：確保 Flask API 有在跑

### 這是什麼

Deployment 管理 Pods。你宣告要兩份 Flask API，它就建立兩個 Pods；Pod 壞了會補新的；image 變更時進行 rollout，必要時可以 rollback。

### 店面比喻

```text
Deployment = 負責開店、聘員工，並確保一直有指定數量的員工在上班
```

### 簡單實作：`api-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: flask-api
  template:
    metadata:
      labels:
        app: flask-api
    spec:
      containers:
        - name: api
          image: your-registry/flask-api:1.0.0
          ports:
            - containerPort: 5000
          env:
            - name: APP_ENV
              value: production
```

| YAML 段落 | 白話意思 |
|---|---|
| `replicas: 2` | 我要維持兩份 Flask API Pod |
| `template.metadata.labels.app: flask-api` | 為建出的 Pods 貼上 `app=flask-api` 標籤 |
| `image` | 每個 Pod 裡要跑哪個 image |
| `containerPort: 5000` | gunicorn 在 container 中聽 `5000` |

```bash
kubectl apply -f api-deployment.yaml
kubectl get deployments
kubectl get pods
```

---

## 4.4 Service：給 Pods 一個穩定入口

### 這是什麼

Service 找到符合 label 的 Pods，提供穩定的網路入口，將 request 分派給目前可服務的 Pod。

### 店面比喻

```text
Service = 公司固定電話；不論今天是哪位員工值班，客人都打同一支電話
```

### 簡單實作：`api-service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: flask-api-service
spec:
  type: ClusterIP
  selector:
    app: flask-api
  ports:
    - port: 80
      targetPort: 5000
```

| YAML 段落 | 白話意思 |
|---|---|
| `type: ClusterIP` | 這是 cluster 內使用的入口 |
| `selector.app: flask-api` | 將流量送到 Deployment 建出的 `app=flask-api` Pods |
| `port: 80` | 其他 cluster 內服務連 Service 時使用的 port |
| `targetPort: 5000` | Service 最後送到 Flask container 的 port |

```bash
kubectl apply -f api-service.yaml
kubectl get services
```

### 只有 Service 會怎樣？

```text
你有電話號碼，卻沒有員工在接電話。
```

Service 不會：

- 建立 Pod
- 下載 Flask image
- 啟動 gunicorn

如果沒有 label 符合的 Pods，Service 沒有可轉送的 API。

### 只有 Deployment 會怎樣？

```text
員工已在辦公室處理工作，但沒有固定公布的公司電話。
```

Pods 裡的 Flask API 在跑，但其他服務不應依賴隨時可能變動的 Pod IP，也還沒有完整的外部 HTTP 入口。

### Deployment + Service 才是 API 的基本組合

```mermaid
flowchart LR
    C["Cluster 內的呼叫方"] --> S["Service<br/>flask-api-service:80"]
    S --> P1["Pod A<br/>Flask :5000"]
    S --> P2["Pod B<br/>Flask :5000"]
    D["Deployment<br/>replicas: 2"] -. "建立並維持" .-> P1
    D -. "建立並維持" .-> P2
```

兩者的連接點就是 label：

```yaml
# Deployment 建出的 Pod label
labels:
  app: flask-api

# Service 用 selector 找它們
selector:
  app: flask-api
```

---

## 4.5 Ingress：讓外部使用者用 domain 進來

### 這是什麼

Ingress 是 HTTP/HTTPS 路由規則，例如：

```text
api.example.com/* -> flask-api-service:80
```

### 為什麼需要它

外部前端或瀏覽器需要透過公開 domain 呼叫 API。Ingress 可以根據 domain 或 URL path，將流量分給不同 Service。

### 很重要的兩個角色

| 角色 | 說明 |
|---|---|
| Ingress YAML | 寫下「什麼 domain/path 送去哪個 Service」的規則 |
| Ingress Controller | 真正接收 HTTP/HTTPS 流量並執行規則的元件 |

Ingress Controller 可能是 NGINX、Azure Application Gateway、雲端 load balancer 相關 controller 等，**依公司環境可能不同**。Kubernetes 目前也提供較新的 Gateway API；Ingress 仍很常見，實際採用方式依公司平台不同。

### 簡單實作：`api-ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: flask-api-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: flask-api-service
                port:
                  number: 80
```

| YAML 段落 | 白話意思 |
|---|---|
| `ingressClassName: nginx` | 交由哪類 Ingress Controller 處理；依公司環境可能不同 |
| `host: api.example.com` | 前端呼叫的 domain |
| `path: /` | 這個 host 底下所有路徑都匹配 |
| `service.name` | 轉送到 Flask API Service |
| `service.port.number: 80` | 轉送到 Service 的 `80`，Service 再轉到 Pod `5000` |

---

## 4.6 ConfigMap 與 Secret：環境變數放哪裡

| 概念 | 放什麼 | Flask 例子 |
|---|---|---|
| ConfigMap | 非敏感設定 | `APP_ENV=production`、`LOG_LEVEL=info` |
| Secret | 敏感設定 | `DATABASE_URL`、JWT secret、第三方 API key |

### 簡單實作

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: flask-api-config
data:
  APP_ENV: production
  LOG_LEVEL: info
---
apiVersion: v1
kind: Secret
metadata:
  name: flask-api-secret
type: Opaque
stringData:
  DATABASE_URL: postgresql://app:change-me@database-host:5432/appdb
```

在 Deployment 裡載入：

```yaml
          envFrom:
            - configMapRef:
                name: flask-api-config
            - secretRef:
                name: flask-api-secret
```

你的 Flask 程式讀取方式仍然熟悉：

```python
database_url = os.getenv("DATABASE_URL")
app_env = os.getenv("APP_ENV")
```

**正式環境注意：**Secret 管理、加密、輪替與是否整合 Azure Key Vault / AWS Secrets Manager / Vault，**依公司環境可能不同**。不要把真實密碼提交到 Git。

---

## 4.7 Namespace：將資源分類

### 這是什麼

Namespace 是 cluster 裡的邏輯分區。團隊可能使用：

```text
dev namespace
staging namespace
prod namespace
```

也可能讓不同環境使用完全不同 cluster，**依公司環境可能不同**。

### 簡單實作

```bash
kubectl create namespace demo
kubectl get pods -n demo
kubectl apply -n demo -f api-deployment.yaml
```

---

## 5. Kubernetes 部署後端 API 的完整 YAML：以 Flask 為例

以下示範一個簡化版 API：設定、敏感設定、Deployment、Service 與 Ingress。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: flask-api-config
data:
  APP_ENV: production
---
apiVersion: v1
kind: Secret
metadata:
  name: flask-api-secret
type: Opaque
stringData:
  DATABASE_URL: postgresql://app:change-me@database-host:5432/appdb
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: flask-api
  template:
    metadata:
      labels:
        app: flask-api
    spec:
      containers:
        - name: api
          image: your-registry/flask-api:1.0.0
          ports:
            - containerPort: 5000
          envFrom:
            - configMapRef:
                name: flask-api-config
            - secretRef:
                name: flask-api-secret
---
apiVersion: v1
kind: Service
metadata:
  name: flask-api-service
spec:
  selector:
    app: flask-api
  ports:
    - port: 80
      targetPort: 5000
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: flask-api-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: flask-api-service
                port:
                  number: 80
```

### 套用與查看

```bash
kubectl apply -f flask-api-k8s.yaml
kubectl get deployment,pods,service,ingress
kubectl logs deployment/flask-api
```

---

## 6. 從全端工程師角度理解 Kubernetes：以前端 + Flask API + 資料庫為例

## 6.1 系統角色

| 部分 | 常見部署方式 | 說明 |
|---|---|---|
| React/Vue 前端靜態檔案 | CDN / Static Web Hosting；或 Nginx container | 依公司架構可能不同 |
| Flask API | Container + Deployment + Service + Ingress | 本 cheatsheet 主角 |
| PostgreSQL | Managed database 常見；也可能在 K8s | 正式 DB 放法依公司政策不同 |
| 環境變數 | ConfigMap / Secret | API 讀 DB URL、環境名稱等 |
| Log | `kubectl logs` + 集中 log 平台 | Datadog、Azure Monitor、CloudWatch、Loki 等依公司不同 |

## 6.2 使用者從前端呼叫 API 的完整 flow

假設使用者在前端頁面點「查看商品」，前端執行：

```javascript
fetch("https://api.example.com/api/products")
```

```mermaid
flowchart TD
    U["使用者<br/>點擊查看商品"] --> FE["前端 App<br/>fetch https://api.example.com/api/products"]
    FE --> DNS["DNS<br/>api.example.com 指到公開入口"]
    DNS --> IC["Ingress Controller<br/>實際接收 HTTPS request"]
    IC --> IR["Ingress Rule<br/>host api.example.com / -> flask-api-service:80"]
    IR --> S["Service<br/>flask-api-service:80"]
    S --> P1["Pod A<br/>gunicorn + Flask :5000"]
    S --> P2["Pod B<br/>gunicorn + Flask :5000"]
    P1 --> DB["PostgreSQL<br/>通常是 managed DB"]
    P2 --> DB
    D["Deployment<br/>確保 2 個 Pods 活著"] -.-> P1
    D -.-> P2
```

### Request 的逐步旅程

1. 使用者操作前端，前端呼叫 `https://api.example.com/api/products`。
2. DNS 將 `api.example.com` 找到對外公開的 Ingress Controller 入口。
3. Ingress Controller 讀取 Ingress 規則，知道這個 host/path 要去 `flask-api-service:80`。
4. Service 依 `app=flask-api` label 找到可用 Pods，挑一個轉送。
5. Request 進到該 Pod 中的 gunicorn/Flask，實際 port 是 `5000`。
6. Flask 透過 `DATABASE_URL` 連資料庫、產生 JSON response。
7. Response 沿原路回到前端，頁面顯示商品。
8. Deployment 不在每次 request 的傳輸路徑上；它在背景確保 Pod 數量與版本正確。

### 一句話背法

```text
Ingress 看網址，送到 Service；
Service 看 label，送到 Pod；
Pod 裡的 Flask 真正處理 request；
Deployment 在背後確保 Pods 一直存在。
```

---

## 6.3 同一個 domain 用 path 分流

需求：

```text
https://example.com/api/*   -> Flask API
https://example.com/admin/* -> Admin API
https://example.com/*       -> Frontend
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fullstack-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: flask-api-service
                port:
                  number: 80
          - path: /admin
            pathType: Prefix
            backend:
              service:
                name: admin-service
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

**注意：**後端收到的 path 是否保留 `/api`、是否需要 rewrite，取決於 Ingress Controller 與設定，**依公司環境可能不同**。

---

## 7. 部署、Log、Scale、Rollback：工作上最常遇到

### 7.1 部署新版本

你修了一個 Flask bug，CI/CD 通常做：

```text
測試 -> docker build flask-api:1.0.1 -> push registry -> Deployment 使用新 image -> rolling update
```

手動學習範例：

```bash
kubectl set image deployment/flask-api api=your-registry/flask-api:1.0.1
kubectl rollout status deployment/flask-api
```

### 7.2 看 Log

```bash
kubectl get pods
kubectl logs deployment/flask-api
kubectl logs deployment/flask-api -f
```

正式環境通常另有集中 log 平台，**依公司環境可能不同**。

### 7.3 Scale

手動將 API Pods 從 2 份調成 4 份：

```bash
kubectl scale deployment/flask-api --replicas=4
kubectl get pods
```

正式環境也可能使用 HPA 根據 CPU/memory/custom metrics 自動擴縮，**依公司環境可能不同**。

### 7.4 Rollback

若 `1.0.1` 發生錯誤：

```bash
kubectl rollout history deployment/flask-api
kubectl rollout undo deployment/flask-api
kubectl rollout status deployment/flask-api
```

團隊也可能透過 Helm、Argo CD、GitOps 或 CI/CD pipeline rollback，**依公司環境可能不同**。

---

## 8. Web App vs Container Platform vs Kubernetes 對照

| 面向 | Azure/AWS Web App 類型服務 | Azure Container Apps 類型服務 | Kubernetes / AKS 類型環境 |
|---|---|---|---|
| 主要心智模型 | 部署一個 web app/API | 執行 containerized services/jobs | 宣告並管理多種 K8s 資源 |
| 部署輸入 | Code 或 container image | Container image | Image + Deployment/Service/Ingress 等設定 |
| Flask 單一 API | 很適合 | 可以，但未必必要 | 可以，但有較多概念 |
| API + worker + queue | 可做，需看設計 | 很自然，適合事件驅動 scale | 很有彈性，但你/平台團隊管理更多 |
| Environment Variables | Portal/App Settings | Container App 設定/secret | ConfigMap/Secret/外部 secret 系統 |
| 對外 URL | 平台直接提供 | 開 ingress 後提供 | 通常 Service + Ingress/Controller |
| Scale | Plan/instance scale | HTTP 或事件等 scale rules | replicas / HPA / cluster scaling |
| Rollback | 平台 deployment 流程 | revisions 等機制 | Deployment rollout、Helm/GitOps 等 |
| 維運負擔 | 低 | 中低 | 較高，視平台封裝程度 |

---

## 9. 新手最常混淆的觀念

| 問題 | 簡單正解 |
|---|---|
| `WORKDIR /app` 會在我的專案底下建立 `app/` 嗎？ | 不會；它是在 image/container 的檔案系統裡建立或切換到 `/app`。 |
| 我一定要在雲端才能跑 container 嗎？ | 不用；本機安裝 Docker Desktop 就可以 build/run。 |
| Image 和 container 一樣嗎？ | Image 是模板；container 是模板正在執行的實例。 |
| 我要把本機正在跑的 container 傳到雲端嗎？ | 通常推的是 image；雲端用 image 啟動新的 container。 |
| `EXPOSE 5000` 就能從瀏覽器連嗎？ | 不行；本機需 `docker run -p`，K8s 需 Service/Ingress 等入口。 |
| Pod 就是 container 嗎？ | Pod 是 K8s 運行單位，通常裝一個主要 container，但概念不等同。 |
| Deployment 跟 Pod 差在哪？ | Pod 是實際跑 Flask 的實例；Deployment 負責建立、維持、更新 Pods。 |
| Service 會啟動我的 Flask API 嗎？ | 不會；Service 只找已存在且 label 符合的 Pods 轉流量。 |
| 只有 Deployment 可以給外部前端使用嗎？ | API 雖在跑，但缺少穩定、完整的對外連線流程。 |
| Service 跟 Ingress 差在哪？ | Service 是 Pods 的穩定入口；Ingress 依 domain/path 將外部 HTTP request 導到 Service。 |
| 有 Ingress YAML 就一定能連嗎？ | 不一定；還需要真正運作的 Ingress Controller 與 DNS/TLS 設定。 |
| Container 裡的 `localhost` 是我的電腦嗎？ | 不是；container 裡的 localhost 指該 container 自己。 |
| Secret 寫進 YAML 就絕對安全嗎？ | 不是；正式 secret 儲存與權限管理方式依公司環境可能不同。 |
| Scale API Pods 就等於 DB 也會自動撐住嗎？ | 不是；資料庫擴展、連線數與容量需另外設計。 |
| Docker Compose 是 Kubernetes 嗎？ | 不是；Compose 適合本機多 container 開發，K8s 適合管理部署環境。 |

---

## 10. 必背指令速查

### 10.1 Docker

| 指令 | 用途 | 例子 |
|---|---|---|
| `docker build` | 建立 Flask image | `docker build -t flask-api:dev .` |
| `docker run` | 從 image 啟動 container | `docker run --rm -p 5000:5000 flask-api:dev` |
| `docker ps` | 看正在跑的 container | `docker ps` |
| `docker logs` | 查 container log | `docker logs <container>` |
| `docker stop` | 停止占用資源的 container | `docker stop <container>` |
| `docker exec` | 進 container 排查 | `docker exec -it <container> sh` |
| `docker compose up` | 起本機 API + DB | `docker compose up --build` |
| `docker compose down` | 關閉 Compose 環境 | `docker compose down` |

### 10.2 Kubernetes / kubectl

| 指令 | 用途 | 例子 |
|---|---|---|
| `kubectl get pods` | 看 Flask Pods 是否正常 | `kubectl get pods -n dev` |
| `kubectl get deploy` | 看 Deployment 狀態 | `kubectl get deploy` |
| `kubectl get svc` | 看 Service | `kubectl get svc` |
| `kubectl get ingress` | 看外部路由規則 | `kubectl get ingress` |
| `kubectl describe pod` | 看 Pod 為何失敗 | `kubectl describe pod <pod>` |
| `kubectl logs` | 查 Flask log | `kubectl logs deployment/flask-api -f` |
| `kubectl apply -f` | 建立或更新資源 | `kubectl apply -f flask-api-k8s.yaml` |
| `kubectl scale` | 手動調 API 副本數 | `kubectl scale deploy/flask-api --replicas=4` |
| `kubectl rollout status` | 確認升版結果 | `kubectl rollout status deploy/flask-api` |
| `kubectl rollout undo` | 將壞版退回 | `kubectl rollout undo deploy/flask-api` |

---

## 11. 七天實作練習路線

| 天數 | 學習目標 | 實作任務 | 完成後應能回答 |
|---|---|---|---|
| Day 1 | 跑懂 Flask container | 建 `app.py`、Dockerfile；`docker build/run`；呼叫 `/health` | Image 和 container 差在哪？`/app` 在哪裡？ |
| Day 2 | 理解 port/env/log | 用 `-p 8080:5000`、`-e APP_ENV=local`；看 `docker logs`；停止 container | `-p` 左右各代表什麼？如何停止資源？ |
| Day 3 | 本機多服務 | 用 Compose 起 Flask + Postgres；API 讀 `DATABASE_URL` | API container 如何找到 DB container？ |
| Day 4 | 第一次 K8s 部署 | 用 Docker Desktop Kubernetes、kind 或 minikube；建立 Deployment | Deployment 為何不等於 Service？ |
| Day 5 | 建立穩定 API 入口 | 加 Service；確認 Service selector 對到 Pod labels | 沒有 Pod 時 Service 會怎樣？ |
| Day 6 | 外部流量與設定 | 加 ConfigMap、Secret、Ingress；理解 domain/path flow | 前端打 URL 後 request 經過哪些物件？ |
| Day 7 | 上班常用操作 | 更新 image、查看 logs、scale、故意部署壞版再 rollback | API 壞掉時我怎麼查與退版？ |

本機 K8s 工具與 Ingress 安裝方式依作業系統與公司環境可能不同。

---

## 12. 入職前該問公司的問題

| 要問的問題 | 你想釐清什麼 |
|---|---|
| 我們部署到 App Service、Container Apps、AKS/EKS/GKE，還是公司內部平台？ | 你的主要 mental model 與操作工具 |
| Dev、staging、prod 是 namespace 分開還是 cluster 分開？ | 避免在錯誤環境操作 |
| Image registry 用 ACR、ECR、Harbor 還是其他？ | Image 怎麼 build 與 push |
| CI/CD 如何更新 image 與 deployment？ | 上線流程 |
| K8s 設定用純 YAML、Helm、Kustomize 或 Argo CD/GitOps？ | 你應先學哪套工具 |
| Domain、TLS、Ingress / Gateway 由誰維護？ | API 對外入口如何建立 |
| Secrets 使用 K8s Secret、Key Vault、Secrets Manager 還是 Vault？ | 不要誤把敏感資料提交至 Git |
| Log、metrics、alerts 在哪裡看？ | 出錯排查第一站 |
| 正式 rollback 流程是什麼？ | 壞版如何快速救回 |
| Local development 是 Docker Compose 還是其他方式？ | 你如何最快在本機開始開發 |
| Database 是 managed DB 還是在 Kubernetes 中？ | API 連線、migration 與資料風險 |

---

## 13. 最後的全局 Overview：你應該在腦中看到的兩張圖

### 13.1 Container：從你的 Flask code 到使用者收到 response

```mermaid
flowchart TD
    DEV["你在本機寫程式<br/>app.py / requirements.txt / Dockerfile"]
    BUILD["docker build<br/>依 Dockerfile 建 image"]
    IMG["Image<br/>Python + Flask + code + CMD"]
    LOCAL["本機 container<br/>docker run -p 5000:5000"]
    TEST["你測試<br/>localhost:5000/health"]
    REG["Registry<br/>儲存 image"]
    CLOUD["雲端 container runtime<br/>App Service / Container Apps"]
    URL["公開 HTTPS endpoint"]
    USER["前端 / 使用者"]

    DEV --> BUILD --> IMG
    IMG --> LOCAL --> TEST
    IMG --> REG --> CLOUD --> URL --> USER
```

讀圖方式：

```text
Dockerfile 不會直接被使用者呼叫。
它先產生 image；image 在本機或雲端啟動成 container；
正在跑的 container 才真正接收 HTTP request。
```

### 13.2 Kubernetes：前端 request 如何進入 Flask API

```mermaid
flowchart TD
    USER["使用者"]
    FE["前端<br/>呼叫 https://api.example.com/api/products"]
    DNS["DNS / 公開入口"]
    CTRL["Ingress Controller<br/>真的接 HTTPS 流量"]
    ING["Ingress Rule<br/>api.example.com -> flask-api-service:80"]
    SVC["Service<br/>固定入口，依 label 選 Pod"]
    POD1["Pod A<br/>Flask container :5000"]
    POD2["Pod B<br/>Flask container :5000"]
    DB["Database<br/>通常 managed DB"]
    DEP["Deployment<br/>image + replicas + rollout/rollback"]
    CFG["ConfigMap / Secret<br/>APP_ENV / DATABASE_URL"]

    USER --> FE --> DNS --> CTRL --> ING --> SVC
    SVC --> POD1
    SVC --> POD2
    POD1 --> DB
    POD2 --> DB
    DEP -. "維持與更新" .-> POD1
    DEP -. "維持與更新" .-> POD2
    CFG -. "注入環境變數" .-> POD1
    CFG -. "注入環境變數" .-> POD2
```

讀圖方式：

```text
外部 user flow：Frontend -> Ingress -> Service -> Pod/Container -> DB -> Response
部署管理 flow：Deployment -> 建立/更新/補回 Pods
設定管理 flow：ConfigMap/Secret -> 提供環境變數給 Pods
```

---

## 14. 結語

作為原本熟悉 Azure / AWS Web App 的 Flask 全端工程師，你不需要一開始就鑽進 Kubernetes 底層。先把新的責任拆清楚：

```text
以前：我把 Flask code 交給 Web App 平台跑。

現在 Docker：
我把 Flask code、Python、dependencies 與啟動方式做成 image，
先在本機跑 container，確認同一個包可以工作。

現在 Kubernetes：
我宣告 image 要跑幾份、request 怎麼進來、設定從哪取得、
怎麼查看 log、怎麼 scale、怎麼 rollback。
```

先真正跑通一次：

```text
Flask -> Docker build/run -> Deployment -> Service -> Ingress -> Logs/Scale/Rollback
```

你就已經掌握入職最實用的主線。
