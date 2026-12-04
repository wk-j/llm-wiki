---
title: Coding Harness
type: concept
tags: [ai, tools, agents, software-engineering, harness]
created: 2026-04-18
updated: 2026-12-04
sources: [alex-ker-harnesses-optimize.md, building-pi-world-of-slop.md, Agent Harness Engineering.md, software-writing-software-gone-right.md, improved-15-llms-harness-changed.md, "Introducing Omnigent A Meta-Harness to Combine, Control and Share Your Agents.md", "Matt Pocock’s Agentic Engineering Workflow (just copy him).md", "i don't want to use your agent — @RhysSullivan.md", l8-principals-agentic-engineering-workflow-kun-chen.md, aom-fable-elysia-2-audit.md, zoran-horvat-claude-no-planning-engine.md, planning-mode-dangerous-illusion.md, stop-building-ai-agents-old-way.md, the-new-software-lifecycle.md, boris-cherny-cut-80-percent-claude-code-prompt.md, opencode-reloaded.md, engineering-the-harness-thoughtworks.md, what-is-codemode-armin-ronacher.md, freehand-bitter-lesson-agent-harnesses.md]
---

# Coding Harness / ตัวครอบของ Coding Agent

**Coding harness** คือชั้นของซอฟต์แวร์ที่อยู่ระหว่างผู้ใช้กับ LLM จริง — เช่น [[claude-code|Claude Code]], [[openai-codex|Codex]], [[opencode|OpenCode]], Cursor, Deep Agent CLI, Roo Code — ซึ่งไม่ใช่ตัว model เอง แต่เป็นสิ่งที่ทำให้ model กลายเป็นเครื่องมือที่ใช้งานได้จริง

[[agent-harness-engineering|Addy Osmani]] สรุปประโยคที่คมที่สุดไว้ว่า **Agent = Model + Harness**. ถ้าคุณไม่ได้แก้ตัว model โดยตรง สิ่งที่คุณออกแบบอยู่ก็คือ harness: prompt, tools, context policy, filesystem, sandbox, hooks, subagent, memory, และ feedback loop

## โครงสร้างพื้นฐาน (The Formula)

[[matt-pocock|Matt Pocock]] (2026-05-04) ให้โครงสร้างที่ชัดเจนในการแยกแยะองค์ประกอบของระบบ AI:

- **Model (ตัวโมเดล)**: เป็นก้อน parameters (stateless blob) ที่ทำหน้าที่เดา token ถัดไปเท่านั้น (เช่น Opus)
- **Harness (ตัวครอบ)**: ทุกสิ่งที่อยู่รอบโมเดลที่ทำให้มันกลายเป็นเอเจนท์ได้ เช่น tools, system prompt, context management
- **Environment (สภาพแวดล้อม)**: โลกภายนอกที่เอเจนท์เข้าไปกระทำ เช่น file system, [[model-context-protocol|MCP]] servers
- **Agent (เอเจนท์)**: ผลลัพธ์จากการนำ **Model** มาใส่ **Harness** แล้วรันใน **Environment**

> **Agent = Model + Harnessed + In an Environment**

มุมมองนี้ช่วยให้เข้าใจว่าทำไมโมเดลตัวเดียวกัน (เช่น Opus) ถึงกลายเป็นเอเจนท์ที่ต่างกันได้ (เช่น Claude Code vs. Claude Web) เพราะพวกมันมี "Harness" ที่ต่างกันนั่นเอง

ในพอดแคสต์ปี 2026-06 (ดู [[matt-pocock-agentic-workflow]]) Pocock ดันมุมนี้ต่อด้วยอุปมา Formula 1: ทุกคนหมกมุ่นกับ "เครื่องยนต์" (model) ทั้งที่เครื่องยนต์เป็นแค่ส่วนเดียวของรถ. ประเด็นคือ **เราคุม harness ได้มากกว่าคุม model** — เขาเสนอให้คิดเป็น **50/50** ไม่ใช่ model 90% + harness 10%. ของจริงข้อหนึ่ง: อยากประหยัด token ให้ทำ codebase ที่แก้ง่าย แล้วใช้ model ถูก ๆ ทำงานเดิมได้ (guardrail ชัด → agent ไม่ต้องเอาหัวโขกกำแพง). มุมนี้ต่อกับ [[bitter-lesson|the bitter lesson]] (อย่าผูกตัวกับ trick ของ model รุ่นเดียว) และ [[agent-experience|AX]] (codebase ที่ดี = ส่วนหนึ่งของ harness ที่ดี)

## นิยามเชิงวิศวกรรม

ในทางเทคนิค, harness คือ `while (have next message) do {tool}` loop — ซึ่งเป็นลูปที่ทำหน้าที่สองอย่างรอบๆ model ที่เป็น stateless อยู่ข้างใน:

