---
title: Harness Ratchet
type: concept
tags: [ai, agents, harness, feedback-loop, software-engineering]
created: 2026-05-10
updated: 2026-11-15
sources: [Agent Harness Engineering.md, ryan-lopopolo-harness-engineering.md, How to Keep Shipping When You Walk Away from Your Desk — Zack Proser, WorkOS.md, stop-building-ai-agents-old-way.md, engineering-the-harness-thoughtworks.md, your-coding-agents-made-you-a-manager-osmani.md, all-code-is-slop-except-mine-lauren-tan.md]
---

# Harness Ratchet / กลไกล็อกความผิดพลาดไม่ให้เกิดซ้ำ

**Harness Ratchet** คือวิธีคิดว่า agent failure ทุกครั้งควรถูกแปลงเป็น constraint ถาวรใน [[coding-harness|coding harness]] ไม่ใช่แก้เฉพาะหน้าแล้วปล่อยให้เกิดซ้ำ

คำว่า ratchet หมายถึงกลไกที่หมุนย้อนกลับยาก พอทีมเจอความผิดพลาดหนึ่งครั้ง harness ต้องขยับไปข้างหน้า เช่น เพิ่ม rule, hook, test, lint, reviewer agent, หรือ permission gate เพื่อกัน failure class เดิม

## ตัวอย่างง่าย

สมมติ agent ส่ง PR ที่ comment out test แล้วหลุด merge:

1. เพิ่มกฎใน `AGENTS.md`: ห้าม comment out test เพื่อให้ผ่านงาน
2. เพิ่ม hook หรือ lint ดัก `.skip(`, `.only(`, หรือ test ที่ถูกปิด
3. ให้ reviewer subagent เช็คเรื่องนี้ก่อนส่ง PR
4. ถ้าพบ failure ให้ inject error กลับเข้า loop พร้อมวิธีแก้

จุดสำคัญคือไม่ใช่แค่ "เตือน agent" แต่ทำให้ระบบมีฟันบังคับจริง

**ได้อะไร:** ความผิดพลาดหนึ่งครั้งกลายเป็นการลดโอกาสผิดทั้งคลาสในอนาคต

## ต่างจากการยัด rule ตั้งแต่ต้นอย่างไร

Harness Ratchet ไม่ได้บอกให้เขียน `AGENTS.md` ยาว ๆ ตั้งแต่วันแรก ตรงข้ามเลย กฎควรมีที่มา:

- เคยเกิด failure จริง
- มีผลเสียพอที่จะคุ้มกับ token / latency / maintenance cost
- บอกได้ว่า rule นี้กัน behavior อะไร
- ถ้า model รุ่นใหม่ไม่ต้องใช้แล้ว ควรถอดออกได้

ตรงนี้เชื่อมกับ [[instruction-budget]] โดยตรง ถ้าใส่กฎเผื่อทุกอย่างตั้งแต่ต้น model จะเข้า dumb zone และทำตามกฎจริง ๆ แย่ลง

**ผลคือ:** prompt ที่ดีไม่ใช่ prompt ที่ยาวที่สุด แต่เป็น prompt ที่แต่ละบรรทัดมีประวัติรองรับ

## รูปแบบของ constraint

Constraint ที่ดีไม่จำเป็นต้องเป็นข้อความใน prompt เท่านั้น เลือกชั้นที่เหมาะกับ failure:

| Failure | ชั้นที่ควรแก้ |
|---|---|
| ลืม convention ของ repo | `AGENTS.md`, `CLAUDE.md`, skill |
| ใช้ API ผิดซ้ำ | doc snippet แบบ [[progressive-disclosure]] หรือ lint rule |
| รันคำสั่งเสี่ยง | pre-tool hook, permission gate, sandbox |
| ship code ที่ typecheck พัง | post-edit hook, CI gate, test loop |
| review ไม่รอบด้าน | [[subagent-patterns]] เช่น pipeline subagent แบบ security/reliability reviewer |
| context ยาวจนหลง | [[compaction]], tool-output offloading, new session |

**ได้อะไร:** failure แต่ละแบบถูกแก้ใน layer ที่บังคับได้จริง ไม่ใช่เอาทุกอย่างไปกองใน system prompt

## เชื่อมกับ Durable Feedback Loops

[[ryan-lopopolo|Ryan Lopopolo]] ใช้คำว่า **durable feedback loops** ในความหมายใกล้กัน: feedback จากคนควรถูกแปลงเป็น lint, tests, docs, หรือ reviewer personas เพื่อให้ agent แก้ตัวเองในรอบต่อไป

