---
title: "All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI"
type: source
tags: [coding-agents, software-quality, verification, harness, software-architecture]
url: https://www.youtube.com/watch?v=O_zcc6Xl12g
author: Lauren Tan (poteto)
channel: AI Engineer
published: 2026-11-14
date_ingested: 2026-11-15
created: 2026-11-15
updated: 2026-11-15
sources: ["https://www.youtube.com/watch?v=O_zcc6Xl12g"]
---

# All Code Is Slop (Except Mine) / โค้ดใครก็ slop ยกเว้นของฉัน

[[lauren-tan|Lauren Tan]] (ในเน็ตใช้ชื่อ poteto เป็น engineer ในทีม [[grok-bot|Grok Bot]] และอยู่ในทีม React core) ขึ้นเวที AI Engineer มาเล่าว่าทีมเธอส่ง PR ได้เป็นหมื่นตัวต่อเดือนโดยคุณภาพไม่ตกได้ยังไง คลิปยาว 17:31 นาที ช่อง AI Engineer ลง YouTube วันที่ 2026-11-14

เธอเปิดด้วยการถามคนดูว่าใครเคยเปิดโค้ดคนอื่นแล้วคิดในใจว่า "slop ทั้งนั้น" แล้วบอกว่าตัวเองก็เคย ก่อนตั้งเป้าของ talk ว่า

> "today I'm going to convince you that you can turn that slop into gold."

(วันนี้จะทำให้เชื่อว่า slop เปลี่ยนเป็นทองได้)

ธีสิสของเธออยู่ในประโยคนี้

> "the meta of being a software engineer is figuring out how to maintain or even improve the quality of your code while massively increasing your productivity."

(meta ในความหมายแบบเกม คือวิธีเล่นที่ได้ผลที่สุดตอนนี้ สำหรับ software engineer มันคือการรักษาคุณภาพโค้ดไว้ หรือทำให้ดีขึ้นด้วยซ้ำ ขณะที่ productivity พุ่งขึ้นหลายเท่า)

## สรุปสั้น

- **ทั้งหมดคือเรื่อง trust** ไม่ได้ให้เชื่อ agent แบบหลับหูหลับตา แต่ให้ลงทุนกับ environment ของ agent จนเชื่อได้ว่ามันจะทำถูก Lauren ใช้เวลา 6 เดือนกว่าจะถึงจุดที่ส่ง PR หลักพันได้ และหลายตัวออกไปตอนเธอนอนหลับ
- **ลงแรงตาม [[agent-trust-pyramid|พีระมิดกลับหัว]]** ชั้นกว้างสุดคือตัวโค้ด (API, architecture) ถัดมาคือ lint, type, test แล้วจึงเป็น verification ทั้งแบบ runtime และ formal ส่วน prose อย่าง rules, skills, `AGENTS.md` อยู่ปลายแหลม ใส่แค่นิดเดียว
- **codebase คือ input ก้อนใหญ่สุดของ agent** agent ตัวถัดไปจะลอก workaround หรือ tech debt ที่ค้างอยู่ต่อ เพราะของพวกนี้ดูเหมือน pattern ประจำ repo เธอเรียกแนวทางนี้ว่า [[organic-architecture|organic architecture]] และเทียบงานวิศวกรกับงานทำสวน
- **แก้ agent ทุกครั้ง ให้จบที่ deterministic check** หรือออกแบบ API ใหม่จนปัญหานั้นเกิดไม่ได้อีก อย่าเพิ่มบรรทัดใน rules ตรงกับ [[harness-ratchet]]
- **แบน comment เกือบหมด** เพราะ agent ใช้ comment เป็นที่เขียนข้ออ้างว่าทำไมไม่แก้ที่ต้นเหตุ และ comment บังคับใช้ไม่ได้ ทีมใช้ lint rule ที่มี error message บอกให้แก้ root cause แทน
- **review เหลือแค่ดู verification artifact** เช่น video, screenshot, diagram, statechart และผล formal verification ดู [[runtime-verification]] กับ [[formal-verification]]
- **token ส่วนใหญ่ไปกับ verification** Lauren มองว่านี่คือยุคทองของ testing เพราะ agent ทำให้เทคนิคที่เคยแพงเกินไปกลายเป็นของคุ้ม
- **ผลที่อ้าง:** ทีมส่ง 11,000 PR ในหนึ่งเดือน revert ราว 0.5% ออก stable วันละครั้ง และแอปเร็วขึ้นกว่าตอนเปิดตัว
- **ทำฐานให้แน่นก่อนสร้าง software factory** ถ้า inner loop ยังผลิต slop การ automate loop นั้นก็แค่ได้ slop มากขึ้น แล้วต้องเผา token เพิ่มไปเรื่อย ๆ

