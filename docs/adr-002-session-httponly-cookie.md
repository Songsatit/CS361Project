# ADR V4-V7: Session ด้วย JWT ใน HttpOnly Cookie

## Status

Accepted (บันทึกย้อนหลังเมื่อ 2 ธ.ค. 2569 จากหลักฐานใน implementation; ไม่ได้เขียนตอนตัดสินใจ)

## Context

V4 เพิ่ม authentication และการแยกสิทธิ์ตามบทบาท ระบบต้องเก็บ session ของผู้ใช้ที่เห็นข้อมูลเกรดส่วนบุคคล
ถ้า token อ่านได้ด้วย JavaScript ช่องโหว่ XSS จะทำให้ token รั่วได้

## Decision

- ออก JWT จาก AuthFunction แล้วตั้งเป็น cookie `HttpOnly; Secure; SameSite=Lax` (backend/src/api.mjs)
- ให้ Amplify rewrite `/api/*` ไป API Gateway เพื่อให้ frontend กับ API เป็น same-origin
- ตรวจ CSRF header, JWT issuer/audience/อายุ ที่ server ทุกคำขอ
- ตั้ง CSP/HSTS ใน `customHttp.yml`

## Alternatives considered

- เก็บ token ในที่ที่ JavaScript อ่านได้ (เช่น localStorage)
- เรียก API ข้ามโดเมน (ไม่ใช้ same-origin rewrite)

## Consequences

- ลดความเสี่ยง token รั่วจาก XSS และใช้ SameSite=Lax ได้
- ต้องมี CSRF header และต้องตั้ง rewrite ใน Amplify Console เอง (ทำมือ ดู docs/amplify-api-rewrite.md)
- โค้ดยังคืน token ใน body ช่วง transition (ดู comment ใน api.mjs) ควรเอาออกเมื่อ frontend ไม่ใช้แล้ว

## Evidence

- backend/src/api.mjs, customHttp.yml, docs/amplify-api-rewrite.md
- backend/test: CSRF header ขาด -> 403, JWT ผิด -> 401 (npm test ผ่าน 123/123 เมื่อ 2 ธ.ค. 2569)
