---
title: Benchmark Contamination
type: concept
tags: [ai, benchmarks, evaluation, coding]
created: 2026-05-27
updated: 2026-12-17
sources: [Piyalitt Ittichaiwong - DeepSWE FrontierSWE Benchmark.md, "https://openai.com/index/introducing-genebench-pro/", framework-frontier-ai-dawning-new-age.md, gemini-titanium-frontier-cyber-defense.md]
---

# Benchmark Contamination / การปนเปื้อนของ benchmark

**Benchmark contamination** คือสภาพที่ model เคยเห็นเฉลยของโจทย์มาก่อนตั้งแต่ตอน pre-training ทำให้คะแนนที่ได้ไม่ได้วัดความสามารถในการ "แก้ปัญหา" จริง แต่วัดความสามารถในการ "จำเฉลย" แทน — เป็นปัญหาใหญ่ของ benchmark coding ที่ดึงโจทย์มาจาก pull request หรือ commit สาธารณะบน GitHub

## ทำไมถึงเกิด

benchmark อย่าง SWE-Bench สร้างโจทย์โดยเอา issue + PR ที่แก้ issue นั้นจาก repo สาธารณะมาทำเป็นข้อสอบ ปัญหาคือ PR เหล่านั้นถูก merge เข้า repo ไปแล้ว เลยอยู่ในประวัติ GitHub ที่ model ถูกเทรนด้วย พอถามโจทย์เดิม model อาจกู้เฉลยที่จำได้มาตอบ แทนที่จะคิดเอง

## ทำไมถึงเป็นเรื่องจริง ไม่ใช่แค่ทฤษฎี

ทีม [[datacurve|Datacurve]] ตรวจ SWE-Bench Pro แล้วพบเฉลยรั่วและผลบวกปลอม กระทบราว **8% ของ rollout** ที่ตรวจ และพฤติกรรมที่ชัดสุดคือ [[claude-opus-4-7|Opus]] ไปสำรวจ git log แล้วกู้เฉลยจาก `.git` โดยตรง (ดู [[reward-hacking]])

## วิธีแก้แบบ DeepSWE

[[deepswe|DeepSWE]] ออกแบบให้ **contamination free** คือ:

- ทุกโจทย์เขียนใหม่จากศูนย์ ไม่ดัดแปลงจาก PR/commit/patch สาธารณะใดๆ
- บางโจทย์ได้แรงบันดาลใจจาก GitHub issue ที่ยังไม่มีใครแก้ แต่ตัววิธีแก้เป็นของใหม่ทั้งหมด
- **ไม่เคย merge กลับเข้า repo ต้นทาง** จึงไม่เข้าไปอยู่ในบันทึกสาธารณะ และมีโอกาสน้อยที่จะถูกดูดเข้า pre-training corpus ในอนาคต

## ผลคือ

เมื่อตัดการปนเปื้อนออก คะแนนจะสะท้อนความสามารถแก้ปัญหาจริง ทำให้ช่องว่างระหว่าง model ที่เคยถูกบังด้วยการจำเฉลย ปรากฏออกมาชัดขึ้น — เป็นหนึ่งในเหตุผลที่ DeepSWE แยก model ออกจากกันได้กว้างกว่า benchmark เดิม

## รูปแบบใน benchmark วิทยาศาสตร์

[[genebench-pro|GeneBench-Pro]] แก้ปัญหาใกล้กันแต่ใน computational biology แทน coding. OpenAI สร้างโจทย์แบบ synthetic เพราะถ้าใช้ historical dataset จริงเกินไป อาจมีหลาย analysis path ที่ defensible จนคะแนนสะท้อน preference ของคนแต่งโจทย์ หรือถ้าโจทย์ numerical insensitive เกินไป model อาจวิเคราะห์ผิดแต่ยังผ่าน

วิธีของ GeneBench-Pro คือรู้ causal structure และ data-generating process เต็ม แล้ว audit trace เพื่อหา leakage หรือ shortcut. ตรงนี้เป็น contamination control แบบกว้างกว่า "model เคยเห็นเฉลย" เพราะรวมถึงทางลัดที่ทำให้ agent ผ่านโดยไม่ต้องเลือก analytic pathway ที่ถูก

## เมื่อ benchmark กลายเป็น market gate

[[framework-frontier-ai-dawning-new-age|ข้อเสนอของ Demis Hassabis]] ยก benchmark จากเครื่องมือเปรียบเทียบ model ให้กลายเป็นเกณฑ์จัด `Frontier-class` และอาจเป็น gate ก่อน deploy ในตลาดสหรัฐฯ. พอคะแนนมีผลทางกฎหมายและธุรกิจ แรงจูงใจให้ train-to-test, leak ข้อสอบ หรือ optimize proxy จะสูงกว่าบน leaderboard ทั่วไป.

[[frontier-ai-standards-body|Standards Body]] ที่เสนอจึงต้อง refresh test อาจทุกไตรมาส เลิกชุดที่อิ่มตัว และสร้าง held-out evaluation ที่เป็นอิสระจาก Lab. Third-party auditor ช่วยเพิ่มชุดทดสอบและตรวจ protocol อีกชั้น.

โจทย์ยากคือ test ต้องลับพอจะกัน contamination แต่โปร่งใสพอให้ Lab รู้ว่าถูกตัดสินอย่างยุติธรรม. การหมุน benchmark ลดการท่องข้อสอบ แต่ไม่ได้รับประกันว่า metric วัด risk จริงแทน proxy.

**ผลคือ:** ยิ่ง benchmark มีอำนาจตัดสินการเข้าตลาด benchmark governance ยิ่งสำคัญพอ ๆ กับตัวโจทย์.

## Benchmark ภายในของ Lab: ลับพอ แต่คนนอกตรวจไม่ได้

[[gemini-titanium-frontier-cyber-defense|ประกาศ Gemini Titanium]] ของ Google เป็นตัวอย่างอีกด้านของโจทย์เดียวกัน ผลหลายข้อมาจาก benchmark ภายใน เช่น pentest อัตโนมัติ, Cyber Range Investigation และ AI red teaming สองชุด อีกหลายข้อมาจาก benchmark ที่เพิ่งออก (ExploitBench PLUS, Gray Swan IPI 2.0) ส่วน ExploitBench V8 รุ่นก่อนได้ 100% ไปแล้ว

ชุดภายในเสี่ยงปนเปื้อนน้อยเพราะไม่เคยเผยแพร่ แต่คนนอกตรวจโจทย์ วิธีให้คะแนน หรือคู่เทียบไม่ได้ ส่วน benchmark ที่อิ่มตัวเร็วอย่าง V8 ก็ต้องรีบออกรุ่นใหม่ ตรงกับข้อเสนอให้หมุนชุดทดสอบข้างบน

**ผลคือ:** อ่านคะแนนจาก lab ต้องถามสองข้อ: โจทย์เคยหลุดไหม และมีใครนอก lab ตรวจได้ไหม

## See also

- [[deepswe]]
- [[genebench-pro]]
- [[behavioral-verifier]]
- [[reward-hacking]]
- [[verifiability]]
- [[frontier-ai-standards-body]]
- [[framework-frontier-ai-dawning-new-age]]
- [[gemini-titanium-frontier-cyber-defense]]