## เปลี่ยน slop เป็นทอง (0:00)

ช่วงนี้ตั้งโจทย์ว่า พอมี agent แล้ว ปริมาณงานไม่ใช่ของหายากอีกต่อไป

Lauren เล่าว่าเดือนก่อน talk เธอส่ง PR ขึ้น production คนเดียว 3,000 ตัว ก่อนยุค agent ไม่ค่อยมีใครสนใจ volume ยกเว้นคนที่เก่งผิดปกติ บริษัทเก่าของเธอเรียกคนกลุ่มนี้ว่า "coding machines" เธอยกตัวอย่าง Bret Taylor ที่เล่ากันว่า rewrite Google Maps ทั้งหมดในวันหยุดสุดสัปดาห์เดียว ตอนนี้มี agent แล้ว ใครก็เป็น coding machine ได้

บางคนเรียกระบบที่พาไปถึงจุดนั้นว่า software factory แต่ Lauren ขอเรียกให้ง่ายกว่านั้น ว่าทั้งหมดคือเรื่อง trust

> "Not blind trust but investing in your agents environment so you can trust that your agents are going to do the right thing."

(ไม่ใช่เชื่อแบบหลับหูหลับตา แต่ลงทุนกับ environment ของ agent จนเชื่อได้ว่ามันจะทำสิ่งที่ถูก)

เธอใช้เวลา 6 เดือนกว่าจะส่ง PR หลักพันได้ และเชื่อว่าคนอื่นจะใช้เวลาน้อยกว่านี้

**ผลคือ:** คำถามของ talk ไม่ใช่ "จะให้ agent เขียนเยอะขึ้นยังไง" แต่เป็น "จะเชื่องานที่ agent เขียนได้ยังไง"

## พีระมิดความเชื่อใจกับคุณภาพ codebase (2:03)

ส่วนนี้คือกรอบหลักของ talk ว่าควรลงแรงกับ environment ของ agent ตรงไหนก่อน

Lauren วาดพีระมิดกลับหัว ชั้นบนกว้างสุดคือที่ที่ควรลงแรงมากสุด (รายละเอียดที่ [[agent-trust-pyramid]])

1. **ตัวโค้ด** API ที่ออกแบบดี, architecture, refactoring
2. **lint rule, type system, compiler และ test หลายแบบ** สองชั้นแรก deterministic ใช้คู่กันเพื่อจำกัดว่า agent ทำอะไรได้ และบังคับให้มันทำถูกเป็นปกติ
3. **verification ทั้ง runtime และ formal** ใช้หา bug ตรวจ property และ invariant ที่ต้องจริงเสมอ และดูว่า agent เข้าใจเป้าหมายกับเจตนาของเราจริงไหม
4. **ปลายแหลมคือ prose นิดเดียว** rules, skills, `AGENTS.md` เก็บไว้ใช้กับเรื่องที่ต้องใช้วิจารณญาณ

หลักที่ตามมาคือ ตอนจะแก้ agent ให้ถามก่อนว่าทำเป็น deterministic check ได้ไหม อย่าเพิ่งไปเติมบรรทัดใน rules หรือ `AGENTS.md`

> "it's far more reproducible when it's in code and it lets you trust it more."

(พอเขียนเป็นโค้ด ผลจะออกมาเหมือนเดิมทุกครั้ง และเชื่อได้มากกว่า)

### codebase เหมือนสวน

Lauren เทียบ codebase กับสวน ปี 2024 เธอเข้างานมา review PR ที่เพื่อนร่วมทีมเขียน 3 ตัว ตอนนี้ตัวเลขนั้นใกล้ 300 วิศวกรหนึ่งคนกลายเป็นทีมของ agent เป็นร้อยเป็นพัน โค้ดเข้ามาเร็วจนเหมือนไหลไม่หยุด เหมือนของมีชีวิต

ในภาพนี้ constraint กับ guardrail ที่เราวางไว้คือฐานคอนกรีต โค้ดใหม่ที่ agent เขียนจะงอกล้อมรอบฐานนั้น งานวิศวกรเลยเริ่มคล้ายงานทำสวน

