# CS361Project G650-08

# Curriculum Information & Graduation Verification System (V7)

ระบบข้อมูลหลักสูตรและตรวจสอบการสำเร็จการศึกษา รองรับการดูหลักสูตร การกรอกผลการเรียน
การประเมินตามหมวด การส่งตรวจ และการตรวจสอบโดยเจ้าหน้าที่ตามสิทธิ์

โค้ดหลักอยู่ที่ branch `main`

## ลิงก์และการเข้าถึง

- ระบบที่ Deploy แล้ว: https://main.d1dj5sn1325cn9.amplifyapp.com/
- Architecture Diagram V7: [docs/v7-architecture.png](docs/v7-architecture.png)
- GitHub Repository: https://github.com/Songsatit/CS361Project.git

![Architecture Diagram V7](docs/v7-architecture.png)

## ภาพรวมความสามารถตามเวอร์ชัน

| เวอร์ชัน | ขอบเขตหลัก |
|---|---|
| V1 | ค้นหาและเรียกดูข้อมูลคณะ หลักสูตร รายวิชา แผนการเรียน และ prerequisite |
| V2 | เชื่อมต่อข้อมูลแบบ dynamic ผ่าน API Gateway, Lambda และ RDS MySQL |
| V3 | เพิ่ม authentication, ข้อมูลผู้ใช้ และการควบคุมสิทธิ์ตามบทบาท |
| V4 | เพิ่มการกรอกเกรด การประเมินการจบ การส่งตรวจ และ workflow เจ้าหน้าที่ |
| V5 | เพิ่ม Infrastructure as Code, SAM/CloudFormation, CI และ runbook สำหรับ deploy |
| V6 | เพิ่ม Locust read-only load test และวิเคราะห์ API throttle, latency และ cost |
| V7 | เพิ่มการจัดหมวดหลักสูตรจริง เงื่อนไขกลุ่มวิชา prerequisite warnings และ evidence |

## สถาปัตยกรรมโดยย่อ

ผู้ใช้เปิด Static SPA จาก AWS Amplify แล้วเรียก `/api/*` ผ่าน API Gateway ไปยัง Lambda
ใน VPC โดย Lambda อ่านและเขียนข้อมูลหลักสูตร ผลการเรียน และ workflow ใน Amazon RDS
MySQL ส่วนการยืนยันตัวตนใช้ TU REST API ผ่าน NAT Instance ระบบบันทึก log ของ Lambda
ไว้ใน CloudWatch และมี importer สำหรับนำเข้าข้อมูลหลักสูตรจาก Course Catalog API

การประเมินการจบแบ่งเป็นหมวดและกลุ่มเงื่อนไข เช่น `all`, `one_of`, `one_group_of`
และ `pick_credits` โดยแสดงหน่วยกิตที่ได้ หน่วยกิตที่ขาด วิชาบังคับที่ยังไม่ผ่าน
และคำเตือนให้ผู้ใช้กับเจ้าหน้าที่ตรวจสอบได้

## หลักฐานการทดสอบ

- V5 deployment evidence: [evidence/v5](evidence/v5)
- V6 load-test evidence: [evidence/v6](evidence/v6)
- V7 runtime screenshots: [evidence/v7](evidence/v7)
- V6 cost evidence: อยู่ใน `evidence/v6/cost-explorer-2026-12-01-02-*.json`

## V5: Deploy ด้วย IaC

V5 ใช้ AWS SAM/CloudFormation และสคริปต์ `infra/deploy-learnerlab.sh` โดยต้องรันจาก
AWS CloudShell ใน `us-east-1` ห้ามใส่ password หรือ API key ลง README หรือ commit ลง Git

```bash
cd ~/CS361Project
export FRONTEND_ORIGIN='https://main.<amplify-app-id>.amplifyapp.com'
export DB_APP_PASSWORD='ใส่ผ่าน shell ที่ปลอดภัย'
export TU_APPLICATION_KEY='ใส่ผ่าน shell ที่ปลอดภัย'

bash infra/deploy-learnerlab.sh infra    # สร้าง/ปรับ network และ RDS เมื่อได้รับอนุมัติ
bash infra/deploy-learnerlab.sh backend  # deploy API/Lambda
bash infra/deploy-learnerlab.sh dbinit   # สร้าง DB/import/migration เมื่อได้รับอนุมัติ
bash infra/deploy-learnerlab.sh outputs  # แสดง stack outputs
```

## V6: Load test ด้วย Locust

Workload อยู่ที่ [loadtest/locustfile.py](loadtest/locustfile.py) และคู่มือเต็มอยู่ที่
[loadtest/README.md](loadtest/README.md) การทดสอบเป็น read-only และ Step Load จะเพิ่มผู้ใช้
เป็น 10, 20, 40 และ 80 คน

