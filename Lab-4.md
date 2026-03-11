# Lab 4: Kubernetes 101 - Basic Security (Network Policy)

**เป้าหมาย:** 
ตามกติกา Zero-Trust เราจะต้องปิดกั้น Traffic พื้นฐาน โดยใช้ `NetworkPolicy` ปกติของ Kubernetes (ระดับ Namespace, L3/L4) 

## 1. เตรียมระบบจำลอง Environment
เราจะมี `backend` ซ่อนอยู่หลังบ้าน, `frontend` เป็นผู้ใช้งานที่ถูกต้อง และ `hacker` เป็นคนร้ายที่แอบแฝงเข้ามา

สร้าง `system-pod.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-backend
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: frontend-pod
  namespace: default
  labels:
    app: frontend
spec:
  containers:
  - name: netshoot
    image: nicolaka/netshoot
    command: ["sleep", "infinity"]
---
apiVersion: v1
kind: Pod
metadata:
  name: hacker-pod
  namespace: default
  labels:
    app: hacker
spec:
  containers:
  - name: netshoot
    image: nicolaka/netshoot
    command: ["sleep", "infinity"]
```

รันคำสั่ง 
```bash
kubectl apply -f system-pod.yaml
```

## 2. Default Deny Policy
ปัจจุบัน Pod ทั้งหมดสามารถคุยกันเองได้ตามค่าเริ่มต้น เราจึงต้องสร้าง Policy เป็น "ปิดกั้น Traffic เข้าทั้งหมด" สำหรับ Backend
สร้างไฟล์ `deny-all.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-backend-ingress
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
```

ทดสอบจากทั้งรัน `frontend-pod` และ `hacker-pod`:
```bash
# หา IP ของ backend Pod ในระบบ
BACKEND_IP=$(kubectl get pod -l app=backend -o jsonpath='{.items[0].status.podIP}')
echo $BACKEND_IP

# เข้าจาก hacker (จะต้องเกิดการ Timeout)
kubectl exec -it hacker-pod -- curl -m 3 http://$BACKEND_IP

# เข้าจาก frontend (จะต้อง Timeout เช่นเดียวกัน)
kubectl exec -it frontend-pod -- curl -m 3 http://$BACKEND_IP
```

## 3. อนุญาตเฉพาะผู้ประสงค์ดี
สร้างไฟล์ `allow-frontend.yaml` เพื่อเปิดพอร์ตให้เฉพาะ Label `app: frontend`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 80
```

รันการตั้งค่าและทดสอบอีกครั้ง:
```bash
kubectl apply -f allow-frontend.yaml

# ทดสอบ curl เข้าจาก frontend (ต้องได้ผลลัพธ์ 200)
kubectl exec -it frontend-pod -- curl -m 3 http://$BACKEND_IP

# ทดสอบ curl เข้าจาก hacker (ต้อง Timeout โดนบล็อก)
kubectl exec -it hacker-pod -- curl -m 3 http://$BACKEND_IP
```

นี่คือพื้นฐานของการจัดการ Security กลุ่ม Network (Zero-Trust/Micro-segmentation) โดยใช้ Kubernetes ในระดับเบื้องต้น
