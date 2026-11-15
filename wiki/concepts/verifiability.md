---
title: Verifiability
type: concept
tags: [ai, reinforcement-learning, machine-learning, logic]
created: 2026-04-30
updated: 2026-11-15
sources: [Andrej Karpathy From Vibe Coding to Agentic Engineering.md, all-code-is-slop-except-mine-lauren-tan.md]
---

# Verifiability / ความสามารถในการตรวจสอบ

**Verifiability** คือคุณสมบัติของงานหรือผลลัพธ์ที่สามารถวัดความถูกต้องได้ด้วยวิธีการที่ชัดเจนและเป็นระบบ (Deterministic) ซึ่งเป็นปัจจัยหลักที่กำหนดว่า AI จะสามารถ "เก่ง" ในด้านนั้นๆ ได้เร็วเพียงใดผ่านกระบวนการ Reinforcement Learning (RL)

## แก่นความคิด
AI ในปัจจุบันถูกพัฒนาด้วย RL ซึ่งต้องอาศัย "Reward Functions" ในการตัดสินว่าคำตอบใดดีหรือไม่ดี หากงานใดมีความสามารถในการตรวจสอบสูง Labs ก็จะสามารถสร้าง Loop การฝึกสอนที่เข้มข้นได้ ทำให้ความสามารถของ AI ในด้านนั้นพุ่งสูงขึ้นเป็นพิเศษ

- **High Verifiability (เก่งเร็ว)**: งานที่มีคำตอบถูก/ผิดชัดเจน เช่น การเขียนโค้ด (Compile ผ่านไหม? Test ผ่านไหม?), คณิตศาสตร์ (คำตอบตรงไหม?), หมากรุก (ชนะไหม?)
- **Low Verifiability (เก่งช้า)**: งานที่ขึ้นอยู่กับรสนิยมหรือบริบทที่ซับซ้อน เช่น การเขียนนิยาย (สนุกไหม?), งานออกแบบ (สวยไหม?), การตัดสินใจเชิงจริยธรรม

## ความเกี่ยวข้องกับ [[jagged-intelligence]]
สาเหตุที่ AI มีความฉลาดแบบฟันปลา (Jagged) เพราะ Labs มักจะ "Pull the lever" (ดึงคันโยก) ในจุดที่ Verifiable ได้ง่ายก่อน ทำให้ AI เก่งงานที่ยากสำหรับมนุษย์ แต่กลับอ่อนแอในงานที่ Verifiable ได้ยากหรือ Labs ไม่ได้ให้ความสำคัญ

## โอกาสสำหรับ Founders
Karpathy แนะนำว่า หากผู้ประกอบการสามารถค้นพบโดเมนที่มี **Verifiability สูง** แต่ Labs ยังไม่ได้เข้าไปจัดการ (ไม่ได้อยู่ใน Data Distribution หลัก) โดเมนนั้นจะเป็นโอกาสทองในการทำ Fine-tuning หรือสร้าง RL Environment เฉพาะทางเพื่อให้ AI เก่งกว่าโมเดลทั่วไปอย่างมหาศาล

## Payoff / ผลคือ
หากเราสามารถทำสิ่งหนึ่งให้เป็นระบบที่ "ตรวจสอบได้" (Verifiable) เราจะสามารถนำพลังของ AI มาใช้แบบ Automation ได้เกือบ 100%

## ยุคทองของ verification ในงานโค้ด

[[lauren-tan|Lauren Tan]] (engineer ทีม [[grok-bot|Grok Bot]]) มองอีกด้านของเรื่องนี้ใน [[all-code-is-slop-except-mine-lauren-tan|All Code Is Slop (Except Mine)]] ว่า agent ไม่ได้แค่เก่งในงานที่ตรวจได้ แต่ยังทำให้งานตรวจถูกลงด้วย เทคนิคที่เคยแพงเกินไป เช่น [[formal-verification]] และ [[property-based-testing]] เริ่มคุ้มกับ product code ทั่วไป เธอบอกว่า token ส่วนใหญ่ของเธอไปที่ verification

**ผลคือ:** ในงานโค้ด verifiability ไม่ได้เป็นคุณสมบัติตายตัวของงาน ทีมเพิ่มได้เองด้วยการลงทุนกับเครื่องตรวจ

## ดูเพิ่ม
- [[formal-verification]]
- [[runtime-verification]]
- [[jagged-intelligence]]
- [[agentic-engineering]]
- [[andrej-karpathy]]
- [[facts-first]] — การเอาหลัก verifiability ไปใช้กับ "ความต้องการ" ของระบบ: เก็บเป็น executable assertion แทน prose spec
- [[behavioral-verifier]] — verifier ที่ดีต้องตรวจพฤติกรรม ไม่ใช่วิธีเขียน
- [[llm-nondeterminism]] — อีกด้านของเหรียญ: ของที่ต้องให้ model ตีความ verify แบบ deterministic ไม่ได้
