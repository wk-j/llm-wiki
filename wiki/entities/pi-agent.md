---
title: pi
type: entity
tags: [product, tool, agents, terminal, typescript]
created: 2026-04-28
updated: 2026-12-04
sources: [mario-zechner-pi-agent.md, building-pi-world-of-slop.md, improved-15-llms-harness-changed.md, code-isnt-free-mario-zechner-hard-truths-coding-ai.md, dillon-mulroy-ships-production-code-he-didnt-write.md, what-is-codemode-armin-ronacher.md, freehand-bitter-lesson-agent-harnesses.md]
---

# pi (pi.dev) / ไพ

**pi** เป็น terminal-based coding agent ที่พัฒนาโดย [[mario-zechner]] เน้นความเรียบง่าย (Minimalism) และความสามารถในการดัดแปลง (Extensibility) สูงสุด โดยถูกสร้างขึ้นเพื่อเป็นทางเลือกให้กับ [[claude-code]] ที่เริ่มมีความซับซ้อนมากเกินไป

## จุดเด่น (Core Features)

- **Minimal Core**: เริ่มต้นด้วยเครื่องมือเพียง 4 อย่าง (read, write, edit, bash) และ system prompt ที่สั้นมาก
- **[[tree-structured-sessions]]**: เก็บประวัติงานแบบเป็นกิ่ง (Branching) ช่วยให้สลับบริบทหรือลองผิดลองถูกได้โดยไม่เสีย context หลัก
- **Hot-reloading Extensions**: ผู้ใช้สามารถเขียน tool หรือ UI เสริมด้วย TypeScript และโหลดเข้าสู่ระบบได้ทันทีโดยไม่ต้องปิดโปรแกรม
- **No Hidden Context**: ไม่มีการฉีดข้อมูลหรือเบื้องหลังใดๆ ที่ผู้ใช้มองไม่เห็น (เช่น MCP หรือ sub-agents ที่รันลอยๆ) ทุกอย่างต้องโปร่งใสและตรวจสอบได้ — *อัปเดต 2026-10:* Pi 1.0 เพิ่ม MCP แล้ว แต่ผ่าน [[codemode|Codemode]] โดยไม่ฉีด MCP tool definition เข้า context ตรง ๆ ดูหัวข้อด้านล่าง
- **Full Cost Tracking**: มีการคำนวณต้นทุน (Token cost) อย่างละเอียดในทุกขั้นตอน
- **Self-modifying Extensions**: pi ship documentation และ example code ให้ agent อ่าน เพื่อให้ agent เขียน extension ของตัวเองได้ เช่น subagent support, plan mode, MCP, custom compaction, custom provider, tool ใหม่, หรือ UI ใหม่

## ปรัชญาการออกแบบ

pi ยึดถือแนวคิด [[malleable-tools]] ซึ่งมองว่าเครื่องมือควรปรับตัวตาม Developer ไม่ใช่ให้ Developer ปรับตัวตามเครื่องมือ ฟีเจอร์ที่ซับซ้อนอื่นๆ (เช่น Web search, Multi-agent) ถูกออกแบบให้สร้างผ่านระบบ Extension แทนที่จะฝังไว้ในตัวโปรแกรมหลัก

ใน [[building-pi-world-of-slop|Building pi in a World of Slop]], Mario ย้ำว่า pi ไม่ได้ต้องชนะด้วย feature list แต่ต้องทำให้ผู้ใช้ "เอา control กลับมา" จาก harness ที่ซ่อน context หรือเปลี่ยน behavior ตาม release โดยผู้ใช้มองไม่เห็น