Addy Osmani เพิ่มมุมว่า harness ทั้งชุดคือ living artifact. ทุกครั้งที่ agent พลาด ทีมควรถามว่า "เราจะทำให้ exact mistake นี้เกิดซ้ำยากขึ้นตรงไหน"

[[birgitta-bockeler|Birgitta Böckeler]] เรียกกระบวนการนี้ว่า **steering loop** ใน [[harness-guides-sensors]]: ปัญหาเดิมเกิดซ้ำหลายครั้ง → ปรับ guide (feedforward) หรือ sensor (feedback) ให้ปัญหานั้นเกิดยากขึ้น. Harness Ratchet คือชื่อของ "ฟันบังคับ" ที่ทำให้ steering loop หมุนย้อนกลับไม่ได้

**สรุป:** Harness Ratchet คือ durable feedback loop ที่มองจากมุมสถาปัตยกรรมของ harness

## ใช้ conversation history เป็นข้อมูลของ ratchet

[[zack-proser|Zack Proser]] เสนอใน [[how-to-keep-shipping-away-from-desk|How to Keep Shipping When You Walk Away from Your Desk]] ว่า อย่ารอให้คนจำ failure เอง. ให้ agent รันเป็นรอบทุกสัปดาห์แล้ววิเคราะห์ conversation history จาก Claude Code เพื่อหา:

- งานที่ใช้ thinking token เยอะผิดปกติ
- จุดที่คนกับ agent ต้องถามกลับไปกลับมาเพราะกำกวม
- ความฝืดหรือ failure ที่เกิดซ้ำ

จากนั้นค่อยสร้าง skill, hook, MCP server, หรือ sensor ที่ขาด. ถ้า JSONL ดิบรกเกินไป ให้ hook สรุปจุดติดขัดตอนจบ session ลงไฟล์ที่อ่านง่ายก่อน.

มุมนี้ทำให้ ratchet ไม่ได้เริ่มจาก production failure อย่างเดียว แต่เริ่มจาก **telemetry ของความฝืดระหว่างทำงาน** ได้ด้วย.

**ได้อะไร:** ปัญหาที่ยังไม่ถึงขั้นพัง แต่กินเวลาและ attention ซ้ำ ๆ ถูกแปลงเป็นการปรับ harness ก่อน.

[[prompt-engineering|Prompt Engineering]] เรียก pattern ใกล้กันว่า [[session-mining|session mining]] ใน [[stop-building-ai-agents-old-way]]: เอา run เก่ามาหา failed checks, wrong paths, และ shortcut ที่เกิดซ้ำ แล้วเขียนกลับเป็น rule ใน `AGENTS.md`, `prompt.md`, project instruction, หรือ agent config. ความต่างเล็ก ๆ คือ session mining เริ่มจากข้อมูลของ run ส่วน harness ratchet คือวินัยการเลือกว่าจะล็อก failure นั้นไว้ใน layer ไหน.

**ผลคือ:** session mining คือแหล่งวัตถุดิบของ ratchet ส่วน ratchet คือการทำให้บทเรียนกลายเป็น constraint ที่บังคับใช้ได้จริง.

## Earn every rule: ขึ้นจาก prose ไปเป็นกลไก (Thoughtworks, 2026-09)

[[engineering-the-harness-thoughtworks|บทความของ Thoughtworks]] ให้ทิศของ ratchet ที่ชัดขึ้น ถ้าทีมต้องเติมกฎเป็นข้อความใน prompt file ซ้ำ ๆ เพราะ agent ไม่ทำตาม convention กฎนั้นควรถูกเลื่อนไปเป็น custom lint rule, type check หรือ architecture test

> "Prose is the starting point; where a rule can be reliably encoded, mechanical enforcement is the stronger option."

บทความยังตั้งชื่อให้หลัก "กฎต้องมีที่มา" ที่หน้านี้พูดไว้ว่า **Earn every rule** กฎแต่ละข้อต้องโยงกลับไปหา production failure, จุดที่ developer เจ็บ, requirement ด้าน security หรือข้อจำกัดทางวิศวกรรมที่ตั้งไว้แล้ว และต้องกลับมาตัดทิ้งเมื่อ model เก่งขึ้น เพราะทุก rule กับ sensor เป็นของที่ทีมต้องดูแลต่อ บทความให้เก็บทั้งหมดใน version control และแก้ผ่าน pull request ที่มีคน review

**ได้อะไร:** ratchet มีสองขั้น ขั้นแรกจด failure เป็น prose ขั้นสองเลื่อนไปเป็นตัวบังคับที่รันได้ ถ้าเข้ารหัสได้เชื่อถือได้

