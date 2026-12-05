---
title: Freehand
type: entity
tags: [ai, agents, harness, microsoft, product]
created: 2026-12-04
updated: 2026-12-04
sources: [freehand-bitter-lesson-agent-harnesses.md]
---

# Freehand

**Freehand** คือ harness ทั่วไปที่ Microsoft Research เปิดในปี 2026 พร้อมเปเปอร์ [[freehand-bitter-lesson-agent-harnesses|Freehand: The Bitter Lesson Comes to Agent Harnesses]]. กฎของมันบรรทัดเดียว: ให้ model ได้ shell, memory ที่แก้เอง, และ meter แล้วให้ model ตัดสินที่เหลือ.

รหัสอยู่ที่ https://github.com/microsoft/FreeHand. หน้าโครงการอยู่ที่ https://microsoft.github.io/FreeHand/.

## Model เห็นอะไร

ผิวที่ model เห็นมีสามอย่าง และชุดเดียวกันใช้ทุก model ทุกงาน:

- prompt ประมาณ 200 คำ ที่บอกวิธีทำงานของ loop เท่านั้น ไม่สั่ง workflow
- tool เดียวคือ `bash(command, timeout_s?)`. ถ้าไม่ใส่เวลา ระบบใช้ 120 วินาที. Model ตั้งได้ตั้งแต่ 1 ถึง 86,400 วินาที
- footer หนึ่งบรรทัดทุกเทิร์น บอกเลขเทิร์น, ขนาด context, token, ค่าใช้จ่าย, และเวลาที่ผ่านไป

ประวัติสนทนาอยู่ใน `/freehand/transcript.json` ตาม schema ของผู้ให้บริการ model. Model แก้ไฟล์นี้ผ่าน bash ได้ ทั้งตัดของเก่า, ย่องานย่อยที่จบแล้ว, หรือแทรกรูป base64 เพื่อดูในเทิร์นถัดไป. ตอบโดยไม่เรียก tool เท่ากับจบงาน.

ขอบที่ยังอยู่กับเครื่องรันคือ permission, sandbox, และงบรวม. เปเปอร์ออกแบบให้รันใน container หรือ VM ที่แยก credential.

## มันต่างจาก harness ที่ tool น้อยอยู่แล้วตรงไหน

[[pi-agent|Pi]] ก็ core เล็ก แต่ยังมี tool สี่ตัวและกฎว่าต้องใช้ `read` / `edit` / `write` อย่างไร รวมทั้งสรุป context อัตโนมัติใกล้เพดาน window. [[mini-swe-agent|mini-swe-agent]] มี bash ตัวเดียวเหมือนกัน แต่ยังล็อก timeout ที่ 30 วินาทีและมี checklist ของงาน SWE.

ในเปเปอร์ ผู้เขียนรายงานว่าบน model แนวหน้า Freehand ได้คะแนนสูงกว่าและถูกกว่า harness เหล่านี้. บน model ชั้นรอง ลำดับคะแนนกลับด้าน และ harness ของค่ายเจ้าของ model นำ. รายละเอียดตัวเลข เงื่อนไขการวัด และจุดที่เวลายังไม่ชนะทุกช่อง อยู่ที่หน้าแหล่ง.

**ได้อะไร:** Freehand เป็นผลิตภัณฑ์ที่ทดสอบข้ออ้าง "harness ควรตัดสินน้อยลงเมื่อ model เก่งขึ้น" ไม่ใช่แค่ harness อีกตัวที่มี tool น้อย.

## ดูเพิ่ม

- [[freehand-bitter-lesson-agent-harnesses]]
- [[microsoft]]
- [[coding-harness]]
- [[bitter-lesson]]
- [[compaction]]
- [[mini-swe-agent]]
- [[pi-agent]]
- [[openai-codex]]
- [[claude-code]]
- [[opencode]]
