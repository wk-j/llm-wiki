---
title: CodeMender
type: entity
tags: [cybersecurity, ai-agents, google, tools]
created: 2026-12-17
updated: 2026-12-17
sources: [gemini-titanium-frontier-cyber-defense.md]
---

# CodeMender / agent หาและแก้ช่องโหว่อัตโนมัติของ Google

CodeMender คือ agent ของ Google ที่หาช่องโหว่ในโค้ดแล้วเขียน patch ให้อัตโนมัติ ตอนนี้อยู่ในหมวด security ของ [[google-cloud|Google Cloud]] ([cloud.google.com/security/codemender](https://cloud.google.com/security/codemender))

## บทบาทในประกาศ Gemini Titanium

ใน [[gemini-titanium-frontier-cyber-defense|ประกาศ Gemini Titanium]] ทีม security ของ Chrome ใช้ CodeMender ทดสอบ [[gemini-titanium|Titanium]] กับ codebase C++ ของ Chromium Google รายงานว่าเจอช่องโหว่ใหม่ 140 จุด และ patch ของ Titanium ดีกว่า model ชั้นนำอื่นในกว่า 97% ของกรณี

Google วางให้ Titanium เป็นตัวคิดหลักของ CodeMender สำหรับพาร์ตเนอร์ Fairwind Beacon ต่อเข้ากับเครื่องมือของ developer และ CI/CD (pipeline build/deploy อัตโนมัติ) Google เคลมว่าแก้ได้ครบกว่าใช้ model เดี่ยว ๆ Titanium จะมาใน CodeMender "in the coming weeks" และ CodeMender เป็นหนึ่งในช่องทางที่ Google คิดจะใช้ขยาย Titanium ให้คนนอก Beacon

**ผลคือ:** CodeMender เป็นตัวอย่างว่าคุมการเข้าถึง model ผ่าน agent ได้ ผู้ใช้ได้ผลลัพธ์ (patch) โดยไม่ต้องเรียก model ไซเบอร์ตรง ๆ ดู [[ai-vulnerability-discovery]]

## See also

- [[gemini-titanium]]
- [[gemini-titanium-frontier-cyber-defense]]
- [[fairwind-program]]
- [[google-cloud]]
- [[ai-vulnerability-discovery]]