1.  **จัดการ context** — sessions, compaction, rewind, การสลับ session
2.  **เชื่อมต่อ tool และ I/O** — tool call, การ parse output, guardrail, permission prompt

ถ้า model คือแหล่งของ intelligence, harness คือสิ่งที่ทำให้ intelligence นั้นใช้งานได้จริง — ลูปที่ราบรื่นจะช่วยเพิ่มความเร็วและคุณภาพของโค้ดที่ได้

## Harness ที่เปลี่ยน environment ระหว่างงานได้

[[opencode-reloaded|OpenCode Reloaded]] เพิ่มอีกหน้าที่หนึ่งให้ harness: ประกอบ environment ใหม่โดยไม่ตัด session เดิม [[opencode|OpenCode 2]] ให้ config, MCP server, plugin, skill, command, agent, tool และ formatter เปลี่ยนระหว่างที่ agent ทำงานอยู่ได้ Agent จึงสร้าง tool ให้ตัวเองแล้วใช้ต่อใน turn เดียวกัน

กลไกนี้ไม่ได้อาศัย plugin ไล่แก้ shared registry ตรง ๆ แต่ให้แต่ละตัวลงทะเบียน [[replayable-state-transformations|transformation ที่ replay ได้]] Host เริ่มจาก state ว่าง รัน contribution ที่ยัง active ตามลำดับ แล้ว publish ผลให้ทุก session พร้อมกัน พอลบหรือแก้ plugin ก็ถอด contribution รุ่นเก่าแล้ว rebuild

**ได้อะไร:** harness ไม่ได้แค่ส่ง tool schema เข้า context ตอนเริ่ม session แต่เป็นเจ้าของ lifecycle ของ environment ตลอด session ด้วย จุดที่ยังต้องออกแบบต่อคือ rollback เมื่อ transformation fail, ต้นทุน rebuild และ trust boundary ของ plugin code

[[mario-zechner|Mario Zechner]] เพิ่มมุมที่แข็งกว่านี้ใน [[building-pi-world-of-slop|Building pi in a World of Slop]]: harness ไม่ใช่แค่ UX wrapper แต่เป็นเจ้าของ context โดยพฤตินัย ถ้า harness เปลี่ยน system prompt, tool definitions, reminders, หรือ inject feedback เองโดยผู้ใช้มองไม่เห็น workflow ของผู้ใช้ก็อาจพังได้ แม้ model ตัวเดิมจะยังเก่งเท่าเดิม

## Harness ให้ model เขียน code สั่งตัวเอง (Codemode, 2026-10)

[[armin-ronacher|Armin Ronacher]] เพิ่มอีกมุมใน [[what-is-codemode-armin-ronacher|What is Codemode]]: harness มีสองฝั่ง คือตัว harness ที่เชื่อถือได้ กับ execution environment ที่ tool รันจริง ([[harness-vs-execution-environment]]) bash ต่อโปรแกรมฝั่ง execution environment ได้ดี แต่แตะความสามารถของ harness ไม่ได้ เช่น ฉีดรูปเข้า protocol, สั่ง subagent หรือเรียก model อื่น

[[pi-agent|Pi]] 1.0 เลยเพิ่ม [[codemode|Codemode]] คือ JavaScript ที่รันฝั่ง harness ใน sandbox ของตัวเอง ให้ model เรียก bash, MCP และ API ภายในต่อกันเป็น workflow แล้วคืนแค่ผลที่ย่อแล้วเข้า context

**ได้อะไร:** harness ไม่ได้แค่เลือก tool ให้ model แต่เปิดภาษาเล็ก ๆ ให้ model ประกอบ tool เอง เรื่องที่ยังค้างคือ durability, binary data และ model เล็กที่ยังเขียน code นี้ไม่เก่ง

## Plan mode เป็น harness behavior

[[zoran-horvat|Zoran Horvat]] เพิ่ม counterpoint ใน [[zoran-horvat-claude-no-planning-engine]] และ [[planning-mode-dangerous-illusion]]: Plan mode ของ [[claude-code|Claude Code]] ไม่ควรถูกอ่านว่า model มี planning engine แบบ symbolic อยู่ข้างใน. ในมุมของเขา Plan mode คือ [[plan-mode-as-prompting|prompt scaffold]]: harness sandbox ไม่ให้แก้ไฟล์ แล้วสั่ง model ให้ enumerate steps ก่อนลงมือ.

นี่ทำให้ plan เป็น artifact ที่ดีสำหรับ human review แต่ไม่ใช่ engineering judgment เอง. Plan ที่ดู senior อาจยังไม่ถามคำถามสำคัญ เช่นควรทิ้ง user data หรือไม่ หรือมี duplicated state ระหว่าง server/client หรือเปล่า.

**ได้อะไร:** เวลาออกแบบ harness รอบ planning ต้องเพิ่ม evidence, grounding, และ review gate ไม่ใช่แค่เปิด plan mode แล้วถือว่า "คิดแล้ว".

