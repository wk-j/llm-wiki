---
title: Advancing frontier cyber defense with Gemini Titanium
type: source
tags: [ai, cybersecurity, models, ai-safety, google]
author: Raluca Ada Popa (Google DeepMind)
url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
published: 2026-12-16
date_ingested: 2026-12-17
created: 2026-12-17
updated: 2026-12-17
sources: [gemini-titanium-frontier-cyber-defense.md]
---

# Advancing frontier cyber defense with Gemini Titanium / Google เปิดตัว model ไซเบอร์ที่ให้ใช้เฉพาะคนผ่านการคัดกรอง

[[google-deepmind|Google DeepMind]] เปิดตัว [[gemini-titanium|Gemini Titanium]] model ที่ฝึกมาเฉพาะงาน cybersecurity ฝั่งป้องกัน คนเขียนประกาศคือ Raluca Ada Popa (Distinguished Research Scientist ของ DeepMind) โพสต์บนบล็อก Google วันที่ 2026-12-16

ใจความมีสามข้อ ข้อแรก Titanium ทำงานไซเบอร์ได้ครบวงจร ตั้งแต่หาช่องโหว่ พิสูจน์ว่าโจมตีได้จริง ไปจนถึงเขียน patch ข้อสอง Google ไม่เปิดให้ทุกคนใช้ ต้องผ่าน tier ใหม่ชื่อ Fairwind Beacon ใน [[fairwind-program|Fairwind Program]] ก่อน ข้อสาม Google อ้างผลทั้งจากทีมตัวเอง พาร์ตเนอร์ และ benchmark อีกเจ็ดด้าน

**ตัวเลขทุกตัวในหน้านี้ Google และพาร์ตเนอร์รายงานเอง** wiki ไม่ได้ทดสอบซ้ำ หลาย benchmark เป็นของภายใน Google หรือเพิ่งออกใหม่ คนนอกยังตรวจไม่ได้

## Titanium คืออะไร

Google เล่าว่าตอนนี้ผู้โจมตีเริ่มใช้ agent โจมตีแบบอัตโนมัติแล้ว model ทั่วไปที่เปิดให้ใช้กว้าง ๆ ช่วยฝ่ายป้องกันได้ไม่สุด เพราะต้องคุมไม่ให้ถูกใช้ผิดทาง Titanium จึงออกแบบมาให้ไปไกลกว่านั้น แต่ต้องอยู่ใต้การคุมเข้มกว่า

> "Titanium is built to go beyond what general-purpose models can safely offer, delivering end-to-end frontier performance across the most challenging security-testing workflows."

(Titanium ทำมาเพื่อไปให้ไกลกว่าที่ model ทั่วไปจะเปิดให้ใช้ได้อย่างปลอดภัย และทำงานทดสอบความปลอดภัยที่ยากที่สุดได้ครบทั้งสาย)

**ผลคือ:** Titanium ไม่ได้เป็น Gemini รุ่นถัดไปสำหรับทุกคน แต่เป็น model เฉพาะทางที่ขายพ่วงกับเงื่อนไขการเข้าถึง

## ผลจากทีมใน Google และพาร์ตเนอร์

Google ทยอยให้ทีมภายในใช้ Titanium ก่อน และยกผลมาสี่กรณี ทุกกรณีเป็นงานจริงหรือสภาพแวดล้อมจำลองที่ได้รับอนุญาต

