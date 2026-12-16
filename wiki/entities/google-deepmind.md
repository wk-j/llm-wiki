---
title: Google DeepMind
type: entity
tags: [org, ai, lab, research]
created: 2026-06-26
updated: 2026-12-17
sources: [Self Learning for Agents Clearly Explained.md, framework-frontier-ai-dawning-new-age.md, claude-text-watermarking-squintist.md, never-been-better-time-to-go-into-math-3blue1brown.md, gemini-titanium-frontier-cyber-defense.md]
---

# Google DeepMind / กูเกิล ดีปมายด์

Google DeepMind คือห้องวิจัย AI ของ Google ใน wiki นี้ ทีมโผล่อยู่ในสามเรื่องหลัก เรื่องแรกคือ **AlphaEvolve** ระบบที่ให้ AI ช่วยค้นวิธีแก้โจทย์วิทยาศาสตร์และคณิตศาสตร์ เรื่องที่สองคือข้อเสนอของ [[demis-hassabis|Demis Hassabis]] ผู้ร่วมก่อตั้ง DeepMind ว่าควรตรวจ model ที่เสี่ยงสูงอย่างไรก่อนปล่อยให้คนใช้ เรื่องที่สามคือ **[[synthid|SynthID]]** เทคโนโลยี watermark เนื้อหาที่ AI สร้าง นอกจากนี้ยังโผล่ในคำเล่าของ [[3blue1brown|3Blue1Brown]] เรื่อง model ที่ตอบโจทย์ geometry ระดับ IMO

สองเรื่องนี้เชื่อมกันตรง ๆ พอ AI ช่วยเร่งงานวิจัยได้มากขึ้น เราก็ต้องมีวิธีตรวจว่าความสามารถใหม่จะถูกใช้ผิดทางหรือหลุดจากการควบคุมหรือไม่

## AlphaEvolve ทำอะไร

AlphaEvolve เป็นระบบที่ให้ AI ลองเขียน code เพื่อแก้โจทย์ แล้วใช้โปรแกรมอีกชุดตรวจว่าคำตอบดีขึ้นจริงไหม วิธีทำงานมีห้าขั้น:

1. AI เสนอ code แบบหนึ่ง
2. ระบบนำ code นั้นไปทดสอบ
3. โปรแกรมให้คะแนนจากผลทดสอบ
4. ถ้าดีกว่าเดิมก็เก็บไว้
5. AI ใช้คำตอบที่ชนะเป็นจุดเริ่มของรอบต่อไป

จุดสำคัญคือคนไม่ต้องอ่านทุกคำตอบเอง เพราะโจทย์มีเกณฑ์ที่คอมพิวเตอร์ตรวจได้ทันที เช่น code รันเร็วขึ้นแค่ไหน หรือคำตอบคณิตศาสตร์ถูกหรือไม่

[[self-learning-for-agents-explained|แหล่งที่เล่าเรื่อง AlphaEvolve]] อ้างผลไว้สามอย่าง:

- ทำส่วนประมวลผล attention ให้เร็วขึ้น **32.5%**
- เจอวิธีคูณเมทริกซ์ที่ดีกว่าสถิติเดิมซึ่งอยู่มาตั้งแต่ปี **1969**
- ช่วยปรับขั้นตอนฝึก AI ให้เร็วขึ้น

ตัวอย่างสุดท้ายทำให้เห็นภาพง่ายที่สุด: AI ไม่ได้แค่ช่วยคนทำงาน แต่เริ่มช่วยปรับเครื่องมือที่ใช้สร้าง AI รุ่นต่อไปด้วย ใน [[three-learning-layers|กรอบการเรียนรู้สามชั้น]] นี่ต่างจากการจดบทเรียนไว้ใน memory เพราะตัวระบบกำลังช่วยปรับวิธีสร้าง AI รุ่นถัดไป

## AlphaEvolve ใช้ไม่ได้กับทุกงาน

วิธีนี้ต้องมีตัวตรวจที่ตอบได้ชัดว่า “ดีขึ้น” หรือ “แย่ลง” Code กับคณิตศาสตร์เหมาะ เพราะเครื่องรัน test และให้คะแนนได้

แต่งานอย่างตอบลูกค้า วางกลยุทธ์ หรือเขียนเรื่องให้น่าอ่าน ไม่มีคะแนนตายตัว ระบบจึงไม่รู้เองว่าคำตอบไหนดีกว่า ถ้าไม่มีคนช่วยตัดสิน

