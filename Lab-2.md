# Lab 2: Kubernetes 101 - Networking & Services

**เป้าหมาย:** 
เพราะว่า Pod อาจถูกลบและสร้างใหม่ได้ตลอดเวลา ทำให้ IP Address ของ Pod เปลี่ยนไปเสมอ `Service` เกิดมาเพื่อเป็นตัวกลางในการเชื่อมต่อ เป็น Load Balancer ภายใน และให้ตัวแปลงชื่อ (DNS) ที่คงที่ใน Namespace (`default`)

## 1. สร้าง Service สำหรับ Deployment
สร้างไฟล์ `web-service.yaml` เพื่อต่อเข้ากับ `web-deployment` จาก Lab 1 (ระบบจะใช้ Label selector เพื่อค้นหา Pods ของคุณ):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  namespace: default
spec:
  selector:
    app: web-app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: ClusterIP
```

รันคำสั่ง:
```bash
kubectl apply -f web-service.yaml -n default
kubectl get svc -n default
```
(จะเห็นบริการ `web-svc` และมี CLUSTER-IP แสดงขึ้นมา)

## 2. ทดสอบความสามารถ Service Discovery
สร้าง Pod ชั่วคราว (เรียกใช้เครื่องมือ netshoot) เพื่อเป็นผู้ใช้งาน:
```bash
kubectl run netshoot-test --image=nicolaka/netshoot -n default -it --rm --restart=Never -- /bin/bash
```

ใน bash ของ netshoot Container ให้ทดลองใช้เครื่องมือเครือข่ายเรียกหา `web-svc`:
```bash
# พิมพ์คำสั่งด้านล่างใน terminal ของ netshoot
# Kubernetes Service จะสร้าง DNS ชื่อตรงกับชื่อ Service ให้
curl http://web-svc

# หรือใช้ชื่อเต็ม (FQDN - Fully Qualified Domain Name)
# รูปแบบ: <service-name>.<namespace>.svc.cluster.local
curl http://web-svc.default.svc.cluster.local
```

ทดลองใช้คำสั่ง `nslookup` เพื่อดูข้อมูล DNS:
```bash
nslookup web-svc
```

คุณจะพบว่า `web-svc` แจกจ่าย Traffic กลับไปยัง Pod จำนวน 3 ตัวที่เราสร้างไว้ได้โดยอัตโนมัติ เสมือนเป็น Load Balancer ของระบบ
