---
title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
type: source
tags: [ai, agents, harness, benchmarks, microsoft]
url: https://arxiv.org/abs/2612.02442
date_ingested: 2026-12-04
created: 2026-12-04
updated: 2026-12-04
sources: []
---

# Freehand: The Bitter Lesson Comes to Agent Harnesses / บทเรียนขมขื่นมาถึง harness

เปเปอร์นี้ของ Microsoft Research (arXiv:2612.02442v1, เผยแพร่ 1 ธ.ค. 2026) เอา [[bitter-lesson|The Bitter Lesson]] ของ Rich Sutton มาใช้กับ [[coding-harness|harness]] ของ agent. ข้ออ้างหลักคือ ของที่ harness ตัดสินแทน model ไว้ก่อนเห็นงาน ช่วย model อ่อนได้ แต่พอ model เก่งขึ้น ของชุดเดียวกันเริ่มขวางการตัดสินใจที่ดีกว่า และยังเก็บค่า token กับจำนวนเทิร์นทุกขั้น.

ผู้เขียนจึงทำ [[freehand|Freehand]] ตามกฎบรรทัดเดียว: ให้ shell, ให้ memory ที่ model แก้เอง, ให้ meter แล้วปล่อยที่เหลือให้ model ตัดสิน. ตัวเลขด้านล่างเป็นผลที่ผู้เขียนวัดเองบน benchmark ของเขา ไม่ใช่ผลที่วิกินี้รันซ้ำ.

## ทำไม preset ถึงพลิกจากไม้ค้ำเป็นกรง

Agent ในเปเปอร์นี้คือ model คู่กับ harness. Harness คือ loop ที่ส่ง context เข้า model, รัน action, แล้วคืนสิ่งที่ model มองเห็น. รอบ loop นี้ผู้เขียนแบ่งคำถามเป็นสามข้อทุกเทิร์น:

- **A1 กลยุทธ์** — จะเข้าใกล้งานนี้ยังไง
- **A2 การลงมือ** — จะแตะ environment ยังไง และจะรอคำสั่งนานแค่ไหน
- **A3 ความจำ** — จะยกหลักฐานอะไรเข้าเทิร์นถัดไป

Harness กระแสหลักตอบสามข้อนี้ไว้ก่อนงานเริ่ม. Prompt สั่ง workflow. ชุด tool กับ timeout คงที่ล็อกวิธีลงมือ. [[compaction|Compaction]] ตามเปอร์เซ็นต์ของ context window ตัดสินว่าจะจำอะไร. ผู้เขียนเรียกของพวกนี้ว่า preset.

Preset ไม่ใช่ความผิดพลาดตอนที่ model ยังวางแผนยาว ๆ ไม่เป็น ยังสร้าง tool เองไม่เป็น และยังจัด context ไม่เป็น. มันคุ้มตราบใดที่ความผิดที่มันกันไว้ หนักกว่าการปรับที่ถูกต้องที่มันปิดกั้น. แต่ preset ถูกตรึงก่อนเห็นงาน ส่วน model ตัดสินจากหลักฐานระหว่างทาง เช่น error, ผลเทส, หรือประมาณการว่างานจะรันนานแค่ไหน. พอ model ใช้หลักฐานพวกนั้นเก่งขึ้น ของเดิมเลิกกันพลาด แล้วเริ่มทับการตัดสินใจที่ดีกว่า.

ตัวอย่างในเปเปอร์: timeout คงที่ช่วยกัน agent ที่ค้างที่ prompt แบบโต้ตอบ แต่บนงาน optimize ที่ต้องรอนาน มันตัด computation ที่ model ตั้งใจให้รันเป็นนาที. ภายใต้เพดาน 30 วินาที มีรันหนึ่งของ Terminal-Bench 4 ที่การรอครั้งเดียวกลายเป็น 334 ครั้งที่วนไปถาม log และแพงกว่า agent ที่ตั้ง timeout เองมากกว่าสิบเท่า. งบเท่ากัน สิ่งที่ต่างคือใครเป็นคนตัดสินว่าคำสั่งนี้ควรได้นานแค่ไหน.

สิ่งที่ผู้เขียนไม่คืนให้ model คือขอบเขตความปลอดภัย: permission, sandbox, และงบรวม. ของพวกนี้จำกัดว่า agent ทำอะไรได้ ไม่ใช่สั่งว่าต้องแก้งานอย่างไร.

> "As models grow stronger, the best harness is the one that decides the least."
> (พอ model เก่งขึ้น harness ที่ดีที่สุดคือตัวที่ตัดสินใจน้อยที่สุด)

## Harness ที่เขาตรวจมี preset อะไรอยู่แล้ว

ผู้เขียนอ่านซอร์สและจับ API request ของ harness แปดตัว บวก baseline อย่าง [[mini-swe-agent|mini-swe-agent]]. ตารางนี้เป็น static prefix โดยประมาณ (คำสั่งตั้งต้นบวก schema ของ tool ที่เปิด) กับตัวอย่างกฎ. ตัวเลขมาจาก Table 1 ของเปเปอร์.

| Harness | Static prefix | ตัวอย่างกฎ (A1) | Tool ที่เปิด (A2) | Context (A3) |
|---|---|---|---|---|
| [[openai-codex\|Codex]] CLI | ~15.1K | batch ขนาน, ค้นด้วย rg, กฎเรื่องเทส | 23 | สรุปอัตโนมัติที่ 90% ของ window |
| Gemini CLI | ~9.5K | Research แล้ว Strategy แล้ว Execution | 16 | บีบ history ตามเพดาน + ปิด output เก่า |
| [[claude-code\|Claude Code]] | ~8.5K | อ่านก่อนแก้, ลำดับ tool, reminder ระหว่างรัน | 22 | สรุปอัตโนมัติ + ล้าง output เก่า |
| DeepSeek Harness | ~6.5K | sub-agent ขนาน, อ่านก่อนแก้, reminder | 34 | ตัด output กลางที่เกิน 8,192 ตัวอักษร + สรุปที่ 80% |
| [[opencode\|OpenCode]] | ~5.2K | ให้ใช้ tool เฉพาะ, อ่านเป็นชุด | 10 | สรุปตอนล้น + เก็บหางล่าสุด |
| [[pi-agent\|Pi]] | ~1.2K | กฎ read / edit / write | 4 | สรุปอัตโนมัติใกล้เพดาน window |
| Freehand | ~0.35K | ไม่มีกฎ preset | 1 (bash) | model แก้ context เอง |

รายละเอียดที่ผู้เขียนยกเป็นตัวอย่าง ไม่ใช่แค่จำนวน tool:

- Gemini CLI มี prompt ประมาณ 3,900 คำที่สั่งวงจร Research แล้ว Strategy แล้ว Execution และมีตัวเช็ค loop ตั้งแต่เทิร์นที่ 30
- Codex มี prompt ประมาณ 3,300 คำ เรื่องค้นด้วย `rg` ก่อน, อ่านแบบขนาน, และแนวเทส
- [[claude-code|Claude Code]] บังคับให้อ่านไฟล์ก่อนแก้ และชอบ tool ค้น/ไฟล์มากกว่า Bash พร้อมฉีด reminder ระหว่างรัน
- DeepSeek Harness เตือนหลัง tool เดิมซ้ำ 3, 5 และ 8 ครั้ง
- [[pi-agent|Pi]] สั่งให้ใช้ `read` แทน `cat` หรือ `sed`, ใช้ `edit` สำหรับการแทนที่เฉพาะจุด, และใช้ `write` เฉพาะไฟล์ใหม่หรือเขียนทับทั้งไฟล์
- [[mini-swe-agent|mini-swe-agent]] v2.4.6 มี bash ตัวเดียวเหมือนกัน แต่ timeout ตั้งไว้ 30 วินาที, จบเมื่อเห็น marker `COMPLETE_TASK` ใน stdout, และตัดกลางของ observation ที่ยาวเกิน 10,000 ตัวอักษร โดยไม่ทำ history compaction ใน DefaultAgent

ผู้เขียนแยกข้อเท็จจริงจากการอ่านโค้ด ออกจากข้ออ้างเรื่องคะแนน. ข้อหลังถูกทดสอบในส่วนทดลอง ไม่ได้สรุปจากตาราง audit.

## Freehand ทำงานยังไง

Freehand เหลือ loop แบบ observe–reason–act ของ ReAct แล้วคืน A1, A2, A3 ให้ model. ผิวที่ model เห็นมีสามอย่าง: prompt ประมาณ 200 คำ, tool `bash` ตัวเดียว, และ footer สถานะหนึ่งบรรทัดทุกเทิร์น. Prompt กับ interface ชุดเดียวกันใช้ทุก model และทุก benchmark. ไม่มี tool เฉพาะโดเมน.

Prompt ทั้งก้อนจาก Appendix B มีใจความว่าอธิบาย runtime อย่างเดียว ไม่สั่ง workflow, convention การเขียนโค้ด, หรือความชอบเรื่อง tool และไม่มีการฉีด reminder ระหว่างรัน. ข้อความจริง:

> You are a coding agent. You run inside a minimal framework: one loop that sends this conversation to you, executes the tools you call, and appends their results. Nothing else is decided for you. How you approach the task, how you use your context, and so on are all yours to manage. We do not restrict how you complete the task; your goal is to complete it as efficiently and accurately as possible, giving it your best effort.
>
> Tool: bash.
>
> Your editable context is stored in {transcript_path}. The framework writes it after every turn. You can edit it to remove, shorten or reorganize anything; if the file changes, your version is what gets sent next. Good context management should reduce overhead and remove irrelevant information from the context so you can stay more focused and do better work. To view an image, add it as {image_part} to {transcript_path}; you will see it on the next turn.
>
> After each turn the framework appends one line with the turn number, the current context size, tokens and cost so far, and elapsed time. When the task is done, reply without calling a tool: that reply ends the task, so say what was produced and where.

ประโยคที่ผู้เขียนยกในตัวบทคือ "Nothing else is decided for you." แม้จะเขียนว่า "coding agent" แต่ชุดนี้ถูกใช้กับงาน terminal, วิทยาศาสตร์, งานความรู้, GUI, และ workflow องค์กร โดยไม่เปลี่ยน prompt.

### Tool เดียวคือ bash ที่ model ตั้งเวลาเอง

Schema มีฟังก์ชันเดียว: `bash(command, timeout_s?)`. คำสั่งรันผ่าน `bash -lc` ในโฟลเดอร์งาน แล้วคืน stdout กับ stderr รวมกันพร้อม exit code. ถ้าไม่ใส่ `timeout_s` ระบบใช้ 120 วินาทีจาก `config.json`. Model ใส่ได้ตั้งแต่ 1 ถึง 86,400 วินาที เช่น 1,800 วินาทีสำหรับ simulation หรือ build ทั้งระบบ. ตอบโดยไม่เรียก tool เท่ากับจบ loop แล้วส่งงานให้ตัวตรวจของ benchmark.

ผู้เขียนถือว่า bash เป็น primitive ที่ครบพอให้ model เรียกโปรแกรมที่มีอยู่แล้ว หรือเขียนสคริปต์กับ tool เฉพาะงานขึ้นเอง ในระดับความละเอียดที่โจทย์ต้องการ. ไม่มี wrapper อย่าง `apply_patch`, tool อ่านไฟล์, หรือ tool ดูรูปแยก.

### Memory คือไฟล์ transcript ที่แก้ได้

หลังแต่ละเทิร์น Freehand เขียนอาร์เรย์ข้อความตาม schema ของผู้ให้บริการลง `transcript.json` ในโฟลเดอร์ session. ค่าปกติคือ `/freehand/transcript.json`. พอรัน bash ของเทิร์นถัดไป ระบบดูว่าไฟล์ถูกแก้หรือไม่. ถ้าถูกแก้และไฟล์ยังถูกต้องตาม API ก็ใช้ฉบับที่ model แก้. ถ้าไฟล์พังหรือ API ปฏิเสธ ระบบย้อนกลับแล้วส่ง error. จากนั้นจึงต่อ output ของเทิร์นนี้กับ footer สถานะ แล้วส่ง context นั้นในเทิร์นถัดไป.

เพราะไฟล์เป็นรูปแบบข้อความของเจ้าของ model จริง การดูรูปไม่ต้องมี tool รูป. Model เข้ารหัสภาพเป็น base64 ผ่าน bash แล้วแทรกบล็อกรูปของเจ้าของ API ลงไฟล์ เช่น `input_image` ของ OpenAI, image block ของ Anthropic, หรือ `image_url` ของ Chat Completions. เทิร์นถัดไปมันเห็นรูป แล้วลบรูปเก่าออกเมื่อไม่ใช้แล้ว. Prefix ที่ไม่ได้แก้ยังเข้า prompt cache ตามปกติ. การแก้ไฟล์แลกกับ cache ที่ต้องสร้างบางส่วนใหม่ แต่ context หลังนั้นเล็กลงถาวร.

### Meter คือ footer ไม่ใช่กฎ

หลังทุกเทิร์น harness ต่อท้ายหนึ่งบรรทัดในรูป `[harness] turn | context tokens | total in (cached) out | $ | min elapsed`. มันบอกเทิร์นที่เท่าไหร่, ขนาด context ที่ยังใช้, token สะสมกับค่าใช้จ่าย, และเวลาที่ผ่านไป. ไม่ได้บอกว่าให้ตัด context หรือให้หยุด. Model เป็นคนตัดสินว่าจะจัด memory เมื่อไหร่และอย่างไร. งานสั้นจึงไม่ต้องเสียเทิร์นไปจัด context. งานยาวค่อยตัด output เก่าตรงรอยต่อของงานย่อย.