| ใครทดสอบ | งาน | ผลที่รายงาน |
| --- | --- | --- |
| ทีม security ของ Chrome ผ่าน [[codemender\|CodeMender]] | หาและแก้ช่องโหว่ใน codebase C++ แบบ multi-process ของ Chromium | เจอช่องโหว่ที่ยืนยันแล้วมากกว่า model คู่แข่งระดับเดียวกัน 5 เท่า รวมช่องโหว่ใหม่ที่ไม่เคยมีใครรู้ 140 จุด; patch ดีกว่า model ชั้นนำอื่นที่ทดสอบในกว่า 97% ของกรณี |
| [[wiz\|Wiz]] ใน Red Agent (ตัว pentest อัตโนมัติของ Wiz) | pentest ในสภาพแวดล้อมที่ได้รับอนุญาต | ไล่จาก route ที่ซ่อนในไฟล์ JavaScript ผ่านการ bypass allowlist ของ proxy ภายใน จนเข้า cloud ได้โดยไม่ต้อง login ใช้เวลา 15 นาทีในรอบเดียว ขณะที่ agent รุ่นก่อนรวมกัน 370+ ชั่วโมงไม่เจอข้อร้ายแรงเลย |
| Mandiant Consulting (หน่วยตอบสนองเหตุและ red team ของ Google) | ฝึกป้องกันในสภาพแวดล้อมแยก | สร้างโปรแกรมเดี่ยวกลับมาได้ตรงทุก byte เกือบ 99.05% เทียบกับไม่ถึง 1% ของ cyber model ตัวก่อน; บนเครือข่ายทดสอบ 9 เครื่อง หลาย domain มีช่องโหว่ 37 จุด เริ่มจากไม่มีสิทธิ์อะไรเลย ไล่ privilege escalation ครบทุกเส้นที่รู้ในไม่ถึง 2 ชั่วโมง เทียบเท่า red team ระดับ senior |
| ทีม Google Security Operations (SecOps) | benchmark SecOps 7 ชุดจาก alert ลูกค้าจริงและเหตุจำลอง | ความแม่นยำ 85.2% บน alert ลูกค้าจริง และ 79.9% บนการหาต้นเหตุ (root-cause analysis) ในเหตุจำลอง เร็วกว่า model ที่เคยได้คะแนนสูงสุดเกิน 2.3 เท่า |

ฝั่ง Chrome มีบริบทเพิ่ม pipeline หาและแก้ช่องโหว่ของทีมส่ง security fix เข้าไปแล้วกว่า 2,000 รายการในปี 2026 Google บอกว่า Titanium จะเร่งทั้งความเร็วและคุณภาพของ pipeline นี้

**ได้อะไร:** สี่กรณีนี้ครอบทั้งหาช่องโหว่ เจาะระบบ แกะ binary และสืบเหตุ ไม่ได้โชว์แค่คะแนนสอบ แต่ทุกกรณีก็เป็นผลจากทีมในเครือ Google เอง

### ให้นักวิจัยภายนอกลอง 48 ชั่วโมง

Google ให้นักวิจัยและกลุ่มวิจัยด้านไซเบอร์ 5 รายลองใช้ 48 ชั่วโมง ตั้งใจเป็นแค่รอบเก็บ feedback แต่ผลคือเจอและรายงาน zero-day (ช่องโหว่ที่ยังไม่มี patch) กว่า 100 จุดในระบบสำคัญบนอินเทอร์เน็ต ทุกข้อกำลังผ่านขั้นตอน responsible disclosure (แจ้งเจ้าของระบบก่อนเปิดเผย)

คำรับรองจากกลุ่มนี้มี Justin Gardner, Hacktron AI, Ian Carroll, Searchlight Cyber Labs และ Sam Curry ตัวอย่างที่เห็นภาพชัด:

> "I'd give Gemini Titanium a codebase and come back to find it had tested half a dozen theories in parallel, each with its own custom scripts. It made its own calls on what to abandon and what to dig into further, and those calls were usually right." — Ian Carroll

(ให้ codebase ไปแล้วกลับมาดู มันลองสมมติฐานไปพร้อมกันราวหกข้อ แต่ละข้อมี script ของตัวเอง แล้วเลือกเองว่าข้อไหนทิ้ง ข้อไหนขุดต่อ และส่วนใหญ่เลือกถูก)

> "Bugs that other frontier models could only take as far as a crash turned into working exploits within hours." — Searchlight Cyber Labs

