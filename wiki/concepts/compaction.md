---
title: Compaction
type: concept
tags: [ai, context-management, claude-code, productivity]
created: 2026-04-16
updated: 2026-12-04
sources: [Using Claude Code Session Management & 1M Context.md, matt-pocock-dumb-zone-compaction.md, components-of-agent-memory-anthropic.md, freehand-bitter-lesson-agent-harnesses.md]
---

# Compaction / การย่อประวัติการสนทนา

เทคนิคการจัดการ session ที่ **บทสนทนาที่ยาวจะถูกสรุปให้เป็นตัวแทนที่สั้นลง** โดยแทนที่ประวัติทั้งหมดด้วยบทสรุปนั้นเพื่อให้สามารถทำงานต่อจากบนนั้นได้ ใน [[claude-code|Claude Code]] สามารถเรียกใช้ได้ด้วยคำสั่ง `/compact` หรือทำงานโดยอัตโนมัติเมื่อใกล้ถึงขีดจำกัดของ context

## วิธีการทำงาน

Claude จะอ่านประวัติ session ปัจจุบัน, สร้างบทสรุปของสิ่งที่เกิดขึ้น (การตัดสินใจที่ทำไป, ไฟล์ที่อ่าน, แนวทางที่ลอง, สถานะปัจจุบัน), และแทนที่ประวัติข้อความด้วยบทสรุปนั้น บทสรุปโดยทั่วไปจะมี token น้อยกว่าต้นฉบับมาก — เป็นการลดน้ำหนักในขณะที่ (ตามหลักการ) ยังคงรักษาสัญญาณที่เกี่ยวข้องกับงานไว้

## Manual vs. Autocompact

**Manual (`/compact`):** มนุษย์เป็นผู้เรียกใช้โดยเจตนา สามารถส่งคำสั่งเพื่อชี้นำว่าจะเก็บอะไรไว้ได้: `/compact focus on the auth refactor, drop the test debugging` ทำให้ได้บทสรุปที่ตรงเป้าหมายมากขึ้น

**Autocompact:** ทำงานโดยอัตโนมัติเมื่อ context window ใกล้จะเต็ม ณ จุดนี้โมเดลจะอยู่ในช่วงที่*อ่อนแอที่สุด* (เกิด [[context-rot]] สูงสุด) ทิศทางจะถูกอนุมานโดยไม่มีคำสั่ง — คุณภาพของบทสรุปขึ้นอยู่กับว่างานที่ผ่านมาคาดเดาได้ง่ายเพียงใด

## อะไรทำให้การย่อไม่ดี

การย่อจะล้มเหลวเมื่อโมเดลไม่สามารถคาดเดาได้ว่าอะไรจะมีความสำคัญต่อไป ตัวอย่างคลาสสิก: autocompact ทำงานหลังจาก session การดีบักที่ยาวนาน; ข้อความถัดไปอ้างถึง "that other warning in bar.ts" โมเดลได้ทิ้งมันไปเพราะน้ำหนักของ session อยู่ที่การดีบัก ไม่ใช่คำเตือน วิธีแก้คือ **ย่อเชิงรุก** — ก่อนที่ window จะบังคับ — และบอก Claude อย่างชัดเจนว่าอะไรสำคัญ

## Compact vs. Clear

Compaction และ `/clear` ทั้งคู่ลดน้ำหนักของ context แต่ต่างกันที่ใครเป็นคนทำงาน:

| | `/compact` | `/clear` |
|---|---|---|
| **ใครสรุป** | Claude | มนุษย์ |
| **สิ่งที่เก็บไว้** | สิ่งที่ Claude ตัดสินว่าเกี่ยวข้อง | สิ่งที่มนุษย์เลือกที่จะเขียนลงไป |
| **ความพยายาม** | ต่ำ | สูงกว่า |
| **ความแม่นยำ** | สูญเสียข้อมูล; ขึ้นอยู่กับวิจารณญาณของ model | แม่นยำ; ขึ้นอยู่กับวิจารณญาณของมนุษย์ |
| **เหมาะสำหรับ** | การทำงานเดิมต่อ | การเริ่มงานใหม่ที่แตกต่าง; การส่งมอบงานที่สำคัญ |

## การชี้นำการย่อ

