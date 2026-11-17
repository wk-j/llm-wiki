---
title: Matt Pocock Technology Assessment Prompt
type: source
tags: [ai, agents, software-engineering, prototyping, evaluation]
date_ingested: 2026-11-17
created: 2026-11-17
updated: 2026-11-17
sources: []
---

# Matt Pocock Technology Assessment Prompt / ให้ agent ประเมินเทคโนโลยีกับงานจริง

[[matt-pocock|Matt Pocock]] ผู้สอน TypeScript และทำ workflow สำหรับ coding agent แชร์ “Prompt of the day” บน X ให้ agent ประเมินเทคโนโลยีจากปัญหาในแอปจริง ตัวอย่างในภาพคือ **XState v6 beta** แต่เขาบอกให้เปลี่ยนเป็นเทคโนโลยีอื่นที่สนใจได้

แก่นไม่ใช่ให้ agent ชม library หรือทำ demo ที่ง่ายที่สุด แต่ให้หาปัญหายากที่มันอาจช่วยได้ สร้าง proof of concept (PoC: งานทดลองเพื่อพิสูจน์แนวทาง) ตรวจผล แล้วค่อยแนะนำว่าควรใช้หรือไม่

## ขั้นตอนที่ Matt เสนอ

1. ศึกษาว่าเทคโนโลยีทำอะไร และแก้ปัญหาอะไร
2. หาปัญหาที่ยุ่งยากที่สุดในแอปของเรา ซึ่งเทคโนโลยีนี้อาจช่วยได้
3. สร้าง PoC ใน draft pull request (PR ที่ยังไม่พร้อม merge)
4. ตรวจสอบผลให้ครบ
5. ประเมินตามเกณฑ์หกด้านด้านล่าง
6. ให้คำแนะนำภาพรวม

> “Find the gnarliest problem in our application that it might assist with”

คำว่า “might” สำคัญ: เลือกโจทย์ที่น่าจะเหมาะมาทดลอง ไม่ได้สรุปไว้ก่อนว่า library นี้แก้ได้แน่ ผลคือ draft PR เป็นที่เก็บหลักฐานก่อนตัดสินใจ ไม่ใช่คำยืนยันว่าควรนำเข้า production

## เกณฑ์ให้คะแนนหกด้าน

- **ความซับซ้อนและข้อยกเว้นของ API** — Matt มองว่ายิ่งมีรายละเอียดให้เลือกมากยิ่งแย่ เพราะ agent ทำงานได้ดีกว่าเมื่อมีทางเลือกน้อย
- **Type safety** — ระบบ type ช่วยกันการใช้งานผิดได้แค่ไหน
- **ความง่ายในการทดสอบ** — เขียน test และตรวจพฤติกรรมได้ง่ายเพียงใด
- **Cyclomatic complexity** — เพิ่มความซับซ้อนจากทางแยกของ control flow มากแค่ไหน
- **คุณภาพเอกสาร** — docs ที่มีให้ใช้ดีเพียงใด
- **ผลต่อ deployment** — ต้องเปลี่ยนวิธีนำระบบขึ้นใช้งานอะไรบ้าง

> “How much nuance there is in the API (more is worse, agents perform better with fewer choices)”

นี่เป็นเกณฑ์และความเห็นของ Matt ไม่ใช่ผลทดลองในภาพ ภาพไม่ได้กำหนดสเกลคะแนน น้ำหนัก หรือรายงานผลประเมิน XState จริง

## เชื่อมกับวิกิ

- [[evidence-based-technology-assessment]] — กลั่นขั้นตอนนี้เป็นกรอบประเมินที่นำไปใช้กับเทคโนโลยีอื่นได้
- [[agent-experience]] — จำนวนทางเลือกและความชัดของ API มีผลต่อการทำงานของ agent ไม่ใช่แค่ประสบการณ์ของคน
- [[throwaway-prototyping]] — ใช้ prototype เพื่อเรียนรู้ก่อนตัดสินใจ แต่ PoC ในโพสต์นี้อยู่ใน draft PR และไม่ได้ระบุว่าต้องทิ้งเสมอ

## ที่มาและข้อจำกัด

- อ่านจากภาพที่ผู้ใช้แนบชื่อ `pasted-2026-11-17-194655.png` แสดงชื่อ Matt Pocock และบัญชี `@mattpocockuk`
- ไม่มี permalink หรือวันเผยแพร่แบบเต็มในภาพ คำว่า `3h` เป็นเวลาสัมพัทธ์ จึงไม่ใช้ชื่อไฟล์เป็นวันเผยแพร่; `date_ingested` คือวันที่บันทึกเข้าวิกิ
- ภาพเป็นคำสั่งตัวอย่าง ไม่ใช่รายงานวิจัยหรือผล PoC ไม่ได้ตรวจสถานะการเปิดตัวหรือ API ของ XState v6 beta และไม่ได้สร้าง PR ตามคำสั่งในภาพ
- ไม่สร้าง entity ของ XState จากภาพนี้ เพราะมีเพียงชื่อรุ่นในตัวอย่าง ไม่มีรายละเอียดผลิตภัณฑ์ให้สรุปอย่างมีหลักฐาน

## ดูเพิ่ม

- [[matt-pocock]]
- [[evidence-based-technology-assessment]]
- [[agent-experience]]
- [[throwaway-prototyping]]
