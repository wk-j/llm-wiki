---
title: Gemini Titanium
type: entity
tags: [ai, models, cybersecurity, ai-safety, google]
created: 2026-12-17
updated: 2026-12-17
sources: [gemini-titanium-frontier-cyber-defense.md]
---

# Gemini Titanium / model ไซเบอร์ฝั่งป้องกันของ Google

Gemini Titanium คือ model ที่ [[google-deepmind|Google DeepMind]] ฝึกเฉพาะงาน cybersecurity เปิดตัววันที่ 2026-12-16 ใช้ได้เฉพาะองค์กรที่ผ่านการคัดกรองใน tier Fairwind Beacon ของ [[fairwind-program|Fairwind Program]] รายละเอียดเต็มอยู่ใน [[gemini-titanium-frontier-cyber-defense]]

## ทำอะไรได้

Google วาง Titanium เป็นเครื่องมือไซเบอร์ครบวงจร เก่งเจ็ดด้าน คือ หาช่องโหว่ พิสูจน์ด้วย exploit, pentest, เขียน patch, reverse engineering, งาน security operations และ AI red teaming สามด้านท้ายเพิ่งฝึกเข้า Gemini เป็นครั้งแรก

ตัวอย่างที่ Google รายงาน:

- ใน Chromium ผ่าน [[codemender|CodeMender]] เจอช่องโหว่ใหม่ 140 จุด และเจอช่องโหว่ที่ยืนยันแล้วมากกว่า model คู่แข่งระดับเดียวกัน 5 เท่า
- ใน Red Agent ของ [[wiz|Wiz]] ไล่จากเบาะแสจนเข้า cloud ได้โดยไม่ต้อง login ใน 15 นาที
- นักวิจัยภายนอก 5 รายได้ลอง 48 ชั่วโมง เจอ zero-day กว่า 100 จุด
- SEC-bench Pro 92.2% pass@1, SRE-Bench 99.2%, ExploitBench PLUS 63.5%

ทุกตัวเลขเป็นผลที่ Google และพาร์ตเนอร์รายงานเอง ส่วนใหญ่เทียบกับ Gemini 4 Neon หรือ model ที่ไม่ระบุชื่อ

## เปิดให้ใช้อย่างไร

ราคา $6 ต่อ 1 ล้าน input token และ $30 ต่อ 1 ล้าน output token ช่วงแรกใช้ได้เฉพาะพาร์ตเนอร์ Beacon ผ่าน API ต่อไปจะใช้ผ่าน CodeMender และ Red Agent ได้ Google บอกว่ากำลังหาทางขยายให้คนนอก Beacon ใช้ทางอ้อมผ่าน agent เหล่านี้

**ผลคือ:** Titanium เป็นตัวอย่างล่าสุดของ model ไซเบอร์ที่ทั้งฝึกเฉพาะทางและคุมผ่านระดับการเข้าถึง แบบเดียวกับ [[gpt-6-cyber|GPT-6 Cyber]] ของ OpenAI ดู [[vetted-access-cyber-models]]

## ความปลอดภัย

Safeguard ด้าน CBRN และ anti-distillation เปิดตลอด ส่วนตัวกันใช้ผิดด้านไซเบอร์ปรับได้สำหรับงานที่ได้รับอนุญาต Google รายงานว่าทน indirect prompt injection ได้ดี (ASR 0.3% บน Gray Swan IPI 2.0 เทียบกับ 2.3% ของ Neon) ประกาศไม่ได้พูดถึงการวัดว่า model ทำตามขอบเขตงานหรือไม่ ต่างจาก GPT-6 Cyber ที่มีผล honeypot

## See also

- [[gemini-titanium-frontier-cyber-defense]]
- [[fairwind-program]]
- [[codemender]]
- [[wiz]]
- [[google-deepmind]]
- [[gpt-6-cyber]]
- [[claude-mythos-preview]]
- [[model-cyber-capability-emergence]]
- [[vetted-access-cyber-models]]
- [[ai-vulnerability-discovery]]