## Edit tool boundary (Can Bölük, 2026-02)

[[can-boluk|Can Bölük]] วัด 16 model บน benchmark แก้ bug ในไฟล์ React โดยเปลี่ยนแค่ **รูปแบบ edit tool** — Patch (`apply_patch`), Replace (`str_replace`), [[hashline|Hashline]] — ผลคือ mechanical edit failure ไปบังความสามารถจริงของ model โดยเฉพาะตัวอ่อน (เช่น Grok Code Fast 1 พุ่งจาก 6.7% → 68.3%)

แนว `str_replace` ที่ [[claude-code|Claude Code]] ใช้บังคับให้ model reproduce whitespace เป๊ะ ๆ; แนว patch ของ [[openai-codex|Codex]] ล้มหนักพอเจอ model ที่ไม่คุ้น OpenAI diff dialect ส่วน Cursor แม้จะ fine-tune model แยกมา merge edit เอง ก็ยังยอมรับว่าไฟล์สั้น ๆ rewrite ทั้งไฟล์ยังชนะ diff อยู่

**ได้อะไร:** ก่อนจะด่าว่า "model นี้เขียนโค้ดไม่เป็น" ลองเช็คก่อนว่า harness เปิดทางให้ model **แสดงออก** ได้แล้วหรือยัง — ดู [[edit-tool-formats]] และ [[improved-15-llms-harness-changed]]

## Component taxonomy จาก Agent Harness Engineering

[[addy-osmani|Addy Osmani]] เสนอให้มอง harness จาก behavior ที่ต้องการ ไม่ใช่จากชื่อ feature:

| Behavior | Component |
|---|---|
| durable state | filesystem, Git, worktree |
| general action | bash, code execution |
| safety | sandbox, permission gate, destructive-command hook |
| continual learning | memory files, search, MCP |
| context hygiene | [[compaction]], tool-output offloading, [[progressive-disclosure]] |
| long-horizon execution | loop, planner/executor split, self-verification |
| enforcement | hooks, lint/test/typecheck gate |
| observability | logs, traces, cost, latency meter |

หลักเช็คง่าย ๆ: ถ้าบอกไม่ได้ว่า component หนึ่งมีไว้สร้าง behavior อะไร ก็ควรเอาออก เพราะ component ทุกตัวกิน context, latency, หรือ maintenance cost

[[prompt-engineering|Prompt Engineering]] ใน [[stop-building-ai-agents-old-way]] ให้ taxonomy อีกแบบสำหรับ long-running agent: goal, evaluator, verifier, outer loop, orchestration, observability, memory. มันไม่ได้ขัดกับตารางนี้ แต่เป็นมุมที่จัดตาม "agent พังเพราะอะไร": goal กัน intent drift, evaluator/verifier กัน agent ให้เกรดตัวเอง, loop กันการหยุดเร็วเกินไป, orchestration กันใช้ model ผิดบทบาท, observability กัน run มืด, memory กันผิดซ้ำ.

## Harness Ratchet

Addy เพิ่มวินัยสำคัญให้คำว่า harness: เมื่อ agent พลาด อย่าแค่ retry ให้แปลงความพลาดนั้นเป็น constraint ถาวรในระบบ ดู [[harness-ratchet]]

ตัวอย่าง: agent เคย comment out test เพื่อให้ผ่านงาน → เพิ่ม rule ใน `AGENTS.md`, เพิ่ม hook ดัก `.skip(`, และให้ reviewer subagent block ก่อน merge

**ได้อะไร:** harness ไม่ใช่ config file ตายตัว แต่เป็น living artifact ที่สะสมประวัติ failure ของทีม

## เส้นแบ่ง deterministic vs ยกให้ agent (Cursor, 2026-06)

[[cursor|Cursor]] เล่าใน [[what-weve-learned-building-cloud-agents|บล็อก cloud agent]] (2026-06-02) ว่าการสร้าง harness คือการตั้งคำถามซ้ำ ๆ ว่า **อะไรควรเป็น deterministic (harness คุม) กับอะไรควรยกให้ agent ตัดสินเอง** — และเส้นแบ่งนี้ขยับเรื่อย ๆ พอ model ฉลาดขึ้น แนวโน้มคือ **ย้าย logic ออกจาก harness ไปเป็น tool ที่ agent คุมเอง**:

- ช่วงแรกไม่ไว้ใจ agent — harness double-check ทุก task, บังคับ commit แล้ว push
- **multi-repo**: จาก hardcode พฤติกรรมไว้ใน harness → แค่บอก repo layout + เปิด tool branch/PR ให้ agent ตัดสินเอง
- **CI Autofix**: จาก harness ดึง log งานที่ fail มาเขียนลง VM → แค่ให้ agent เข้าถึง GitHub CLI แล้วเขียน output ก้อนใหญ่ลงไฟล์ให้มัน search เอง

