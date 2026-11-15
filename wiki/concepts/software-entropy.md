---
title: Software Entropy
type: concept
tags: [entropy, debt, complexity, pragprog]
created: 2026-05-09
updated: 2026-11-15
sources: [matt-pocock-software-fundamentals.md, all-code-is-slop-except-mine-lauren-tan.md]
---

# Software Entropy / เอนโทรปีของซอฟต์แวร์

**Software Entropy** คือแนวคิดจากหนังสือ *The Pragmatic Programmer* ที่อธิบายถึงสภาวะที่ซอฟต์แวร์ค่อยๆ เสื่อมสภาพ ผุพัง และยากต่อการจัดการเมื่อเวลาผ่านไป หากไม่มีการควบคุมดูแลที่ดี

## แก่นความคิด
ในทางฟิสิกส์ Entropy คือการที่ระบบมุ่งไปสู่ความโกลาหล (Disorder) ในซอฟต์แวร์ก็เช่นกัน:
- ทุกครั้งที่มีการแก้ไขโค้ดโดยไม่คำนึงถึง "การออกแบบภาพรวม" (Design of the whole system) โครงสร้างซอฟต์แวร์จะแย่ลงเรื่อยๆ
- **"Broken Window Theory"**: ถ้ามีโค้ดแย่ๆ จุดหนึ่งถูกปล่อยทิ้งไว้ คนอื่น (หรือ AI) ก็จะเริ่มเขียนโค้ดแย่ๆ ตามจุดนั้น จนทั้งระบบพัง

## ความเสี่ยงในยุค AI
[[matt-pocock]] เตือนว่า AI สามารถเร่งสปีดของ Software Entropy ได้มหาศาล:
- **Specs-to-code trap**: การเขียนแค่ spec แล้วให้ AI ปั่นโค้ดออกมาโดยไม่เข้าไปตรวจทาน จะทำให้โค้ดกลายเป็นขยะ (Garbage) เร็วมาก
- **Outrunning your headlights**: การให้ AI เขียนโค้ดปริมาณมากเกินไปโดยไม่มี feedback loop (test/types) มาคอยคุม จะทำให้ entropy พุ่งสูงจนคุมไม่อยู่

### agent ลอก pattern ที่เห็นใน repo (Lauren Tan, 2026-11)
[[lauren-tan|Lauren Tan]] (engineer ทีม [[grok-bot|Grok Bot]]) อธิบายว่าทำไม broken window ถึงลามเร็วขึ้นในยุค agent ใน [[all-code-is-slop-except-mine-lauren-tan|All Code Is Slop (Except Mine)]] codebase คือ input ก้อนใหญ่สุดของ agent agent ตัวถัดไปจึงมักลอก workaround, anti-pattern, deprecated code และ tech debt ต่อ เพราะของพวกนี้ดูเหมือนวิธีที่ repo ใช้กันอยู่ เธอเทียบกับวัชพืชที่ลามทั้งสวนก่อนเราจะทันเห็น ตัวอย่างจริงคือ timer ที่ agent ใช้ปะปัญหาใน Cursor แล้วลามไปทั้งแอปจนแอปหน่วง

วิธีแก้ของเธอคือ [[organic-architecture]] กัน anti-pattern ใหม่ด้วย lint rule ก่อน แล้วค่อยล้างของเก่าออก agent จะได้ไม่เอาไปเป็นตัวอย่างอีก

## วิธีแก้
1. **Invest in Design Daily**: หมั่นดูแลโครงสร้างระบบทุกวัน ไม่ใช่แค่สั่ง AI ทำงานให้เสร็จไปทีละอย่าง
2. **Refactoring**: กล้าที่จะปรับปรุงโค้ดให้ดีขึ้นเสมอเมื่อเห็นจุดที่เริ่มผุพัง
3. **Deep Modules**: ใช้การวางโครงสร้างที่แข็งแรงเพื่อกักเก็บความซับซ้อนไว้ในที่ที่คุมได้

## ดูเพิ่ม
- [[cognitive-debt]]
- [[vibe-coding]]
- [[deep-modules]]
- [[matt-pocock]]
- [[organic-architecture]]
- [[all-code-is-slop-except-mine-lauren-tan]]