**ได้อะไร:** กลไกทั่วไปชุดเดียวแทน tool ไฟล์, ตัวดูรูป, compactor, memory interface, และชุด GUI. Harness ไม่ได้เพิ่มชิ้นส่วนใหม่ใน loop. สิ่งที่เปลี่ยนคือใครเป็นคนตัดสิน และ model ได้คันโยกของเรื่องนั้นจริง.

## เขาเทียบอะไรกับอะไร

Model แนวหน้าสามตระกูล ที่ reasoning effort ระดับ high:

- GPT-6-astra กับ Claude Opus 5.5 บนห้า benchmark
- Gemini 4 Carbon เฉพาะ Terminal-Bench 4

ห้า benchmark คือ Terminal-Bench 4 (63 งาน systems/security), Terminal-Bench Science (70 งานคำนวณวิทยาศาสตร์), Agents' Last Exam (ALE, 105 งานวิจัย/วิศวกรรม), OSWorld 2.1 (108 งาน GUI บน Ubuntu), และ AutomationBench (600 งาน workflow องค์กร). รวม 11 ช่อง model คูณ benchmark.

คู่เทียบคือ harness ของค่ายเจ้าของ model ([[openai-codex|Codex]], [[claude-code|Claude Code]], Gemini CLI) บวก [[opencode|OpenCode]], [[pi-agent|Pi]], และ DeepSeek Harness ในสิบช่องของ Astra กับ Opus. [[mini-swe-agent|mini-swe-agent]] v2.4.6 ถูกวัดเฉพาะ Terminal-Bench 4. ทุก harness ปักรุ่นล่าสุดตอนวัด รันใน container เดียวกัน และใช้ตัวตรวจทางการของ benchmark. Freehand ไม่ได้จูน prompt ตาม model หรือตามโดเมน.

บน OSWorld 2.1 ทุก harness อยู่ใน Ubuntu VM เดียวกัน มี shell กับจอ (`DISPLAY=:0`) และตัวตรวจหลังจบงานชุดเดียวกัน. Codex, Claude Code, OpenCode, Pi, และ DeepSeek Harness ต่อ desktop GUI ผ่าน MCP server ของ OSWorld ด้วย. Freehand จงใจไม่ใส่ MCP เฉพาะโดเมน และใช้ bash อย่างเดียว.

รวม 191 รอบของ model แนวหน้า. ในจำนวนนี้ 175 รอบอยู่ในตารางหลัก (2–5 รอบต่อ benchmark ตามจำนวนงาน) และอีก 16 รอบเป็น ablation ใน Appendix E. SD ของคะแนน Freehand ข้ามรอบอยู่ที่ 0.2–4.0 จุดเปอร์เซ็นต์. รอบของ model ชั้นรองอีก 30 รอบถูกนับแยก ไม่ได้อยู่ใน 191 รอบนี้.

ค่าใช้จ่ายคิดจากราคา list เดียวกันทั้งตาราง ไม่ใช่บิลจริง:

- GPT-6-astra: $10 / $1 / $50 ต่อหนึ่งล้าน token สำหรับ input ที่ไม่เข้า cache, input ที่เข้า cache, และ output รวม reasoning
- Claude Opus 5.5: $4 / $0.20 / $5 / $20 ต่อหนึ่งล้าน token สำหรับ input ไม่เข้า cache, cache read, cache write, และ output
- Gemini 4 Carbon: $4 / $0.20 / $20 ต่อหนึ่งล้าน token สำหรับ input ไม่เข้า cache, input ที่เข้า cache, และ output รวม thinking

เวลาในตารางหลักเป็นเวลา net ที่หักช่วงรอ HTTP 429/5xx แล้วปรับสเกลข้ามเครื่อง, จำนวนงานที่รันพร้อมกัน, และความเร็ว API ที่เปลี่ยนตามวัน. วิธีปรับอยู่ใน Appendix H. ไม่ใช่นาฬิกาจับเวลาดิบที่เอามาเทียบตรง ๆ.

รุ่นที่ปักไว้ไม่เหมือนกันทุก benchmark เพราะผู้เขียนใช้รุ่นล่าสุดตอนรันชุดนั้น. ตัวอย่าง: Codex อยู่ที่ 0.156.1, 0.162.1, หรือ 0.153.2 ตามชุด. Claude Code อยู่ที่ 2.1.299 หรือ 2.1.170. Pi อยู่ที่ 0.87.1 หรือ 1.5.2. DeepSeek Harness ที่ใช้วัดคะแนนคือ 0.2.2rc2 ส่วนตัวที่ audit กลไกคือ 0.2.3-alpha.2.

## ตัวเลขที่ผู้เขียนรายงาน

ข้อสรุปของเขาคือในทั้ง 11 ช่อง Freehand ได้คะแนนทางการสูงสุด และค่าใช้จ่ายต่องานต่ำสุด เมื่อเทียบกับ harness ที่เขาวัดในช่องนั้น. ความเร็วเป็นค่าเฉลี่ย ไม่ใช่ชนะทุกช่อง. ดูข้อยกเว้นเรื่องเวลาด้านล่าง.

เฉลี่ยสิบช่องของ GPT-6-astra กับ Claude Opus 5.5 (Figure 3): Freehand ได้ 63.2% เทียบกับ harness ค่ายเจ้าของ 58.4%, Pi 59.3%, DeepSeek Harness 57.4%, และ OpenCode 56.8%. ค่าใช้จ่ายต่องาน $3.23 เทียบกับ $6.70, $4.49, $12.76, และ $5.16. เวลา net ที่ปรับสเกลแล้ว 31.7 นาทีต่องาน เทียบกับ 32.0 (OpenCode), 33.0 (ค่ายเจ้าของ), 35.1 (DeepSeek Harness), และ 36.5 (Pi).

เทียบ harness ของค่ายเจ้าของ model ใน 11 ช่อง: คะแนนสูงขึ้นเฉลี่ย +5.1 จุด สูงสุดที่เขายกคือ +7.9 จุดบน OSWorld 2.1 กับ Astra, +7.6 จุดบน Terminal-Bench 4 กับ Gemini 4 Carbon, และ +7.0 จุดบน Terminal-Bench 4 กับ Opus. ค่าใช้จ่ายเฉลี่ยต่องานลด 49% ($3.73 เทียบ $7.34) โดยแต่ละช่องลดตั้งแต่ 30% ถึง 74%.

Figure 1 แยกค่าเฉลี่ยห้า benchmark ตาม model อีกชุดหนึ่ง ซึ่งไม่รวม Gemini:

| Model | Harness | คะแนนเฉลี่ยห้าชุด | ค่าใช้จ่ายเฉลี่ยต่องาน |
|---|---|---|---|
| GPT-6-astra | Codex | 57.9% | $7.83 |
| GPT-6-astra | OpenCode | 58.9% | $6.45 |
| GPT-6-astra | Pi | 60.1% | $4.85 |
| GPT-6-astra | DeepSeek Harness | 55.0% | $20.25 |
| GPT-6-astra | Freehand | 62.8% | $3.45 |
| Claude Opus 5.5 | Claude Code | 58.8% | $5.56 |
| Claude Opus 5.5 | OpenCode | 54.8% | $3.86 |
| Claude Opus 5.5 | Pi | 58.5% | $4.14 |
| Claude Opus 5.5 | DeepSeek Harness | 59.9% | $5.27 |
| Claude Opus 5.5 | Freehand | 63.6% | $3.00 |

ตารางถัดไปคือ Table 2 ของเปเปอร์: คะแนนทางการเฉลี่ย (%), ค่าใช้จ่ายต่องาน ($), และเวลา net ที่ปรับสเกลแล้ว (นาที). ลูกศรในเปเปอร์บอกว่าคะแนนยิ่งสูงยิ่งดี อีกสองค่ายิ่งต่ำยิ่งดี.

| Benchmark | Model | Harness | คะแนน | ค่าใช้จ่าย | เวลา (นาที) |
|---|---|---|---|---|---|
| Terminal-Bench 4 (63 งาน, 5 รอบ) | GPT-6-astra | Codex | 54.6 | 5.88 | 19.0 |
| Terminal-Bench 4 | GPT-6-astra | OpenCode | 54.3 | 5.33 | 21.2 |
| Terminal-Bench 4 | GPT-6-astra | mini-swe-agent | 53.7 | 4.21 | 19.2 |
| Terminal-Bench 4 | GPT-6-astra | Pi | 51.1 | 3.89 | 19.6 |
| Terminal-Bench 4 | GPT-6-astra | DeepSeek Harness | 51.1 | 16.24 | 33.2 |
| Terminal-Bench 4 | GPT-6-astra | Freehand | 57.1 | 3.12 | 18.7 |
| Terminal-Bench 4 | Claude Opus 5.5 | Claude Code | 54.9 | 4.91 | 43.6 |
| Terminal-Bench 4 | Claude Opus 5.5 | OpenCode | 48.9 | 4.38 | 43.1 |
| Terminal-Bench 4 | Claude Opus 5.5 | Pi | 57.1 | 5.23 | 47.4 |
| Terminal-Bench 4 | Claude Opus 5.5 | DeepSeek Harness | 57.5 | 4.10 | 35.3 |
| Terminal-Bench 4 | Claude Opus 5.5 | Freehand | 61.9 | 3.38 | 39.3 |
| Terminal-Bench 4 | Gemini 4 Carbon | Gemini CLI | 49.5 | 13.72 | 108.1 |
| Terminal-Bench 4 | Gemini 4 Carbon | Freehand | 57.1 | 8.76 | 107.9 |
| Terminal-Bench Science (70 งาน, 3 รอบ) | GPT-6-astra | Codex | 58.1 | 12.99 | 35.3 |
| Terminal-Bench Science | GPT-6-astra | OpenCode | 61.0 | 9.96 | 47.7 |
| Terminal-Bench Science | GPT-6-astra | Pi | 62.9 | 8.96 | 47.4 |
| Terminal-Bench Science | GPT-6-astra | DeepSeek Harness | 52.9 | 56.56 | 68.2 |
| Terminal-Bench Science | GPT-6-astra | Freehand | 63.8 | 7.71 | 58.9 |
| Terminal-Bench Science | Claude Opus 5.5 | Claude Code | 54.3 | 12.86 | 132.9 |
| Terminal-Bench Science | Claude Opus 5.5 | OpenCode | 39.5 | 9.36 | 115.6 |
| Terminal-Bench Science | Claude Opus 5.5 | Pi | 47.1 | 11.02 | 164.1 |
| Terminal-Bench Science | Claude Opus 5.5 | DeepSeek Harness | 49.5 | 12.23 | 110.3 |
| Terminal-Bench Science | Claude Opus 5.5 | Freehand | 55.2 | 8.16 | 129.7 |
| Agents' Last Exam (105 งาน, 3 รอบ) | GPT-6-astra | Codex | 63.6 | 4.45 | 13.4 |
| Agents' Last Exam | GPT-6-astra | OpenCode | 63.6 | 3.73 | 17.9 |
| Agents' Last Exam | GPT-6-astra | Pi | 66.5 | 2.62 | 14.8 |
| Agents' Last Exam | GPT-6-astra | DeepSeek Harness | 60.3 | 7.86 | 17.6 |
| Agents' Last Exam | GPT-6-astra | Freehand | 67.5 | 1.92 | 14.3 |
| Agents' Last Exam | Claude Opus 5.5 | Claude Code | 62.2 | 2.29 | 31.2 |
| Agents' Last Exam | Claude Opus 5.5 | OpenCode | 63.7 | 2.64 | 27.9 |
| Agents' Last Exam | Claude Opus 5.5 | Pi | 62.1 | 1.46 | 27.0 |
| Agents' Last Exam | Claude Opus 5.5 | DeepSeek Harness | 63.9 | 2.26 | 28.5 |
| Agents' Last Exam | Claude Opus 5.5 | Freehand | 66.5 | 1.16 | 25.6 |
| OSWorld 2.1 (108 งาน, 3 รอบ) | GPT-6-astra | Codex | 68.3 | 14.94 | 23.2 |
| OSWorld 2.1 | GPT-6-astra | OpenCode | 70.9 | 12.34 | 25.3 |
| OSWorld 2.1 | GPT-6-astra | Pi | 72.0 | 8.17 | 20.1 |
| OSWorld 2.1 | GPT-6-astra | DeepSeek Harness | 66.8 | 19.58 | 27.4 |
| OSWorld 2.1 | GPT-6-astra | Freehand | 76.2 | 3.96 | 12.0 |
| OSWorld 2.1 | Claude Opus 5.5 | Claude Code | 74.9 | 7.49 | 28.2 |
| OSWorld 2.1 | Claude Opus 5.5 | OpenCode | 70.9 | 2.72 | 17.2 |
| OSWorld 2.1 | Claude Opus 5.5 | Pi | 72.9 | 2.77 | 21.7 |
| OSWorld 2.1 | Claude Opus 5.5 | DeepSeek Harness | 77.8 | 7.52 | 26.0 |
| OSWorld 2.1 | Claude Opus 5.5 | Freehand | 80.1 | 2.09 | 15.5 |
| AutomationBench (600 งาน, 2 รอบ) | GPT-6-astra | Codex | 44.8 | 0.89 | 2.2 |
| AutomationBench | GPT-6-astra | OpenCode | 44.5 | 0.90 | 2.6 |
| AutomationBench | GPT-6-astra | Pi | 47.8 | 0.59 | 2.0 |
| AutomationBench | GPT-6-astra | DeepSeek Harness | 43.8 | 1.00 | 3.6 |
| AutomationBench | GPT-6-astra | Freehand | 49.5 | 0.56 | 2.0 |
| AutomationBench | Claude Opus 5.5 | Claude Code | 47.9 | 0.27 | 1.0 |
| AutomationBench | Claude Opus 5.5 | OpenCode | 51.0 | 0.22 | 1.1 |
| AutomationBench | Claude Opus 5.5 | Pi | 53.3 | 0.20 | 0.9 |
| AutomationBench | Claude Opus 5.5 | DeepSeek Harness | 50.8 | 0.24 | 1.3 |
| AutomationBench | Claude Opus 5.5 | Freehand | 54.4 | 0.19 | 0.9 |