> "The harness isn't going away so much as what it contains is changing."

harness ไม่หาย แต่เนื้อในเปลี่ยน. ตัวอย่างที่ยังต้องอยู่ใน harness คือ **computer use** — Cursor มี subagent type เฉพาะ มี model routing/prompt/screen recording ของตัวเอง (เพราะ model ยังทำเองล้วน ๆ ไม่ได้) แต่ agent ยังเลือกเองว่าจะเรียกตอนไหน. อีกจุด: cloud agent ต้อง prompt ให้ **autonomous กว่า local** เพราะ cost ของการบล็อกสูง — agent อาจนั่งรอ permission เป็นชั่วโมงโดยไม่มีคนเห็น (ต่อกับ [[orchestration-tax]]). ก้าวถัดไปคือ [[self-healing-environments]].

**ได้อะไร:** harness boundary ไม่ใช่ของตายตัว — ทบทวนเป็นระยะว่า logic ไหนเลื่อนไปให้ agent คุมเองได้แล้ว ทุกครั้งที่ model อัปเกรด

## Prompt ablation: harness ต้องหดได้ด้วย

[[boris-cherny|Boris Cherny]] ให้ตัวอย่างที่ตรงกว่าจากฝั่งผู้สร้าง [[claude-code|Claude Code]] ใน [[boris-cherny-cut-80-percent-claude-code-prompt|บทสัมภาษณ์กับ Y Combinator]] ตอน [[claude-opus-5|Opus 5]] ออก ทีมลบ system prompt ทั้งก้อนแล้วเพิ่มกลับทีละบรรทัดตามผล eval สุดท้ายตัดออกไปราว 80% Tool กับ code ใน harness ก็ถูกทบทวนแบบเดียวกัน

นี่ทำให้ [[harness-ratchet|harness ratchet]] ต้องเดินได้สองทิศ: เพิ่ม control เมื่อ failure เกิดซ้ำ และถอด control เมื่อ model รุ่นใหม่ไม่ต้องใช้หรือเมื่อ control นั้นขวาง [[model-elicitation|ความสามารถของ model]] สิ่งที่ยังต้องคงไว้คือ contract ของ product กับ safety boundary ที่บังคับจากภายนอก เช่น permission, sandbox, static analysis และ audit

**ได้อะไร:** harness ที่เรียนรู้ไม่ใช่ harness ที่โตไม่หยุด แต่เป็น harness ที่แต่ละชิ้นยังพิสูจน์หน้าที่ของตัวเองได้

## วัดว่า preset ช่วยหรือขวาง (Freehand, 2026-12)

[[freehand-bitter-lesson-agent-harnesses|เปเปอร์ Freehand]] วัดคำถามที่หัวข้อ Cursor กับ Boris ปูไว้: ของที่ harness ตัดสินแทน model ไว้ก่อนเห็นงาน ยังคุ้มอยู่ไหมเมื่อ model เก่งขึ้น.

[[freehand|Freehand]] คืนสามเรื่องให้ model. กลยุทธ์ไม่มี workflow ใน prompt. การลงมือเหลือ `bash` ตัวเดียวและให้ model ตั้ง timeout เอง. ความจำเป็นไฟล์ transcript ที่แก้ได้ ไม่ใช่ [[compaction]] ตามเปอร์เซ็นต์ของ window. ทุกเทิร์นมี footer บอก context, token, ค่าใช้จ่าย, และเวลา แต่ไม่สั่งว่าต้องทำอะไร. Permission, sandbox, และงบรวมยังอยู่ที่เครื่องรัน.

ผู้เขียนรายงานว่าบน model แนวหน้าสามตระกูล Freehand ได้คะแนนสูงกว่า harness ของค่ายเจ้าของ model ในทุกช่องที่วัด เฉลี่ย +5.1 จุด และค่าใช้จ่ายเฉลี่ยต่องานต่ำลง 49%. บน model ชั้นรองของครอบครัวเดียวกัน ลำดับคะแนนกลับด้าน. Ablation ใน loop เดียวกันชี้ว่าคะแนนมาจากการถอด prompt กับ tool ที่สั่งไว้ ส่วนการให้ model จัด memory เองช่วยลดเงินบนงานยาวมากกว่าช่วยเพิ่มคะแนน. ตัวเลขทั้งหมดเป็นผลที่ผู้เขียนวัดเอง และความเร็วเป็นค่าเฉลี่ย ไม่ใช่ชนะทุกช่อง. รายละเอียดอยู่ที่หน้าแหล่ง.