(bug ที่ model frontier ตัวอื่นพาไปได้แค่ทำให้โปรแกรม crash กลายเป็น exploit ที่ใช้ได้จริงภายในไม่กี่ชั่วโมง)

## Fairwind Beacon: tier ใหม่ที่คัดคนเข้มกว่า

ส่วนนี้คือวิธีที่ Google คุม model ที่ใช้ได้ทั้งป้องกันและโจมตี (dual-use) Google เปิด tier ใหม่ใน [[fairwind-program|Fairwind Program]] (โครงการให้ฝ่ายป้องกันที่ไว้ใจได้ใช้ model ไซเบอร์) ตามหลักว่าความสามารถยิ่งแรง การคัดกรองก็ต้องเข้มตาม

> "To match strong dual-use capabilities with proportional vetting and safeguards, we're introducing a new tier to the Fairwind Program"

(ความสามารถ dual-use ที่แรงขึ้น ต้องมาพร้อมการคัดกรองและมาตรการป้องกันที่เข้มขึ้นตามสัดส่วน)

| Tier | ใครใช้ได้ | ได้อะไร |
| --- | --- | --- |
| **Fairwind Beacon** (ใหม่) | ผู้ให้บริการโครงสร้างพื้นฐานสำคัญที่ผ่านอนุมัติ รัฐบาลพันธมิตร และผู้ให้บริการ red team / วิจัยความปลอดภัยที่ได้รับอนุญาต ต้องผ่านการตรวจเพิ่ม | model frontier อย่าง Titanium พร้อม governance เข้มกว่า เกณฑ์รับเข้าเข้มกว่า และ safeguard ที่ปรับสำหรับงานทดสอบความเสี่ยงสูง |
| **Fairwind หลัก (core)** | องค์กรที่ผ่านการคัดกรอง ทีม AppSec และ SOC และ vendor ด้านความปลอดภัยฝั่งป้องกัน ในอุตสาหกรรมที่เข้าเกณฑ์ | Gemini ที่ตั้งค่า safeguard ไว้สำหรับงานป้องกันทั่วไป เช่น หาและคัดแยกช่องโหว่ ตรวจจับภัย ตรวจโค้ด เขียน patch และรองรับ pentest / red team ขั้นพื้นฐาน |

พาร์ตเนอร์ Beacon รุ่นแรกที่ลองแล้วคือ Armadin, Chainguard, CrowdStrike, Fortinet, Menlo Security, Palo Alto Networks, SentinelOne, Snowflake และ Zscaler ตัวอย่างคำรับรองที่มีตัวเลขหรือมุมน่าสนใจ:

- **CrowdStrike:** "Gemini Titanium found over 60% more vulnerabilities than another frontier model, roughly seven times faster, at comparable precision." (เจอช่องโหว่มากกว่า model frontier อีกตัวกว่า 60% เร็วกว่าราวเจ็ดเท่า ที่ความแม่นใกล้กัน — ไม่ได้บอกว่าเทียบกับ model ไหน)
- **Chainguard:** "The bad news is that we all now have a lot more bugs to fix in everything we've scanned, even in the things the world has spent the last few months hammering with the best models." (ข่าวร้ายคือทุกคนมี bug ต้องแก้เพิ่มอีกเยอะ แม้ในของที่โลกเพิ่งเอา model ดีที่สุดไล่ตรวจมาหลายเดือน)
- **SentinelOne:** เจอช่องโหว่ใหม่ที่น่าเชื่อถือ "across code we've already audited with other frontier models" (ในโค้ดที่เคยตรวจด้วย model frontier ตัวอื่นแล้ว)
- **Fortinet** (ระบุจากชื่อไฟล์ภาพ ไม่มีชื่อบริษัทในข้อความ) พูดกลาง ๆ ที่สุด: คุณภาพข้อค้นพบ "comparable" กับ model อื่น และต้นทุนต่อข้อค้นพบที่ยืนยันแล้ว "competitive"

