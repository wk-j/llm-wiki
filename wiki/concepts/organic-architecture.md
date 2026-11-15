---
title: Organic Architecture
type: concept
tags: [software-architecture, coding-agents, software-quality, harness]
created: 2026-11-15
updated: 2026-11-15
sources: [all-code-is-slop-except-mine-lauren-tan.md]
---

# Organic Architecture / สถาปัตยกรรมที่โค้ดใหม่งอกตาม

**Organic architecture** เป็นคำของ [[lauren-tan|Lauren Tan]] (engineer ทีม [[grok-bot|Grok Bot]] ที่ส่ง PR ได้หลักพันต่อเดือน) ไอเดียคือ codebase เป็น input ก้อนใหญ่สุดของ coding agent agent จะเขียนโค้ดใหม่ตาม pattern ที่เห็นอยู่ใน repo เราจึงต้องออกแบบโครงสร้างให้โค้ดใหม่งอกไปในทางที่ถูกเอง แทนการคอยไล่จับตอน review

ที่มาคือ talk [[all-code-is-slop-except-mine-lauren-tan|All Code Is Slop (Except Mine)]] (AI Engineer, 2026-11-14)

## ทำไม codebase ถึงสำคัญกว่า prompt

ส่วนนี้อธิบายกลไกว่าทำไมของที่อยู่ใน repo มีน้ำหนักกว่าคำสั่งที่เขียนไว้

agent สร้าง output จาก input ที่ได้รับ และ codebase คือ input ก้อนที่ใหญ่ที่สุด ของที่ค้างอยู่ใน repo ไม่ว่าจะเป็น workaround, anti-pattern, deprecated code หรือ tech debt มีโอกาสที่ agent ตัวถัดไปจะลอกต่อ เพราะของพวกนี้ดูเหมือนวิธีที่ repo นี้ใช้กันอยู่แล้ว

Lauren เทียบกับสวน เมื่อก่อนโค้ดเข้ามาทีละไม่กี่ PR ปี 2024 เธอ review PR ของเพื่อนร่วมทีมวันละ 3 ตัว ตอนนี้ใกล้ 300 โค้ดไหลเข้ามาไม่หยุดจนเหมือนของมีชีวิต constraint กับ guardrail ที่เราวางไว้คือฐานคอนกรีต โค้ดใหม่จะงอกล้อมรอบฐานนั้น ถ้าปล่อยวัชพืชไว้จุดเดียว ไม่นานก็ลามทั้งสวน

**ผลคือ:** รักษา codebase ให้สะอาด agent จะลอกแต่ของดี งานวิศวกรเลยเริ่มคล้ายงานทำสวน

## วิธีทำ

ส่วนนี้รวมวิธีที่ทีม Grok Bot ใช้จริงผ่าน Dune (client framework ภายในที่ Lauren เทียบว่าเหมือน Next.js สำหรับแอป [[electron|Electron]])

1. **แบน API ที่ต้องใช้อย่างละเอียดอ่อนถึงจะดี** Lauren สรุปว่า "anything that requires nuance to use well often leads to slop" (อะไรที่ต้องใช้อย่างละเอียดอ่อนถึงจะออกมาดี มักจบที่ slop) ตัวอย่างคือ `useEffect` ของ React ทีมแบนใน product code แล้วเปิดให้ใช้แค่ข้างใน API ของ framework
2. **ให้โครงสร้าง directory บอก context** แยก directory ระดับบนสุดเป็น electron main กับ electron renderer แล้วใช้ dependency graph analyzer กับ lint rule ห้าม import ข้ามกัน ปัญหาเดิมที่ agent ลาก main-thread code เข้า renderer จนแอปกระตุก จึงเกิดไม่ได้อีก
3. **ถ้า agent ปะ workaround ซ้ำ ๆ ให้ดูว่า architecture ขัดกันตรงไหน** ใน [[cursor|Cursor]] agent ใช้ `setTimeout` กับ timer อื่นเป็น quick fix เพราะ style แบบ imperative ของ VS Code ชนกับแบบ declarative ของ React ต้นเหตุจริงอยู่ที่ architecture ไม่ใช่ที่ agent
4. **กันของใหม่ก่อน แล้วค่อยล้างของเก่า** เริ่มจาก lint rule ที่ห้าม anti-pattern เกิดเพิ่ม แล้วค่อยเก็บของเดิมที่ค้างอยู่ ถ้าไม่ล้าง agent ก็ยังเห็นของเก่าเป็นตัวอย่าง

**ผลคือ:** ปัญหาหายไปทั้งประเภท ("categorically eliminated") ไม่ใช่แค่จับได้บ่อยขึ้น และไม่ต้องเสียเวลาคนตอน review

## ต่างจากการเขียนกฎใน prompt ยังไง

กฎใน `AGENTS.md` หรือ comment บอก agent ว่าไม่ควรทำอะไร แต่ไม่ได้ห้ามจริง ส่วน organic architecture ทำให้ทางผิดเดินไม่ได้ หรือเดินแล้ว lint ล้ม Lauren ไปไกลถึงขั้นแบน comment 99% เพราะเห็น agent ใช้ comment เป็นที่เขียนข้ออ้างว่าทำไม workaround ถึงสมเหตุสมผล (ดู [[agent-trust-pyramid]])

ข้อนี้ต่อจาก [[agent-experience|agent experience]] ของ [[matt-pocock|Matt Pocock]] ที่ว่า codebase ที่ดีคือ AX ที่ดีที่สุด organic architecture บอกกลไกว่าทำไม และบอกว่าต้องลงมือตรงไหน

## เรื่องที่ยังตอบไม่ได้

- **ต้องมีคนออกแบบฐาน** Dune เกิดจากบทเรียนทำ desktop app หลายปี ทีมที่ไม่มีคนรู้ว่า API ตัวไหนพาไปสู่ slop จะวาง constraint ที่ถูกได้ยาก
- **legacy ทำยากกว่า greenfield** [[birgitta-bockeler|Birgitta Böckeler]] เตือนใน [[harness-guides-sensors]] ว่า harness จำเป็นที่สุดตรงที่สร้างยากที่สุด repo เก่าที่เต็มไปด้วย pattern ผิดต้องล้างของเดิมก่อน agent ถึงจะเลิกลอก
- **แบนแล้วต้องมีทางออก** Dune ยังให้ใช้ `useEffect` ได้ข้างใน framework ถ้าแบนโดยไม่มีทางเลือกที่ดีกว่า agent อาจหาทางอ้อมใหม่ที่แย่กว่าเดิม talk ไม่ได้เล่าว่าทีมเจอเคสแบบนี้ไหม

## See also

- [[all-code-is-slop-except-mine-lauren-tan]]
- [[agent-trust-pyramid]]
- [[software-entropy]]
- [[agent-experience]]
- [[harness-ratchet]]
- [[harness-guides-sensors]]
- [[deep-modules]]
- [[vibecoded-slop]]
