---
title: mini-swe-agent
type: entity
tags: [ai, agents, harness, benchmarks, coding]
created: 2026-05-27
updated: 2026-12-04
sources: ["Piyalitt Ittichaiwong - DeepSWE FrontierSWE Benchmark.md", freehand-bitter-lesson-agent-harnesses.md]
---

# mini-swe-agent

harness แบบมินิมอลที่ให้ agent ใช้แค่ **bash tool ตัวเดียว** พร้อม system prompt ร่วมกัน [[deepswe|DeepSWE]] ใช้มันรันทุก model เพื่อให้คะแนนสะท้อนความสามารถของตัว model เอง ไม่ใช่ scaffolding รอบตัวมัน (เทียบแนวคิด harness กับ [[agent-harness-engineering]] ที่ว่า Agent = Model + [[harness-engineering|Harness]])

## ข้อดี / ข้อแลก

- **ข้อดี:** แยก model ออกจากผลของ harness ได้สะอาด — ทุกค่ายเล่นบนสนามเดียวกัน
- **ข้อแลก:** ลดความสมจริง เพราะแต่ละค่ายถูกฝึกมากับเครื่องมือคนละแบบ เช่น GPT ถนัด `apply_patch` ส่วน Claude ถนัด `text_editor` การบังคับให้ทุกการแก้ผ่าน bash อย่างเดียวอาจกด model ไว้ต่ำกว่าเพดานจริง
- developer จริงก็ไม่ได้ใช้ผ่าน mini-swe-agent แต่ใช้ผ่าน harness เฉพาะอย่าง [[openai-codex|Codex CLI]], [[claude-code|Claude Code]], Cursor และ Gemini CLI — ตรงนี้คือ trade-off ที่ทีมงาน DeepSWE ยอมรับเอง

## Bash ตัวเดียวไม่เท่ากับคืนการควบคุม (Freehand, 2026-12)

[[freehand-bitter-lesson-agent-harnesses|เปเปอร์ Freehand]] ใช้ mini-swe-agent v2.4.6 เป็นตัวเทียบบน Terminal-Bench 4 กับ GPT-6-astra. มันมี bash ตัวเดียวเหมือน [[freehand|Freehand]] แต่ยังล็อก timeout ที่ 30 วินาที, จบเมื่อเห็น marker ใน stdout, และมี checklist หกขั้นของงาน SWE.

ผู้เขียนรายงานว่า Freehand ได้ 57.1% ที่ $3.12 ต่องาน ขณะ mini-swe-agent ได้ 53.7% ที่ $4.21. Timeout 30 วินาทีไปขัดจังหวะ 38 จาก 63 งาน. ตัวเลขนี้เป็นผลที่ผู้เขียนวัด และวัดแค่ชุดนี้กับ model นี้ ไม่ได้ล้างเหตุผลของ DeepSWE ที่ใช้ mini-swe-agent เพื่อให้ทุก model อยู่บน tool เดียวกัน.

**ได้อะไร:** "มี bash ตัวเดียว" กับ "ให้ model ตั้งเวลา จัดความจำ และเลือกวิธีทำงานเอง" ไม่ใช่เงื่อนไขเดียวกัน.

## See also

- [[deepswe]]
- [[harness-engineering]]
- [[agent-harness-engineering]]
- [[edit-tool-formats]]
- [[freehand]]
- [[freehand-bitter-lesson-agent-harnesses]]