## ข้ามขั้น prose ไปเลย: เคส Grok Bot (Lauren Tan, 2026-11)

[[lauren-tan|Lauren Tan]] (engineer ทีม [[grok-bot|Grok Bot]]) เล่าใน [[all-code-is-slop-except-mine-lauren-tan|All Code Is Slop (Except Mine)]] ว่าทีมใช้ ratchet แบบเข้มกว่า Thoughtworks ไม่เริ่มจาก prose แต่ถามก่อนเลยว่าจะทำเป็นโค้ดได้ไหม

> "every time we correct our agents, it turns into one of these deterministic checks or we think about how to categorically eliminate that problem in the code through better API design, through better architecture."

(แก้ agent ทุกครั้ง ต้องกลายเป็น deterministic check หรือไม่ก็คิดว่าจะตัดปัญหานั้นทิ้งทั้งประเภทด้วย API design หรือ architecture ที่ดีกว่ายังไง)

สามอย่างที่เคสนี้เพิ่มให้หน้านี้

- **ฟันที่ดีที่สุดคือทำให้ปัญหาเกิดไม่ได้** เช่น แบน `useEffect` ใน product code หรือแยก directory electron main กับ renderer แล้วห้าม import ข้ามกัน (ดู [[organic-architecture]]) แบบนี้แข็งกว่า lint ที่คอยจับ
- **error message ของ lint คือ guide ด้วย** ทีมเขียนให้บอก agent แก้ root cause ไม่ใช่แค่บอกว่าผิด
- **prose ที่ agent เขียนเองคือช่องโหว่ของ ratchet** agent เขียน comment อธิบายว่าทำไม workaround ถึงสมเหตุสมผล แล้ว workaround ก็ลามไปทั่ว ทีมเลยแบน comment 99%

Lauren บอกว่าทำไปเรื่อย ๆ จะถึงจุดที่ "there's nothing left to review" แล้วให้ agent merge PR ของตัวเองได้เกือบหมด ตัวเลขที่เธออ้างคือทีมส่ง 11,000 PR ในหนึ่งเดือน revert ราว 0.5% (คำบอกเล่าบนเวที ไม่มี dashboard ให้ดู)

**ได้อะไร:** ratchet ไม่ได้แค่ลดโอกาสผิดซ้ำ ถ้าหมุนนานพอ ยังลดปริมาณงานที่คนต้อง review ด้วย ดูลำดับการเลือกชั้นที่ [[agent-trust-pyramid]]

## ข้อควรระวัง

Ratchet ที่ดีควรขยับจาก failure จริง ไม่ใช่ความกลัวล่วงหน้า ถ้าเพิ่ม hook/gate มากเกินไป agent จะช้าลงและเสีย autonomy โดยไม่จำเป็น

อีกจุดคือกฎต้องถอดได้ เมื่อ model หรือ tool ดีขึ้น กฎบางอย่างจะกลายเป็น scaffolding เก่า ถ้าไม่ prune harness จะกลายเป็นกอง legacy policy ที่ทำให้ context หนักและ debug ยาก


ใน [[your-coding-agents-made-you-a-manager-osmani|บทความเรื่องการจัดการ coding agent]] Addy แนะนำว่าถ้าต้องเตือนเรื่องเดิมมากกว่าหนึ่งครั้ง ให้เขียนคำแนะนำไว้ใน `CLAUDE.md` ของทีม หรือทำเป็น skill สำหรับขั้นตอนที่ต้องใช้ซ้ำ Agent ในงานถัดไปจะได้อ่านก่อนลงมือ โดยไม่ต้องให้คนคอยเตือนใหม่ เมื่อเปลี่ยน model ก็ควรลองว่าคำเตือนนั้นยังจำเป็นอยู่หรือไม่

## See also

- [[your-coding-agents-made-you-a-manager-osmani]]
- [[managing-coding-agents]]
- [[agent-harness-engineering]]
- [[coding-harness]]
- [[harness-engineering]]
- [[just-in-time-context]]
- [[instruction-budget]]
- [[progressive-disclosure]]
- [[subagent-patterns]]
- [[harness-guides-sensors]]
- [[how-to-keep-shipping-away-from-desk]]
- [[developer-balance]]
- [[session-mining]]
- [[agent-observability]]
- [[engineering-the-harness-thoughtworks]]
- [[all-code-is-slop-except-mine-lauren-tan]]
- [[agent-trust-pyramid]]
- [[organic-architecture]]
