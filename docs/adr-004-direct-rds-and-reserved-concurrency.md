# ADR V5-V6: ต่อ RDS ตรง (UseProxy=false) และจำกัด Reserved Concurrency

## Status

Accepted (บันทึกย้อนหลังเมื่อ 2 ธ.ค. 2569) · ส่วน reserved concurrency ถูกทดสอบแล้วว่าไม่ได้แก้คอขวด (ดู ADR-005)

## Context

Lambda หลาย instance ที่เปิด connection ไป RDS MySQL พร้อมกันอาจทำให้ DB ถูกท่วม RDS Proxy แก้ปัญหานี้ได้แต่มีค่าใช้จ่ายเพิ่ม

## Decision

- ตั้ง `UseProxy=false` ให้ Lambda ต่อ RDS ตรงผ่าน `DB_HOST` (RDS Proxy และ Secrets Manager ใน diagram เป็น optional/ไม่ใช้)
- จำกัด reserved concurrency: CurriculumRead 20, Auth 5 (`ReadReservedConcurrency`, `AuthReservedConcurrency` ใน backend/template.yaml)

## Alternatives considered

- RDS Proxy (connection pooling): ค่าใช้จ่ายเพิ่ม

## Consequences

- ต้นทุนต่ำกว่า แต่ไม่มี connection pool และเสี่ยง throttle เมื่อ concurrency ถึงเพดาน
- V6: เพิ่ม reserved concurrency ไม่ช่วย (failure 29.00% -> 29.18%) เพราะคอขวดคือ API Gateway throttle ไม่ใช่ Lambda/DB

## Evidence

- backend/template.yaml, evidence/v6 (v6-baseline.html, v6-after.html)