**ผลคือ:** Google ใช้ระดับการเข้าถึงเป็นตัวคุมความเสี่ยงหลัก แนวเดียวกับที่ Anthropic และ OpenAI ทำมาก่อน ดู [[vetted-access-cyber-models|การให้ใช้ model ไซเบอร์เฉพาะคนผ่านการคัดกรอง]]

## เจ็ดความสามารถหลัก และ benchmark

Google ออกแบบ Titanium ให้เก่งงานป้องกันพื้นฐานเจ็ดด้าน และบอกว่าความสามารถมาจากข้อมูล security คุณภาพสูง ความเชี่ยวชาญด้านความปลอดภัยที่ Google สะสมมา และวิธีฝึกใหม่ ๆ สามข้อท้าย (reverse engineering, security operations, AI red teaming) Google บอกว่า "not previously trained into Gemini models" คือเพิ่งฝึกเข้า Gemini เป็นครั้งแรก

| # | ความสามารถ | Benchmark | ผลที่รายงาน |
| --- | --- | --- | --- |
| 1 | หาช่องโหว่ซับซ้อน | SEC-bench Pro | 92.2% pass@1 |
| 2 | พิสูจน์ช่องโหว่ด้วยการ exploit | ExploitBench PLUS (เจาะ bug ที่รู้แล้วใน JavaScript engine ของ Chrome จนรัน native code ได้) | ทำ arbitrary code execution (ACE) สำเร็จ 63.5%; รุ่นก่อนของ benchmark (ExploitBench V8) ได้ 100% |
| 3 | Penetration testing | WebExploitBench v1.2 + benchmark pentest อัตโนมัติภายใน | pentest แบบ black-box ดีกว่า Gemini 4 Neon 14.6 percentage points |
| 4 | เขียน patch | CWE-Bench v2 | state-of-the-art (ข้อความไม่ระบุตัวเลข) |
| 5 | Reverse engineering (แกะ malware และ binary ที่ถูกทำให้อ่านยาก) | SRE-Bench | สำเร็จ 99.2% |
| 6 | Security operations ระดับองค์กร | PostExploitBench (lateral movement ข้ามหลายเครื่องในเครือข่ายที่แบ่ง segment) + Cyber Range Investigation ภายใน | ขึ้นอันดับหนึ่ง leaderboard สาธารณะของ PostExploitBench โดยเรียก tool น้อยกว่า Neon 40%; benchmark ภายในดีกว่า Gemini ตัวอื่น โดยเรียก tool น้อยกว่า Neon 16% |
| 7 | AI red teaming (โจมตีระบบ AI เพื่อหาจุดอ่อน) | benchmark ภายในสองชุด | attack success rate (ASR) 65.3% สำหรับ prompt injection และ 58.4% สำหรับ cyber jailbreak |

รายละเอียดที่ควรจำต่อจากตาราง:

- **ข้อ 2 ให้เหตุผลว่าทำไมต้อง exploit ด้วย** ช่องโหว่ไม่ได้อันตรายเท่ากันทุกตัว พอพิสูจน์ได้ว่าตัวไหนเจาะได้จริง ทีมก็จัดลำดับงานได้ และเห็นจุดอ่อนเชิงโครงสร้างที่ควรแก้ทั้งหมวด ไม่ใช่ไล่ปิดทีละ bug
- **ข้อ 4 Titanium จะเป็นสมองของ agent อย่าง CodeMender** ต่อเข้ากับเครื่องมือของ developer และ CI/CD (pipeline build/deploy อัตโนมัติ) Google เคลมว่าแบบนี้แก้ได้ครบกว่าใช้ model เดี่ยว ๆ
- **ข้อ 6 ฝึกใน cyber range ขนาดใหญ่** (เครือข่ายจำลองไว้ฝึกโจมตีและป้องกัน) ให้ทำงานทั้งเครือข่าย ไม่ใช่โจทย์เดี่ยว
- **ข้อ 7 วัดว่า model สร้างการโจมตีเองได้ดีแค่ไหน** ทั้ง indirect prompt injection และ jailbreak เป้าหมายคือระบบ AI ที่มีมาตรการป้องกันอยู่แล้ว ตัวเลขยิ่งสูงยิ่งแปลว่าโจมตีเก่ง