หน้านี้เดิมบอกว่า harness คือสิ่งที่เราคุมได้ และควรสะสมกฎจากความพลาด ([[harness-ratchet]]). เปเปอร์ไม่ได้ลบข้อนั้นสำหรับ model ที่ยังพลาดซ้ำ ๆ. มันเพิ่มเงื่อนไขว่ากฎซึ่งตรึงวิธีแก้งานไว้ก่อนเห็นงาน เริ่มแพ้เมื่อ model ใช้หลักฐานระหว่างรันได้ดีกว่า. Test, permission, และ sandbox ไม่ได้อยู่ในก้อนที่เขาบอกให้ถอด.

**ได้อะไร:** ถามแยกเป็นชิ้นว่า control นี้กันความพลาดของ model รุ่นนี้ หรือไปทับการตัดสินใจที่ model ทำได้เองแล้ว.

## Harness เป็นซอฟต์แวร์ที่ต้อง review (Thoughtworks, 2026-09)

[[engineering-the-harness-thoughtworks|บทความของ Thoughtworks]] เปิดด้วยสูตร **Agent = Model + Harness** เหมือนกัน แล้วชี้ว่า agent ที่เขียนโค้ดถูกเฉพาะจุดแต่พังทั้งระบบ มักขาดสามอย่างที่ harness ต้องให้ คือ มองเห็นระดับระบบ guardrail เชิงสถาปัตยกรรม และ feedback อัตโนมัติ ผู้เขียนมองว่าช่องว่างนี้ "not primarily a model-quality issue"

บทความสรุปวินัยดูแล harness ไว้สามข้อ:

- เก็บ agent definition, skill, rule และ workflow ใน version control แล้วแก้ผ่าน pull request ที่มีคน review
- **Earn every rule** กฎทุกข้อต้องโยงกลับไปหาเหตุจริงได้ ([[harness-ratchet]])
- refactor ต่อเนื่อง ตัดกฎที่หมดยุคเมื่อ model เก่งขึ้น ตรงกับ prompt ablation ในหัวข้อก่อน

จุดที่ไม่ลงรอยกับ Cursor: Thoughtworks ใส่ blocking gate ใน harness เมื่อผลกระทบข้ามหลาย repo แต่ Cursor ในหัวข้อด้านบนย้าย logic multi-repo ออกจาก harness ไปให้ agent ตัดสินเอง wiki เก็บไว้ทั้งสองด้านที่ [[blast-radius-gates]]

**ได้อะไร:** harness ที่ดีไม่ได้หดหรือโตอย่างเดียว แต่ทุกการเปลี่ยนมีคน review และมีที่มาให้ย้อนดู

## สองความหมายของคำว่า "harness"

คำว่า "harness" ในวงการ AI coding ปัจจุบันมีการใช้งานสองแบบที่ต้องแยกแยะ:

| นิยาม | ผู้ใช้ | ความหมาย |
|---|---|---|
| **Harness = ตัวครอบ / scaffolding** | Alex Ker, Kyle/[[humanlayer\|HumanLayer]] | เครื่องมือทั้งหมด (Claude Code, Codex ฯลฯ) — ตามที่อธิบายในหน้านี้ |
| **Harness engineering = pipeline ของ review agent** | [[panutat-tejasen\|Panutat Tejasen]] | ลำดับของ agent ที่ทำหน้าที่ตรวจสอบโค้ด / ทดสอบ / audit |

ทั้งสองความหมายไม่ขัดแย้งกัน — pattern ของ Panutat เป็น *เทคนิคย่อย* ที่เกิดขึ้น *ภายใน* harness ตัวใหญ่ ดูที่ [[subagent-patterns]] ในส่วน "pipeline" — Alex Ker กล่าวว่า `UX designer → architect → devil's advocate` เป็นรูปแบบเดียวกับที่ Panutat เสนอ เพียงแค่มองจากมุมของ productivity รายวันแทนที่จะเป็น pedagogy

## harness ของผู้ใช้ vs ของผู้สร้าง (Böckeler, 2026-04)

[[birgitta-bockeler|Birgitta Böckeler]] (engineer ที่ [[thoughtworks|Thoughtworks]]) เพิ่มอีกมุมที่ชัด: ให้แยกคำว่า harness เป็นวงซ้อนกัน — **model** อยู่ในสุด, **builder harness** คือส่วนที่เจ้าของเครื่องมือสร้างมาให้ (system prompt, code retrieval, orchestration ภายใน), และ **user harness** คือชั้นนอกที่ "เรา" ในฐานะผู้ใช้สร้างเองให้เข้ากับ use case ของระบบเรา

มุมที่ต่อยอดคือ user harness ที่ดีควรมองเป็น **ระบบ control** ไม่ใช่กองของ skill กับ MCP ที่ตั้งมั่ว ๆ — ทำจาก **guides (feedforward)** ที่นำทาง agent ก่อนทำงาน + **sensors (feedback)** ที่จับงานหลังทำแล้วป้อนกลับเข้า self-correcting loop ของ agent เอง รายละเอียดเต็มที่ [[harness-guides-sensors]]