**ได้อะไร:** AlphaEvolve เก่งในงานที่ตรวจผลอัตโนมัติได้ ไม่ใช่หลักฐานว่า AI เรียนรู้เองได้ดีในทุกเรื่อง

## Demis Hassabis เสนอให้ตรวจ model ก่อนปล่อย

ใน [[framework-frontier-ai-dawning-new-age|A Framework for Frontier AI and the Dawning of a New Age]] Hassabis คาดว่า [[artificial-general-intelligence|Artificial General Intelligence หรือ AGI]] อาจมาในอีกไม่กี่ปี

AGI ในความหมายของเขาคือ AI ที่มีความสามารถทางความคิดกว้างใกล้มนุษย์ ไม่ได้เก่งแค่งานเดียว

เขาไม่ได้เสนอให้ปล่อยเทคโนโลยีวิ่งไปโดยไม่มีคนคุม กลับเสนอ [[frontier-ai-standards-body|หน่วยมาตรฐานสำหรับ Frontier AI]]

คำว่า Frontier AI ในที่นี้หมายถึง model ที่ความสามารถสูงจนเริ่มมีความเสี่ยงร้ายแรง หน่วยที่เสนอจะตรวจเรื่องอย่างการโจมตีระบบคอมพิวเตอร์ ความเสี่ยงด้านชีวภาพ การหลอกตัวตรวจ และการพยายามข้ามข้อห้าม ก่อนอนุญาตให้ปล่อย model

ตรงนี้ยังเป็น **ข้อเสนอ** หน่วยงานดังกล่าวยังไม่ได้ตั้งขึ้น และคำคาดการณ์ว่า AGI จะมาในอีกไม่กี่ปีก็ยังเป็นความเห็นของ Hassabis ไม่ใช่ข้อสรุปที่วงการเห็นตรงกัน

**ผลคือ:** DeepMind ปรากฏใน wiki ทั้งในฐานะทีมที่เร่งความสามารถของ AI และในฐานะต้นทางของข้อเสนอว่าควรสร้างกติกาให้ตามความสามารถนั้นทัน

## SynthID: watermark เนื้อหา AI

DeepMind สร้าง [[synthid|SynthID]] — วิธีฝัง signal ลับลงในเนื้อหาที่ AI generate ทั้งรูป วิดีโอ และข้อความ ฝั่งข้อความใช้ tournament sampling ตอน model เลือกคำ (ดู [[llm-text-watermarking]]) ทีมตีพิมพ์ผลใน Nature พร้อมการทดลอง live ใน Gemini ราว 20 ล้าน response ว่าผู้ใช้แยกไม่ออกและช้าลงไม่ถึง 1% แล้วเปิด reference implementation เป็น open source ให้คนทดสอบได้เอง

การเปิด code มีสองหน้า: โปร่งใสและตรวจสอบได้ แต่ทีมวิจัยภายนอกก็ใช้เวอร์ชันสาธารณะพิสูจน์ว่า paraphrase ล้าง mark ได้ 58/59 เคส (บน home version ไม่ใช่ระบบ production) — งานนี้ทำให้ SynthID เป็นตัวอย่างสาธารณะที่ชัดที่สุดของ text watermarking ที่ [[anthropic|Anthropic]] น่าจะเดินตามใน [[claude-text-watermarking-squintist|ข่าว Claude watermark]] (ยังเป็นการอนุมานของแหล่ง)

## Model ที่ตอบโจทย์ geometry ระดับ IMO

[[3blue1brown|3Blue1Brown]] (ช่อง YouTube สอนคณิตศาสตร์) เล่าใน [[never-been-better-time-to-go-into-math-3blue1brown|วิดีโอเรื่องอนาคตของคณิตศาสตร์]] ว่าราวปี 2023 DeepMind ปล่อย model ที่ตอบโจทย์ geometry ระดับ IMO (การแข่งขันคณิตศาสตร์โอลิมปิกระหว่างประเทศ) ได้ ตอนนั้นเขาเห็นว่าดูทำเฉพาะทางและใช้แรงค้น ไม่ตรงกับเจตนาของโจทย์ที่ต้องใช้ความคิดสร้างสรรค์ แต่ไม่กี่ปีต่อมา language model ทั่วไปก็แก้โจทย์ IMO ได้แล้ว

