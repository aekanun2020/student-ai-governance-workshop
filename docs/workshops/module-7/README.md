# Workshop Module 5: แผนดำเนินงาน AI Governance 30/60/90 วัน

เอกสารนี้ใช้สำหรับ Workshop Module 5 เพื่อเปลี่ยนช่องว่างด้าน AI Governance ให้เป็นแผนปฏิบัติการ 90 วันที่ระบุลำดับงาน เจ้าของ สิ่งที่ต้องพึ่งพา หลักฐาน จุดตัดสินใจ และผลลัพธ์ที่ตรวจสอบได้

แผนต้องเริ่มจากบริบทและความเสี่ยงจริงขององค์กร ไม่ใช่ถือว่าทุกรายการต้องทำด้วยความเข้มเท่ากัน ระยะ 30/60/90 วันเป็นกลไกจัดลำดับของหลักสูตร ไม่ใช่กรอบเวลาบังคับที่ NIST หรือ ISO กำหนดให้ทุกองค์กรใช้เหมือนกัน

## หลักการจัดลำดับ

- **0–30 วัน — Establish visibility and mandate:** ทำให้องค์กรเห็นขอบเขต AI มีเจ้าของ มีอำนาจสั่งการ และป้องกันความเสียหายเร่งด่วน
- **31–60 วัน — Design and pilot:** ออกแบบนโยบาย วิธีประเมิน Controls หลักฐาน และทดลองกับกรณีใช้งานจริง
- **61–90 วัน — Operationalize and decide:** ฝังงานในกระบวนการเดิม ตัดสินใจจากความเสี่ยงคงเหลือ และกำหนดวงจรติดตามปรับปรุง

## ตารางแผนดำเนินงาน 10 แผน