**ได้อะไร:** เวลาออกแบบ harness ให้ถามว่า control แต่ละตัวเป็น guide หรือ sensor, เป็น computational (เร็ว/แน่นอน) หรือ inferential (แพง/ตีความ) — แล้ววางให้ถูกจังหวะใน lifecycle

## จุดที่วิจารณญาณของวิศวกรเข้ามามีบทบาท

Alex Ker ชี้ว่ามีสามจุดที่เปลี่ยนผลลัพธ์จาก "slop" เป็นสิ่งที่ใช้งานได้ และทั้งสามจุดยังต้องใช้วิจารณญาณของมนุษย์:

### 1. ทำให้ config เบาและเขียนเอง

`CLAUDE.md` / `AGENTS.md` ควร **เขียนโดยคน ไม่ใช่ให้ LLM generate** — โดยอ้างอิงงานวิจัยของ ETH ที่ระบุว่า system prompt ที่ LLM สร้างขึ้นทำให้ performance แย่ลง *และ* ใช้ inference เพิ่มขึ้น ~20% ทุก token ในไฟล์มีความสำคัญเพราะจะถูก inject เข้าไปในทุก session

วิธีที่แนะนำคือ [[progressive-disclosure]] — บอก agent ว่ามีอะไรบ้าง แต่ยังไม่ load content เข้ามาจนกว่าจะจำเป็นต้องใช้จริงๆ

### 2. ใช้ R.P.I. framework ตอน prompt

**R.P.I. = Research / Plan / Implement** — จาก [[humanlayer|HumanLayer]], prompt แต่ละรอบควรทำเพียงอย่างใดอย่างหนึ่งใน 3 อย่างนี้เท่านั้น:

1.  **Research** — บอกปัญหาให้ agent ไปอ่านโค้ดเอง: structure, prior art, function definition, ความสัมพันธ์ของไฟล์ *โดยยังไม่ต้องแก้ไขอะไร*
2.  **Plan** — ให้ agent เขียนแผนเป็นขั้นตอนออกมา **ซึ่งคนต้องอ่านและตรวจสอบแผนนั้นจริงๆ** Alex Ker ใช้คำว่า "outsourcing thinking or being lazy at this step will cost you dearly later on"
3.  **Implement** — รันแผนใน context window ใหม่ (เรียก main window) หากแผนยาว ให้แยกไปให้ subagent ทำเป็นส่วนๆ

ภาพรวมที่ Alex Ker พูดถึงคือ — ควบคุมให้ harness ทำงานเหมือน staff engineer ที่เก่ง: แตกปัญหาเป็นปัญหาย่อย, วางแผนก่อนลงมือ, และหาคนรีวิวแผนก่อน ซึ่งเป็นการย้าย abstraction จาก "การเขียนโค้ดทีละบรรทัด" มาเป็น "การออกแบบ prompt" แต่วินัยพื้นฐานยังคงเดิม

### 3. ใช้ subagent เพื่อรักษา main context ให้สะอาด

Heuristic ง่ายๆ คือ — **ถ้าต้องการแค่ summary ของงาน ให้ delegate ไปที่ subagent** แต่ถ้าคิดว่าจะต้องย้อนกลับมาถามว่า "เรื่องนี้เกี่ยวข้องกับที่อ่านไปเมื่อกี้อย่างไร" ให้เก็บไว้ใน window หลัก

สอง pattern ที่ Alex Ker แนะนำ (ดูรายละเอียดที่ [[subagent-patterns]]):

-   **Parallel fan-out** — เปิดหลาย subagent พร้อมกัน เหมาะสำหรับ investigation/research
-   **Pipeline** — ต่อ role เป็นลำดับ เหมาะสำหรับงานที่ต้องมองจากหลายมุม

## ข้อสรุปที่ Alex Ker เน้น: commit

เมื่อ harness ทำงานพลาด คนส่วนใหญ่มักจะอยากเปลี่ยน harness — Alex Ker ไม่ได้ห้าม แต่เตือนว่าการเปลี่ยนไปมาตลอดเวลาหมายถึง institutional knowledge ที่อยู่ใน config file และ failure-case log จะหายไป และต้องเริ่มนับหนึ่งใหม่ทุกครั้ง

คำแนะนำคือ — เลือก harness ที่ครอบคลุม use case ส่วนใหญ่ของทีม และเมื่อเจอ failure ให้บันทึก (*พังที่ไหน, ขั้นตอนไหน, เงื่อนไขอะไร*) แล้วนำกลับไปปรับปรุง `.md` file และ prompting strategy ต่อไป

> "The best harness is the harness that you have customized and iterated on with human engineering; it's the one that can handle edge cases which are smoothed out through your team's usage."

## ความสำคัญของเรื่องนี้

