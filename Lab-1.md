# Lab 1: Kubernetes 101 - Pods & Deployments

**เป้าหมาย:** 
เรียนรู้วิธีการ Deploy Application เบื้องต้นบน Kubernetes โดยใช้ Pod (หน่วยที่เล็กที่สุด) และ Deployment (ตัวจัดการ Pod) พร้อมทดสอบการทำงานภายใน Namespace ตัวเอง (`default`)

## 1. สร้าง Pod ง่ายๆ ด้วย Nginx
Pod คือที่อยู่ของ Container สร้างไฟล์ `nginx-pod.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  namespace: default
  labels:
    app: website
spec:
  containers:
  - name: nginx
    image: nginx:alpine
    ports:
    - containerPort: 80
```

รันคำสั่งใช้งานและตรวจสอบ:
```bash
kubectl apply -f nginx-pod.yaml -n default
kubectl get pods -n default
```

## 2. เข้าไปรันคำสั่งใน Pod
เมื่อ Pod อยู่ในสถานะ `Running` เราสามารถใช้ `kubectl exec` เพื่อเข้าไปรันคำสั่งเสมือนการ SSH เข้าไปใช้งานคอนเทนเนอร์
```bash
kubectl exec -it web-pod -n default -- /bin/sh
```
ภายใน Pod ลองรันคำสั่งง่ายๆ:
```bash
ip a
wget -qO- 127.0.0.1
exit
```

## 3. จัดการระบบอัตโนมัติด้วย Deployment
การสร้าง Pod เดี่ยวๆ ระบบจะไม่ Restart หรือสเกลจำนวนให้ หากเกิดปัญหา Node ล่ม ดังนั้นเราควรใช้สิ่งที่เรียกว่า `Deployment` 
สร้างไฟล์ `web-deploy.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
```

รันคำสั่ง:
```bash
kubectl apply -f web-deploy.yaml -n default
kubectl get pods -n default
```

ทดลองลบ Pod หนึ่งตัว แล้วสังเกตว่า Deployment จะสร้าง Pod ใหม่ขึ้นมาอัตโนมัติเพื่อให้ครบ 3 replicas:
```bash
kubectl delete pod <pod-name-from-deployment> -n default
kubectl get pods -n default -w
```
(กด Ctrl+C เพื่อออกจากโหมด wait)