ใน [[code-isnt-free-mario-zechner-hard-truths-coding-ai|Code Isn't Free]], เหตุผลนี้ชัดขึ้นจากมุม workflow: Mario บอกว่า [[claude-code|Claude Code]] เปลี่ยน harness ถี่มาก ทั้ง system prompt, tool definitions, และ hidden reminders. ถ้า workflow ผู้ใช้ผูกกับ prompt template / slash command / skill ของตัวเอง การเปลี่ยนใต้เท้าแบบนี้ทำให้เครื่องมือรู้สึกไม่ stable. pi จึงพยายามเป็น core เล็กที่ผู้ใช้เห็นและแก้ control surface ได้เอง.

## วิธีใช้จริงของ Mario

Mario ไม่ได้ใช้ pi เป็นกองทัพ agent ที่วิ่งเองทั้งหมด. Workflow หลักคือให้ agent อ่าน issue และ source ที่เกี่ยวข้องก่อน แล้วเสนอ analysis กับทางเลือก. จากนั้นเขาเข้า code เอง, reproduce เองเมื่อจำเป็น, ใช้ agent เป็น rubber duck, นิยาม interface/module/test ด้วยตัวเองให้ชัด แล้วค่อยให้ agent implement.

หลัง implement เขา review diff และ annotate line ที่ต้องแก้ผ่าน extension ของ pi. งาน core mechanics จะถูกอ่านละเอียดเหมือน review คนจริง. งาน prototype อาจ vibe code ได้ แต่ถ้าเริ่มมี value เขาจะกลับมา refactor โดยนิยาม boundary เองก่อน.

**ผลคือ:** pi ในมือ Mario ไม่ใช่เครื่องมือแทน judgement. มันเป็นเครื่องมือเร่ง analysis, exploration, และ implementation หลังคนวาง guardrail แล้ว.

## วิธีใช้ของ Dillon Mulroy

[[dillon-mulroy|Dillon Mulroy]] ใช้ pi ด้วยเหตุผลคล้าย Mario เขาต้องการ harness ที่ core เล็ก system prompt สั้น tool น้อย และไม่เปลี่ยน behavior ถี่ เขาใช้ `/tree` แยกการสำรวจ framework, storage และ test setup เป็นกิ่ง แล้วคัดเฉพาะ summary ที่ตัวเองเห็นว่าจำเป็นกลับเข้าสายหลัก

Dillon เรียกวิธีนี้ว่าใกล้กับการเป็น subagent ของตัวเอง มนุษย์เป็นคนเลือก context แทนปล่อยให้ core agent ตัดสินว่า summary ใดควรกลับมา ข้อดีคือ control สูง ข้อเสียคือใช้แรงและต้องมี intuition เรื่อง model context มาก

จากนั้นเขาค่อยสร้าง spec ที่ประกอบด้วย TypeScript types, interfaces, call stack และ test ก่อนให้ pi implement และใช้ [[plannotator|Plannotator]] ส่ง comment จาก plan หรือ local diff กลับเข้า session

**ได้อะไร:** pi รองรับ workflow สองแบบที่ไม่เหมือนกัน Mario ใช้ agent เป็นคู่คิดและยังลง code เองมาก ส่วน Dillon ให้ agent ลง implementation เกือบหมด แต่ทั้งคู่ยังเก็บ architecture, review และ accountability ไว้กับคน

## Pi 1.0: MCP ผ่าน Codemode

[[armin-ronacher|Armin Ronacher]] เล่าใน [[what-is-codemode-armin-ronacher|What is Codemode]] (2026-10-06) ว่า Pi 1.0 เพิ่ม MCP support ผ่าน [[codemode|Codemode]] ข้อนี้ดูขัดกับภาพเดิมที่ Mario บอกว่า Pi ไม่มี MCP แต่เหตุผลยังเหมือนเดิม คือไม่อยากให้ tool definition ท่วม context Pi ไม่ได้ส่ง MCP tool ให้ LLM เห็น agent ต้องเรียก tool search ใน Codemode แล้วเรียก tool ผ่าน code บทความไม่ได้บอกว่า MCP อยู่ใน core หรือเป็น extension

รายละเอียดที่บทความให้:

- Codemode รันฝั่ง harness บน QuickJS ใน WASM ไม่มี network ไม่มี file system ไม่มี timer RAM จำกัด แยกจาก execution environment ที่ bash รัน (ดู [[harness-vs-execution-environment]])
- bash ที่เรียกเป็น tool call ปกติ ใส่แค่ 2,000 บรรทัดท้ายเข้า context ที่เหลืออยู่ใน overflow file ถ้าเรียกผ่าน Codemode code จะได้ output ใหญ่กว่านั้นแบบมีโครงสร้าง
- Pi จำกัด tool ที่รันพร้อมกันไว้ 4 ตัว ที่เหลือเข้าคิว
- API ภายในอย่าง image generation และ classifier model ([[jev|Jev]]) เปิดผ่าน Codemode อย่างเดียว ไม่ทำเป็น tool ปกติ
- `store()` เก็บข้อมูลลง session transcript ให้ Codemode รอบหน้าโหลดกลับ
- Codemode เปิดเป็นปกติเฉพาะตอนเปิด MCP ถ้าจะเปิดเองตั้ง `"defaultTools": ["+codemode"]`

**ได้อะไร:** Pi ยังรักษา core เล็กกับ context สะอาด แต่ต่อ MCP กับ API ภายในได้โดย model เขียน code เรียกเอง

## ถูกวัดคู่กับ Freehand (2026-12)

[[freehand-bitter-lesson-agent-harnesses|เปเปอร์ Freehand]] audit Pi ว่ายังมี tool สี่ตัว (`read`, `write`, `edit`, `bash`), prefix คงที่ประมาณ 1.2K token, กฎให้ใช้ tool ไฟล์แทน shell, และสรุป context อัตโนมัติเมื่อเหลือที่ใน window อีก 16,384 token. บน model แนวหน้า ผู้เขียนรายงานว่า [[freehand|Freehand]] ได้คะแนนสูงกว่าและถูกกว่า Pi. บนหลายช่อง Pi เองก็สูงกว่า harness ของค่ายเจ้าของ model. ตัวเลขเป็นผลที่ผู้เขียนวัด และรุ่น Pi ที่ปักไว้คือ 0.87.1 หรือ 1.5.2 ตามชุดทดสอบ ไม่ใช่ภาพ Pi 1.0 เรื่อง Codemode ในหน้านี้.

**ได้อะไร:** core เล็กของ Pi ยังมี preset เรื่องวิธีอ่านไฟล์และวิธีจำ. เปเปอร์ชี้ว่าของที่เหลือตรงนั้นยังขยับคะแนนได้บน model แนวหน้า.

## Fork และการทดลอง harness

[[oh-my-pi|oh-my-pi]] ของ [[can-boluk|Can Bölük]] เป็น fork ที่หยิบ pi มาเป็นฐานสำหรับทดลอง harness แบบ model-agnostic — รวม [[hashline|Hashline]] edit tool และ react-edit-benchmark; ดู [[improved-15-llms-harness-changed]]

## ดูเพิ่ม

- [[mario-zechner]]
- [[code-isnt-free-mario-zechner-hard-truths-coding-ai]]
- [[dillon-mulroy-ships-production-code-he-didnt-write]]
- [[dillon-mulroy]]
- [[plannotator]]
- [[oh-my-pi]]
- [[can-boluk]]
- [[tree-structured-sessions]]
- [[malleable-tools]]
- [[terminalbench]]
- [[codemode]]
- [[what-is-codemode-armin-ronacher]]
- [[harness-vs-execution-environment]]
- [[armin-ronacher]]
- [[freehand]]
- [[freehand-bitter-lesson-agent-harnesses]]
