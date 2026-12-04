---
title: Codex (OpenAI)
type: entity
tags: [ai, tools, cli, coding, harness]
created: 2026-04-18
updated: 2026-12-04
sources: [alex-ker-harnesses-optimize.md, "Piyalitt Ittichaiwong - GPT-5.5 Launch.md", "รู้จักกับ Loop Engineering — mikelopster transcript", piyalitt-codex-keynote-attention-not-token.md, gpt-5-6-and-openai-build-week-aimeowyak.md, freehand-bitter-lesson-agent-harnesses.md]
---

# Codex (OpenAI)

Coding harness จาก [[openai|OpenAI]] — เป็นหนึ่งใน harness หลักๆ ในตลาด เทียบเคียงได้กับ [[claude-code|Claude Code]], [[opencode|OpenCode]], Cursor, Deep Agent CLI, และ Roo Code ไฟล์นี้ถูกตั้งชื่อว่า `openai-codex` เพื่อแยกความแตกต่างจากโมเดล "OpenAI Codex" ยุค 2021 ที่เก่ากว่า

## ตำแหน่งในภูมิทัศน์ของ Harness (ตาม Alex Ker, 18 เม.ย. 2026)

### จุดที่เหมือนกับเจ้าอื่น

- **Skills progressive disclosure:** Codex, Claude Code, และ OpenCode ต่างก็ใช้รูปแบบเดียวกัน — คือจะโหลดแค่ชื่อและคำอธิบายของ skill ตอนเริ่มต้น; ส่วน `SKILL.md` ทั้งหมดจะถูกโหลดเมื่อต้องการใช้งาน เอกสารของ Codex เอง **เรียกสิ่งนี้อย่างชัดเจนว่า "progressive disclosure"** และยกให้เป็นหัวใจหลักในการทำให้ context สะอาด

### จุดที่แตกต่าง — การจัดการ MCP tool

| Harness | กลยุทธ์การโหลด MCP tool |
|---|---|
| [[claude-code\|Claude Code]] | โหลด tool-search index ตอนเริ่มต้น; ดึง schema เมื่อต้องการใช้งาน (~85% context reduction ตามที่ Anthropic รายงาน) |
| **Codex** | โหลด definition ของ MCP tool ที่ตั้งค่าไว้ทั้งหมดเข้ามาใน context ตอนเริ่ม session |
| [[opencode\|OpenCode]] | โหลด definition ของ MCP tool ที่ตั้งค่าไว้ทั้งหมดเข้ามาใน context ตอนเริ่ม session (เอกสารเตือนให้ผู้ใช้จำกัดจำนวน server) |

ดังนั้น ผู้ใช้ Codex ที่ต้องพึ่งพา MCP server จำนวนมากจะเสีย "ภาษี context" ตอนเริ่มต้นมากกว่าผู้ใช้ Claude Code — ผลในทางปฏิบัติคือ: ควรเลือกเชื่อมต่อ MCP server อย่างระมัดระวังในแต่ละโปรเจกต์บน Codex

## การใช้งานภายใน OpenAI (จาก GPT-5.5 launch, 2026-04-23)

- 85%+ ของพนักงาน OpenAI ใช้ Codex **ทุกสัปดาห์** — ครอบคลุม eng / finance / comms / marketing / data science / PM
- ตัวอย่าง: ฝ่ายการเงินตรวจ K-1 จำนวน 24,771 ฟอร์ม / 71,637 หน้า เสร็จเร็วขึ้น 2 สัปดาห์จากปีก่อน
- Codex + [[gpt-5-5|GPT-5.5]] เขียน custom heuristic algorithm แบ่งและกระจาย production traffic → เพิ่มความเร็ว token generation > 20% (โมเดลช่วยพัฒนา infra ที่ serve ตัวเอง)
- Plan coverage กว้างขึ้น: Plus / Pro / Business / Enterprise / **Edu** / **Go** พร้อม context window 400K

## Schedule และ goal-oriented work

[[mikelopster]] ใน [[mikelopster-loop-engineering|คลิป Loop Engineering]] วาง Codex ไว้เป็นอีก surface ที่มี primitive แนว loop ถึงแม้ในคลิปจะบอกว่าไม่ได้มี `/loop` แบบเดียวกับ Claude Code. เขาชี้ไปที่ schedule / scheduled task และแนว `/goal`: ผู้ใช้ระบุเป้าหมาย แล้ว agent แตกงาน, สร้าง checklist/subagent, และ verify ไปเรื่อย ๆ จนถึงเงื่อนไขจบ.

มุมนี้ทำให้ Codex อยู่ในกลุ่มเดียวกับ [[claude-code|Claude Code]] ในฐานะ coding harness ที่เริ่มรองรับ workflow แบบ [[loop-engineering|loop engineering]]. แต่ข้อจำกัดเหมือนกัน: ถ้า feedback gate ไม่ชัด หรือ output ยังต้องให้คนตัดสินทุกครั้ง ก็จะกลายเป็น [[orchestration-tax|orchestration tax]] มากกว่าการเพิ่ม throughput.

## Keynote AI Engineer World's Fair (สรุป Piyalitt, 2026-07)

จาก [[piyalitt-codex-keynote-attention-not-token]] — [[romain-huet|Romain Huet]] และ [[alexander-embiricos|Alexander Embiricos]] นำ keynote ก่อนส่งไม้ต่อ [[peter-steinberger|Peter Steinberger]]:

**ผลิตภัณฑ์ปี 2026:** Codex app, Goal Mode, Remote — ทีมใช้ Codex สร้าง Codex เอง. agent เริ่มทำงานบนคอมพิวเตอร์ได้แทบทุกอย่างแล้ว ไม่ได้ช่วยแค่ตอนเขียน code แต่ช่วยตั้งแต่ก่อนเขียน (ทำไมงานนี้ต้องเกิด) ไปจนถึงหลังเขียน (review, deploy).

**Codex app:** chat เรียบง่ายที่ใช้ได้ทั้ง coding และงานอื่น — เริ่มจากคุยให้เข้าใจก่อน แล้วค่อยลงลึก ตรงข้ามกับ IDE ที่มักบังคับให้เริ่มจาก code. ตอน pitch เคยโดนค้านหนักว่า developer ไม่มีวันออกจาก terminal แต่วันนี้คนกลุ่มเดียวกันกลายเป็นผู้ใช้.

**Stack เปิดทุกชั้น:** harness open source, `AGENTS.md` เป็นชื่อกลาง, model ของ OpenAI เป็นค่าเริ่มต้นแต่ไม่ล็อก, และ harness ชุดเดียวกันถูกใช้ใน post-training. App Server ขยายได้ถึง iOS, browser ในตัว, plugin (browser use, computer use, data science, design). subscription ใช้ได้ใน OpenCode, Pi, Droid, OpenClaw, Xcode, JetBrains.

**Codex Cloud:** การเปิดตัวใหญ่ครั้งแรก — ภาพอนาคตไม่มีเส้นแบ่ง local/cloud; agent เดียวเลือกสภาพแวดล้อมเอง.

**[[value-maxing|Value maxing]]:** ฉลาด+ถูก+เร็วพร้อมกัน (Terra, Luna, Cerebras 750 t/s — ตัวเลขยัง source-attributed).

**บทเรียน Peter:** manager agent + worker, [[inner-loop-outer-loop|inner/outer loop]], [[attention-bottleneck|attention]] เป็นคอขวดที่ซื้อเพิ่มไม่ได้.

## Computer use ใน field report GPT-5.6

[[gpt-5-6-and-openai-build-week-aimeowyak|ไลฟ์ AIMeowYak]] มอง [[computer-use|computer use]] เป็นจุดเด่นที่สุดของ Codex + GPT-5.6: agent เปิด browser, คลิกเร็ว, ทำงานเบื้องหลังบน Mac และเปิดหลายงานคู่ขนานได้ ตัวอย่างคืออ่านเว็บ subscription ที่ผู้ใช้ล็อกอินอยู่ สรุปเป็น PowerPoint และใช้สิทธิ์สถาบันของผู้ใช้ดาวน์โหลด paper ฉบับเต็ม

แหล่งเดียวกันมอง Codex เป็น superset ของ Work สำหรับผู้ใช้สาย technical เพราะมี workflow เรื่อง repo/PR เพิ่มมา แต่บอกว่า Work ยังเหมาะกับคนที่ไม่อยากยุ่งกับ Git และต้องการงานเอกสารทั่วไป นี่เป็นการจัดตำแหน่งจากผู้ใช้ ไม่ใช่คำจำกัดความทางการของ OpenAI

จุดเสี่ยงตามมาคือ model ที่มี agency สูงอาจทำเกินสั่งหรือก่อค่าใช้จ่ายโดยไม่ถาม จึงต้องมี permission, budget และ approval gate โดยเฉพาะ action ที่ส่งข้อมูล ซื้อ ลบ หรือใช้ API แพง

## ถูกวัดในเปเปอร์ Freehand (2026-12)

[[freehand-bitter-lesson-agent-harnesses|เปเปอร์ Freehand]] audit Codex ว่ามี prefix คงที่ประมาณ 15.1K token, จุดเรียกประมาณ 23 จุด, และสรุป context อัตโนมัติที่ 90% ของ window. บน GPT-6-astra ผู้เขียนรายงานว่า [[freehand|Freehand]] ได้คะแนนสูงกว่าและถูกกว่า Codex ในห้า benchmark ที่เขาวัด. บน GPT-6 Sol ซึ่งเป็นรุ่นชั้นรอง Codex นำคะแนนกลับ. การสลับเฉพาะ prompt กับชุด tool ของ Codex เข้าไปใน loop ของ Freehand ทำให้คะแนนตกและแพงขึ้นในการทดลองของเขา. ตัวเลขเป็นผลที่ผู้เขียนวัดเอง.

## ดูเพิ่ม

- [[claude-code]]
- [[opencode]]
- [[openai]]
- [[gpt-5-5]]
- [[alex-ker-harnesses-optimize]]
- [[coding-harness]]
- [[progressive-disclosure]]
- [[model-context-protocol]]
- [[loop-engineering]]
- [[mikelopster-loop-engineering]]
- [[piyalitt-codex-keynote-attention-not-token]]
- [[peter-steinberger]]
- [[value-maxing]]
- [[computer-use]]
- [[gpt-5-6-and-openai-build-week-aimeowyak]]
- [[ai-engineer-worlds-fair]]
- [[freehand]]
- [[freehand-bitter-lesson-agent-harnesses]]