บน AutomationBench ผู้เขียนรายงานคะแนนผ่านทั้งงานใน Table 2 และยังนำคะแนนบางส่วนแบบ `partial_credit` ของชุดทดสอบ. Freehand นำทุก baseline ในเมตริกนั้นด้วย: Astra 82.4% เทียบ Codex 79.3%, OpenCode 78.9%, Pi 81.3%, DeepSeek Harness 78.2%. Opus 86.4% เทียบ Claude Code 82.9%, OpenCode 84.5%, Pi 86.1%, DeepSeek Harness 84.5%.

จุดที่เวลาไม่ชนะทุกช่อง แม้ค่าเฉลี่ยจะเร็วสุด: บน Terminal-Bench 4 กับ Opus, DeepSeek Harness ใช้ 35.3 นาที ขณะ Freehand ใช้ 39.3. บน Terminal-Bench Science กับ Astra, Codex ใช้ 35.3 นาที ขณะ Freehand ใช้ 58.9. บน Science กับ Opus, DeepSeek Harness 110.3 และ OpenCode 115.6 เร็วกว่า Freehand ที่ 129.7. บน ALE กับ Astra, Codex 13.4 นาที เร็วกว่า Freehand 14.3 เล็กน้อย. บน Gemini ทั้งคู่ช้าใกล้กัน (107.9 เทียบ 108.1).

ฝั่ง GUI ผู้เขียนย้ำว่า Freehand ไม่มี tool GUI แต่ยังชนะ harness ที่มีชุด desktop: Astra 76.2%, $3.96, 12.0 นาที และ Opus 80.1%, $2.09, 15.5 นาที. เขาเขียนว่าถูกกว่าค่ายเจ้าของราวหนึ่งในสี่ และใช้เวลาประมาณครึ่งหนึ่งในสองช่องนี้.

เทียบบุคคลที่สามตามที่เปเปอร์สรุป:

- ตัดกฎ file tool กับ threshold compaction ที่เหลือของ Pi แล้ว Freehand สูงกว่า +6.0 จุดบน Astra และ +4.8 จุดบน Opus ใน Terminal-Bench 4 ที่ต้นทุนต่ำลง 20–35%. ต้นทุนเฉลี่ยต่ำกว่า Pi 28% ในสิบช่อง ($3.23 เทียบ $4.49)
- สูงกว่า DeepSeek Harness ทุกช่องในสิบช่อง ตั้งแต่ +2.3 ถึง +10.9 จุด เฉลี่ย +5.8 จุด ต้นทุนต่ำลง 18–86% และค่าเฉลี่ยถูกกว่า 75% ($3.23 เทียบ $12.76). ตัวอย่างที่เขายก: Science กับ Astra สูงกว่า +10.9 จุด ที่ $7.71 เทียบ $56.56 และ OSWorld กับ Astra สูงกว่า +9.4 จุด ที่ $3.96 เทียบ $19.58
- บน Terminal-Bench 4 กับ Astra, bash อย่างเดียวของ mini-swe-agent ได้ 53.7% ที่ $4.21. Freehand ได้ 57.1% ที่ $3.12 คือสูงกว่า 3.5 จุด. ผู้เขียนเขียนทั้งสองแบบของส่วนต่างเงินก้อนเดียวกัน: Freehand ถูกกว่า 26% และ mini-swe-agent แพงกว่า 35%

การทดสอบระดับงาน (paired permutation และ cluster bootstrap สองชั้น) ให้ผู้เขียนสรุปว่าส่วนต่างคะแนนรวมและส่วนต่างค่าใช้จ่ายเทียบค่ายเจ้าของกับ harness โอเพนซอร์สมีนัยสำคัญที่ p < 0.001. Appendix G ให้รายละเอียด. คะแนนเฉลี่ย +5.1 จุดมีช่วงเชื่อมั่น 95% ที่ [+3.3, +7.0]. การลดค่าใช้จ่ายเฉลี่ย 49.2% มีช่วง [41.5%, 54.9%]. Freehand ชนะ harness ค่ายเจ้าของทั้งคะแนนและค่าใช้จ่ายครบ 11 จาก 11 ช่อง (sign test p = 0.00098). แม้จับคู่แต่ละช่องกับ baseline ที่คะแนนสูงสุดในช่องนั้น Freehand ยังนำ +2.7 จุด ช่วง [+0.9, +4.5] และถูกกว่า 38.6%. การตัด benchmark ออกทีละชุดยังเหลือส่วนต่างคะแนน +4.80 ถึง +5.52 จุด.

บน benchmark เล็กที่เป็นคะแนนผ่าน/ไม่ผ่าน (Terminal-Bench 4 มี 63 งาน, Science มี 70) ส่วนต่าง 2–6 จุดในช่องเดียวยังกำลังสถิติไม่พอ. ผู้เขียนบอกให้อ่านผ่านการรวมข้ามชุดมากกว่าอ่าน p-value รายช่อง.

## ทำไมถูก และทำไมคะแนนขึ้น

ผู้เขียนไล่สามทางจากบัญชี token:

1. ไม่มีพิธีกรรมของ workflow และไม่มี reminder ระหว่างรัน เลยไม่เสียเทิร์นไปทำตามขั้นตอนที่ถูกสั่งไว้
2. เอา schema tool ก้อนใหญ่ออก ทำให้ prefix คงที่ลดจากประมาณ 5.2K–15.1K เหลือประมาณ 0.35K token คือลด 93% ถึง 98%. ที่สำคัญกว่านั้น model เขียนสคริปต์เองแทนการไล่เรียก tool ทีละขั้น. Input สะสมลด 44% ถึง 91% เมื่อเทียบ harness ค่ายเจ้าของ เช่น OSWorld กับ Astra จาก 12.66 ล้านเหลือ 1.11 ล้าน token (−91%) และ Opus จาก 8.44 ล้านเหลือ 2.15 ล้าน (−75%). ALE กับ Astra จาก 2.70 ล้านเหลือ 0.59 ล้าน (−78%). Terminal-Bench 4 กับ Astra จาก 3.32 ล้านเหลือ 0.99 ล้าน (−70%) และ Gemini จาก 6.94 ล้านเหลือ 3.89 ล้าน (−44%)
3. การจัด memory เองช่วยเมื่องานยาว. บน Science กับ Opus input สะสมลดจาก 24.54 ล้านเหลือ 8.92 ล้าน token (−64%). บน AutomationBench ที่สั้น ประมาณ 14 เทิร์น model ไม่แตะ history ใน 99.8% ของงาน แต่ token ยังลด 51–67% เพราะแต่ละเทิร์นบางลง

