---
title: Runtime Verification
type: concept
tags: [verification, coding-agents, testing, code-review]
created: 2026-11-15
updated: 2026-11-15
sources: [all-code-is-slop-except-mine-lauren-tan.md]
---

# Runtime Verification / ให้ agent รันโค้ดแล้วพิสูจน์งานตัวเอง

ในความหมายที่ [[lauren-tan|Lauren Tan]] (engineer ทีม [[grok-bot|Grok Bot]]) ใช้ runtime verification คือการให้ coding agent รันโค้ดที่ตัวเองเขียนได้จริง และใช้เครื่องมือ debug แบบที่คนใช้ เช่น Chrome DevTools Protocol แล้วส่งหลักฐานกลับมาให้คนดู เธอเรียกว่า "a fancy way of saying giving your agent a way to run the code for itself" (ชื่อหรูของการให้ agent รันโค้ดเองได้)

ในวงการ formal methods คำนี้มีความหมายแคบกว่า คือการตรวจ trace ระหว่างโปรแกรมรันเทียบกับ spec หน้านี้ใช้ความหมายแบบ Lauren

ที่มาคือ talk [[all-code-is-slop-except-mine-lauren-tan|All Code Is Slop (Except Mine)]] (AI Engineer, 2026-11-14)

## ส่วนประกอบ

ส่วนนี้คือของที่ทีม Grok Bot ใส่ไว้ใน skill ด้าน runtime verification

- **Feature map** แผนผังฟีเจอร์ทั้งหมดของแอปจากมุมผู้ใช้ คล้าย site map พอคนสั่งว่า "ไอ้ตัวที่อยู่ sidebar ซ้าย" agent ไม่ต้องเดา เพราะมีคำเรียกที่ใช้ร่วมกัน
- **CLI กับ driver ที่เขียนเอง** ใส่ไว้ใน skill ให้ agent เรียกตัวเดิมซ้ำได้ทุกครั้ง ไม่ต้องเขียน script ใหม่ทุกรอบ ประหยัด token และเขียน test ให้ตัว CLI ได้
- **verification artifact** video, screenshot และ diagram ที่ agent แนบกลับมา Lauren บอกว่า code review ของทีม "has now really shrunk into looking at verification artifacts" (หดเหลือแค่ดู verification artifact)

ใน plugin [[pstack]] ของ Lauren มี skill `/create-verification-skill` ที่สร้าง verify skill ประจำโปรเจกต์พร้อม feature map และ `/maintain-verification-skill` ไว้แก้ feature map ที่ไม่ตรงกับแอปแล้ว

**ผลคือ:** agent พิสูจน์งานตัวเองด้วยการใช้แอปจริง คนตรวจผลจากหลักฐานแทนการไล่อ่าน diff

## ขยายเป็น outer loop

พอ runtime verification แข็งแล้ว ก็เอาไปรันโดยไม่ต้องมีคนสั่งได้ ทุกครั้งที่ทีมตัด release ใหม่ Grok Bot จะเปิด Cursor project ให้ fuzz ทั้ง build โดยรันแอปแล้วใช้แบบผู้ใช้จริง เจอ bug ก็เปิด PR แก้ทีละตัวแล้ว auto-merge (ดู [[inner-loop-outer-loop]])

แหล่งอื่นใน wiki ใช้แนวเดียวกัน [[zack-proser|Zack Proser]] วาง gate ชั้นที่สองเป็นการให้ agent คลิก browser flow จริง (ดู [[harness-guides-sensors]]) ส่วน Cursor ใน [[what-weve-learned-building-cloud-agents]] บอกว่า environment ที่ครบคือปัจจัยใหญ่สุดของคุณภาพงาน agent เพราะ agent ต้องรันและทดสอบของจริงได้ (ดู [[agent-development-environment]])

**ผลคือ:** runtime verification เป็นทั้งด่านตรวจของ PR และเครื่องหา bug ที่รันเองได้

## ข้อจำกัด

- artifact บอกแค่ว่า flow ที่ agent เลือกทดสอบผ่าน ไม่ได้บอกว่าครอบทุก flow ที่ควรทดสอบ
- feature map ต้องมีคนดูแลให้ตรงกับแอป ถ้าแอปเปลี่ยนแต่ map ไม่เปลี่ยน agent จะเรียกฟีเจอร์ผิดตัว
- talk ไม่ได้บอกว่าคนดู artifact ละเอียดแค่ไหน และ PR ที่ auto-merge มีคนสุ่มตรวจไหม

## See also

- [[all-code-is-slop-except-mine-lauren-tan]]
- [[formal-verification]]
- [[agent-trust-pyramid]]
- [[agentic-code-review]]
- [[behavioral-verifier]]
- [[agent-development-environment]]
- [[pstack]]