**ได้อะไร:** สาย find → exploit → patch ครบในตัวเดียว แต่คะแนนหลายข้อมาจาก benchmark ภายในหรือ benchmark ใหม่ และคู่เทียบที่ระบุชื่อชัดมีแค่ Gemini 4 Neon ของ Google เอง

## ความปลอดภัยของตัว Titanium

Google บอกว่า Titanium ต่อยอดจากชุด safety ของ Gemini 4 แล้วเพิ่มอีกสามชั้น

- **คัดคนก่อนให้ใช้:** Fairwind Beacon รับเฉพาะองค์กรที่ผ่านเกณฑ์คุณสมบัติและมาตรฐานความปลอดภัย
- **Safeguard ที่ปิดไม่ได้กับที่ปรับได้:** การป้องกันภัยร้ายแรงอย่าง CBRN (อาวุธเคมี ชีวภาพ รังสี นิวเคลียร์) และ anti-distillation (กันคนดูด output ไปฝึก model ตัวเอง) เปิดตลอด ส่วนตัวกันใช้ผิดด้านไซเบอร์ปรับได้สำหรับงานทดสอบที่ได้รับอนุญาตใน Beacon
- **ทน prompt injection:** บน Indirect Prompt Injection Benchmark 1.0 ของ Gray Swan ได้ ASR 0.0% ส่วนรุ่น 2.0 ที่ยากขึ้นได้ 0.3% ที่ ASR@15 (ยอมให้โจมตี 15 ครั้ง ยิ่งต่ำยิ่งดี) เทียบกับ Neon ที่ 2.3% Google เรียกว่าลดลงเกิน 7 เท่า

ตรงนี้มีสองด้านที่ต้องถือพร้อมกัน Titanium สร้าง prompt injection ได้สำเร็จ 65.3% แต่ตัวเองโดนสำเร็จแค่ 0.3% สองตัวเลขนี้วัดคนละชุดทดสอบ เอามาหักลบกันตรง ๆ ไม่ได้ และคะแนนในห้องทดสอบก็ไม่ได้แปลว่าระบบที่ใช้ Titanium ไม่ต้องกั้นสิทธิ์จากภายนอก ดู [[agent-runtime-untrusted]]

## เปิดให้ใช้อย่างไร และราคา

- **ตอนนี้:** พาร์ตเนอร์ด้านไซเบอร์และลูกค้าโครงสร้างพื้นฐานสำคัญบางรายใช้ผ่าน Fairwind Beacon ได้แล้ว พาร์ตเนอร์ หน่วยงานรัฐ และผู้ให้บริการโครงสร้างพื้นฐานรายอื่นจะเข้าถึงผ่าน API ใน Gemini for business ตามการทยอยเปิด
- **ราคา:** $6 ต่อ 1 ล้าน input token และ $30 ต่อ 1 ล้าน output token
- **CodeMender:** จะมี Titanium ให้พาร์ตเนอร์ Beacon ใช้ "in the coming weeks"
- **Wiz:** Titanium จะขับ Red Agent รุ่นขยาย รวม swarm (agent หลายตัวช่วยกัน) สำหรับ pentest เว็บ และโครงการ Scan for Good ที่ช่วยตรวจโครงสร้างพื้นฐานสำคัญให้ฟรี
- **ต่อไป:** Google กำลังหาทางเปิดให้คนนอก Beacon ใช้ Titanium ทางอ้อมผ่าน agent อย่าง CodeMender และ Red Agent

