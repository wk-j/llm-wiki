---
title: Fairwind Program
type: entity
tags: [cybersecurity, ai-safety, google, initiative]
created: 2026-12-17
updated: 2026-12-17
sources: [gemini-titanium-frontier-cyber-defense.md]
---

# Fairwind Program / โครงการให้ฝ่ายป้องกันที่ไว้ใจได้ใช้ model ไซเบอร์ของ Google

Fairwind Program คือโครงการของ [[google-deepmind|Google DeepMind]] ที่ให้ฝ่ายป้องกันไซเบอร์ที่ผ่านการคัดกรองได้ใช้ Gemini ที่ตั้งค่ามาสำหรับงาน security เว็บของโครงการอยู่ที่ [deepmind.google/fairwind-program](https://deepmind.google/fairwind-program/)

## สอง tier

ตอนเปิดตัว [[gemini-titanium|Gemini Titanium]] (2026-12-16) Google แบ่งโครงการเป็นสองระดับ ยิ่งความสามารถแรง การคัดกรองก็ยิ่งเข้ม

| Tier | ใครใช้ได้ | ได้อะไร |
| --- | --- | --- |
| Fairwind หลัก (core) | องค์กรที่ผ่านการคัดกรอง ทีม AppSec และ SOC และ vendor ด้านความปลอดภัยฝั่งป้องกัน | Gemini พร้อม safeguard สำหรับงานป้องกันทั่วไป เช่น หาและคัดแยกช่องโหว่ ตรวจจับภัย ตรวจโค้ด เขียน patch และ pentest / red team ขั้นพื้นฐาน |
| Fairwind Beacon (ใหม่) | ผู้ให้บริการโครงสร้างพื้นฐานสำคัญ รัฐบาลพันธมิตร และผู้ให้บริการ red team / วิจัยความปลอดภัยที่ได้รับอนุญาต ต้องผ่านการตรวจเพิ่ม | model frontier อย่าง Titanium พร้อม governance เข้มกว่า และ safeguard ด้านไซเบอร์ที่ปรับได้สำหรับงานทดสอบที่ได้รับอนุญาต |

พาร์ตเนอร์ Beacon รุ่นแรกมี Armadin, Chainguard, CrowdStrike, Fortinet, Menlo Security, Palo Alto Networks, SentinelOne, Snowflake และ Zscaler องค์กรที่สนใจสมัครผ่านทีมดูแลบัญชี [[google-cloud|Google Cloud]]

**ผลคือ:** Fairwind คือกลไกคุม dual-use model ของ Google เทียบได้กับ [[project-glasswing|Project Glasswing]] ของ Anthropic และโปรแกรม Daybreak ของ OpenAI ดู [[vetted-access-cyber-models]]

## See also

- [[gemini-titanium]]
- [[gemini-titanium-frontier-cyber-defense]]
- [[google-deepmind]]
- [[google-cloud]]
- [[vetted-access-cyber-models]]
- [[project-glasswing]]
