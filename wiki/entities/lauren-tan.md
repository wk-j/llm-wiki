---
title: Lauren Tan
type: entity
tags: [person, coding-agents, react, software-quality]
created: 2026-11-15
updated: 2026-11-15
sources: [all-code-is-slop-except-mine-lauren-tan.md]
---

# Lauren Tan (poteto)

**Lauren Tan** ใช้ชื่อในเน็ตว่า **poteto** ([X](https://x.com/poteto), [GitHub](https://github.com/poteto)) เป็น engineer ในทีม [[grok-bot|Grok Bot]] README ของ [[pstack]] บอกว่าเธอเคยทำงานกับ codebase ใหญ่ที่ Meta, Netflix และ [[cursor|Cursor]] และอยู่ในทีม React core ที่ช่วยสร้างและดูแล React Compiler

## ใน wiki นี้

Lauren คือผู้พูด talk [[all-code-is-slop-except-mine-lauren-tan|All Code Is Slop (Except Mine)]] บนเวที AI Engineer (ลง YouTube 2026-11-14) เธออ้างว่าเดือนก่อน talk เธอส่ง PR ขึ้น production คนเดียว 3,000 ตัว และทีมส่งรวม 11,000 ตัว โดย revert ราว 0.5%

จุดยืนหลักของเธอ

- **ทั้งหมดคือเรื่อง trust** ลงทุนกับ environment ของ agent จนเชื่อได้ว่ามันจะทำถูก เรียงลำดับการลงแรงตาม [[agent-trust-pyramid]]
- **แก้ agent ทุกครั้งต้องกลายเป็น deterministic check** หรือออกแบบ API ใหม่จนปัญหานั้นเกิดไม่ได้อีก (ดู [[organic-architecture]] และ [[harness-ratchet]])
- **แบน comment เกือบหมด** เพราะ agent ใช้ comment เป็นที่เขียนข้ออ้าง และ comment บังคับใช้ไม่ได้
- **review คือการดู verification artifact** ดู [[runtime-verification]] กับ [[formal-verification]]
- **ทำฐานให้แน่นก่อน automate** ถ้า inner loop ผลิต slop การ automate ก็แค่ได้ slop มากขึ้น

## งานที่เกี่ยวข้อง

- [[pstack]] plugin ของ skill และ playbook สำหรับ Cursor กับ Claude Code ที่เธอใช้เอง README เปิดด้วย "if you want to go fast, go deep first." (อยากไปเร็ว ต้องลงลึกก่อน)
- Dune client framework ภายในของ Grok Bot ที่ฝัง constraint กับ lint rule ไว้ (talk ไม่ได้บอกว่าเธอเป็นคนสร้างเองหรือสร้างร่วมกับทีม)

## See also

- [[all-code-is-slop-except-mine-lauren-tan]]
- [[grok-bot]]
- [[pstack]]
- [[cursor]]
