---
title: Formal Verification
type: concept
tags: [verification, formal-methods, testing, coding-agents]
created: 2026-11-15
updated: 2026-11-15
sources: [all-code-is-slop-except-mine-lauren-tan.md]
---

# Formal Verification / พิสูจน์ความถูกต้องด้วยคณิตศาสตร์

**Formal verification** คือการพิสูจน์ด้วยคณิตศาสตร์ว่าระบบมีคุณสมบัติที่ต้องการ แทนการลองรันทีละเคสแบบ test ทั่วไป มีสองสายใหญ่

- **Model checking** เขียน model ของระบบ แล้วให้เครื่องไล่ทุก state ที่เป็นไปได้ หาว่ามี state ไหนผิดกฎ (invariant) ไหม ตัวอย่างเครื่องมือคือ **TLA+**
- **Theorem proving** เขียนบทพิสูจน์ที่เครื่องตรวจได้ทีละขั้น ตัวอย่างคือ **Lean**

## ทำไมกลับมาน่าสนใจในยุค agent

ส่วนนี้อธิบายว่าทำไมเทคนิคที่มีมานานถึงเริ่มเข้ามาอยู่ในงานทั่วไป

เมื่อก่อน formal verification แพงเกินกว่าทีมส่วนใหญ่จะใช้ เพราะเข้าใจยาก เขียนยาก และดูแลยาก [[lauren-tan|Lauren Tan]] (engineer ทีม [[grok-bot|Grok Bot]]) ชี้ว่า agent ทำให้ต้นทุนเหล่านี้ลดลงมาก

> "we are entering a golden age of software testing and verification because agents let us test everything to a much greater degree than used to be economical."

(เรากำลังเข้ายุคทองของ testing และ verification เพราะ agent ทำให้ test ทุกอย่างได้ลึกกว่าที่เคยคุ้มทุน)

**ผลคือ:** เทคนิคที่เคยอยู่แค่ในงานวิจัยหรือระบบ critical เริ่มคุ้มกับ product code ทั่วไป

## ตัวอย่างจากทีม Grok Bot

ใน talk [[all-code-is-slop-except-mine-lauren-tan|All Code Is Slop (Except Mine)]] Lauren เล่าว่าทีมเพิ่งเริ่มใช้

- **TLA+** ทำ model checking ของ user flow หลัก ๆ เช่น notification ข้ามหลายอุปกรณ์หลาย platform
- **Lean** พิสูจน์ algorithm บางตัว เช่น library virtualization ที่ทีมเขียนเอง ว่าไม่มีอาการจอกระพริบหรือสั่น (flicker, jitter)

เธอบอกว่าเจอ bug มาหลายตัวแล้ว ดูมีหวังมาก แต่ "it's certainly not a silver bullet" (ไม่ใช่ยาวิเศษแน่ ๆ) ทีมถือเป็นอีกชั้นหนึ่งใน environment ของ agent (ดู [[agent-trust-pyramid]])

**ผลคือ:** ใช้ formal method กับจุดที่ test เข้าไม่ถึง เช่น state ที่เกิดจากหลายอุปกรณ์พร้อมกัน ไม่ได้ใช้แทน test ทั้งหมด

## ใช้ตรวจเจตนา ไม่ใช่แค่หา bug

ส่วนนี้คือประโยชน์อีกด้านที่ Lauren เน้น

formal verification ช่วยให้คิดชัดขึ้นว่า product ควรทำงานยังไง และ agent เข้าใจเจตนาเราจริงไหม Lauren ทำ skill `/statechart` ใน plugin [[pstack]] README อธิบายว่า skill นี้ตรวจ TLA+ model แล้ววาดสิ่งที่ผู้ใช้เห็นเป็น statechart แบบ Mermaid ทำเครื่องหมาย state ที่ผิดกฎ และบอกทางที่สั้นที่สุดไปถึงแต่ละ state เธอว่า review แบบนี้ง่ายกว่ามากเมื่อดูคู่กับ video และ screenshot

pstack ยังมี `/create-formal-verification-skill` ที่พิสูจน์ property ทีละข้อด้วยเครื่องมือที่เหมาะ แล้วสร้าง skill ประจำโปรเจกต์ไว้ตรวจซ้ำทุกครั้งที่โค้ดเปลี่ยน

**ผลคือ:** คนไม่ต้องอ่าน spec ยาว ๆ แค่ดูแผนภาพ state ก็รู้ว่า agent เข้าใจ flow ตรงกับที่เราคิดไหม

## ข้อจำกัด

- **พิสูจน์ model ไม่ได้พิสูจน์โค้ด** TLA+ ตรวจ model ที่เขียนแยกจาก implementation ถ้า model กับโค้ดไม่ตรงกัน ผลพิสูจน์ก็ไม่ได้ครอบโค้ดจริง pstack จึงต้องมี `/maintain-formal-verification-skill` ไว้ไล่ตามโค้ดที่เปลี่ยน
- **property ผิด พิสูจน์ผ่านก็ไม่มีความหมาย** ถ้า agent เขียนทั้ง property และโค้ด คนยังต้องตรวจว่า property ตรงกับสิ่งที่ต้องการ ตรงนี้คือเหตุผลที่ statechart มีประโยชน์
- talk ไม่ได้บอกว่าใครเขียน model ใช้เวลาเท่าไร และเจอ bug แบบไหน

## โยงกับหน้าอื่น

- [[property-based-testing]] อยู่กึ่งกลางระหว่าง test ทั่วไปกับ formal verification ใช้ property เหมือนกัน แต่สุ่ม input แทนการพิสูจน์ทุกกรณี
- [[facts-first]] เก็บความจริงของระบบเป็น assertion ที่เครื่องตรวจได้ formal property คือ fact ที่แข็งที่สุด
- [[verifiability]] งานที่ตรวจได้ชัดคืองานที่ AI ทำได้ดีเร็ว formal method ทำให้ส่วนที่เคยตรวจยากกลายเป็นตรวจได้
- [[proof-as-raw-data]] มุมของ [[3blue1brown|3Blue1Brown]] เรื่องบทพิสูจน์จากเครื่อง ในฝั่งคณิตศาสตร์

## See also

- [[all-code-is-slop-except-mine-lauren-tan]]
- [[runtime-verification]]
- [[property-based-testing]]
- [[agent-trust-pyramid]]
- [[facts-first]]
- [[verifiability]]
- [[pstack]]