ปัญหาคือโค้ดเป็น input ก้อนใหญ่สุดของ agent พวก workaround, anti-pattern, deprecated code และ tech debt มีโอกาสที่ agent ตัวถัดไปจะลอกต่อ เพราะของพวกนี้ดูเหมือน pattern ที่ repo ใช้กันอยู่ เหมือนวัชพืชที่ลามไปทั้งสวนก่อนเราจะทันเห็น

**ผลคือ:** ต้องรักษา codebase ให้สะอาดที่สุดเท่าที่ทำได้ agent จะได้ลอกแต่ของดี (ดู [[organic-architecture]] และ [[software-entropy]])

## Dune: สถาปัตยกรรมที่บังคับได้ (5:00)

ส่วนนี้คือตัวอย่างจริงของ organic architecture

**Dune** คือ client framework ที่ทีมสร้างให้ Grok Bot Lauren บอกว่าในทางเทคนิคไม่มีอะไรน่าตื่นเต้น ให้นึกภาพเป็น Next.js สำหรับแอป [[electron|Electron]] ที่น่าสนใจคือ constraint กับ lint rule ที่ฝังบทเรียนจากการทำ desktop app ไว้ข้างใน

**บทเรียนแรก: อะไรที่ต้องใช้อย่างละเอียดอ่อนถึงจะออกมาดี มักจบที่ slop** ตัวอย่างคลาสสิกคือ `useEffect` ของ React มีที่ใช้ของมัน แต่คนใช้ผิดบ่อยจนมีมุกว่าต้องจบ PhD ถึงจะใช้เป็น agent เองก็ใช้มันไม่เก่ง ทีมเลยแบน `useEffect` ใน product code ให้ใช้ได้แค่บางจุดข้างใน API ของ Dune

> "effectively, this problem has now been categorically eliminated, and we never need to catch that during code review again."

(ปัญหานี้หายไปทั้งประเภท ไม่ต้องคอยจับใน code review อีกเลย)

**บทเรียนที่สอง: ใช้โครงสร้าง directory บอก context** ตอนทำ [[cursor|Cursor]] (เป็นแอป Electron เหมือนกัน) ทีมเห็น agent import โค้ดฝั่ง main thread เข้าไปใน renderer thread บ่อย ทำให้เกิด long task และหน้าจอกระตุก (jank) ใน Grok Bot กับแอปที่สร้างบน Dune ทีมทำเรื่องนี้ให้เป็น convention ที่ชัดมาก มี directory ระดับบนสุดสองอัน ชื่อตรงตัวว่า electron renderer กับ electron main แล้วใช้ dependency graph analyzer กับ lint rule ห้าม import ข้ามกัน

**ผลคือ:** lint rule พวกนี้ตั้งง่าย แต่ทุกข้อคือเรื่องที่คน review ไม่ต้องคิดถึงอีก

## เลิกใช้ comment แล้วใช้ lint rule แทน (6:56)

ส่วนนี้อธิบายว่าทำไม prose ที่ agent เขียนเองถึงอันตราย

Lauren เห็นว่า agent ใช้ Markdown ทุกแบบ ทั้งเอกสาร code comment rules และ skills เป็นที่เขียนเหตุผลว่าทำไมไม่ทำสิ่งที่ถูก อีกอาการคือพอเราทักเรื่องเล็ก ๆ ครั้งเดียว agent จะถือเป็นกฎเหล็กที่ห้ามแหกตลอดไป

ตัวอย่างจาก Cursor: agent ชอบใช้ timer แบบ imperative เช่น `setTimeout`, `requestAnimationFrame`, `requestIdleCallback` เป็น quick fix เพราะ agent กำลังปะรอยต่อระหว่าง style แบบ imperative ของ VS Code กับแบบ declarative ของ React Lauren ยอมรับว่า architecture ที่ทีมเลือกเองทำให้ทั้งแอปและ agent ทำงานแย่ลง พอสร้าง timer แล้วทิ้งรัว ๆ ก็เกิด major garbage collection บ่อย แอปเลยหน่วงและกระตุก ที่แย่สุดคือ agent เขียน comment อธิบายว่าทำไม quick fix นี้สมเหตุสมผล ไม่นาน timer ก็ลามไปทั้งแอป

Grok Bot เลยแบน comment ไป 99% ด้วยเหตุผลสามข้อ