ส่งคำสั่งแบบ inline: `/compact focus on X, ignore Y` มีประโยชน์ในการตัด output ของ tool ที่ไม่เกี่ยวข้องจำนวนมาก (เช่น log การรันเทส, dump การอ่านไฟล์) ในขณะที่ยังคงรักษาการตัดสินใจและสถานะปัจจุบันไว้

## Compact ที่ phase boundary

[[matt-pocock|Matt Pocock]] เสนอ pattern ใน [[matt-pocock-dumb-zone-compaction]]: ถ้า agent ทำเรื่องโง่ใน session ยาว ให้ `/rewind` กลับไปก่อนจุดพลาด แล้ว `/compact` ก่อนลองใหม่. วิธีนี้ทำให้เห็น [[dumb-zone|dumb zone]] ชัดมาก เพราะรอบใหม่มักดูฉลาดขึ้นเมื่อกิ่งที่ผิดและ noise ถูกเอาออกจาก active context.

จุดสำคัญคือ compact ควรทำที่ **phase boundary** เช่น หลัง research จบ, หลัง debug เจอสาเหตุ, หรือหลังตัดสิน architecture แล้ว. ถ้า compact กลางความสับสน summary อาจเก็บ assumption ผิดและทิ้ง signal สำคัญ.

ได้อะไร: `/compact` ที่ดีไม่ใช่แค่ลด token. มันเปลี่ยน transcript รก ๆ ให้เป็น task state ที่ agent ใช้ต่อได้.

## ต่างจาก memory ที่ใช้ข้าม session อย่างไร

[[components-of-agent-memory-anthropic|Anthropic แยกสองเรื่องนี้ไว้ชัดในบทความเดือน พ.ย. 2026]]: compaction ย่อประวัติเพื่อทำงานเดิมต่อ ส่วน agent memory ในบทความหมายถึงความรู้จากประสบการณ์ที่เก็บให้ session อื่นใช้ได้ ความรู้แบบหลังอาจผ่าน [[dreaming|การทบทวนเบื้องหลัง]] แล้วจัดลง [[agent-memory-hierarchy|memory หลายชั้น]]

**ได้อะไร:** เวลาออกแบบระบบต้องตัดสินใจทั้งว่าจะส่งต่องานค้างอย่างไร และจะเก็บบทเรียนใดไว้ใช้กับงานถัดไป

## ให้ model ตัด transcript เอง แทนการยิงตามเปอร์เซ็นต์ (Freehand, 2026-12)

[[freehand-bitter-lesson-agent-harnesses|เปเปอร์ Freehand]] แยกการย่ออัตโนมัติตามเพดาน window ออกจากงานที่ model ทำเอง. Harness ที่เขา audit เช่น Codex, Claude Code, Pi, และ OpenCode เก็บประวัติแบบต่อท้าย แล้วค่อยสรุปเมื่อ context ใกล้เต็ม. [[freehand|Freehand]] เขียนประวัติลง `transcript.json` ให้ model ตัด ย่อ หรือจัดใหม่ผ่าน bash และโชว์ขนาด context กับค่าใช้จ่ายทุกเทิร์นโดยไม่สั่งให้ตัด.

ใน ablation บน GPT-6-astra การถอดวิธีนี้แล้วใส่การสรุปที่ 90% ไม่ขยับคะแนนบน Agents' Last Exam และ Terminal-Bench 4 แต่ทำให้ค่าใช้จ่ายต่องานสูงขึ้น. บนงานสั้นอย่าง AutomationBench model ไม่แตะ history เกือบทุกงาน. บนงานยาวอย่าง Terminal-Bench Science และงาน GUI มันตัดตรงรอยต่อของงานย่อย หรือลบภาพที่ดูจบแล้ว. ตัวเลขเป็นผลที่ผู้เขียนวัดเอง.

**ได้อะไร:** การย่อตามเปอร์เซ็นต์กับให้ model เลือกเองไม่ใช่ปุ่มเดียวกัน. ในเปเปอร์นี้ปุ่มหลังช่วยเรื่องเงินบนงานยาว มากกว่าช่วยเรื่องคะแนน.

## ดูเพิ่ม

- [[dumb-zone]]
- [[context-rot]]
- [[claude-code-session-management]]
- [[claude-code]]
- [[advisor-strategy]]
- [[freehand]]
- [[freehand-bitter-lesson-agent-harnesses]]