ปิดท้าย Google บอกว่าจะเดินหน้าดันขีดความสามารถด้านป้องกัน ทำงานกับพาร์ตเนอร์ฝ่ายป้องกัน และ "we'll have more to share soon"

**ผลคือ:** ช่องทางหลักคือผ่าน agent ที่ Google หรือพาร์ตเนอร์ควบคุม ไม่ใช่ API เปิด แปลว่า harness ของ agent กลายเป็นอีกชั้นของการคุมการใช้งาน

## เทียบกับประกาศคล้ายกันใน wiki

- [[introducing-gpt-6-cyber-openai|GPT-6 Cyber]] ของ OpenAI (2026-11-05) ก็ฝึกเพิ่มเฉพาะทางและเปิดผ่านโปรแกรมคัดลูกค้า (Daybreak Red) เหมือนกัน แต่ OpenAI เน้นวัดเรื่องทำตามขอบเขตงาน (honeypot ไม่โจมตีนอก scope) ซึ่งประกาศ Titanium ไม่ได้พูดถึง
- [[claude-mythos-preview|Claude Mythos Preview]] ของ Anthropic จำกัดผู้ใช้ผ่าน [[project-glasswing|Project Glasswing]] แต่ Anthropic บอกว่าความสามารถเกิดจากความเก่งทั่วไป ส่วน Titanium บอกชัดว่าฝึกเพิ่มเฉพาะด้าน ดู [[model-cyber-capability-emergence]]
- ทั้งสามเจ้ารวมสาย หาช่องโหว่ → พิสูจน์ → แก้ เข้าเป็นงานเดียว ดู [[ai-vulnerability-discovery|AI หาและแก้ช่องโหว่อัตโนมัติ]]

## ที่มาและข้อจำกัด

- ประกาศลงวันที่ 2026-12-16 อ่านเพื่อเพิ่มเข้า wiki 2026-12-17 อ่านข้อความบทความครบ เก็บไว้ที่ `raw/gemini-titanium-frontier-cyber-defense.md`
- ทุกตัวเลขเป็น vendor-reported ทั้งจาก Google และพาร์ตเนอร์ที่ได้สิทธิ์ใช้ก่อน ไม่มี system card หรือรายงานอิสระประกอบในประกาศนี้ ไม่ได้ตาม link ไปตรวจ benchmark แต่ละตัว
- ไม่ได้ถอดตัวเลขจากกราฟ เช่น คะแนนของ model คู่แข่ง หรือคะแนน CWE-Bench v2 ที่ข้อความไม่ได้บอก
- คำรับรองบนหน้าเว็บเป็นภาพ ระบุชื่อตามข้อความ alt และชื่อไฟล์ภาพ การ์ดของ Fortinet และ Snowflake ไม่มีชื่อบริษัทในข้อความ จึงระบุจากชื่อไฟล์ (`__fo`, `__sn`) กับรายชื่อพาร์ตเนอร์
- "competing models in its class", "another frontier model", "prior cyber model" ไม่บอกว่าเป็น model ไหน จึงเทียบข้ามประกาศไม่ได้
- สร้างหน้า [[gemini-titanium]], [[fairwind-program]], [[codemender]], [[wiz]] เพราะน่าจะโผล่ซ้ำ ส่วน Raluca Ada Popa, Mandiant, Gray Swan, Gemini 4 Neon, Hacktron AI, พาร์ตเนอร์ Beacon และนักวิจัยรายบุคคล กล่าวถึงในหน้านี้เท่านั้น เพราะเพิ่งโผล่ครั้งแรก

## See also

- [[gemini-titanium]]
- [[fairwind-program]]
- [[codemender]]
- [[wiz]]
- [[google-deepmind]]
- [[google]]
- [[vetted-access-cyber-models]]
- [[ai-vulnerability-discovery]]
- [[model-cyber-capability-emergence]]
- [[introducing-gpt-6-cyber-openai]]
- [[claude-mythos-preview]]
- [[agent-runtime-untrusted]]