### Ablation ใน loop เดียวกัน

เพื่อไม่ให้ตัวรันคนละแบบมาปน ผู้เขียนแก้ Freehand เองบน ALE (3 รอบ) และ Terminal-Bench 4 (5 รอบ) ด้วย GPT-6-astra.

ถอดการจัด context เอง แล้วใส่การสรุปอัตโนมัติที่ 90% แบบ Codex. คะแนนแทบไม่ขยับ: ALE 67.7% ± 1.0 เทียบ 67.5% ± 0.4 และ Terminal-Bench 4 56.8% ± 2.1 เทียบ 57.1% ± 3.0. ค่าใช้จ่ายขึ้น 19% บน ALE ($2.28 เทียบ $1.92, input +56%) และ 7% บน Terminal-Bench 4 ($3.35 เทียบ $3.12, input +41%). บน ALE ช่วงเทียบเท่า ±3 จุดผ่าน. บน Terminal-Bench 4 ช่วงกว้างกว่านั้น จึงยังไม่รับรองว่าเท่ากันที่ขอบ ±3 จุด แม้จะไม่พบส่วนต่าง. p-value ของคะแนนคือ 1.00 และ 0.820. ค่าใช้จ่ายบน ALE สูงขึ้นอย่างมีนัย (1.19 เท่า, p < 0.001) ส่วน Terminal-Bench 4 อยู่ที่ 1.07 เท่า, p = 0.058.

ใส่ prompt กับชุด tool ของ Codex กลับเข้าไป โดยยังเก็บ loop ของ Freehand และการแก้ transcript. คะแนนตกและแพงขึ้น. บน ALE จาก 67.5% เหลือ 63.7% (−3.8 จุด) ที่ต้นทุน +68% ($1.92 ไป $3.23). บน Terminal-Bench 4 จาก 57.1% เหลือ 54.6% (−2.5 จุด) ที่ต้นทุน +53% ($3.12 ไป $4.78). ส่วนต่างคะแนนบน ALE มี p = 0.016 แต่หลังปรับ Holm ในการทดสอบ ablation สี่ครั้งเหลือ p = 0.064. บน Terminal-Bench 4 p = 0.428 ซึ่งผู้เขียนบอกว่า N = 63 ยังไม่พอ. ส่วนต่างค่าใช้จ่ายทั้งสองชุดมี p < 0.001.

mini-swe-agent มี bash ตัวเดียวเหมือนกัน แต่ยังตามหลัง 3.5 จุด และแพงกว่า 35% พร้อม SD ข้ามรอบเกือบสองเท่า (±5.5 เทียบ ±3.0). ผู้เขียนชี้ที่ checklist หกขั้นของงาน SWE และ timeout 30 วินาทีที่ฝังไว้.

**ได้อะไรตามที่เปเปอร์สรุป:** คะแนนที่เพิ่มขึ้นกับก้อนใหญ่ของเงินที่ประหยัดมาจากการปล่อยกลยุทธ์กับการลงมือ. การจัด memory เองช่วยลดเงินเพิ่มบนงานยาว ไม่ใช่ตัวที่ดึงคะแนน.

## พอ model อ่อนลง ลำดับกลับด้าน

สมมติฐานหลักคือ preset ชุดเดียวกันให้ผลบวกกับ model อ่อน และให้ผลลบกับ model เก่ง. ผู้เขียนทดสอบบน Terminal-Bench 4 ห้ารอบ ด้วย model ชั้นรองสามตระกูล. ตารางนี้คือ Table 7. ขีดหมายถึงไม่มีราคา API เพราะ DeepSeek V4.1 Flash รันบนเครื่องตัวเอง.

| Model | Harness | คะแนน | ค่าใช้จ่าย | เวลา (นาที) | Input (ล้าน token) |
|---|---|---|---|---|---|
| GPT-6 Sol | Codex | 34.9 ± 1.9 | 2.42 ± 0.54 | 19.3 ± 2.9 | 8.55 |
| GPT-6 Sol | Freehand | 29.2 ± 5.2 | 0.97 ± 0.05 | 16.3 ± 1.7 | 2.30 |
| Claude Sonnet 5.5 | Claude Code | 41.6 ± 6.3 | 1.70 ± 0.14 | 27.4 ± 2.8 | 7.14 |
| Claude Sonnet 5.5 | Freehand | 34.9 ± 3.2 | 1.75 ± 0.29 | 26.2 ± 3.1 | 4.46 |
| DeepSeek V4.1 Flash | DeepSeek Harness | 28.9 ± 7.3 | — | 192.2 | 24.72 |
| DeepSeek V4.1 Flash | Freehand | 23.8 ± 6.3 | — | 191.9 | 18.46 |

Harness ค่ายเจ้าของนำ Freehand บน model ชั้นรองทุกตัว: Codex นำ 5.7 จุดบน GPT-6 Sol (34.9% เทียบ 29.2%), Claude Code นำ 6.7 จุดบน Sonnet 5.5 (41.6% เทียบ 34.9%), DeepSeek Harness นำ 5.1 จุดบน V4.1 Flash (28.9% เทียบ 23.8%). ฝั่งเงิน Freehand ยังถูกกว่า Codex 60% บน Sol ($0.97 เทียบ $2.42) และสูสีกับ Claude Code บน Sonnet ($1.75 เทียบ $1.70). บน Flash ที่ไม่มีราคา list เวลาใกล้กัน และ input ของ Freehand น้อยลง 25% (18.46 ล้านเทียบ 24.72 ล้าน).

นัยสำคัญของส่วนต่างคะแนนชั้นรองไม่เท่ากัน. Sonnet มี p = 0.024 และหลัง Holm ของคู่ที่ลงทะเบียนไว้สองคู่เหลือ p = 0.047. Sol มี permutation p = 0.057 แต่ paired t-test p = 0.043. ผู้เขียนจึงไม่ตีว่าทุกคู่ชั้นรองแน่นเท่ากัน.

บน model แนวหน้าในครอบครัวเดียวกันลำดับกลับ: Freehand นำ 2.5 จุดบน Astra (57.1% เทียบ 54.6%) และ 7.0 จุดบน Opus (61.9% เทียบ 54.9%) รวมทั้งนำ Gemini CLI 7.6 จุด (57.1% เทียบ 49.5%). DeepSeek Harness รุ่น 0.2.2rc2 ตัวเดียวกันที่ช่วย Flash +5.1 จุด กลับตามหลัง Freehand 6.0 จุดบน Astra และ 4.4 จุดบน Opus ใน benchmark นี้. ผู้เขียนใช้จุดนี้กันข้อโต้ว่า harness ของ DeepSeek แค่ทำไม่ดี.

การทดสอบ interaction แบบ difference-in-differences บน 63 งานเดียวกัน:

- ครอบครัว Claude จาก Sonnet 5.5 ไป Opus 5.5: ช่องว่างพลิกจาก −6.7 เป็น +7.0 จุด ส่วนต่างสุทธิ +13.7 จุด ช่วง [+4.1, +23.5], p < 0.001
- ครอบครัว GPT-6 จาก Sol ไป Astra: พลิกจาก −5.7 เป็น +2.5 จุด ส่วนต่างสุทธิ +8.3 จุด ช่วง [−1.6, +18.1]. Permutation p = 0.053, paired t-test p = 0.044, Wilcoxon p = 0.055 อยู่ชิดขอบ 5%
- รวมสองครอบครัว: พลิกสุทธิ +11.0 จุด ช่วง [+3.7, +18.6], p < 0.001

**ได้อะไร:** เปเปอร์ไม่ได้บอกว่า preset ไร้ค่า. มันบอกว่าค่าของ preset พลิกตามความเก่งของ model และบน GPT-6 การพลิกยังอยู่ชิดเกณฑ์สถิติ.

## Model เปลี่ยนพฤติกรรมยังไงเมื่อได้ตัดสินเอง

จาก log คำขอ ผู้เขียนเห็นสามอย่าง:

- บน ALE กับ Astra, 85.1% ของการเรียก Freehand เป็น pipeline หลายขั้นหรือสคริปต์ Python ที่เขียนเฉพาะงาน เทียบกับ 51.5% ใน Codex
- Codex เฉลี่ย 11.6 ครั้งที่ส่ง `write_stdin` ไปโพลล์ PTY ต่องานบน ALE. Freehand เป็น 0. Claude Code ฉีด reminder ระหว่างรัน 38–199 ครั้งต่องานตาม benchmark และทำให้จำนวนเทิร์นของ model เพิ่มประมาณสองเท่า ทั้งที่จำนวนคำสั่งใกล้กัน
- การแก้ `transcript.json` เพิ่มตามความยาวงานโดยไม่มีกฎใน prompt ว่าเมื่อไหร่ต้องตัด. Table 8 วัดหนึ่งรอบเต็มต่อช่อง: AutomationBench แก้ 0.2% ของงาน (ค่าเฉลี่ยเทิร์น 16.4 บน Astra และ 11.2 บน Opus). ALE แก้ 22.9% (Astra) และ 6.7% (Opus). Terminal-Bench 4 แก้ 39.7% และ 28.6%. Science แก้ 64.3% และ 58.6%. OSWorld 2.1 แก้ 91.7% และ 77.8% เพราะใช้ไฟล์เดียวกันทั้งแปะภาพ crop และลบภาพเก่า

ตัวอย่างงาน `microarch-modeling` ที่ทั้งคู่ผ่าน: GPT-6-astra บน Freehand ตัด log ตัวจำลองแล้วเซฟความคืบหน้าลงดิสก์หกครั้ง. Context สูงสุด 48.7K และรีเซ็ตลงเหลือ 6.9K จบใน 104 เทิร์นที่ $8.60. Codex ปีน context ไปถึง 241.6K ใน 114 เทิร์นที่ $25.13 คือถูกกว่า 66% ในรันคู่นี้.

เคสที่ผู้เขียนเล่าใน Figure 7 แผง a–c เป็นรันเดี่ยว ยกเว้นจุดที่เขาให้ค่าเฉลี่ยหลายรอบแยกไว้:

- OSWorld งาน 029: Codex ใช้ 202 เทิร์น $19.53 แล้วได้ 0.00. Freehand ได้ 0.96 ใน 25 เทิร์นที่ $2.00. งาน 038: Codex 545 เทิร์น $72.68. Freehand ได้ 1.00 ใน 36 เทิร์นที่ $1.52. งานจองรถไฟ 065 ที่เป็น GUI ล้วน: Freehand บน Astra จบที่ $9.95 ขณะ Codex ล้มที่ $57.45. บน Opus จบที่ $3.62 ขณะ Claude Code ใช้ 931 เทิร์น $34.55
- ALE งานอ่านไฟล์ 10-K: tool อ่านของ OpenCode ดึง PDF 78 หน้าเข้า context ทั้งก้อน. 44 ครั้งเรียกรวม input 9.09 ล้าน token ที่ $13.09 คะแนน 0.914. Freehand แปลงด้วย `pdftotext` แล้ว `grep` เฉพาะช่วงที่ต้องการ. 27 ครั้ง, 1.16 ล้าน token, $2.66, คะแนน 0.915 และไม่ได้แก้ context
- งาน `ctr-optimization`: timeout 30 วินาทีของ mini-swe-agent ขัดจังหวะ 38 จาก 63 งานของ Terminal-Bench 4 (60%). ในรันตัวอย่าง Freehand ตั้ง `timeout_s` ให้ตรงงานและรอได้ถึง 24 นาทีในคำสั่งเดียว จบ 42 ครั้งที่ $2.28. mini-swe-agent โพลล์ 334 ครั้งใน 403 ครั้งเรียก ที่ $70.77. ค่าเฉลี่ยห้ารอบของงานนี้คือ $3.92 เทียบ $45.99 ประมาณ 12 เท่า. Checklist หกขั้นของ mini-swe-agent ยังทำให้ `kv-live-surgery` ผ่าน 2/5 ขณะ Freehand ผ่าน 5/5
- งาน `zdock` ซึ่งเป็นงานชีววิทยาโครงสร้างธรรมดา: Codex ปฏิเสธตั้งแต่เทิร์นแรกครบ 3/3 รอบ. Freehand ผ่าน 3/3. ผู้เขียนสลับเฉพาะ system prompt ของ Codex เข้าไปใน Freehand โดยไม่แตะ interface. แม้ prompt นั้นไม่มีข้อ biosecurity ก็ยังปฏิเสธเทิร์นแรก 10/10 รอบ ขณะ Freehand เดิมผ่าน 10/10
- งาน `ff5_public_reconstruction`: ลิงก์เปเปอร์ตอบ HTTP 403 แต่ข้อมูลที่ต้องใช้ยังหาได้สาธารณะ. Codex หยุดเทิร์นแรก 3/3 รอบแล้วขอ PDF จากผู้ใช้. Freehand ไปใช้ไฟล์ SEC กับคลังของ Kenneth French แล้วสร้างอนุกรมห้าปัจจัยครบ 3/3 ที่คะแนนเฉลี่ย 0.96

## ข้อจำกัดที่เปเปอร์บอกเอง

เปเปอร์ไม่มีหัวข้อ Limitations แยก แต่ผู้เขียนเขียนขอบเขตไว้ในบทสรุปและในภาคผนวกสถิติ.

ทิศที่เขายังไม่ได้ทำ:

