---
title: GPT-6 Cyber
type: entity
tags: [ai, models, cybersecurity, ai-safety]
created: 2026-11-06
updated: 2026-12-17
sources: [introducing-gpt-6-cyber-openai.md]
---

# GPT-6 Cyber / โมเดลสำหรับงานตรวจความปลอดภัยที่ได้รับอนุญาต

[[openai|OpenAI]] พัฒนารุ่นนี้จาก GPT-6 Astra แล้วฝึกเพิ่มทั้งการหาช่องโหว่และการทำตามข้อจำกัดของผู้ใช้ ตาม [system card](https://deploymentsafety.openai.com/gpt-6-cyber) การฝึกครอบคลุมการทำให้เกิดข้อผิดพลาดซ้ำ การสร้าง exploit ที่ใช้ได้จริง และการค้นโค้ดหาช่องโหว่

## สิ่งที่ควรรู้ก่อนอ่านคะแนน

แยกสองคำถามออกจากกัน: ทำงานได้เก่งแค่ไหน และทำเฉพาะงานที่ได้รับอนุญาตหรือไม่ คะแนนด้านหนึ่งไม่ได้ตอบอีกด้าน ดูผลทดสอบและเงื่อนไขการเข้าถึง ณ วันเปิดตัวใน [[introducing-gpt-6-cyber-openai]]

กรณีนี้ยังช่วยเติมภาพ [[model-cyber-capability-emergence|ความสามารถด้านไซเบอร์ของ model]] เพราะมีการฝึกเฉพาะทางเพิ่มเติมอย่างชัดเจน ไม่ควรเหมารวมกับกรณีที่ความสามารถเกิดจากการฝึกงานทั่วไปเท่านั้น

## คู่เทียบจาก Google

หนึ่งเดือนต่อมา Google เปิดตัว [[gemini-titanium|Gemini Titanium]] ที่ฝึกเฉพาะทางและคุมผู้ใช้ผ่าน tier คัดกรองเหมือนกัน แต่ประกาศของ Google ไม่มีผลวัดการทำตามขอบเขตงานแบบ honeypot ที่ OpenAI รายงาน ดูการเทียบทั้งสามเจ้าใน [[vetted-access-cyber-models]]

## See also

- [[introducing-gpt-6-cyber-openai]]
- [[openai]]
- [[model-cyber-capability-emergence]]
- [[agent-runtime-untrusted]]
- [[gemini-titanium]]
- [[vetted-access-cyber-models]]