วิดีโอไม่ได้บอกชื่อ model wiki เดาว่าเป็น AlphaGeometry แต่ยังไม่ได้ตรวจ เขาเองก็ไม่แน่ใจเรื่องปี ("I want to say") เขาใช้เรื่องนี้เป็นตัวอย่างของหลัก "the position is overrated but the velocity is not" (ดู [[jagged-intelligence]])

**ได้อะไร:** ผลงานเฉพาะทางที่ดูไม่น่าตื่นเต้นในวันแรก อาจเป็นแค่จุดเริ่มของความสามารถที่ model ทั่วไปทำได้ในไม่กี่ปี

## Gemini Titanium: model ไซเบอร์ที่ให้ใช้เฉพาะคนผ่านการคัดกรอง

วันที่ 2026-12-16 DeepMind เปิดตัว [[gemini-titanium|Gemini Titanium]] model ที่ฝึกเฉพาะงาน cybersecurity ฝั่งป้องกัน ประกาศเขียนโดย Raluca Ada Popa (Distinguished Research Scientist ของ DeepMind) สรุปไว้ใน [[gemini-titanium-frontier-cyber-defense]]

Titanium หาช่องโหว่ เขียน exploit เพื่อพิสูจน์ ทำ pentest เขียน patch แกะ binary ช่วยทีม SecOps และโจมตีระบบ AI เพื่อหาจุดอ่อนได้ ทีม Chrome ใช้ผ่าน [[codemender|CodeMender]] แล้วเจอช่องโหว่ใหม่ใน Chromium 140 จุด ส่วนนักวิจัยภายนอก 5 รายลอง 48 ชั่วโมงเจอ zero-day กว่า 100 จุด (ตัวเลขที่ Google รายงานเอง)

เพราะใช้โจมตีได้ด้วย DeepMind จึงเปิดให้เฉพาะองค์กรที่ผ่าน tier Fairwind Beacon ของ [[fairwind-program|Fairwind Program]] ราคา $6 / $30 ต่อ 1 ล้าน token (input / output)

**ผลคือ:** DeepMind ขยับจากผู้เสนอให้ตรวจ model เสี่ยงก่อนปล่อย มาเป็นผู้ปล่อย model เสี่ยงเองภายใต้การคัดผู้ใช้ ดู [[vetted-access-cyber-models]]

## แยกให้ออกว่าอะไรคืออะไร

- ผลของ AlphaEvolve เป็นตัวเลขที่แหล่งข่าวอ้าง ต้องกลับไปดูงานวิจัยต้นทางก่อนใช้เป็นหลักฐานแข็ง
- AGI “อาจมาในอีกไม่กี่ปี” เป็นการคาดการณ์ของ Hassabis
- โลกที่ทรัพยากรเหลือเฟือเป็นภาพอนาคตที่เขาหวัง ไม่ใช่ผลลัพธ์ที่รับประกันแล้ว
- Frontier AI Standards Body เป็นแบบร่างของระบบกำกับ ไม่ใช่หน่วยงานที่มีอำนาจอยู่ตอนนี้
- ตัวเลขของ Gemini Titanium เป็นผลที่ Google และพาร์ตเนอร์รายงานเอง หลายชุดเป็น benchmark ภายใน
- model geometry ระดับ IMO มาจากความจำของ 3Blue1Brown ในวิดีโอ ไม่ได้ระบุชื่อหรือปีแน่นอน

**ได้อะไร:** อ่านงานของ DeepMind โดยแยก “ผลงานที่ทดลองแล้ว”, “คำคาดการณ์” และ “ข้อเสนอเชิงนโยบาย” ออกจากกัน

## See also

- [[three-learning-layers]]
- [[self-learning-for-agents-explained]]
- [[reward-hacking]]
- [[demis-hassabis]]
- [[artificial-general-intelligence]]
- [[frontier-ai-standards-body]]
- [[framework-frontier-ai-dawning-new-age]]
- [[synthid]]
- [[llm-text-watermarking]]
- [[never-been-better-time-to-go-into-math-3blue1brown]]
- [[gemini-titanium]]
- [[gemini-titanium-frontier-cyber-defense]]
- [[fairwind-program]]
- [[codemender]]