| ลำดับ | แผน | 0–30 วัน | 31–60 วัน | 61–90 วัน | เจ้าภาพหลักที่แนะนำ | หลักฐานเมื่อเสร็จ | NIST AI RMF ที่เกี่ยวข้อง |
|---:|---|---|---|---|---|---|---|
| 1 | **โครงสร้างกำกับ บทบาท และอำนาจตัดสินใจ** | แต่งตั้ง Executive Sponsor และ Working Group; ระบุเจ้าของกระบวนการ; กำหนดอำนาจอนุมัติ หยุด ยกระดับ และยอมรับความเสี่ยง | จัดทำ TOR/RACI; กำหนด Decision Gate, quorum, escalation และ exception route; ทดลองประชุมตัดสินใจหนึ่งกรณี | อนุมัติโครงสร้างถาวร; ฝังบทบาทในคณะกรรมการและกระบวนการเดิม; เปิด Decision Log และรอบรายงานผู้บริหาร | Governing Body / Executive Sponsor | Charter/TOR, RACI, Delegation of Authority, Decision Log และรายงานการประชุม | **GOVERN** 1–3, 5–6 |
| 2 | **ขอบเขต ทะเบียน AI และการมองเห็นวงจรชีวิต** | นิยาม AI และขอบเขตการรายงาน; สำรวจระบบ เครื่องมือ ผู้ให้บริการ และ Shadow AI; ระบุ Owner และสถานะวงจรชีวิตเบื้องต้น | สร้าง AI Inventory ขั้นต่ำ; เชื่อมข้อมูลวัตถุประสงค์ ผู้ได้รับผลกระทบ ข้อมูล รุ่น ผู้ขาย และระดับความเสี่ยง; ให้ Owner รับรองข้อมูล | เชื่อมทะเบียนกับ Procurement, Application/Asset Register และ Change Management; กำหนดรอบยืนยันและเกณฑ์เลิกใช้ | AI Governance Office / IT Portfolio / Procurement | AI Inventory ที่มี Owner และสถานะยืนยัน, Data Dictionary, รอบทบทวน และรายการระบบไม่ทราบเจ้าของ | **GOVERN** 1.5, 4; **MAP** 1–5 |
| 3 | **นโยบาย กฎหมาย จริยธรรม และข้อกำหนดการใช้ AI** | รวบรวมกฎหมาย สัญญา นโยบาย และพันธกรณีที่ใช้จริง; ออก Interim Rules สำหรับการใช้ GenAI ข้อมูลอ่อนไหว เครื่องมือที่อนุญาต และการรายงานเหตุ | ร่าง Policy v0.9 จากความเสี่ยงและบทบาทจริง; รับความเห็นจากกฎหมาย ความเสี่ยง ความมั่นคงปลอดภัย ข้อมูล จัดซื้อ HR และหน่วยธุรกิจ; กำหนด exception process | ปรับ Policy v1.0; เสนอผู้มีอำนาจอนุมัติ; ประกาศใช้ เชื่อมกับมาตรฐาน/ขั้นตอน และกำหนดรอบทบทวน | Policy Owner / Legal / Compliance | Obligation Register, Policy v1.0, บันทึกข้อคิดเห็นและการอนุมัติ, Exception Register และ Communication Record | **GOVERN** 1, 3, 6 |
| 4 | **MAP: การประเมินผลกระทบและ Inherent Risk** | กำหนดบริบท วัตถุประสงค์ ผู้ได้รับผลกระทบ สถานการณ์ความเสียหาย และเกณฑ์ Likelihood/Impact; ประเมิน **Inherent Risk ก่อน Controls** ของระบบสำคัญ | สร้างแบบคัดกรองและ AI Impact/Risk Assessment; ทดลองกับกรณีความเสี่ยงสูง; ทดสอบความสม่ำเสมอของผู้ประเมินและจุดยกระดับ | อนุมัติเกณฑ์ Tiering; ฝังการประเมินที่ Intake, Procurement, Design และ Change Gate; กำหนดเหตุการณ์ที่ต้องประเมินใหม่ | Enterprise Risk / Business Owner / Impact Assessment Lead | Scoping Record, Stakeholder/Harm Analysis, Inherent Risk Rating พร้อมเหตุผล, Risk Tier และ Reassessment Trigger | **MAP** 1–5 |
| 5 | **การออกแบบและนำ Controls ไปใช้** | จับคู่ Inherent Risk กับมาตรการเร่งด่วน; ระบุ Control Owner และข้อจำกัดการใช้; หยุดหรือจำกัดกรณีที่ยังไม่มีมาตรการจำเป็น | ออกแบบ Control Library ตามวงจรชีวิต ครอบคลุมข้อมูล ความเป็นธรรม Human Oversight เอกสาร ความมั่นคงปลอดภัย ผู้ขาย เหตุการณ์ และการเลิกใช้; ทดลองกับระบบสำคัญ | ฝัง Controls ใน SDLC, MLOps, Procurement และ Operations; กำหนด Control Test, exception และ remediation workflow | Control Owners / Security / Data / Engineering / Procurement | Control Matrix, Requirement-to-Control Traceability, Design/Implementation Evidence, Exception และ Remediation Record | **GOVERN**, **MAP**, **MANAGE** 1–3 |
| 6 | **MEASURE: TEVV และการประกันคุณภาพหลักฐาน** | ระบุ Claim/Requirement ที่ต้องพิสูจน์; ทำ Evidence Inventory; ประเมิน **Evidence Risk** เช่น หลักฐานไม่มี ไม่ตรงคำกล่าวอ้าง ไม่น่าเชื่อถือ ไม่เป็นปัจจุบัน หรือย้อนรอยไม่ได้ | จัดทำ TEVV Plan และเกณฑ์ผ่าน; ทดสอบประสิทธิภาพ ความทนทาน ความเป็นธรรม ความเป็นส่วนตัว ความปลอดภัย และ Human Oversight ตามบริบท; ให้ผู้ทบทวนอิสระตรวจหลักฐานสำคัญ | ดำเนิน Control Effectiveness Testing; ปิดช่องว่างหลักฐาน; จัด Evidence Pack ที่เชื่อม Claim–Method–Result–Limitation–Owner และกำหนดรอบทดสอบซ้ำ | Model Risk / QA / Validation / Internal Control | TEVV Plan/Report, Test Dataset Record, Threshold/Acceptance Criteria, Evidence Quality Assessment, Limitation และ Independent Review | **MEASURE** 1–4 |
| 7 | **Risk Re-estimation, Residual Risk และการตัดสินใจ** | กำหนดผู้มีอำนาจยอมรับความเสี่ยงและ Decision Options: อนุมัติแบบมีเงื่อนไข จำกัดใช้ แก้ไข ยกระดับ หรือไม่อนุมัติ | ประเมินความเสี่ยงหลังใช้ Controls โดยอาศัยผล MEASURE; บันทึกความไม่แน่นอน ช่องว่างหลักฐาน และข้อสมมติ; ทดลอง Decision Gate | อนุมัติหรือปฏิเสธตาม **Residual Risk**; บันทึกเหตุผล เงื่อนไข วันหมดอายุ ตัวชี้วัด และ Trigger ที่ทำให้ต้องทบทวนใหม่ | Accountable Executive / Risk Acceptance Authority | Risk Register ที่แสดง Inherent–Control–Residual Risk, Decision Record, Conditional Approval และ Risk Acceptance | **MEASURE** 4; **MANAGE** 1–3 |
| 8 | **การติดตาม เหตุการณ์ การเปลี่ยนแปลง และการเลิกใช้** | นิยามเหตุ AI ช่องทางรายงาน เจ้าของเหตุ เกณฑ์ความรุนแรง อำนาจหยุด และหลักฐานที่ต้องเก็บ; ระบุระบบที่ต้องติดตามเร่งด่วน | กำหนด KPI/KRI, drift/failure thresholds, playbook, change trigger และเกณฑ์ทบทวน; ซ้อม tabletop exercise | เปิด monitoring และ incident workflow; เชื่อมกับ Change Management/BCP; ทบทวนเหตุและ Near Miss; กำหนด retrain, rollback, suspension และ retirement criteria | Operations / Incident Response / Business Owner | Monitoring Dashboard, Alert Threshold, Incident/Change Log, Exercise Report, Post-incident Review และ Retirement Plan | **MEASURE** 2; **MANAGE** 2–4 |
| 9 | **สมรรถนะ การสื่อสาร และการนำไปใช้** | แบ่งกลุ่มผู้เรียนตามบทบาท; แจ้ง Interim Rules และช่องทางขอคำปรึกษา/รายงานเหตุ; วัดความเข้าใจตั้งต้น | สร้าง Role-based Training สำหรับ Board, Owner, Developer, Validator, Procurement และ End User; ทดลองกับกลุ่มเป้าหมาย | บังคับใช้การฝึกก่อนรับบทบาทสำคัญ; ประเมินความสามารถจากงานจริง; ติดตาม adoption, bypass และคำถามที่เกิดซ้ำ | HR/L&D / Communications / AI Governance Office | Competency Matrix, Training Content/Attendance/Assessment, Communication Plan และ Adoption Metrics | **GOVERN** 2.2, 4; **MANAGE** 4 |
| 10 | **AIMS การตรวจประเมินและการปรับปรุงต่อเนื่อง** | กำหนดขอบเขต AI Management System, วัตถุประสงค์ ตัวชี้วัด baseline และรายการเอกสาร/หลักฐานที่ต้องควบคุม | ทำ Gap Review และ Internal Control Review; กำหนด audit universe, management review input, nonconformity และ corrective-action process | ดำเนิน Internal Audit/Readiness Review รอบแรก; ประชุม Management Review; อนุมัติ Corrective Action และ Roadmap รอบถัดไป | AIMS Owner / Internal Audit / Management Review Body | AIMS Scope/Objectives, Audit/Review Report, Findings, Corrective Action Log, Management Review และ Improvement Backlog | **GOVERN** ครอบคลุม; วงจร **MAP–MEASURE–MANAGE** |

