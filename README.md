# CS361Project G650-08

# Curriculum Information & Graduation Verification System (V7)

ระบบข้อมูลหลักสูตรและตรวจสอบการสำเร็จการศึกษา รองรับการดูหลักสูตร การกรอกผลการเรียน
การประเมินตามหมวด การส่งตรวจ และการตรวจสอบโดยเจ้าหน้าที่ตามสิทธิ์

โค้ดหลักอยู่ที่ branch `main`
 
## 🔗 ลิงก์และการเข้าถึง
 
- **ระบบที่ Deploy แล้ว:** [https://main.d1dj5sn1325cn9.amplifyapp.com/]
- **Architecture Diagram V7:** [![V7 Architecture Diagram](docs/v7-architecture.png)](docs/v7-architecture.png)
- **GitHub Repository:** [https://github.com/Songsatit/CS361Project.git]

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
 
---
 
## 🖥️ วิธีรันระบบจากเครื่อง (Local Setup)
 
ระบบเป็น Static Website ล้วน ๆ (HTML/CSS/JS) ไม่มี backend หรือ dependency ที่ต้องติดตั้ง
 
1. Clone repository นี้ลงเครื่อง แล้วสลับไปที่ branch `main`
```bash
   git clone https://github.com/Songsatit/CS361Project.git
   cd CS361Project
   git checkout main
```
2. เปิดระบบได้หลายวิธี เลือกวิธีใดวิธีหนึ่ง:
   - เปิดไฟล์ index.html ด้วยเบราว์เซอร์โดยตรง
   - ใช้ VS Code extension "Live Server" คลิกขวาที่ index.html แล้วเลือก 
     "Open with Live Server"

3. ไม่ต้องติดตั้ง dependency เพิ่มเติม ระบบใช้ JavaScript ล้วนพร้อมข้อมูลที่ฝังไว้ในไฟล์ `script.js`
---
## Project Definition

ระบบข้อมูลหลักสูตรและการตรวจสอบการสำเร็จการศึกษา เป็นระบบกลางที่ช่วยให้ผู้ใช้สามารถเข้าถึง ค้นหา และสอบถามข้อมูลที่เกี่ยวข้องกับหลักสูตร เช่น ข้อมูลหลักสูตร แผนการเรียน รายวิชา วิชาบังคับก่อน และเงื่อนไขการสำเร็จการศึกษา

ระบบจะพัฒนาอย่างต่อเนื่องตาม Requirements ของ V1–V7 โดยในแต่ละ Version จะเพิ่มความสามารถและปรับปรุง Architecture ให้เหมาะสมกับความต้องการของระบบ

## Project Vision

พัฒนาระบบที่รองรับกระบวนการด้านการศึกษาอย่างครบวงจร ตั้งแต่การเข้าถึงข้อมูล การค้นหา การตรวจสอบการสำเร็จการศึกษา ไปจนถึงการบริหารจัดการข้อมูลหลักสูตรอย่างเป็นระบบและปลอดภัย

## V1 – Information

V1 มุ่งเน้นให้บุคคลทั่วไปสามารถเข้าถึงข้อมูลหลักสูตรได้โดยไม่ต้องเข้าสู่ระบบ

### Primary User

บุคคลทั่วไปที่ต้องการดู ค้นหา และสอบถามข้อมูลที่เกี่ยวข้องกับหลักสูตร

### V1 Features

- ดูข้อมูลคณะ สาขา และหลักสูตร
- ค้นหาและกรองข้อมูลตามคณะและสาขา
- ดูรายละเอียดหลักสูตร
- ดูโครงสร้างหลักสูตรและแผนการเรียน
- ค้นหาและดูรายละเอียดรายวิชา
- ดูวิชาบังคับก่อนและความสัมพันธ์ระหว่างรายวิชา
- ดูเงื่อนไขการสำเร็จการศึกษา
- สอบถามข้อมูลที่เกี่ยวข้องกับหลักสูตร

## Boundary

### Inside the System

- ข้อมูลหลักสูตร
- ข้อมูลแผนการเรียน
- ข้อมูลรายวิชา
- รายละเอียดรายวิชา
- วิชาบังคับก่อน
- เงื่อนไขการสำเร็จการศึกษา
- การค้นหาและเรียกดูข้อมูล
- การสอบถามข้อมูลเกี่ยวกับหลักสูตร

### Outside the System

- การลงทะเบียนเรียน
- การจัดตารางเรียน
- การบริหารจัดการหลักสูตร
- การตรวจสอบการสำเร็จการศึกษาของนักศึกษาแต่ละบุคคล

### External Actor

- บุคคลทั่วไป

### External Systems / Data Sources

แหล่งข้อมูลภายนอกที่เกี่ยวข้องจะต้องได้รับการตรวจสอบและยืนยันก่อนนำมาใช้เป็นแหล่งข้อมูลของระบบ เช่น

- ระบบข้อมูลมหาวิทยาลัย
- ระบบหรือเว็บไซต์ TCAS
- เว็บไซต์หรือเอกสารหลักสูตรจากแหล่งข้อมูลทางการ

### Boundary Flows

**ผู้ใช้ → ระบบ**

- ค้นหาคณะ / สาขา / หลักสูตร
- กรองข้อมูลตามคณะและสาขา
- ดูรายละเอียดหลักสูตร
- ดูโครงสร้างและแผนการเรียน
- ค้นหาและดูรายละเอียดรายวิชา
- ดูวิชาบังคับก่อน
- ดูเงื่อนไขการสำเร็จการศึกษา
- สอบถามข้อมูลเกี่ยวกับหลักสูตร

**ระบบ → ผู้ใช้**

- แสดงผลการค้นหา
- แสดงรายละเอียดหลักสูตรและสาขา
- แสดงรายการและรายละเอียดรายวิชา
- แสดงวิชาบังคับก่อนและความสัมพันธ์ระหว่างรายวิชา
- แสดงเงื่อนไขการสำเร็จการศึกษา
- แสดงคำตอบหรือข้อมูลที่เกี่ยวข้องกับคำถาม

**External Systems / Data Sources → ระบบ**

- ข้อมูลหลักสูตรและรายวิชา
- ข้อมูลการเปลี่ยนแปลงหลักสูตร
- ข้อมูลจากแหล่งข้อมูลต้นทางที่เกี่ยวข้อง

> รูปแบบการรับหรือแลกเปลี่ยนข้อมูล และ Source of Truth จะได้รับการตรวจสอบและกำหนดให้ชัดเจนตามผลการ Validate และ Project Grill
