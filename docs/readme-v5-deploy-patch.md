<!-- วางต่อท้ายหัวข้อ "V5: Deploy ด้วย IaC" ใน README.md -->

### Deploy ซ้ำตั้งแต่ศูนย์ (ลำดับที่ใช้ใน evidence/v5)

![V5 workflow](docs/v5-deployment-workflow.png)

1. เปิด CloudShell (us-east-1) แล้ว clone repo
2. ตั้ง environment variable ด้วยค่าลับผ่าน shell เท่านั้น (ห้าม commit)
3. `bash infra/deploy-learnerlab.sh infra` -> รอ stack `cs361-infra-v5` เป็น `CREATE_COMPLETE`
4. `bash infra/deploy-learnerlab.sh backend` -> รอ stack `cs361-app-v5` เป็น `CREATE_COMPLETE`
5. `bash infra/deploy-learnerlab.sh dbinit` -> ต้องได้ `"ok":true` และ counts ตรงที่คาด (curriculum 3, course 165, prerequisite 112, graduation_rule 12)
6. `bash infra/deploy-learnerlab.sh outputs` -> เก็บ `ApiUrl`
7. ตั้ง Amplify rewrite `/api/<*>` -> `<ApiUrl>/api/<*>` (Rewrite 200) ตาม docs/amplify-api-rewrite.md ใน Console (ขั้นนี้ทำมือ)
8. (ถ้าต้องการ) เปิด `EnableDemoLogin` สำหรับสาธิต และปิดหลังเสร็จ

ค่า default ของ API throttle ใน `backend/template.yaml` ตรงกับ V6 After-2 คือ 60/100:

```bash
EXTRA_PARAMS="ApiThrottleRate=60 ApiThrottleBurst=100" bash infra/deploy-learnerlab.sh backend
```

เปลี่ยนโหมด NAT: `bash infra/deploy-learnerlab.sh nat instance|gateway|none`
ลบทั้งหมด: `bash infra/deploy-learnerlab.sh teardown`
ตรวจ migration ที่ apply จริง: query ตาราง `schema_migrations` หลัง dbinit