- comment เก่าแล้วไม่ตรงกับโค้ด (stale) ง่าย และคนก็ไม่ค่อยอ่าน
- comment เป็นทางหนีให้ agent อ้างว่าไม่ทำสิ่งที่ถูกเพราะทำยาก
- ข้อที่แย่สุดคือ comment บังคับใช้ไม่ได้ ตั้งใจดีว่าจะเตือน agent ตัวถัดไป แต่สุดท้ายเชื่อไม่ได้

ทีมเปลี่ยนไปใช้ lint rule ที่ error message ชัดและช่วยได้จริง บอก agent ให้แก้ root cause ไม่ใช่ปะรอบ ๆ

หลักของทีมคือ แก้ agent ทุกครั้งต้องกลายเป็น deterministic check หรือไม่ก็คิดว่าจะตัดปัญหานั้นทิ้งทั้งประเภทด้วย API design หรือ architecture ที่ดีกว่ายังไง

> "And at some point you'll realize there's there's nothing left to review. And you can just let agents merge their most of their own pull requests."

(ถึงจุดหนึ่งจะพบว่าไม่เหลืออะไรให้ review แล้ว ปล่อยให้ agent merge PR ของตัวเองได้เกือบหมด)

**ผลคือ:** การแก้แต่ละครั้งที่กลายเป็นโค้ด ทำให้รายการที่ต้องเฝ้าตอน review สั้นลงถาวร

## Runtime verification กับ feature map (9:40)

ส่วนนี้คือเครื่องมือที่ให้ agent ทำงานเองได้มากขึ้น และให้คนเชื่องานของ agent ได้มากขึ้น

code review ของทีมหดเหลือแค่ดู verification artifact เช่น video, screenshot, diagram และผล formal verification

แบบพื้นฐานสุดคือ runtime verification พูดง่าย ๆ คือให้ agent รันโค้ดเองได้ และใช้เครื่องมือ debug แบบที่คนใช้ เช่น Chrome DevTools Protocol (ดู [[runtime-verification]])

ใน skill ด้าน runtime verification ทีมมีของที่เรียกว่า **feature map** คือแผนผังฟีเจอร์ทั้งหมดของแอปจากมุมผู้ใช้ คล้าย site map พอเราพูดว่า "ไอ้ตัวที่อยู่ sidebar ซ้าย" agent ไม่ต้องเดา เพราะมีคำเรียกที่ใช้ร่วมกันแล้ว ทีมยังใส่ CLI ที่เขียนเองไว้ใน skill ให้ agent เรียก CLI กับ driver ตัวเดิมได้ทุกครั้ง ประหยัด token และเขียน test ให้ตัว CLI ได้ด้วย

**ผลคือ:** agent พิสูจน์งานตัวเองด้วยการใช้แอปจริง ส่วนคนตรวจจาก artifact แทนการไล่อ่าน diff

## Formal verification กับการทดสอบ UI (10:50)

ส่วนนี้คือของที่ทีมเพิ่งเริ่มลอง

- **TLA+** ใช้ทำ model checking ของ user flow หลัก ๆ เช่น notification ข้ามหลายอุปกรณ์หลาย platform
- **Lean** ใช้พิสูจน์ algorithm บางตัว เช่น library virtualization ที่ทีมเขียนเอง ใช้ Lean ตรวจว่าไม่มีอาการจอกระพริบหรือสั่น (flicker, jitter)

Lauren บอกว่ายังทดลองอยู่ ดูมีหวังมาก และเจอ bug มาหลายตัวแล้ว แต่ไม่ใช่ยาวิเศษ ทีมถือว่าเป็นอีกชั้นหนึ่งใน environment ของ agent (ดู [[formal-verification]])

อีกอย่างที่เพิ่งเริ่มคือ [[property-based-testing|property-based testing]] สำหรับ UI ด้วย library ชื่อ **Bombadil** ตอนนี้จับ UI bug ได้แล้วหลายตัว

**ผลคือ:** formal method กับ PBT เข้ามาเป็นชั้นเสริม ไม่ได้มาแทน test

## เอา token ไปจ่ายให้ verification (11:51)

ช่วงนี้ถอยออกมามองภาพรวม ว่าสิ่งที่ขาดไปตอนเชื่อ agent ไม่ได้คือ verification