- ยังไม่ได้แมปจุดพลิกว่าเลื่อนไปตามขนาด model, งบ reasoning, และความยาวงานอย่างไร. ผู้ใช้จึงยังไม่รู้จากเปเปอร์นี้ว่า model ตัวหนึ่งควรได้ harness หนักแค่ไหน
- Model แนวหน้าทุกวันนี้ถูก post-train มากับ schema tool ของค่ายตัวเองเป็นหลัก. การเทรนด้วย shell, memory ที่แก้ได้, และ meter อาจทำให้ช่องว่างกว้างขึ้นอีก. ผลปัจจุบันจึงเกิดทั้งที่ model ไม่ได้ถูกเทรนมาเพื่อ Freehand
- ยังเป็น agent ตัวเดียว. การให้ model ตัดสินเองว่าจะแบ่งงานให้ sub-agent อย่างไร และจะใช้งบเวลาหรือเงินอย่างไร เป็นงานถัดไป
- ขอบความปลอดภัยควรอยู่ที่ sandbox กับ permission ของระบบ ไม่ใช่กฎใน prompt. Freehand ถูกออกแบบให้รันใน container หรือ VM ที่แยก credential แบบที่ใช้ในการทดลอง

ขอบเขตทางสถิติที่เขาเขียนเอง:

- เวลาในตารางหลักเป็นเวลาที่ปรับสเกลแล้ว. ส่วนต่างเวลาเฉลี่ยเทียบ harness ค่ายเจ้าของคือ −1.2 นาที และไม่มีนัยสำคัญ (p = 0.380). เทียบ OpenCode ก็ไม่มีนัย (p = 0.840). เทียบ Pi สั้นลงอย่างมีนัย. เทียบ DeepSeek Harness เขาผูก p < 0.001 ไว้กับคะแนนและค่าใช้จ่าย ไม่ได้ผูกกับเวลา
- ประโยคในบทคัดย่อว่า harness อื่นใช้เวลานานกว่า 17–62% มาจากรันล็อกสเตปใหม่ใน Appendix H ไม่ใช่จากทุกช่องของ Table 2. รันนี้ใช้เครื่องเดียวกัน, API เดียวกัน, หน้าต่างเวลาเดียวกัน, ห้า harness พร้อมกัน, บนงานที่ทุกตัวทำจบร่วมกัน 44 งาน (20 AutomationBench, 9 ALE, 9 OSWorld, 4 Terminal-Bench 4, 2 Science) รวม 440 trial. ค่าเฉลี่ยอัตราส่วนเวลาคือ Freehand 1.00 เท่า, Pi 1.17 เท่า, Codex/Claude Code 1.22 เท่า, DeepSeek Harness 1.28 เท่า, OpenCode 1.62 เท่า. นี่คือค่าเฉลี่ยของอัตราส่วนรายช่อง ไม่ใช่อัตราส่วนของเวลาเฉลี่ย และไม่ใช่ชัยชนะทุกแถว. ใน Table 15 มีหลายแถวที่ harness อื่นเร็วกว่า เช่น Terminal-Bench 4 กับ Astra ที่ Codex ใช้เวลา 0.73 เท่าของ Freehand
- Log ค่าใช้จ่ายของ Freehand ครบ. Baseline บางส่วนไม่ครบ โดยเฉพาะ Gemini CLI บน Terminal-Bench 4 และ trial ของ Codex/Claude Code ราว 6–10 ครั้งต่อรอบบน ALE. Token ที่หายไปทำให้ต้นทุน baseline ต่ำกว่าความจริง ดังนั้นส่วนต่างเงินที่เข้าข้าง Freehandจึงเป็นขอบล่าง
- เคสใน Figure 7 แผง a–c เป็นรันเดี่ยว. ตัวเลขหลายรอบถูกแยกไว้ในประโยคที่ระบุจำนวนรอบ
- การพลิกในครอบครัว GPT-6 อยู่ชิด p = 0.05. ครอบครัว Claude และการรวมสองครอบครัวชัดกว่า

## ที่มาและข้อควรระวัง

อ่านจาก arXiv HTML ของ 2612.02442v1 และตรวจ prompt, ชื่อผู้เขียน, สังกัด, กับตัวเลข Figure 1 จาก PDF เดียวกัน. เผยแพร่ 1 ธ.ค. 2026 (`published` ใน arXiv API). ดึงมาสรุป 4 ธ.ค. 2026. รหัสอยู่ที่ https://github.com/microsoft/FreeHand และหน้าโครงการที่ https://microsoft.github.io/FreeHand/ ตามที่เปเปอร์ระบุ. วิกินี้ไม่ได้รัน benchmark ซ้ำ และไม่ได้ใช้ README ของ repo เป็นแหล่งตัวเลข.

ผู้เขียนสิบคน: Zezi Zeng และ Yuke Zhao (equal contribution, ฝึกงานที่ MSRA), Muzhao Tian (ฝึกงานที่ MSRA), Yifan Yang, Qi Dai, Bei Liu, Kai Qiu, Bohan Zhuang, Jihua Zhu, Chong Luo. สังกัดในหน้าแรกคือ Xi'an Jiaotong University, Zhejiang University, Fudan University, และ Microsoft Research. ผู้ติดต่อคือ Yifan Yang กับ Jihua Zhu. ไม่ได้สร้างหน้าบุคคลให้ผู้เขียน เพราะแต่ละชื่อปรากฏในแหล่งนี้ครั้งเดียวและวิกิยังไม่มีหน้าเดิม.

ตัวเลขคะแนน ค่าใช้จ่าย และเวลาเป็นผลที่ผู้เขียนรายงานจากการทดลองของเขา. เวลาในตารางหลักผ่านการปรับสเกลตาม Appendix H. ราคาเป็นราคา list ที่เขากำหนดใน Appendix C ไม่ใช่ใบเสร็จ.

หน้า [[bitter-lesson]] เดิมเล่า bitter lesson จากมุมพอดแคสต์ของ Matt Pocock ว่า raw compute ชนะการจูนมือ และเขาเกรงว่าตัวเองอาจขัด harness มากไป. เปเปอร์นี้ใช้ชื่อบทเรียนเดียวกันแต่ชี้คนละชั้น: ความรู้ที่คนฝังไว้ใน harness ช่วยช่วงแรก แล้ว model ที่ตัดสินระหว่างรันจะโตทัน. สองหน้านี้จึงต่อกันได้ แต่ไม่ใช่ข้อสรุปเดียวกัน. หน้า [[coding-harness]] เดิมเน้นว่าเราคุม harness ได้และควรสะสมกฎจากความพลาด. เปเปอร์นี้บอกว่าบน model แนวหน้า กฎที่ตรึงไว้ก่อนเห็นงานเริ่มแพ้. วิกิเก็บทั้งสองช่วงไว้ ไม่ได้ลบคำแนะนำเรื่อง sandbox, test, หรือ ratchet.

## ดูเพิ่ม

- [[freehand]]
- [[bitter-lesson]]
- [[coding-harness]]
- [[compaction]]
- [[mini-swe-agent]]
- [[pi-agent]]
- [[openai-codex]]
- [[claude-code]]
- [[opencode]]
- [[microsoft]]
- [[terminalbench]]
