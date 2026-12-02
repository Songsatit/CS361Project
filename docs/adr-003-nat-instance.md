# ADR V5: ใช้ NAT Instance แทน NAT Gateway

## Status

Accepted (บันทึกย้อนหลังเมื่อ 2 ธ.ค. 2569)

## Context

Lambda อยู่ใน private subnet เพื่อต่อ RDS แต่ต้องเรียก TU REST API และ Course Catalog API ภายนอก จึงต้องมีทางออกอินเทอร์เน็ต
โครงการใช้ AWS Academy Learner Lab ที่มีงบจำกัด (ประมาณ 50 USD)

## Decision

ใช้ NAT Instance เป็นค่าเริ่มต้น (`NatMode=instance` ใน infra/network-db.yaml)
สลับเป็น `gateway` หรือ `none` ได้ด้วย `bash infra/deploy-learnerlab.sh nat <mode>` (ดู docs/learner-lab-runbook.md)

## Alternatives considered

- NAT Gateway: เสถียรกว่าแต่ค่าใช้จ่ายสูงกว่า
- ไม่มี NAT (`none`): TU login ใช้ไม่ได้

## Consequences

- ต้นทุนต่ำกว่า แต่เสถียรน้อยกว่า gateway และเป็น single point of failure (ไม่มี multi-AZ)
- NAT เป็นสาเหตุที่ต้องตรวจเมื่อ analyze tail latency ใน V6 (ยังไม่ได้วัด)

## Evidence

- docs/learner-lab-runbook.md, infra/network-db.yaml, infra/deploy-learnerlab.sh (คำสั่ง nat)