Lauren ยก tweet ของ Cindy เมื่อ 6 เดือนก่อน ที่บ่นว่าเชื่อ agent ไม่ได้เพราะ bug แนบเนียนหลุด merge เข้าไป 6 เดือนต่อมา Cindy บอกว่า token ที่ใช้แต่ละวัน 70% ไปที่ verification Lauren บอกว่าตรงกับที่เธอเจอ token ส่วนใหญ่ของเธอก็ไปที่ verification เหมือนกัน

เธอชี้ว่าเทคนิคในขั้นตอนของ Cindy ไม่มีอะไรใหม่ เป็นเครื่องมือ software engineering ดี ๆ ที่เมื่อก่อนแพงเกินไป เพราะเข้าใจยาก เขียนยาก ดูแลยาก แต่ agent ทำให้ต้นทุนเหล่านี้ลดลงมาก

> "we are entering a golden age of software testing and verification because agents let us test everything to a much greater degree than used to be economical."

(เรากำลังเข้ายุคทองของ testing และ verification เพราะ agent ทำให้ test ทุกอย่างได้ลึกกว่าที่เคยคุ้มทุน)

formal verification ยังช่วยให้คิดชัดขึ้นว่า product ควรทำงานยังไง และ agent เข้าใจเจตนาเราจริงไหม Lauren ทำ skill ชื่อ `statechart` ใน plugin [[pstack]] ของเธอ ไว้วาด state machine จากมุมผู้ใช้ เธอว่า review แบบนี้ง่ายกว่ามากเมื่อดูคู่กับ video และ screenshot

**ผลคือ:** ต้นทุน verification ไม่ได้หายไป แต่ย้ายจากแรงคนไปเป็น token และ token ก้อนใหญ่สุดควรอยู่ตรงนี้

## 11,000 PR กับ revert rate 0.5% (13:32)

ส่วนนี้คือผลตอบแทนที่ Lauren อ้างว่าได้จากการลงทุนทั้งหมด ตัวเลขทุกตัวเป็นคำบอกเล่าบนเวที

| ตัวชี้วัด | ตัวเลขที่อ้าง |
|---|---|
| PR ของทีมที่ขึ้น production | 11,000 ตัว ในเดือนก่อน talk |
| PR ของ Lauren คนเดียว | 3,000 ตัว ในเดือนก่อน talk |
| ความถี่ออก stable | ราววันละครั้ง |
| คนที่ส่ง PR อย่างน้อย 1 ตัว | ราว 227 คน ในเดือนตุลาคม |
| สัดส่วน PR ที่ถูก revert | ราว 0.5% ทรงตัว และลดลงเมื่อเทียบเป็นสัดส่วน |

นอกจากทีมหลักที่ส่งงานมากขึ้น ยังมีคนแวะมาส่ง PR (drive-by contributor) เยอะขึ้น หลายคนไม่ได้มี context มาก แต่ก็ส่งงานได้

Lauren บอกว่าจุดที่น่าสนใจที่สุดคือ performance ของ Grok Bot ไม่ได้แค่ทรงตัว แต่ดีขึ้นหลายด้านเทียบกับตอนเปิดตัว ทั้งเปิดแอป พิมพ์ เปิด chat ใหม่ และสลับ chat แม้จะยังเป็นแอป Electron ที่มีเพดานอยู่ เธอบอกว่าตอนนี้ Grok Bot เร็วกว่า agent UI อีกหลายตัวแล้ว

**ผลคือ:** talk เสนอว่า velocity กับคุณภาพไม่ต้องแลกกัน ถ้าฐานแข็งพอ

## ฐานต้องมาก่อน software factory (15:11)

ช่วงปิดคือคำแนะนำว่าจะเริ่มตรงไหน

ก่อนกระโดดไปสร้าง software factory และ automate ทุกอย่าง ให้แก้ agent ด้วยการปรับ codebase ก่อน เริ่มจาก lint rule ที่กันไม่ให้ anti-pattern เกิดใหม่ แล้วค่อยเก็บของเก่า จากนั้นทำเรื่อง verification ให้แข็ง เธอบอกว่างานพวกนี้ต้องทำอยู่แล้วก่อนจะ automate

> "if your inner coding loop produces slop, then automating that loop just produces more slop and you need to throw more and more and more tokens at the problem"

(ถ้า inner loop ของการเขียนโค้ดยังผลิต slop การ automate loop นั้นก็แค่ได้ slop มากขึ้น แล้วต้องเผา token ใส่ปัญหาเพิ่มขึ้นเรื่อย ๆ)

