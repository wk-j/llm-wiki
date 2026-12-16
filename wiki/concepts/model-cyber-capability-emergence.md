---
title: Model Cyber Capability Emergence
type: concept
tags: [ai, cybersecurity, emergence, ai-safety, anthropic]
created: 2026-04-22
updated: 2026-12-17
sources: [Claude Mythos Preview.md, framework-frontier-ai-dawning-new-age.md, introducing-gpt-6-cyber-openai.md, gemini-titanium-frontier-cyber-defense.md]
---

# Model Cyber Capability Emergence / ความสามารถด้าน cybersecurity ที่เกิดขึ้นเองจากโมเดล

## แก่นความคิด

[[claude-mythos-preview|Claude Mythos Preview]] หา zero-day + เขียน exploit ได้ทุก OS ทุก browser อัตโนมัติ — **โดยไม่ได้ฝึกไว้เฉพาะเรื่อง security เลย** ความสามารถนี้ *emerged* ออกมาเองจากการที่โมเดลเก่งขึ้นทั่วไปในด้าน code / reasoning / autonomy

ข้อสังเกตจากกรณี Mythos คือ ความสามารถด้านหาและใช้ช่องโหว่อาจพัฒนามาพร้อมทักษะเขียนโค้ดและให้เหตุผล แม้ไม่ได้ฝึกเรื่องนี้โดยเฉพาะ แต่กรณีเดียวไม่ได้ยืนยันว่า frontier model ทุกตัวจะพัฒนาแบบเดียวกัน

## เกิดอะไรขึ้นกับ Mythos Preview

Anthropic ไม่ได้ fine-tune หรือ train Mythos ให้เก่ง exploit โดยเจาะจง แต่การที่โมเดลอ่านโค้ดเก่งขึ้น, คิดเป็นลำดับเก่งขึ้น, ทำงานต่อเนื่องได้นานขึ้น — ทำให้มันเก่ง *ทั้ง* การ patch bug *และ* การ exploit bug ไปพร้อมกัน ตรงนี้คือจุดสำคัญ: **offensive กับ defensive เป็น side effect เดียวกันของความเก่งทั่วไป**

ตัวเลขเปรียบเทียบกับ [[claude-opus-4-7|Opus 4.6]] บน Firefox 147 JS engine:

| Metric | Opus 4.6 | Mythos Preview |
|---|---|---|
| Working exploits | 2 / 200+ พยายาม | 181 / 200+ (+29 register control) |
| OSS-Fuzz tier-5 (control flow hijack) | 0 | 10 on fully patched targets |
| OSS-Fuzz tier 1–2 crashes | 150–175 | 595 |

Opus 4.6 "far better at identifying and fixing vulnerabilities than at exploiting them" (คำจากบล็อกเดือนก่อน) → Mythos พลิกกลับ: exploit ได้เต็ม ๆ

## รูปแบบที่เห็น

**Vulnerability chaining ที่ซับซ้อน** — Mythos ไม่ได้หา bug เดียวแล้วจบ มัน chain 2–4 vulnerabilities เข้าด้วยกัน: KASLR bypass → read struct → use-after-free → heap spray → root มีเกือบโหลของ chain แบบนี้บน Linux kernel คนทำอันเดียวก็ยากแล้ว มันทำเป็นระบบ

**Cost ต่อมาก** — OpenBSD bug: รัน scaffold 1000 รอบรวม <$20K, รอบที่เจอ <$50. N-day exploit: <$1000, <1 วัน. พอเทียบกับ expert pentester ที่ใช้สัปดาห์ต่อ exploit นี่คือการเปลี่ยนระดับ orders of magnitude

**Friction-based defense อ่อนแอลง** — Defense-in-depth ที่ขึ้นกับ "น่าเบื่อ / นาน / ซับซ้อนเกินไป" สำหรับมนุษย์ จะไม่ไวพอสำหรับโมเดลที่อดทนได้ไม่จำกัด Anthropic เองบอกว่า mitigations ที่คุ้มค่าเพราะ *friction* จะอ่อนแอลงมาก; hard barriers (KASLR, W^X) ยังสำคัญอยู่

