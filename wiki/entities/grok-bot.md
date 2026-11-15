---
title: Grok Bot
type: entity
tags: [product, ai-agents, coding-agents, electron]
created: 2026-11-15
updated: 2026-11-15
sources: [all-code-is-slop-except-mine-lauren-tan.md]
---

# Grok Bot

**Grok Bot** คือแอป agent ที่ SpaceXAI ทำร่วมกับ [[cursor|Cursor]] [The Next Web](https://thenextweb.com/news/spacexai-grok-bot-ai-agents-cursor) รายงานว่าเปิด beta วันที่ 2026-08-11 ตัว agent เข้าแอปและเว็บไซต์ผ่านหน้าจอแทน API จำ context ข้ามงานได้ ทำงานประสานกันเอง และส่งงานกลับให้คนเมื่อต้องตัดสินใจ รองรับ macOS, Windows, Linux และ iOS ส่วน Android ตามมาทีหลัง ช่วงแรกเปิดให้เฉพาะสมาชิก SuperGrok Heavy, Cursor Ultra และ Cursor Teams Premium

ข่าวเดียวกันบอกว่า SpaceX ตกลงซื้อ Anysphere บริษัทแม่ของ Cursor ในเดือนมิถุนายน 2026 และ SpaceXAI กับ Cursor กำลังรวมเป็นบริษัทเดียว ชื่อ talk ใน wiki เขียนชื่อบริษัทว่า "SpaceXSI" (ดูข้อสังเกตใน source)

## ใน wiki นี้

Grok Bot เป็นเคสหลักของ talk [[all-code-is-slop-except-mine-lauren-tan|All Code Is Slop (Except Mine)]] ของ [[lauren-tan|Lauren Tan]] ตัวเลขด้านล่างเป็นคำบอกเล่าบนเวที

- **client เป็นแอป [[electron|Electron]]** สร้างบน Dune framework ภายในที่ Lauren เทียบว่าเหมือน Next.js สำหรับแอป Electron Dune ฝัง constraint และ lint rule เช่น แบน `useEffect` ใน product code และห้าม import ข้ามระหว่าง electron main กับ electron renderer (ดู [[organic-architecture]])
- **แบน comment 99%** แล้วใช้ lint rule ที่บอกให้แก้ root cause แทน
- **ตัวเลขการส่งงาน** ทีมส่ง 11,000 PR ในเดือนก่อน talk, ออก stable ราววันละครั้ง, เดือนตุลาคมมีคนส่ง PR อย่างน้อย 1 ตัวราว 227 คน, revert ราว 0.5%
- **performance** Lauren บอกว่าเปิดแอป พิมพ์ เปิด chat และสลับ chat เร็วขึ้นกว่าตอนเปิดตัว
- **ใช้เป็น outer loop** มี connector, routine ที่สั่ง Cursor cloud agent ได้ และ project ที่คุม agent เป็นร้อยเป็นพัน ทุกครั้งที่ตัด release Grok Bot จะเปิด Cursor project ให้ fuzz ทั้ง build เจอ bug ก็เปิด PR แก้แล้ว auto-merge (ดู [[runtime-verification]])

## See also

- [[all-code-is-slop-except-mine-lauren-tan]]
- [[lauren-tan]]
- [[cursor]]
- [[electron]]
- [[cloud-agents]]