พอฐานพร้อม ทั้งตัวโค้ด static analysis และ verification แบบ runtime กับ formal การสร้าง factory ของตัวเองบนฐานนั้นจะง่ายมาก (ดู [[inner-loop-outer-loop]])

ตรงนี้เธอขายของนิดหน่อย ว่า Grok Bot เหมาะใช้สร้าง outer loop เพราะมี connector, routine ที่สั่ง Cursor cloud agent ได้ และ project ที่คุม agent ได้เป็นร้อยเป็นพัน ตัวอย่างคือทุกครั้งที่ตัด release ใหม่ Grok Bot จะเปิด Cursor project ให้ fuzz ทั้ง build โดยรันแอปแล้วใช้แบบผู้ใช้จริง เจอ bug ก็เปิด PR แก้ทีละตัว แล้ว auto-merge เอง

> "our codebase is good enough that pull requests tend to just be good by default and most product code that we land no longer really requires deep human review."

(codebase ดีพอจน PR ออกมาดีเป็นปกติ และ product code ส่วนใหญ่ที่ merge ไม่ต้องให้คน review ลึก ๆ แล้ว)

**ผลคือ:** ลำดับที่ถูกคือฐาน → verification → automation ถ้าสลับลำดับ automation จะขยาย slop แทนที่จะขยายคุณภาพ

## โยงกับหน้าอื่นใน wiki

talk นี้เป็นเรื่องเล่าจากหน้างานที่ไปทางเดียวกับหลายกรอบที่ wiki มีอยู่ แต่มีบางจุดที่ยังไม่ลงรอยกับแหล่งอื่น

- **ไปทางเดียวกับ [[harness-ratchet]] แต่เริ่มจากโค้ดก่อน** [[engineering-the-harness-thoughtworks|Thoughtworks]] ให้เริ่มกฎเป็น prose แล้วค่อยเลื่อนเป็นกลไกเมื่อเข้ารหัสได้ Lauren ให้คิดเรื่อง deterministic check ก่อนเลย และแบน comment ที่ agent เขียนเอง
- **พีระมิดอ่านผ่าน [[harness-guides-sensors]] ได้ตรง ๆ** สองชั้นบนคือ guide กับ sensor แบบ computational ส่วนปลายแหลมคือ guide แบบ inferential
- **ข้อขัดแย้งกับ [[mario-zechner|Mario Zechner]]** ใน [[building-pi-world-of-slop]] Mario บอกว่างาน critical ต้องอ่านทุกบรรทัด เพราะการอ่านคือสิ่งที่สร้าง mental model ในหัวคน ส่วน Lauren บอกว่า product code ส่วนใหญ่ไม่ต้องให้คน review ลึกแล้ว สองคนอาจพูดถึงงานคนละระดับความเสี่ยง แต่ talk ไม่ได้แยก risk tier ให้เห็น เรื่องที่ยังตอบไม่ได้คือ ถ้าโค้ดส่วนใหญ่ไม่มีใครอ่าน ทีมจะยังเข้าใจระบบพอแก้ตอน production พังไหม (ดู [[comprehension-debt]])
- **คำตอบแบบหนึ่งของ [[orchestration-tax]]** แทนที่จะหาทางเพิ่ม attention ให้คน Lauren ลดสิ่งที่ต้องใช้ attention ด้วยการตัดหมวดของ review ทิ้งทีละหมวด
- **ให้เหตุผลเชิงกลไกกับ [[agent-experience]]** [[matt-pocock|Matt Pocock]] บอกว่า codebase ที่ดีคือ AX ที่ดีที่สุด Lauren อธิบายว่าเพราะ codebase คือ input ก้อนใหญ่สุดของ agent
- **หนุนมุมของ [[behavioral-verifier]] กับ [[property-based-testing]]** verification ที่ตรวจพฤติกรรมคือด่านหลักของโค้ดที่ agent เขียน

## ข้อสังเกตตอน ingest