## ตำแหน่งของ Inherent Risk และ Evidence Risk

- **Inherent Risk อยู่ในแผน 4 — MAP:** ประเมินความเสี่ยงก่อนพิจารณาประสิทธิผลของ Controls เพื่อไม่ให้การมีเอกสารหรือมาตรการที่ยังไม่พิสูจน์แล้วทำให้ระดับความเสี่ยงต่ำลงก่อนเวลา
- **Evidence Risk อยู่ในแผน 6 — MEASURE:** ตรวจความเสี่ยงที่หลักฐานอาจไม่เพียงพอ ไม่เกี่ยวข้อง ไม่น่าเชื่อถือ ไม่เป็นปัจจุบัน หรือย้อนรอยไม่ได้ ก่อนนำผลไปสนับสนุนการประเมิน Control Effectiveness และ Residual Risk
- คำว่า **Evidence Risk** ในตารางนี้เป็นภาษาสังเคราะห์เพื่อการสอน ไม่ใช่ชื่อหมวดอย่างเป็นทางการของ NIST AI RMF โดยตรง แต่ใช้ทำให้หน้าที่ของ MEASURE และข้อจำกัดของหลักฐานปรากฏชัดใน Roadmap

## ข้อมูลขั้นต่ำของแต่ละ Action

| ฟิลด์ | คำถามที่ต้องตอบ |
|---|---|
| Gap / Risk Link | งานนี้แก้ช่องว่างหรือสถานการณ์ความเสียหายใด |
| Action | ต้องลงมือทำอะไร โดยใช้คำกริยาที่ตรวจสอบได้ |
| Owner / Accountable | ใครลงมือ และใครรับผิดชอบผลสุดท้าย |
| Dependency | ต้องรอข้อมูล ระบบ คน งบประมาณ หรือคำตัดสินใจใด |
| Milestone / Evidence | ใช้อะไรยืนยันว่างานเสร็จและย้อนรอยได้ |
| Decision Gate | ใครต้องตัดสินใจเรื่องใด และเมื่อใด |
| Success Measure | รู้ได้อย่างไรว่าความเสี่ยงลดหรือความพร้อมเพิ่ม ไม่ใช่เพียงผลิตเอกสารเสร็จ |
| Status / Due Date | สถานะล่าสุดและกำหนดแล้วเสร็จคืออะไร |

