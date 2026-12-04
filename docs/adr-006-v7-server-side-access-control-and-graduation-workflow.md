# ADR V7: Server-side Access Control and Graduation Review Workflow

## Status

Accepted (บันทึกย้อนหลังเมื่อ 3 ธ.ค. 2569 จาก implementation และหลักฐาน V7)

## Context

V7 รวมการกรอกผลการเรียน การประเมินการสำเร็จการศึกษา และการตรวจโดยอาจารย์/เจ้าหน้าที่ไว้ในระบบเดียว ข้อมูลผลการเรียนเป็นข้อมูลส่วนบุคคล จึงต้องแยกสิทธิ์ระหว่างนักศึกษา ผู้ตรวจ และผู้ดูแลหลักสูตรอย่างชัดเจน

ระบบยังต้องรองรับกรณีที่นักศึกษากรอกข้อมูลเองและส่งให้เจ้าหน้าที่ตรวจ โดยต้องป้องกันการแก้ไขหลังส่งตรวจ และต้องบันทึกประวัติการเปลี่ยนสถานะเพื่อให้ตรวจสอบย้อนหลังได้

## Decision

1. ตรวจ `role`, เจ้าของข้อมูล และ `assignment` ที่ Backend ทุกคำขอที่เกี่ยวข้องกับผลการเรียนและการตรวจจบ ไม่พึ่งการซ่อนปุ่มใน Frontend
2. ให้นักศึกษาอ่านได้เฉพาะข้อมูลของตนเอง อาจารย์/เจ้าหน้าที่อ่านได้เฉพาะนักศึกษาที่ได้รับ assignment และให้ `curriculum_admin` จัดสรรรายชื่อได้แต่ไม่มีสิทธิ์อ่านผลการเรียน
3. ใช้ workflow สถานะ:

   ```text
   DRAFT -> SUBMITTED -> RETURNED หรือ APPROVED
   ```

4. อนุญาตให้แก้ไขเฉพาะ `DRAFT` และ `RETURNED` เมื่อเป็นเจ้าของข้อมูล ล็อกการแก้ไขหลัง `APPROVED` และปฏิเสธการ review หากสถานะไม่ใช่ `SUBMITTED`
5. บังคับ CSRF header สำหรับคำขอที่เปลี่ยนข้อมูล และเก็บ session ใน `HttpOnly; Secure; SameSite=Lax` cookie
6. ติดป้ายข้อมูลที่นักศึกษากรอกเองว่า `self_reported/unverified` แม้ข้อมูลดังกล่าวจะถูกนำไปคำนวณผลประเมินตามค่า `CountSelfReportedGrades=true` ระบบจะไม่อนุญาตให้อนุมัติจบจนกว่าเจ้าหน้าที่จะตรวจยืนยัน
7. บันทึก assignment และการเปลี่ยนสถานะ submission ลง audit log

## Alternatives considered

- ตรวจสิทธิ์เฉพาะใน Frontend: ไม่เลือก เพราะผู้ใช้สามารถเรียก API โดยตรงและ bypass การซ่อนปุ่มได้
- ให้ Curriculum Admin อ่านผลการเรียนได้เพื่อความสะดวก: ไม่เลือก เพราะขัดกับ least privilege และ separation of duties
- ใช้สถานะเดียวโดยไม่เก็บ history: ไม่เลือก เพราะตรวจสอบว่าใครส่งกลับหรืออนุมัติเมื่อใดไม่ได้
- เก็บ token ใน localStorage: ไม่เลือกเป็นแนวทางหลัก เพราะ JavaScript อ่าน token ได้เมื่อเกิด XSS

## Consequences

### Positive

- ลดความเสี่ยงการเปิดเผยผลการเรียนข้ามบุคคล
- บังคับ workflow ที่อธิบายได้และตรวจสอบย้อนหลังได้
- แยกหน้าที่ระหว่างผู้จัดสรรนักศึกษากับผู้ตรวจผลการเรียน
- ป้องกันการอนุมัติจากข้อมูลที่นักศึกษากรอกเองและยังไม่ยืนยัน

### Trade-offs and known gaps

- HttpOnly cookie ต้องใช้ CSRF header และต้องตั้ง Amplify same-origin rewrite
- การตรวจ assignment ที่ Backend เพิ่ม query และ logic ใน API
- ระบบยังคืน token ใน response body ช่วง transition ตาม comment ใน `backend/src/api.mjs`; ควรนำออกเมื่อ frontend ไม่ต้องใช้แล้ว
- หลักฐาน V7 ส่วน runtime และ policy บางอย่างยังขึ้นกับข้อมูล Demo และ automated tests

## Evidence

- `backend/src/api.mjs`: cookie, CSRF, role/assignment checks และ submission workflow
- `backend/migrations/021_graduation_submission_workflow.sql`: submission status และ history
- `backend/migrations/017_graduation_user_directory.sql`: directory ของผู้ที่ login ผ่าน TU
- `backend/test/`: automated tests ด้าน auth, role, CSRF และ graduation
- `evidence/v7/`: runtime screenshots
- `docs/v7-architecture.png`: Architecture V7
- `docs/adr-002-session-httponly-cookie.md`: รายละเอียด cookie และ same-origin rewrite