- **ที่มา:** ผู้ใช้ส่งมาแค่ URL wiki ดึง metadata กับ auto-caption ภาษาอังกฤษ (`en-orig`) ด้วย `yt-dlp` ตอน ingest (2026-11-15) วันเผยแพร่ 2026-11-14 ความยาว 17:31 และหัวข้อตามเวลามาจาก description ของคลิป wiki ไม่ได้ดูภาพบนจอ จึงไม่มีรายละเอียดจากสไลด์ เช่น comment สีแดงที่ Lauren ชี้ หรือหน้าตา statechart
- **Auto-caption เพี้ยนชื่อเฉพาะ** หน้านี้แก้เป็นรูปมาตรฐาน "Potato" → poteto, "Grokbot/Graph Bot/Grabot/Gulp bot/Growth Bot" → Grok Bot, "Dunanaps" → แอปที่สร้างบน Dune, "TLA Plus" → TLA+, "a lean" → Lean, "P stack, potato stack" → pstack, "runtime informal verification" → runtime and formal verification, "use effect" → `useEffect`, "Brett Taylor" → Bret Taylor คำพูดที่ยกมาคงคำซ้ำตาม caption ไว้
- **ชื่อบริษัท:** ชื่อคลิปเขียน "SpaceXSI" แต่ข่าวเปิดตัว Grok Bot ใช้ชื่อ SpaceXAI [The Next Web](https://thenextweb.com/news/spacexai-grok-bot-ai-agents-cursor) (2026-08-11) รายงานว่า SpaceX ตกลงซื้อ Anysphere บริษัทแม่ของ Cursor ด้วยหุ้นมูลค่า 60 พันล้านดอลลาร์ในเดือนมิถุนายน และ SpaceXAI กับ Cursor กำลังรวมเป็นบริษัทเดียว wiki ยังไม่ได้ตรวจกับประกาศของบริษัทเอง
- **ตัวเลขทั้งหมดเป็นคำบอกเล่าบนเวที** 3,000 PR, 11,000 PR, 227 คน, revert 0.5%, stable วันละครั้ง และ performance ที่ดีขึ้น ไม่มี dashboard หรือ benchmark ให้ดู คำว่า "last month" ไม่ได้ระบุเดือน มีแค่ตัวเลขผู้ร่วมที่บอกว่าเป็นเดือนตุลาคม talk ไม่ได้บอกนิยามของ revert ขนาด PR เฉลี่ย หรือสัดส่วน PR ที่ agent merge เอง
- **tweet ของ Cindy:** caption มีแค่ชื่อต้น ค้นไม่เจอ tweet ต้นทาง ตัวเลข 70% จึงเป็นคำที่ Lauren เล่าต่ออีกที
- **Bombadil:** ตรวจแล้วว่าเป็น property-based testing framework สำหรับ web UI ของ Antithesis ([GitHub](https://github.com/antithesishq/bombadil)) talk ไม่ได้เล่าว่าทีมต่อ Bombadil เข้ากับแอป Electron ยังไง
- **pstack:** ตรวจ [README](https://github.com/cursor/plugins/tree/main/pstack) แล้ว มี skill `/statechart` ตรงกับที่ talk พูด และมี `/no-comments` ที่ตรงกับเรื่องแบน comment ส่วน feature map อยู่ใน `/create-verification-skill` ที่สร้าง verify skill ประจำโปรเจกต์
- **"บริษัทเก่า"** ที่เรียกคนเก่ง ๆ ว่า coding machines talk ไม่ได้บอกว่าที่ไหน README ของ pstack บอกว่าเธอเคยทำที่ Meta, Netflix และ Cursor wiki ไม่เดาต่อ เรื่อง Bret Taylor rewrite Google Maps ในวันหยุดสุดสัปดาห์เป็นเรื่องเล่าที่ Lauren ยกมา wiki ไม่ได้ตรวจ
- **ไม่ได้สร้าง entity** ให้ Dune (framework ภายใน พูดถึงแค่ใน talk นี้), Bombadil (เก็บไว้ใน [[property-based-testing]]), Bret Taylor กับ Cindy (talk พูดถึงแค่ครั้งเดียว), TLA+ กับ Lean (เก็บไว้ใน [[formal-verification]]) และ SpaceXAI (เก็บไว้ใน [[grok-bot]])

## See also

- [[lauren-tan]]
- [[grok-bot]]
- [[pstack]]
- [[organic-architecture]]
- [[agent-trust-pyramid]]
- [[runtime-verification]]
- [[formal-verification]]
- [[harness-ratchet]]
- [[harness-guides-sensors]]
- [[agentic-code-review]]
- [[property-based-testing]]
- [[software-entropy]]
- [[vibecoded-slop]]
- [[cursor]]
- [[electron]]