## เกณฑ์ตรวจ Roadmap ก่อนส่ง

- [ ] ทุกแผนย้อนกลับไปยัง Gap, Requirement, Risk หรือผลกระทบที่พบจริง
- [ ] Inherent Risk ถูกประเมินใน MAP ก่อนให้เครดิต Controls
- [ ] Claims และ Controls สำคัญมีแผน TEVV และการประเมินคุณภาพหลักฐานใน MEASURE
- [ ] Residual Risk อาศัยผลของ Controls และหลักฐาน ไม่ใช่ความเห็นลอย ๆ
- [ ] งานสำคัญมี Owner, Accountable, Dependency, Evidence และ Decision Gate
- [ ] แผนมีทั้งการป้องกันความเสียหายเร่งด่วน การสร้างความสามารถ และการฝังในกระบวนการเดิม
- [ ] รายการที่ทำไม่ทัน 90 วันไม่ถูกซ่อน แต่มีเจ้าของ คำตัดสินใจ และแผนระยะถัดไป
- [ ] ผู้มีอำนาจอนุมัติสามารถเลือกดำเนินการต่อแบบมีเงื่อนไข จำกัดใช้ แก้ไข ยกระดับ หรือหยุดได้

## ขอบเขตและที่มา

- เนื้อหา Module 5 และกลไก 30/60/90 วันอ้างอิงจากหนังสือหน้า 26–28, 37, 40–41
- การเปรียบเทียบ Current/Target Profile เพื่อระบุช่องว่างและพัฒนา Action Plan สอดคล้องกับ NIST AI RMF Profiles แต่ NIST ไม่กำหนดรูปแบบตารางหรือระยะ 30/60/90 วัน
- การจัดวาง Inherent Risk ใน MAP, การตรวจหลักฐานใน MEASURE และการนำผลไปตัดสิน Residual Risk ใน MANAGE เป็นการเชื่อมกระบวนการเพื่อการสอน โดยต้องปรับเกณฑ์ เจ้าของ และหลักฐานตามบริบทองค์กร
- ตาราง 10 แผนนี้เป็นเครื่องมือของหลักสูตร ไม่ใช่ข้อรับรองว่าองค์กรปฏิบัติตาม NIST AI RMF หรือ ISO/IEC 42001 ครบถ้วน
