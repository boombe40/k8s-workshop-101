# Homework: Kubernetes & Cilium Zero-Trust Network (Star Wars Edition)

เนื่องจาก Lab ในห้องเรียนเราใช้ shared cluster (Namespace: `default`) ซึ่งมีข้อจำกัดด้านสิทธิ์ระดับ Cluster Level เพื่อความปลอดภัย ทำให้เราไม่สามารถปรับแต่งนโยบายเครือข่ายระดับสูง (CiliumNetworkPolicy, CiliumEgressGateway) ได้ด้วยตัวเองทั้งหมด

การบ้านนี้จึงให้นิสิตจับกลุ่มกันสร้าง Cluster ของตัวเอง เพื่อทดลองฟีเจอร์ระดับสูงเหล่านี้ของ Cilium & eBPF ผ่านธีม **Star Wars Demo**

## Prerequisites
- เครื่อง Linux (แนะนำ Ubuntu 22.04) อย่างน้อย 2 เครื่อง (Master 1, Worker 1)
- ติดตั้ง `k0s` และเลือกใช้ `Cilium` เป็น CNI

---

## Part 1: Cluster Setup (k0s + Cilium)

ให้น้องๆ ศึกษาและทำตามคู่มือการติดตั้งจาก Official Documentation ทั้ง 3 ส่วนดังนี้:

1. **สร้าง Cluster เบื้องต้นด้วย k0sctl**:  
   🔗 [k0sproject/k0sctl GitHub Repository](https://github.com/k0sproject/k0sctl)

2. **ติดตั้ง Cilium แบบ CNI ลงบน k0s**:  
   🔗 [Cilium Installation for k0s](https://docs.cilium.io/en/stable/installation/k0s/)  
   *(หมายเหตุ: แนะนำให้ติดตั้งด้วย Helm หรือ Cilium CLI)*

3. **เปิดใช้งาน Hubble UI**:  
   🔗 [Hubble UI Setup Documentation](https://docs.cilium.io/en/stable/observability/hubble/hubble-ui/#hubble-ui)

---

## Part 2: Star Wars Deployment (Visibility)

**เป้าหมาย:** สร้างกองทัพจักรวรรดิและฝ่ายพันธมิตร เพื่อสังเกตการสื่อสาร

1. **Deploy Application**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: deathstar
spec:
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
    name: http
  selector:
    org: empire
    class: deathstar
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deathstar
spec:
  replicas: 2
  selector:
    matchLabels:
      org: empire
      class: deathstar
  template:
    metadata:
      labels:
        org: empire
        class: deathstar
    spec:
      containers:
      - name: deathstar
        image: cilium/starwars
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: tiefighter
  labels:
    org: empire
    class: tiefighter
spec:
  containers:
  - name: spaceship
    image: nicolaka/netshoot
    command: ["sleep", "infinity"]
---
apiVersion: v1
kind: Pod
metadata:
  name: xwing
  labels:
    org: alliance
    class: xwing
spec:
  containers:
  - name: spaceship
    image: nicolaka/netshoot
    command: ["sleep", "infinity"]
```

2. **Test Connectivity (Default Allow)**
ลองทดสอบการ "Landing" ที่ Death Star จากยานทั้งสองลำ:
```bash
# Tiefighter (ฝ่ายเดียวกัน) - ต้องเข้าได้
kubectl exec tiefighter -- curl -s -XPOST http://deathstar/v1/request-landing

# X-wing (ฝ่ายตรงข้าม) - ปัจจุบันยังเข้าได้ (เพราะไม่มี Rule)
kubectl exec xwing -- curl -s -XPOST http://deathstar/v1/request-landing
```

---

## Part 3: Galactic Defense (L3/L4/L7 Policy)

**เป้าหมาย:** ใช้ CiliumNetworkPolicy (CNP) มาคุมความปลอดภัยแบบละเอียด

1. **L3/L4 Isolation: อนุญาตเฉพาะฝ่ายจักรวรรดิ**
```yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: secure-deathstar-l4
spec:
  endpointSelector:
    matchLabels:
      org: empire
      class: deathstar
  ingress:
  - fromEndpoints:
    - matchLabels:
        org: empire
    toPorts:
    - ports:
      - port: "80"
        protocol: TCP
```
*ทดสอบ:* `tiefighter` ต้องเข้าได้, `xwing` ต้องโดนบล็อก (Timeout)

2. **L7 Deep Dive: ปกป้องจุดอ่อน (Exhaust Port)**
เราจะอนุญาตให้ `tiefighter` มา Landing ได้ (`POST /v1/request-landing`) แต่ห้ามเข้าถึงจุดอ่อน (`POST /v1/exhaust-port`)
```yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: secure-deathstar-l7
spec:
  endpointSelector:
    matchLabels:
      org: empire
      class: deathstar
  ingress:
  - fromEndpoints:
    - matchLabels:
        org: empire
    toPorts:
    - ports:
      - port: "80"
        protocol: TCP
      rules:
        http:
        - method: "POST"
          path: "/v1/request-landing"
```
*ทดสอบคำสั่งจาก tiefighter:*
```bash
# ควรได้ 200 OK (Ship landed)
kubectl exec tiefighter -- curl -i -XPOST http://deathstar/v1/request-landing

# ควรโดน 403 Forbidden (Access denied จาก Envoy proxy ของ Cilium)
kubectl exec tiefighter -- curl -i -XPOST http://deathstar/v1/exhaust-port
```

---

## Part 4: Egress Control (DNS Policy)

**เป้าหมาย:** คุมการเชื่อมต่อออกสู่ "Hyper-space" (ภายนอก Cluster)

1. **DNS-Based Egress Policy**
อนุญาตให้ `deathstar` เชื่อมต่อไปยัง `google.com` ได้เพียงที่เดียวเท่านั้น
```yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: egress-google-only
spec:
  endpointSelector:
    matchLabels:
      class: deathstar
  egress:
  - toFQDNs:
    - matchPattern: "*google.com"
    toPorts:
    - ports:
      - port: "443"
        protocol: TCP
      - port: "80"
        protocol: TCP
  - toEndpoints:
    - matchLabels:
        "k8s:io.kubernetes.pod.namespace": kube-system
        "k8s:k8s-app": kube-dns
    toPorts:
    - ports:
      - port: "53"
        protocol: UDP
      rules:
        dns:
        - matchPattern: "*"
```

---

## Part 5: Advanced Outbound (Egress Gateway - Optional)

**เป้าหมาย:** จัดการไอพีขาออก (Static IP Outbound) กรณีต้องไป whitelist กับระบบภายนอก

*(หมายเหตุ: ฟีเจอร์นี้ต้องเปิดใช้งานผ่าน `cilium install --set egressGateway.enabled=true` และต้องมีสิทธิ์เข้าถึง Node Labeling)*

ให้ใช้ `CiliumEgressGatewayPolicy` เพื่อกำหนดให้ Traffic จากยานที่ต้องการ ออกไปผ่าน **Gateway Node** ที่กำหนด และถือครอง IP ขาออกเพียงหนึ่งเดียว (Static IP) เพื่อความปลอดภัยสูงสุด

---
**สิ่งที่ต้องส่ง:**
1. รายงานสรุปผลการรันคำสั่ง พร้อม Screenshot จาก Hubble UI (ที่แสดง traffic flows)
2. ไฟล์ YAML ที่ใช้งานจริงทั้งหมด
3. ผลการทดสอบ `curl` ในเคสต่างๆ (L4 Filter, L7 Filter, DNS Filter)
