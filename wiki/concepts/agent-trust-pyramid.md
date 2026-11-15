---
title: Agent Trust Pyramid
type: concept
tags: [coding-agents, harness, verification, software-quality]
created: 2026-11-15
updated: 2026-11-15
sources: [all-code-is-slop-except-mine-lauren-tan.md]
---

# Agent Trust Pyramid / พีระมิดความเชื่อใจใน environment ของ agent

[[lauren-tan|Lauren Tan]] (engineer ทีม [[grok-bot|Grok Bot]]) ใช้พีระมิดกลับหัวอธิบายว่าควรลงแรงกับ environment ของ coding agent ตรงไหนก่อน ชั้นบนกว้างสุดคือที่ที่ควรลงแรงมากสุด ยิ่งลงไปยิ่งแคบ จนถึงปลายแหลมที่เป็น prose ชื่อหน้านี้ wiki ตั้งเอง ใน talk เธอเรียกว่า "this inverse pyramid" และบอกว่าทั้งหมดคือเรื่อง trust

ที่มาคือ talk [[all-code-is-slop-except-mine-lauren-tan|All Code Is Slop (Except Mine)]] (AI Engineer, 2026-11-14)

## สี่ชั้น

ส่วนนี้คือตัวพีระมิด ไล่จากชั้นที่กว้างสุดลงไป

| ชั้น | ตัวอย่าง | ทำหน้าที่อะไร | deterministic ไหม |
|---|---|---|---|
| 1. ตัวโค้ด | API design, architecture, refactoring | ทำให้ทางผิดเดินไม่ได้ตั้งแต่แรก | ใช่ |
| 2. เครื่องตรวจแบบ static และ test | lint rule, type system, compiler, test หลายแบบ | จับสิ่งที่หลุดจากชั้นแรก แล้วบอกวิธีแก้ | ใช่ |
| 3. verification | [[runtime-verification]], [[formal-verification]] | หา bug ตรวจ property กับ invariant และดูว่า agent เข้าใจเจตนาเราไหม | ส่วนใหญ่ใช่ |
| 4. prose นิดเดียว | rules, skills, `AGENTS.md` | เรื่องที่ต้องใช้วิจารณญาณ | ไม่ |

Lauren บอกว่าสองชั้นแรกใช้คู่กัน "to constrain what agents can do and force them to do the right thing by default" (เพื่อจำกัดว่า agent ทำอะไรได้ และบังคับให้มันทำถูกเป็นปกติ)

**ผลคือ:** ของที่เชื่อได้มากสุดได้แรงมากสุด ส่วนของที่ต้องตีความได้แรงน้อยสุด

## ใช้ยังไงตอนแก้ agent

พีระมิดนี้ใช้เป็นคำถามไล่ทีละชั้นทุกครั้งที่ต้องทัก agent

1. แก้ด้วย API หรือ architecture จนปัญหานี้เกิดไม่ได้อีกได้ไหม
2. ถ้าไม่ได้ เขียนเป็น lint rule, type หรือ test ที่มี error message บอกให้แก้ที่ root cause ได้ไหม
3. ถ้ายังไม่ได้ verification จับได้ไหม เช่น ให้ agent รันแอปจริง หรือเขียน property
4. ถ้าทั้งหมดไม่ได้จริง ๆ ค่อยเขียนเป็น prose

เหตุผลของ Lauren คือ "it's far more reproducible when it's in code and it lets you trust it more" (พอเป็นโค้ด ผลจะออกมาเหมือนเดิมทุกครั้ง และเชื่อได้มากกว่า)

ถ้าทำแบบนี้ไปนาน ๆ รายการที่ต้องเฝ้าตอน review จะสั้นลงเรื่อย ๆ Lauren บอกว่าถึงจุดหนึ่งจะไม่เหลืออะไรให้ review แล้ว และให้ agent merge PR ของตัวเองได้เกือบหมด

**ผลคือ:** การทัก agent แต่ละครั้งกลายเป็นของถาวรใน codebase แทนบรรทัดที่ไปกองใน instruction file

## ทำไมต้องกดชั้น prose ให้เล็ก

ส่วนนี้คือเหตุผลที่ prose อยู่ปลายแหลม แม้จะเขียนง่ายที่สุด

- **บังคับใช้ไม่ได้** comment หรือกฎที่เขียนไว้เตือน agent ตัวถัดไป "never ends up actually being anything that you can trust" (สุดท้ายไม่ได้เป็นอะไรที่เชื่อได้เลย)
- **agent ใช้ prose เป็นที่แก้ตัว** Lauren เห็น agent เขียน comment อธิบายว่าทำไม quick fix ถึงสมเหตุสมผล แล้ว workaround นั้นก็ลามไปทั้งแอป
- **agent ยึดคำทักเล็ก ๆ เป็นกฎเหล็ก** ทักแค่ครั้งเดียว agent อาจถือเป็นข้อห้ามที่แหกไม่ได้ตลอดไป
- **กิน [[instruction-budget|instruction budget]]** ยิ่งกฎเยอะ model ยิ่งทำตามแต่ละข้อได้แย่ลง

## เทียบกับกรอบอื่นใน wiki

- **[[harness-guides-sensors]]** สองชั้นบนคือ guide กับ sensor แบบ computational ของ [[birgitta-bockeler|Böckeler]] ส่วนชั้น prose คือ guide แบบ inferential พีระมิดเพิ่มลำดับความสำคัญให้กรอบนั้น
- **[[harness-ratchet]]** ทั้งคู่บอกว่าความผิดพลาดที่เกิดซ้ำควรกลายเป็นกลไก ต่างกันที่จุดเริ่ม Thoughtworks ([[engineering-the-harness-thoughtworks]]) ให้เริ่มจาก prose แล้วค่อยเลื่อนเป็นกลไกเมื่อเข้ารหัสได้ Lauren ให้ถามเรื่องกลไกก่อนเลย สองแบบไม่ได้ขัดกันจริง แบบแรกพูดถึงลำดับเวลาที่กฎเกิด แบบหลังพูดถึงว่าควรลงแรงตรงไหน
- **[[facts-first]]** ทั้งคู่ย้ายน้ำหนักจาก prose spec ที่ model ต้องตีความ ไปที่ assertion ที่เครื่องตรวจได้
- **[[organic-architecture]]** คือรายละเอียดของชั้นที่ 1

## เรื่องที่ยังตอบไม่ได้

- talk ไม่ได้บอกวิธีวัดว่าชั้นไหนแข็งพอแล้ว หรือรู้ได้ยังไงว่าถึงจุดที่ "ไม่เหลืออะไรให้ review"
- verification ตรวจได้แค่ property ที่มีคนเขียนไว้ ถ้าเจตนาผิดตั้งแต่ต้น ทุกชั้นก็ผ่านได้ ตรงกับข้อเตือนเรื่อง behaviour harness ใน [[harness-guides-sensors]]

## See also

- [[all-code-is-slop-except-mine-lauren-tan]]
- [[organic-architecture]]
- [[harness-guides-sensors]]
- [[harness-ratchet]]
- [[runtime-verification]]
- [[formal-verification]]
- [[instruction-budget]]
- [[facts-first]]
