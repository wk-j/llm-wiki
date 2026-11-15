---
title: pstack
type: entity
tags: [tool, plugin, skills, coding-agents, verification]
created: 2026-11-15
updated: 2026-11-15
sources: [all-code-is-slop-except-mine-lauren-tan.md]
---

# pstack

**pstack** (ย่อจาก poteto stack) คือ plugin ที่รวม skill, playbook และ subagent สำหรับ [[cursor|Cursor]] กับ [[claude-code|Claude Code]] ของ [[lauren-tan|Lauren Tan]] อยู่ใน repo [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack) ใช้ license MIT

## แนวคิด

README บอกตรง ๆ ว่า pstack ไม่ได้ตั้งใจให้เขียนโค้ดเยอะขึ้น

> "if you want to go fast, go deep first."

(อยากไปเร็ว ต้องลงลึกก่อน)

> "the goal is not to maximize loc, in fact it's the opposite. pstack helps you write less, but higher quality code."

(เป้าไม่ใช่จำนวนบรรทัดมากที่สุด กลับกันเลย pstack ช่วยให้เขียนน้อยลง แต่คุณภาพสูงขึ้น)

Lauren บอกว่านี่คือ skill ชุดเดียวกับที่เธอใช้ทุกวันตอนทำงานที่ Cursor และเชื่อว่าพอเชื่อ agent ตัวเดียวได้แล้ว ก็เปิดหลายตัวขนานกันได้อย่างมั่นใจ

## skill ที่โยงกับ talk

ส่วนนี้คือ skill ใน README ที่ตรงกับเรื่องใน [[all-code-is-slop-except-mine-lauren-tan|All Code Is Slop (Except Mine)]]

| skill | ทำอะไร | โยงกับ |
|---|---|---|
| `/poteto-mode` | ทางเข้าหลัก อ่านคำขอแล้วเลือกจาก playbook 23 แบบ เช่น bug fix, perf, refactoring | ทั้ง talk |
| `/statechart` | ตรวจ TLA+ model แล้ววาดสิ่งที่ผู้ใช้เห็นเป็น statechart แบบ Mermaid พร้อมทำเครื่องหมาย state ที่ผิดกฎ | [[formal-verification]] |
| `/create-verification-skill` | สร้าง verify skill ประจำโปรเจกต์ที่มี feature map | [[runtime-verification]] |
| `/create-formal-verification-skill` | พิสูจน์ property ทีละข้อด้วยเครื่องมือที่เหมาะ แล้วสร้าง skill ไว้ตรวจซ้ำ | [[formal-verification]] |
| `/no-comments` | ลบ comment ก่อน review โดยเรียก subagent ชื่อ Comment Sicko | เรื่องแบน comment ใน talk |
| `/unslop` | ล้างร่องรอยงานเขียนแบบ AI | [[stop-slop-concept]] |

ติดตั้งใน Claude Code ด้วย `/plugin marketplace add cursor/plugins` แล้ว `/plugin install pstack@cursor-plugins` ชื่อคำสั่งจะมี prefix เช่น `/pstack:poteto-mode`

## ข้อสังเกต

- ข้อมูลหน้านี้มาจาก README ที่ wiki อ่านตอน ingest (2026-11-15) ตอนนั้น `/poteto-mode` ส่งงานโค้ดไป Opus 5.5 และงานยากสุดไป Fable 5.2 เป็นค่าตั้งต้น ค่านี้น่าจะเปลี่ยนตาม model รุ่นใหม่
- wiki ยังไม่ได้ลองใช้ plugin เอง

## See also

- [[lauren-tan]]
- [[all-code-is-slop-except-mine-lauren-tan]]
- [[runtime-verification]]
- [[formal-verification]]
- [[cursor]]
- [[claude-code]]