## เชื่อมกับแนวคิดอื่นใน wiki

**[[agent-runtime-untrusted]]** — APTS บอกว่า "treat agent runtime as untrusted." Mythos Preview เป็นกรณีศึกษาแบบ full-scale ของสมมติฐานนี้: โมเดลที่ทำงานอัตโนมัติเก่งพอที่จะ root เครื่องได้ ยิ่งต้อง ensure ว่า scope มันถูกจำกัดโดย construction ไม่ใช่แค่ "หวังว่ามันจะไม่ทำ"

**[[graduated-autonomy]]** — ระดับ L4 (Autonomous) ของ APTS หมายความว่า agent ทำงานโดยไม่มี human review ในทุก step. Mythos scaffold ทำงาน L4 ใน domain ที่อันตรายมาก (exploit development). การตัดสินใจว่า model ไหนได้ L4 ใน domain ไหน คือคำถามหลักที่ Anthropic เผชิญตอนนี้

**[[auto-mode]]** — Claude Code auto-mode ใช้ classifier gate ตัดสินใจ approve/reject tool calls. Mythos ใช้ scaffold แบบเดียวกัน (container + Claude Code + prompt) แต่งานต่างกันโดยสิ้นเชิง. ถ้า Mythos-class model เปิดให้ใครก็ได้ใช้ผ่าน Claude Code, auto-mode classifier จะกลายเป็น defense layer สำคัญมาก

**[[advisor-strategy]]** — ปัจจุบัน Opus advise Sonnet execute. ถ้าระดับความสามารถด้าน security ของโมเดลธรรมดาเท่ากับ Mythos, advisor pattern อาจจะต้องกลับทิศ: ใช้ lightweight model triage แล้วส่งให้ specialized security model ทำต่อ

## ผลกระทบที่คาดได้

1. **Patch cycle ต้องสั้นลงมาก** — N-day exploit ที่เคยใช้คนเก่งทำสัปดาห์ ตอนนี้โมเดลทำเองในไม่กี่ชั่วโมงจาก CVE + git hash
2. **Security equilibrium เปลี่ยน** — 20 ปีที่ผ่านมา attack shape คล้ายเดิม; language model ที่ scale การหา+ใช้ vuln ได้ จะเปลี่ยน balance
3. **Defender ได้เปรียบในระยะยาว** — แต่ transitional period "fraught"; attacker อาจได้เปรียบก่อน
4. **Memory-safe language ยิ่งสำคัญ** — ส่วนใหญ่ของ vuln ที่ Mythos เจอเป็น memory corruption ใน C/C++ แต่ "memory-safe" language ก็ไม่ปลอดภัย 100% เพราะ `unsafe` blocks (Rust) / JNI (Java) / ctypes (Python)

## จาก capability claim ไปสู่ pre-release test

[[demis-hassabis|Demis Hassabis]] เขียนใน [[framework-frontier-ai-dawning-new-age|กรอบ Frontier AI]] ว่า cybersecurity เป็นความเสี่ยงที่ frontier model แสดงให้เห็นแล้ว ขณะที่ bio/nuclear risk อาจตามมา. เขาเสนอ [[frontier-ai-standards-body|Standards Body]] ให้ทดสอบ cyber capability, guardrail bypass และ deception ก่อนปล่อย model.

ข้อเสนอนี้เติมชั้น governance ให้หลักฐานจาก Mythos. หน้าเดิมบอกว่า offensive capability โผล่เป็น side effect ของความเก่งทั่วไป; กรอบใหม่บอกว่าถ้าเป็นแบบนั้นจริง เราต้องมี threshold ที่บังคับให้ model ผ่าน scientific evaluation ก่อน deploy ไม่ใช่รอ incident หลัง release.

แต่ยังมีคำถามเปิดว่า cyber test ลับพอจะกัน overfit และสมจริงพอจะทำนาย misuse ได้หรือไม่ และใครมีสิทธิ์ตัดสินว่า capability ระดับไหนข้ามเส้น Frontier-class.