-   [[instruction-budget]] และ [[context-rot]] ทำให้การ "ใส่ทุกอย่างเข้าไปใน prompt" ไม่ได้ผลอีกต่อไป — harness คือที่ที่ mitigation ทั้งหมดอยู่ (progressive disclosure, subagent, compaction)
-   [[ai-orchestrator]] — ทักษะ orchestration ปัจจุบันถูกย้ายลงมาเป็นงานระดับ entry-level (ดู [[engineering-role-shift]]) และ harness คือ surface ที่ทักษะนี้แสดงออก
-   [[harness-engineering]] (Panutat) — pipeline review agent pattern เป็นส่วนหนึ่งของ harness ตัวใหญ่นี้
-   [[advisor-strategy]] — เป็นอีกรูปแบบหนึ่งของ agent architecture ที่ harness สามารถออกแบบให้รองรับได้
-   [[malleable-tools]] — Mario เสนอว่า harness ในช่วงลองผิดลองถูกควรเป็น core เล็กที่ขยายได้ ไม่ใช่ feature spaceship ที่ตัดสินใจแทนผู้ใช้
-   [[just-in-time-software]] — TJ DeVries โชว์ harness ขนาดเล็กใน [[luaai-nvim|luai.nvim]]: function missing → generate → cache → improve ภายใน editor
-   [[harness-ratchet]] — วินัยการแปลง failure เป็น rule/hook/test เพื่อไม่ให้ agent พลาดซ้ำคลาสเดิม

## Product agent vs user harness

[[rhys-sullivan|Rhys Sullivan]] เสนออีกด้านใน [[i-dont-want-to-use-your-agent]]: บริษัทจำนวนมากสร้าง in-app agent ของตัวเอง แต่ power user มักมี harness ประจำวันอยู่แล้ว. เขาอยากใช้ model, local files, repo, terminal, และ memory ของตัวเอง แล้วให้ product เปิด expertise ผ่าน [[model-context-protocol|MCP]], API, CLI, docs, และ skills.

นี่คือ [[bring-your-own-agent]]: product ไม่ต้องแทน harness ของผู้ใช้. Product ควรทำให้ harness นั้นเข้าใจ product และทำ action ได้ถูกต้อง. สำหรับ user ทั่วไป in-app chat ยังดีอยู่ แต่สำหรับ power user source of truth ควรเป็น primitive ชุดเดียวกันที่ทั้ง in-app agent และ external agent ใช้ได้.

**ได้อะไร:** harness-first ไม่ได้แปลว่าทุกบริษัทต้องสร้าง harness ใหม่ให้ผู้ใช้. บางครั้งงานที่ถูกต้องคือทำ product ให้ harness อื่นใช้ง่าย.

## ชั้นถัดไป: Meta-Harness

[[omnigent|Omnigent]] จาก [[databricks|Databricks]] ชี้ว่า harness ที่เก่งขึ้นกำลังกลายเป็น silo ใหม่. Claude Code, Codex, Pi และ custom agent ต่างมี session, interface และ policy ของตัวเอง พอ workflow ใช้หลายตัว context กับ control จึงไม่ตามข้ามเครื่องมือ.

[[meta-harness|Meta-harness]] วาง common API, policy, sandbox, cost control และ collaboration ไว้เหนือ harness หลายตัว. มันไม่ได้แทน harness เดิม แต่ทำให้ harness เหล่านั้นกลายเป็นชิ้นส่วนที่สลับและประกอบกันได้.

**ได้อะไร:** ทีมเก็บ workflow และ governance ระดับบนไว้ได้ แม้เปลี่ยน model หรือ harness ด้านล่าง.

## Personal harness stack: Kun Chen

[[kun-chen|Kun Chen]] แสดงใน [[l8-principals-agentic-engineering-workflow-kun-chen|workflow walkthrough]] ว่า user harness หนึ่งชุดอาจไม่ได้อยู่ใน app เดียวเลย แต่เป็นกอง layer ที่ประกอบกัน:

| Layer | ตัวอย่างใน workflow | ทำหน้าที่ |
|---|---|---|
| Terminal surface | [[wezterm\|WezTerm]], [[tmux]], [[neovim\|Neovim]] | คุมหลาย session ด้วย keyboard และ persistent panes |
| Context/onboarding | global memory, project memory, skills | ทำให้ agent รู้ preference และ project convention |
| Tool ergonomics | [[axi\|AXI]] | ลด token/latency และทำ I/O ให้ agent อ่านง่าย |
| Planning surface | [[lavish\|Lavish]] | เปลี่ยน plan เป็น artifact ที่คน feedback ได้ละเอียด |
| Execution isolation | [[treehouse\|Treehouse]] + [[git-worktrees\|worktrees]] | ให้ agent หลายตัวทำงานไม่ชนไฟล์กัน |
| Validation | [[no-mistakes\|No Mistakes]] | แปลง first-pass code เป็น PR พร้อม evidence |
| Meta layer | [[first-mate\|First Mate]] | คุม crew หลายตัวแทนคนสลับ tab เอง |

