---
title: Vetted Access for Cyber Models
type: concept
tags: [ai, cybersecurity, ai-safety, governance, models]
created: 2026-12-17
updated: 2026-12-17
sources: [gemini-titanium-frontier-cyber-defense.md, introducing-gpt-6-cyber-openai.md, Claude Mythos Preview.md]
---

# Vetted Access for Cyber Models / ให้ใช้ model ไซเบอร์เฉพาะคนที่ผ่านการคัดกรอง

model ที่หาช่องโหว่และเขียน exploit เก่ง ใช้ได้ทั้งป้องกันและโจมตี (dual-use) ปี 2026 lab ใหญ่สามเจ้าตอบโจทย์นี้คล้ายกัน คือไม่ปล่อย model เต็มความสามารถให้ทุกคน แต่คัดว่าใครใช้ได้ แล้วผูกความแรงของ model กับความเข้มของการคัดกรอง หน้านี้รวมรูปแบบนั้นไว้ที่เดียว

## สามเจ้าทำอะไร

| Lab | Model | ช่องทางที่คุม | จุดที่ต่าง |
| --- | --- | --- | --- |
| [[anthropic\|Anthropic]] (2026-04) | [[claude-mythos-preview\|Claude Mythos Preview]] | [[project-glasswing\|Project Glasswing]] ให้พาร์ตเนอร์และนักพัฒนา open source จำนวนจำกัด; Cyber Verification Program สำหรับมืออาชีพที่โดน safeguard บล็อก | ความสามารถเกิดจากความเก่งทั่วไป ไม่ได้ฝึกเฉพาะ; เน้นใช้ไล่อุดช่องโหว่ก่อน model ระดับนี้แพร่หลาย |
| [[openai\|OpenAI]] (2026-11) | [[gpt-6-cyber\|GPT-6 Cyber]] | ลูกค้า Daybreak Red ที่ผ่านอนุมัติ ผ่าน API และ [[openai-codex\|Codex]] พร้อมเฝ้าระวังการใช้และจำกัดเครือข่าย | ฝึกเฉพาะทาง และวัดการทำตามขอบเขตงาน (honeypot) |
| [[google-deepmind\|Google DeepMind]] (2026-12) | [[gemini-titanium\|Gemini Titanium]] | tier Fairwind Beacon ใน [[fairwind-program\|Fairwind Program]] ส่วน tier หลักได้ Gemini ที่ safeguard แน่นกว่า | ฝึกเฉพาะทาง; safeguard ด้านไซเบอร์ปรับได้ แต่ CBRN และ anti-distillation ปิดไม่ได้; จะขยายผ่าน agent อย่าง [[codemender\|CodeMender]] และ Red Agent ของ [[wiz\|Wiz]] |

## รูปแบบที่ซ้ำกัน

**1. แบ่ง tier ตามความแรง** Google เขียนหลักนี้ไว้ตรงที่สุด:

> "To match strong dual-use capabilities with proportional vetting and safeguards"

(ความสามารถ dual-use ที่แรงขึ้น ต้องมาพร้อมการคัดกรองและ safeguard ที่เข้มขึ้นตามสัดส่วน)

model ทั่วไปได้ safeguard เต็ม ส่วน model เฉพาะทางที่แรงกว่าเปิดให้เฉพาะกลุ่มที่ตรวจแล้ว

**2. Safeguard สองชั้น ชั้นที่ปรับได้กับชั้นที่ปิดไม่ได้** ตัวกันใช้ผิดด้านไซเบอร์ผ่อนได้สำหรับงานที่ได้รับอนุญาต แต่ภัยที่ร้ายกว่า (เช่น CBRN) ยังบล็อกตลอด

**3. กลุ่มผู้ใช้หน้าตาคล้ายกัน** ผู้ให้บริการโครงสร้างพื้นฐานสำคัญ หน่วยงานรัฐ vendor ด้านความปลอดภัย และ red team ที่ได้รับอนุญาต

**4. ขยายผ่าน agent ก่อนเปิด API** Google จะให้คนนอก Beacon ได้ใช้ Titanium ผ่าน CodeMender และ Red Agent ส่วน OpenAI เปิดผ่าน Codex แบบนี้ผู้ให้บริการคุม harness และขอบเขตงานได้ ผู้ใช้ได้ผลลัพธ์โดยไม่ต้องคุม model ตรง ๆ

**ผลคือ:** การคุมย้ายจาก "model ปฏิเสธคำขอ" ไปเป็น "ใครได้ใช้ ผ่านช่องทางไหน" ซึ่งตรวจและเพิกถอนได้ชัดกว่า

## ข้อจำกัดที่ควรจำ

- **การคัดคนไม่ได้กันทุกอย่าง** องค์กรที่ผ่านการคัดกรองก็โดนเจาะบัญชีหรือมีคนในทำผิดได้ เลยยังต้องคุมสิทธิ์ของ agent จากภายนอก ตามหลัก [[agent-runtime-untrusted]]
- **คะแนนที่ใช้ตัดสินว่า "แรงแค่ไหน" ส่วนใหญ่ lab รายงานเอง** และหลายชุดเป็น benchmark ภายใน ข้อเสนอ [[frontier-ai-standards-body|Frontier AI Standards Body]] ของ Demis Hassabis อยากให้หน่วยกลางทดสอบแทน แต่ยังเป็นแค่ข้อเสนอ
- **ช่องว่างระหว่างเจ้าเล็กลงเรื่อย ๆ** Anthropic เองบอกตั้งแต่ 2026-05 ว่าจะนำ model ระดับ Mythos มาให้ลูกค้าทุกคน การคัดกรองจึงอาจเป็นแค่ช่วงเปลี่ยนผ่าน ไม่ใช่สภาพถาวร
- **สามเจ้าวัดความปลอดภัยคนละแบบ** OpenAI วัดการทำตามขอบเขต Google วัดการทน prompt injection จึงเทียบกันตรง ๆ ไม่ได้

**ได้อะไร:** การคัดกรองผู้ใช้ซื้อเวลาให้ฝ่ายป้องกันได้อุดช่องโหว่ก่อน แต่ไม่แทนการคุมสิทธิ์ในระบบ และไม่ได้ตอบว่าใครควรเป็นคนตัดสินเส้นแบ่ง tier

## See also

- [[gemini-titanium]]
- [[fairwind-program]]
- [[gpt-6-cyber]]
- [[claude-mythos-preview]]
- [[project-glasswing]]
- [[model-cyber-capability-emergence]]
- [[ai-vulnerability-discovery]]
- [[agent-runtime-untrusted]]
- [[frontier-ai-standards-body]]
- [[gemini-titanium-frontier-cyber-defense]]
- [[introducing-gpt-6-cyber-openai]]
