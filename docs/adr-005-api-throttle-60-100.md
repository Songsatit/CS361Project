# ADR V6: ยก API Gateway Throttle เป็น 60/100

## Status

Accepted (บันทึกย้อนหลังเมื่อ 2 ธ.ค. 2569)

## Context

Locust step load (10 -> 20 -> 40 -> 80 ผู้ใช้) พบว่าที่ 80 ผู้ใช้ (ประมาณ 32 req/s) request ถูกตอบ 429 ประมาณ 29% ทั้งรอบ
ผ่านได้ประมาณ 20 req/s ใกล้เคียงค่าเดิม `ApiThrottleRate=20` ใน backend/template.yaml การเพิ่ม reserved concurrency ไม่ช่วย

## Decision

ตั้งค่า `ApiThrottleRate=60 ApiThrottleBurst=100` เป็นค่าเริ่มต้นใน `backend/template.yaml` ให้ reproducible กับ V6 After-2
สามารถ override ผ่าน `EXTRA_PARAMS` ของ deploy-learnerlab.sh ได้หากต้องการจำกัดโหลดใน environment อื่น

## Consequences

- After-2: 0 failure จาก 14,638 request, request สำเร็จเพิ่ม 10,547 -> 14,638 (+38.8%)
- ปัญหาถัดไปปรากฏ: P99 1,800 ms, Max 14.7 s (สาเหตุยังไม่ได้วัด)
- ภาระ Lambda/API Gateway/RDS เพิ่มตามจำนวน request ที่ผ่าน; ต้นทุนแยกเฉพาะรอบทดสอบไม่ได้ (Cost Explorer รายวัน)

## Evidence

- evidence/v6/v6-baseline.html, v6-after.html, v6-after2.html และไฟล์ *_stats_history.csv
- วิธีตรวจค่าที่ใช้จริงบน stack: `aws apigatewayv2 get-stage --api-id <ApiId> --stage-name '$default' --query DefaultRouteSettings`
