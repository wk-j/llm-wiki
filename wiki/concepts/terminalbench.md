---
title: TerminalBench
type: concept
tags: [benchmark, agents, terminal, evaluation]
created: 2026-04-28
updated: 2026-12-04
sources: [mario-zechner-pi-agent.md, freehand-bitter-lesson-agent-harnesses.md]
---

# TerminalBench / เทอร์มินัลเบนช์

**TerminalBench** เป็นเกณฑ์วัดประสิทธิภาพ (Benchmark) และระบบประเมิน (Evaluation harness) สำหรับ AI Agents ที่ทำงานผ่าน Terminal

## ลักษณะการทดสอบ

TerminalBench ไม่ได้ทดสอบแค่การเขียน code แต่ทดสอบความสามารถในการ "ใช้คอมพิวเตอร์" (Computer use) ในภาพรวม:
- **82+ Tasks**: ครอบคลุมตั้งแต่การตั้งค่าระบบ, การแก้ปัญหาเน็ตเวิร์ก, ไปจนถึงการเขียนโปรแกรมที่ซับซ้อน
- **Agent + Model**: การวัดผลจะทำเป็นคู่ (Harness + Model) เช่น `pi + Claude 4.5` เพื่อดูว่าตัวครอบ (Harness) ไหนช่วยรีดประสิทธิภาพของโมเดลออกมาได้ดีที่สุด
- **Diverse Scenarios**: มีโจทย์ตั้งแต่ระดับง่ายไปจนถึงระดับที่ต้องใช้การวางแผนหลายขั้นตอน (Multi-step planning)

## ความสำคัญ

เป็นตัวชี้วัดที่ทำให้วงการเห็นว่าความเรียบง่าย (Minimalism) อย่างใน [[terminus-agent]] หรือ [[pi-agent]] สามารถให้ผลลัพธ์ที่ดีกว่าเครื่องมือที่ซับซ้อนแต่จัดการ context ได้ไม่ดี

## Terminal-Bench 4 ในเปเปอร์ Freehand (2026-12)

จำนวน "82+ tasks" ด้านบนมาจากแหล่งช่วงเมษายน 2026 เรื่อง [[pi-agent|pi]]. คนละชุดกับที่ [[freehand-bitter-lesson-agent-harnesses|เปเปอร์ Freehand]] ใช้ในเดือนธันวาคม.

ในเปเปอร์นั้น Terminal-Bench 4 คือ 63 งาน systems/security ที่ผ่านการตรวจแล้ว วัดห้ารอบ. ผู้เขียนรายงานว่า harness ยังขยับคะแนนได้มาก: บน model แนวหน้า [[freehand|Freehand]] นำ harness ของค่ายเจ้าของ model แต่บน model ชั้นรองลำดับกลับด้าน. มีอีกชุดชื่อ Terminal-Bench Science อีก 70 งาน ซึ่งไม่ใช่ Terminal-Bench 4. ตัวเลขเป็นผลที่ผู้เขียนวัดเอง.

**ได้อะไร:** เวลาอ่านคะแนน Terminal-Bench ต้องรู้ทั้งรุ่นของชุดข้อสอบ, model, และ harness. ชื่อใกล้กันไม่ได้แปลว่าเป็นตารางเดียวกัน.

## ดูเพิ่ม

- [[terminus-agent]]
- [[pi-agent]]
- [[arena-ai]] — ระบบวัดผลอีกแบบที่เน้นการโหวตจากคน
- [[freehand]]
- [[freehand-bitter-lesson-agent-harnesses]]