```powershell
py -m pip install locust
$env:API_URL = 'https://main.<amplify-app-id>.amplifyapp.com'
New-Item -ItemType Directory -Force results | Out-Null
py -m locust -f .\loadtest\locustfile.py --host $env:API_URL `
  --headless --html results\v6-after.html --csv results\v6-after --only-summary
```

## วิธีรันระบบจากเครื่อง (Local Setup)

```bash
git clone https://github.com/Songsatit/CS361Project.git
cd CS361Project
git checkout main
```

Frontend เป็น static SPA สามารถเปิด `index.html` ด้วย Live Server ได้ ส่วน API และ
ฐานข้อมูลใช้ค่าที่ deploy บน AWS ตามคู่มือ V5

## Project Definition

ระบบข้อมูลหลักสูตรและตรวจสอบการสำเร็จการศึกษา CS361 เป็นเว็บแอปพลิเคชันที่ให้ผู้ใช้ค้นหา
หลักสูตร รายวิชา แผนการเรียน และวิชาบังคับก่อน นักศึกษาสามารถกรอกผลการเรียน
ตรวจความก้าวหน้าตามหมวด ตรวจ prerequisite แบบแจ้งเตือน และส่งชุดเกรดให้เจ้าหน้าที่ตรวจ

เจ้าหน้าที่สามารถดูเฉพาะนักศึกษาที่ได้รับมอบหมาย ตรวจสอบรายการที่นักศึกษากรอกเอง
ส่งกลับแก้ไข หรืออนุมัติผลการตรวจ โดยระบบบังคับใช้สิทธิ์และสถานะ workflow ที่ server

## Project Vision

พัฒนาระบบที่รองรับกระบวนการด้านการศึกษาอย่างปลอดภัย ตั้งแต่การเข้าถึงข้อมูลหลักสูตร
การกรอกและตรวจผลการเรียน การประเมินการจบตามหมวด ไปจนถึงการทำงานร่วมกันระหว่าง
นักศึกษาและเจ้าหน้าที่ตรวจสอบ

## ขอบเขตระบบ V7

### ผู้ใช้งาน

- นักศึกษา
- อาจารย์/เจ้าหน้าที่ผู้ตรวจ
- Curriculum Admin

### สิ่งที่อยู่ในระบบ

- ข้อมูลหลักสูตร แผนการเรียน รายวิชา และ prerequisite
- การกรอก/แก้ไขเกรดและการเรียนซ้ำ
- การจัดหมวดและประเมินความก้าวหน้าการจบ
- การแจ้งเตือน prerequisite และข้อมูลที่ยังไม่ครบ
- การส่งตรวจ ส่งกลับแก้ไข และอนุมัติผลตรวจ
- การยืนยันหรือปฏิเสธรายการที่นักศึกษากรอกเอง
- การจำกัดสิทธิ์ตามบทบาทและ assignment
- ประวัติการเปลี่ยนสถานะและ audit log

### สิ่งที่อยู่นอกระบบ

- การลงทะเบียนเรียนจริงของมหาวิทยาลัย
- การจัดตารางเรียนจริง
- การแก้ไขข้อมูลทะเบียนต้นฉบับ
- การอนุมัติจบขั้นสุดท้ายโดยสำนักทะเบียน

### ระบบภายนอกและแหล่งข้อมูล

- TU REST API สำหรับยืนยันตัวตนและข้อมูลผู้ใช้
- Course Catalog API สำหรับข้อมูลรายวิชาและหลักสูตร
- AWS Amplify, API Gateway, Lambda, RDS MySQL และ CloudWatch เป็นบริการโครงสร้างพื้นฐาน

### การไหลของข้อมูลหลัก

**ผู้ใช้ → ระบบ**

- เข้าสู่ระบบและดูข้อมูลตามบทบาท
- ค้นหาหลักสูตร/รายวิชา
- กรอกผลการเรียนและส่งตรวจ
- เจ้าหน้าที่ตรวจรายการที่ได้รับมอบหมาย

**ระบบ → ผู้ใช้**

- แสดงหลักสูตร แผนการเรียน และผลตรวจจบ
- แสดงหมวดที่ครบ/ขาดและคำเตือน
- แสดงสถานะ DRAFT, SUBMITTED, RETURNED และ APPROVED
- แสดงเหตุผลการส่งกลับและประวัติการดำเนินการ

**ระบบภายนอก → ระบบ**

- ข้อมูลหลักสูตรและรายวิชาจาก Course Catalog API
- ผลการยืนยันตัวตนจาก TU REST API

V1 เป็นขอบเขตเริ่มต้นของระบบสำหรับการค้นหาและดูข้อมูลหลักสูตร ส่วน README นี้อธิบาย
ขอบเขตระบบปัจจุบันใน V7 ซึ่งต่อยอดจากความสามารถของ V1–V6
