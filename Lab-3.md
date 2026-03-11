# Lab 3: Kubernetes 101 - ConfigMaps & Secrets

**เป้าหมาย:** 
ศึกษาการแยกข้อมูล Configuration และข้อมูลลับ (Secret) ออกจาก Application Code ซึ่งเป็นหลักการสำคัญของการทำ 12-Factor App ภายใน Namespace (`default`)

## 1. สร้าง ConfigMap และ Secret
เราจะสร้างไฟล์ `config-secret.yaml` ซึ่งบรรจุทั้ง ConfigMap สำหรับการตั้งค่าทั่วไป และ Secret สำหรับรหัสผ่าน:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: default
data:
  APP_COLOR: "blue"
  APP_MODE: "production"
---
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
  namespace: default
type: Opaque
stringData:
  DB_USER: "admin"
  DB_PASS: "supersecret123"
```
*(หมายเหตุ: การใช้ field `stringData` ใน Secret ช่วยให้ผู้อ่านไม่ต้องเข้ารหัส Base64 เอง Kubernetes จะจัดการเข้ารหัสให้เมื่อจัดเก็บข้อมูล)*

รันคำสั่ง:
```bash
kubectl apply -f config-secret.yaml -n default
kubectl get cm,secret -n default
```

## 2. นำไปใช้งานร่วมกับ Pod
สร้างไฟล์ `app-with-config.yaml` โดยเราจำลองแอปที่นำค่าคอนฟิกไปใช้เป็น Environment Variables:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-test-pod
  namespace: default
spec:
  containers:
  - name: test-app
    image: nginx:alpine
    env:
    - name: COLOR
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_COLOR
    - name: DATABASE_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: DB_PASS
```

รันคำสั่งสร้าง Pod:
```bash
kubectl apply -f app-with-config.yaml -n default
```

## 3. ตรวจสอบ Environment ของ Container
สามารถใช้ `kubectl exec` เข้าไปดูว่า Environment ถูกใส่ให้ Pod จริงหรือไม่:
```bash
kubectl exec -it config-test-pod -n default -- env | grep -E "COLOR|DATABASE"
```

คุณจะเจอผลลัพธ์:
```text
COLOR=blue
DATABASE_PASSWORD=supersecret123
```
แสดงว่า Application ภายในรู้ข้อมูลรหัสผ่านและโครงสร้างระบบเรียบร้อยโดยที่ไม่ต้อง Hard-code สิ่งเหล่านี้เข้าไปใน Image