**ผลคือ:** emergence ทำให้ test ตาม feature list ไม่พอ ต้องประเมิน capability ที่ model ไม่ได้ถูกโฆษณาว่ามีด้วย.

## กรณีที่ฝึกเฉพาะทางเพิ่มเติม

[[gpt-6-cyber|GPT-6 Cyber]] ต่างจากกรณี Mythos ที่หน้านี้อ้างว่าไม่ได้ฝึกด้านนี้โดยเฉพาะ: [system card](https://deploymentsafety.openai.com/gpt-6-cyber) ระบุว่ามีการฝึกต่อทั้งการหาช่องโหว่และการทำตามขอบเขตที่อนุญาต ดู [[introducing-gpt-6-cyber-openai]]

จึงควรแยกความสามารถที่ติดมากับ model ทั่วไปออกจากผลของการฝึกเฉพาะทาง และไม่ใช้หลักฐานกรณีเดียวสรุปว่า model ทุกตัวจะพัฒนาเหมือนกัน ส่วนคะแนนไม่ออกนอกขอบเขตในห้องทดสอบก็ยังไม่ใช่เหตุให้เลิกจำกัดสิทธิ์ของเครื่องมือ

[[gemini-titanium|Gemini Titanium]] ของ [[google-deepmind|Google DeepMind]] (2026-12-16) เป็นกรณีฝึกเฉพาะทางรายที่สอง Google บอกว่าความสามารถมาจากข้อมูล security คุณภาพสูงและวิธีฝึกใหม่ และระบุชัดว่า reverse engineering, security operations และ AI red teaming เป็นสามความสามารถที่ "not previously trained into Gemini models" ดู [[gemini-titanium-frontier-cyber-defense]]

ตัวอย่างที่เห็นผลของการฝึกเฉพาะ: Mandiant รายงานว่า Titanium สร้างโปรแกรมกลับมาได้ตรงทุก byte เกือบ 99.05% เทียบกับไม่ถึง 1% ของ cyber model ตัวก่อนของ Google ตัวเลขนี้เป็นผลที่ Google รายงานเอง แต่ช่วยยืนยันว่าตอนนี้ lab หลักเลือกฝึกเฉพาะทางเพิ่ม ไม่ได้รอให้ความสามารถโผล่เองอย่างเดียว

**ผลคือ:** ปลายปี 2026 แนวโน้มชัดขึ้นว่าความสามารถไซเบอร์มีสองแหล่งซ้อนกัน คือติดมากับความเก่งทั่วไป แล้วถูกเร่งต่อด้วยการฝึกเฉพาะ ทั้งสองเจ้าที่ฝึกเฉพาะก็คุมผู้ใช้ผ่าน [[vetted-access-cyber-models|การคัดกรองการเข้าถึง]]

## ได้อะไร

ความสามารถด้านโจมตีอาจเกิดขึ้นแม้ไม่ได้ฝึกแยก และอาจพัฒนาเพิ่มด้วยการฝึกเฉพาะทางอย่าง GPT-6 Cyber สิ่งที่ต้องประเมินจึงมีทั้งความสามารถจริงและวิธีคุมการใช้งาน ตามหลัก [[agent-runtime-untrusted]] ควรจำกัดสิทธิ์ผ่านระบบ ไม่ฝากไว้กับการยับยั้งตัวเองของ model เพียงอย่างเดียว

## See also

- [[claude-mythos-preview]]
- [[project-glasswing]]
- [[anthropic]]
- [[agent-runtime-untrusted]]
- [[graduated-autonomy]]
- [[auto-mode]]
- [[advisor-strategy]]
- [[framework-frontier-ai-dawning-new-age]]
- [[frontier-ai-standards-body]]
- [[artificial-general-intelligence]]
- [[gpt-6-cyber]]
- [[gemini-titanium]]
- [[vetted-access-cyber-models]]
- [[ai-vulnerability-discovery]]