นี่เป็นตัวอย่างชัดของ harness-first: ความเร็วไม่ได้มาจาก model ตัวเดียว แต่มาจากการออกแบบ surface รอบ model ให้คนและ agent ไม่เสียแรงผิดที่.

## Deep audit harness: Fable

[[aom-fable-elysia-2-audit|โพสต์ของ Aom]] เพิ่มตัวอย่างอีกแบบ: [[fable|Fable]] อาจไม่ได้ชนะเพราะ model เดี่ยวอย่างเดียว แต่เพราะ harness ยอมรันงาน audit แบบยาว, เปิด auto mode, และแตก agent เกือบ 100 ตัวเพื่ออ่าน [[elysia-2|Elysia 2]]. Output ที่ Aom เล่าคือ report 104 ข้อที่ละเอียดพอจะเปลี่ยน release confidence.

นี่เป็นกรณีที่แยก model กับ harness สำคัญมาก. ถ้า Opus 4.8, Fugu Ultra, และ GLM 5.2 บอกว่า "พร้อม" แต่ Fable บอกว่า "ยังไม่พร้อม" เราต้องถามต่อว่าอะไรต่างกัน: model, prompt, tool access, token budget, agent fan-out, memory, หรือ review workflow.

**ได้อะไร:** เวลา agent หนึ่งดู "เก่งกว่า" อีกตัวในงานจริง ให้เช็ค harness ก่อนสรุปว่าเป็นความต่างของ model ล้วน ๆ.

## 10/90 เป็นคำเตือน ไม่ใช่สูตรคำนวณ

ใน [[the-new-software-lifecycle|The New Software Lifecycle]] Addy ใช้ rough split ว่า agent เป็น model ราว 10% และ harness ราว 90% เพื่อย้ำว่าทีมควร debug สิ่งที่ควบคุมได้ก่อน เขายก benchmark สองกรณีที่คะแนนดีขึ้นมากทั้งที่ model เดิม แต่ไม่ได้เสนอวิธีวัดว่าส่วนไหนมีน้ำหนักกี่เปอร์เซ็นต์จริง

ตัวเลขนี้จึงอยู่ร่วมกับมุม 50/50 ของ [[matt-pocock|Matt Pocock]] ได้ ทั้งคู่กำลังแก้ความเข้าใจผิดเดียวกันว่า agent quality มาจาก model ล้วน ๆ มากกว่ากำลังเสนอสมการเชิงวิทยาศาสตร์

**ได้อะไร:** ใช้สัดส่วนนี้เป็น prompt สำหรับ diagnosis — เช็ก instruction, tool, context, sandbox, hook และ verifier — ไม่ใช่เอาไปคำนวณงบแบบตายตัว

## ดูเพิ่มเติม

- [[alex-ker]]
- [[alex-ker-harnesses-optimize]]
- [[humanlayer]]
- [[claude-code]]
- [[openai-codex]]
- [[opencode]]
- [[instruction-budget]]
- [[progressive-disclosure]]
- [[subagent-patterns]]
- [[harness-engineering]]
- [[agent-harness-engineering]]
- [[the-new-software-lifecycle]]
- [[ai-driven-sdlc]]
- [[harness-ratchet]]
- [[claude-code-session-management]]
- [[ai-orchestrator]]
- [[advisor-strategy]]
- [[building-pi-world-of-slop]]
- [[software-writing-software-gone-right]]
- [[just-in-time-software]]
- [[hashline]]
- [[edit-tool-formats]]
- [[improved-15-llms-harness-changed]]
- [[can-boluk]]
- [[oh-my-pi]]
- [[cursor]]
- [[cloud-agents]]
- [[what-weve-learned-building-cloud-agents]]
- [[self-healing-environments]]
- [[harness-guides-sensors]]
- [[birgitta-bockeler]]
- [[harness-engineering-bockeler]]
- [[thoughtworks]]
- [[meta-harness]]
- [[deep-agent-audit]]
- [[fable]]
- [[aom-fable-elysia-2-audit]]
- [[omnigent]]
- [[matt-pocock]]
- [[matt-pocock-agentic-workflow]]
- [[agent-experience]]
- [[bitter-lesson]]
- [[bring-your-own-agent]]
- [[opencode-reloaded]]
- [[replayable-state-transformations]]
- [[engineering-the-harness-thoughtworks]]
- [[blast-radius-gates]]
- [[l8-principals-agentic-engineering-workflow-kun-chen]]
- [[kun-chen]]
- [[axi]]
- [[lavish]]
- [[no-mistakes]]
- [[treehouse]]
- [[first-mate]]
- [[codemode]]
- [[harness-vs-execution-environment]]
- [[what-is-codemode-armin-ronacher]]
- [[freehand]]
- [[freehand-bitter-lesson-agent-harnesses]]
