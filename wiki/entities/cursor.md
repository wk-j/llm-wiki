---
title: Cursor
type: entity
tags: [company, product, ai, coding-harness, cloud-agents, ide]
created: 2026-06-05
updated: 2026-11-15
sources: [What we’ve learned building cloud agents.md, improved-15-llms-harness-changed.md, all-code-is-slop-except-mine-lauren-tan.md]
---

# Cursor

**Cursor** คือบริษัทและผลิตภัณฑ์ AI coding — เป็น IDE/[[coding-harness|coding harness]] ที่ฝัง AI agent ไว้สำหรับเขียนและแก้โค้ด. นอกจาก editor บน laptop แล้ว Cursor ยังทำ **cloud agent** — agent ที่รันบน VM ในคลาวด์ ทำงานขนานและรันงานยาวข้ามวันได้ ดู [[cloud-agents]].

## สิ่งที่น่าจำ

- **ทำ harness ของตัวเอง ไม่ได้ใช้ของ vendor ตรง ๆ** — Cursor fine-tune model แยกสำหรับ merge edit เอง. [[can-boluk|Can Bölük]] ตั้งข้อสังเกตว่า แม้ Cursor จะมี merge model ของตัวเอง ก็ยังยอมรับว่าไฟล์สั้น ๆ การ rewrite ทั้งไฟล์ยังชนะ diff อยู่ ดู [[edit-tool-formats]].
- **Cloud agent infrastructure** — ในบล็อก [[what-weve-learned-building-cloud-agents|What We've Learned Building Cloud Agents]] (โดย [[josh-ma|Josh Ma]], 2026-06-02) Cursor เล่าว่า:
  - ย้าย agent loop ไปอยู่บน [[temporal|Temporal]] เพื่อ [[durable-execution|durable execution]] — ดัน reliability จาก "one 9" เป็นเกิน "two 9s"
  - Temporal จัดการ **50 ล้าน+ action/วัน** ข้าม **7 ล้าน+ workflow**
  - **มากกว่า 40% ของ PR ใน Cursor monorepo มาจาก cloud agent** และยังเพิ่มขึ้น
  - สร้างสิ่งที่เหมือน "enterprise IT สำหรับ agent" — secret redaction, network policy, credential management

## จุดยืนเชิงแนวคิด

บทเรียนหลักของ Cursor คือ การเอา agent ขึ้นคลาวด์ไม่ใช่แค่ port local agent ขึ้น server แต่เป็นการ **สร้าง operating layer รอบตัว agent** — environment, durability, conversation state ต้องประกอบใหม่หมด. โดยเฉพาะข้อสรุปว่า [[agent-development-environment|environment คือตัวสินค้า]] และแนวโน้ม **"รู้จักหลบให้ agent ทำงาน"** (ย้าย logic จาก harness ที่ deterministic ไปเป็น tool ที่ agent คุมเอง พอ model ฉลาดขึ้น).

## Grok Bot กับบทเรียนจาก client ของ Cursor (2026)

[The Next Web](https://thenextweb.com/news/spacexai-grok-bot-ai-agents-cursor) รายงานว่า SpaceX ตกลงซื้อ Anysphere บริษัทแม่ของ Cursor ในเดือนมิถุนายน 2026 และ SpaceXAI กับ Cursor ร่วมกันเปิด [[grok-bot|Grok Bot]] (agent ที่ทำงานผ่านหน้าจอแอปและเว็บ) วันที่ 2026-08-11

[[lauren-tan|Lauren Tan]] เคยทำงานที่ Cursor เธอยกบทเรียนจาก client ของ Cursor (แอป [[electron|Electron]]) สองเรื่องไว้ใน [[all-code-is-slop-except-mine-lauren-tan|All Code Is Slop (Except Mine)]]

- agent ชอบ import โค้ดฝั่ง main thread เข้าไปใน renderer ทำให้เกิด long task และหน้าจอกระตุก
- agent ใช้ timer อย่าง `setTimeout` เป็น quick fix เพื่อปะรอยต่อระหว่าง style แบบ imperative ของ VS Code กับแบบ declarative ของ React แล้วเขียน comment อธิบายว่าทำไมถึงสมเหตุสมผล timer เลยลามไปทั้งแอปจนเกิด garbage collection หนักและแอปหน่วง

Lauren บอกว่า architecture ที่ทีมเลือกเองคือต้นเหตุ บทเรียนนี้นำไปสู่ [[organic-architecture]] ใน Grok Bot plugin [[pstack]] ของเธอก็อยู่ใน repo `cursor/plugins`

## See also
- [[grok-bot]]
- [[lauren-tan]]
- [[pstack]]

- [[what-weve-learned-building-cloud-agents]]
- [[josh-ma]]
- [[cloud-agents]]
- [[temporal]]
- [[durable-execution]]
- [[agent-development-environment]]
- [[coding-harness]]
- [[edit-tool-formats]]
- [[can-boluk]]
