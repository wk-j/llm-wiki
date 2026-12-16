---
title: Wiz
type: entity
tags: [cybersecurity, organizations, cloud, ai-agents]
created: 2026-12-17
updated: 2026-12-17
sources: [gemini-titanium-frontier-cyber-defense.md]
---

# Wiz

Wiz คือบริษัท cloud security ใน wiki นี้โผล่ครั้งแรกผ่าน Red Agent ตัว pentest อัตโนมัติที่ใช้ AI ([wiz.io/solutions/red-agent](https://www.wiz.io/solutions/red-agent)) ข้อมูลภายนอก (ไม่ได้อยู่ในประกาศที่ ingest): Google ประกาศซื้อ Wiz ในปี 2025

## Red Agent กับ Gemini Titanium

ใน [[gemini-titanium-frontier-cyber-defense|ประกาศ Gemini Titanium]] Wiz ลอง [[gemini-titanium|Titanium]] ใน Red Agent บนสภาพแวดล้อมที่ได้รับอนุญาต Titanium เจอ route ที่ซ่อนในไฟล์ JavaScript แล้วต่อเข้ากับการ bypass allowlist ของ proxy ภายใน จนเข้า cloud ได้โดยไม่ต้อง login ใช้เวลา 15 นาทีในรอบเดียว ขณะที่ agent รุ่นก่อนใช้รวม 370+ ชั่วโมงแล้วไม่เจอข้อร้ายแรงเลย (ตัวเลขที่ Google และ Wiz รายงาน)

หลังจากนั้น Wiz จะใช้ Titanium ใน Red Agent รุ่นขยาย รวม swarm (agent หลายตัวช่วยกัน) สำหรับ pentest เว็บ และในโครงการ Scan for Good ที่ช่วยตรวจโครงสร้างพื้นฐานสำคัญให้ฟรี

**ผลคือ:** Red Agent เป็นอีกช่องทางที่ Google ใช้ปล่อย Titanium ผ่าน agent ที่คุมได้ แทนการเปิด API ตรง ดู [[vetted-access-cyber-models]] และมาตรฐานคุมแพลตฟอร์ม pentest อัตโนมัติใน [[owasp-apts]]

## See also

- [[gemini-titanium]]
- [[gemini-titanium-frontier-cyber-defense]]
- [[google]]
- [[owasp-apts]]
- [[vetted-access-cyber-models]]
