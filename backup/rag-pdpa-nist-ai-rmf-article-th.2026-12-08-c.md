# จาก Rubric สู่การตัดสินใจ: บริหารความเสี่ยง RAG–PDPA ด้วย NIST AI RMF ทั้ง 4 Functions

> **หมายเหตุเมื่อ 7 ธันวาคม 2026:** บทความนี้ใช้ระบบ RAG–PDPA ที่สมมติขึ้นเพื่ออธิบายวิธีคิด ตัวเลขทุกตัวในบทความ เช่น Faithfulness 0.88 และ 0.95 และคะแนนใน Risk Matrix เป็นตัวเลขตัวอย่าง ตัวเลขเหล่านี้ไม่ใช่ผลวัดของระบบ “ถาม PDPA” ที่ผู้เรียนพิมพ์ถามเองในห้องเรียน ข้อเท็จจริงของระบบจริงอยู่ใน[หน้ากรณีจริง: ระบบ “ถาม PDPA”](../cases/ask-pdpa-real-system-th.md) ผู้เรียนใช้บทความนี้เป็นวิธีคิด แล้วใช้หน้ากรณีจริงกับสิ่งที่เห็นเองเป็นข้อมูล ฉบับก่อนแก้อยู่ใน `backup/rag-pdpa-nist-ai-rmf-article-th.2026-12-07.md`
>
> **หมายเหตุเมื่อ 8 ธันวาคม 2026:** บทความนี้ถูกแก้ 3 เรื่องเพื่อให้ตรงกับสไลด์ Part 1 เรื่องแรก คำว่า Exposure ที่เคยหมายถึงปริมาณการใช้งาน ถูกเปลี่ยนเป็นคำว่า “ปริมาณและความถี่การใช้งาน” ทั้ง 5 ที่ เรื่องที่สอง หัวข้อ 5 เพิ่มคำว่า Risk Exposure ซึ่งหลักสูตรใช้เรียกระดับความเสี่ยง เรื่องที่สาม หัวข้อ 6 และบทสรุปบอกให้ตรงกันว่า Residual Risk ถูกประเมินและบันทึกที่ใด ฉบับก่อนแก้อยู่ใน `backup/rag-pdpa-nist-ai-rmf-article-th.2026-12-08.md` ในวันเดียวกัน หัวข้อ 5 เพิ่มย่อหน้าใต้ตารางตัวอย่างอีกหนึ่งย่อหน้า เพื่อบอกว่าแถวใดเป็นงานประเมินและแถวใดเป็นการตัดสินใจของ MANAGE ฉบับก่อนเพิ่มย่อหน้านี้อยู่ใน `backup/rag-pdpa-nist-ai-rmf-article-th.2026-12-08-b.md`

## บทนำ

สมมติว่าองค์กรต้องการสร้างผู้ช่วยตอบคำถามเกี่ยวกับพระราชบัญญัติคุ้มครองข้อมูลส่วนบุคคล หรือ PDPA โดยใช้ Retrieval-Augmented Generation (RAG) ระบบจะรับคำถามจากผู้ใช้ ค้นข้อความจากเอกสารกฎหมายหรือเอกสารที่องค์กรอนุมัติ แล้วส่งบริบทที่ค้นได้ให้โมเดลภาษาสร้างคำตอบ

เมื่อมองเพียงด้านเทคนิค โจทย์อาจดูเหมือนเป็นเรื่องการเลือก embedding model การแบ่ง chunk การตั้งค่า top-k การเขียน prompt และการประเมินคำตอบด้วย RAGAS หรือ DeepEval แต่เมื่อระบบถูกนำมาใช้ในบริบทที่เกี่ยวข้องกับกฎหมาย คำถามสำคัญไม่ได้มีเพียงว่า “ระบบตอบได้ดีเพียงใด” หากยังรวมถึง “ใครได้รับผลกระทบหากระบบตอบผิด” “องค์กรยอมรับความผิดพลาดได้แค่ไหน” “ใครมีอำนาจอนุมัติ” และ “เมื่อผลทดสอบไม่ผ่านต้องทำอะไรต่อ”

นี่คือเหตุผลที่สไลด์ “ตัวอย่าง RAG–PDPA: เดินครบ 4 Functions” วางระบบเดียวกันลงใน NIST AI Risk Management Framework (AI RMF) ผ่าน 4 Functions ได้แก่ GOVERN, MAP, MEASURE และ MANAGE สี่ส่วนนี้ไม่ใช่ขั้นตอนสร้างซอฟต์แวร์ตามลำดับแบบน้ำตก และไม่ใช่ checklist ที่ทำครั้งเดียวแล้วจบ แต่เป็นวงจรบริหารความเสี่ยงที่เชื่อมบริบท หลักฐาน การตัดสินใจ และการติดตามเข้าด้วยกัน

แก่นของทั้งหน้าอธิบายได้ด้วยประโยคเดียวว่า:

> GOVERN กำหนดกติกาและอำนาจตัดสินใจ MAP ทำให้เห็นว่าอะไรอาจผิดและส่งผลต่อใคร MEASURE สร้างหลักฐานว่าความเสี่ยงนั้นเกิดได้มากน้อยเพียงใด ส่วน MANAGE ใช้หลักฐานดังกล่าวเลือกมาตรการและตัดสินว่าจะอนุมัติ จำกัด ระงับ หรือยุติระบบ

เอกสาร [NIST AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) ระบุว่า GOVERN เป็นกลไกครอบคลุมอีกสาม Functions และการดำเนินงานควรเป็นวงจรต่อเนื่องตลอดอายุของระบบ ผู้ใช้กรอบสามารถย้อนกลับไปมาระหว่าง MAP, MEASURE และ MANAGE ตามความเปลี่ยนแปลงของบริบท ระบบ ข้อมูล และความเสี่ยงได้

---

## 1. GOVERN: ก่อนวัดความเสี่ยง ต้องรู้ก่อนว่าใครเป็นผู้กำหนดกติกา

GOVERN ไม่ได้เริ่มจากการเลือก metric แต่เริ่มจากการกำหนดขอบเขต ความรับผิดชอบ และอำนาจตัดสินใจขององค์กร เพราะแม้ทีมเทคนิคจะวัด Faithfulness ได้อย่างแม่นยำเพียงใด คะแนนนั้นก็ยังไม่มีความหมายเชิงการบริหาร หากองค์กรไม่เคยกำหนดว่าอะไรถือว่ายอมรับได้ ใครต้องรับผิดชอบ และใครมีอำนาจสั่งหยุดระบบ

สำหรับ RAG–PDPA องค์กรควรกำหนดอย่างน้อยเรื่องต่อไปนี้

- ระบบมีไว้เพื่อให้ข้อมูลทั่วไป ค้นเอกสาร หรือให้คำแนะนำทางกฎหมาย
- ผู้ใช้เป็นบุคลากรภายใน เจ้าหน้าที่คุ้มครองข้อมูลส่วนบุคคล ผู้บริหาร หรือประชาชนทั่วไป
- แหล่งข้อมูลใดได้รับอนุมัติให้ระบบใช้ตอบคำถาม
- คำถามประเภทใดระบบตอบได้ ตอบไม่ได้ หรือต้องส่งต่อผู้เชี่ยวชาญ
- ใครเป็น Use Case Owner และใครรับผิดชอบด้านกฎหมาย ความเป็นส่วนตัว ความมั่นคงปลอดภัย และเทคโนโลยี
- ใครมีอำนาจอนุมัติแบบใช้งานเต็มรูปแบบ อนุมัติแบบมีเงื่อนไข ระงับ หรือยุติระบบ
- Risk Tolerance ขององค์กรอยู่ที่ระดับใด
- เหตุการณ์หรือผลทดสอบประเภทใดเป็น Stop Criteria

ผลลัพธ์ของ GOVERN จึงไม่ควรเป็นเพียงข้อความเชิงหลักการ เช่น “องค์กรจะใช้ AI อย่างรับผิดชอบ” แต่ต้องเป็นกติกาที่นำไปปฏิบัติและตรวจสอบได้ เช่น Approved Scope, Decision Rights, Escalation Path, Risk Acceptance Authority และ Stop Criteria

ตัวอย่างข้อกำหนดอาจเขียนว่า:

> ระบบ RAG–PDPA ใช้สำหรับช่วยค้นและสรุปข้อมูลจากเอกสารที่องค์กรอนุมัติเท่านั้น ห้ามใช้ตัดสินสิทธิของบุคคลโดยอัตโนมัติ คำตอบที่อาจก่อให้เกิดผลทางกฎหมายต้องผ่านผู้เชี่ยวชาญก่อนนำไปดำเนินการ และผู้มีอำนาจรับความเสี่ยงคงเหลือต้องลงนามก่อนเปิดใช้งาน

ข้อกำหนดลักษณะนี้ทำหน้าที่เป็นสะพานเชื่อมจาก Policy ไปยัง MAP, MEASURE และ MANAGE เพราะทำให้ทีมรู้ว่าจะต้องประเมินความเสี่ยงใด ใช้หลักฐานอะไร และใครเป็นผู้ตัดสินผลสุดท้าย

---

## 2. MAP: เปลี่ยนคำว่า “AI อาจตอบผิด” ให้เป็น Risk Scenario ที่ตรวจสอบได้

คำว่า “AI อาจ hallucinate” กว้างเกินกว่าจะบริหารความเสี่ยงได้ MAP จึงต้องนำระบบไปวางในบริบทจริงแล้วระบุให้ได้ว่า ความผิดพลาดชนิดใดอาจเกิดขึ้น เกิดกับใคร และก่อให้เกิดผลกระทบอย่างไร

### 2.1 ทำความเข้าใจผู้ใช้และบริบทการใช้งาน

ระบบที่ใช้โดยเจ้าหน้าที่กฎหมายภายในกับระบบที่เปิดให้ประชาชนทั่วไปใช้ อาจใช้โมเดลและฐานข้อมูลเดียวกัน แต่มีความเสี่ยงไม่เท่ากัน ผู้เชี่ยวชาญอาจตรวจพบคำตอบที่ผิดได้ง่ายกว่า ขณะที่ประชาชนอาจเชื่อและนำคำตอบไปดำเนินการทันที ระดับความสามารถของผู้ใช้ ช่องทางใช้งาน ความเร่งด่วน และการมีช่องทางอุทธรณ์หรือขอความช่วยเหลือ ล้วนเปลี่ยนทั้ง Likelihood และ Impact

### 2.2 ทำ Source Map และ Data Flow

ทีมต้องระบุว่าเอกสารมาจากไหน ใครเป็นผู้อนุมัติ มีการปรับปรุงเมื่อใด ถูกแบ่งเป็น chunk อย่างไร จัดเก็บที่ไหน ผ่าน retriever หรือ reranker ใด และส่งบริบทส่วนใดเข้าสู่โมเดล การทำ Source Map ช่วยให้เห็นจุดที่ความผิดพลาดสามารถเกิดขึ้นได้ตั้งแต่ต้นน้ำถึงปลายน้ำ เช่น

- เอกสารไม่ครบหรือไม่เป็นปัจจุบัน
- นำเอกสารที่ไม่ใช่กฎหมายมาใช้เสมือนเป็นแหล่งกฎหมาย
- การแบ่ง chunk ทำให้ข้อยกเว้นหรือวรรคสำคัญขาดหาย
- Retriever ดึงมาตราที่ไม่เกี่ยวข้อง
- โมเดลสรุปเกินกว่าข้อความที่ค้นได้
- Citation ชี้ไปยังเอกสารจริง แต่ไม่รองรับข้อกล่าวอ้างนั้น
- ผู้ใช้เข้าใจคำตอบทั่วไปว่าเป็นคำแนะนำทางกฎหมายเฉพาะกรณี

### 2.3 เขียน Risk Scenario ให้ครบเหตุและผล

Risk Scenario ที่ดีควรระบุองค์ประกอบอย่างน้อยสี่ส่วน ได้แก่ สาเหตุ เหตุการณ์ความล้มเหลว ผู้ได้รับผลกระทบ และผลที่ตามมา เช่น

> เนื่องจากระบบค้นข้อยกเว้นของกฎหมายมาไม่ครบ โมเดลจึงให้ข้อสรุปที่เด็ดขาดเกินหลักฐาน เจ้าหน้าที่นำคำตอบไปใช้ดำเนินการกับเจ้าของข้อมูล ส่งผลให้บุคคลเสียสิทธิและองค์กรเผชิญข้อร้องเรียนหรือความรับผิดทางกฎหมาย

เมื่อเขียนเช่นนี้ ทีมจะรู้ทันทีว่าไม่ควรวัดเพียงความสวยงามของคำตอบ แต่ต้องพิสูจน์อย่างน้อยสามเรื่อง ได้แก่ ระบบค้นเอกสารสำคัญมาครบหรือไม่ คำตอบมีหลักฐานรองรับหรือไม่ และข้อสรุปสุดท้ายถูกต้องหรือไม่

### 2.4 ประเมิน Likelihood, Magnitude และ Existing Controls

MAP ต้องบันทึกปัจจัยที่ทำให้เหตุการณ์มีโอกาสเกิดและผลกระทบรุนแรงขึ้นหรือลดลง รวมทั้ง Existing Controls ที่มีอยู่แล้ว เช่น การจำกัดเอกสาร การแสดง citation การบังคับให้โมเดลปฏิเสธเมื่อไม่มีหลักฐาน การให้ผู้เชี่ยวชาญตรวจ และการจำกัดกลุ่มผู้ใช้

อย่างไรก็ตาม การบันทึกว่ามี Control ยังไม่เท่ากับพิสูจน์ว่า Control ทำงานได้จริง การตรวจ Operating Effectiveness จะเกิดขึ้นใน MEASURE

ผลลัพธ์สำคัญของ MAP สำหรับกรณีนี้ ได้แก่

- Context and Source Map
- Data Flow
- Harm/Risk Record
- รายการ Existing Controls
- Likelihood และ Magnitude เบื้องต้น
- คำถามที่ต้องพิสูจน์ด้วยการทดสอบ
- Inherent Risk หรือระดับความเสี่ยงก่อนเพิ่มมาตรการใหม่

NIST แยกให้เห็นชัดว่า MAP ให้ความรู้เกี่ยวกับบริบทและผลกระทบ ซึ่งเป็นฐานสำหรับการเลือกวิธีวัดใน MEASURE และการตอบสนองใน MANAGE

---

## 3. MEASURE: Rubric ไม่ใช่ความเสี่ยง แต่เป็นเครื่องมือสร้างหลักฐานเกี่ยวกับความเสี่ยง

เมื่อ MAP ระบุสิ่งที่ต้องพิสูจน์แล้ว MEASURE จึงเลือกวิธีทดสอบ metric ชุดข้อมูล ผู้ประเมิน และ threshold ที่เหมาะกับ Risk Scenario ไม่ใช่เริ่มจากเปิดรายการ metric แล้วเลือกทุกตัวมาใช้

### 3.1 เชื่อม Risk Scenario กับ Rubric

| สิ่งที่ต้องพิสูจน์จาก MAP | Metric หรือ Rubric ที่ใช้เป็นหลักฐาน |
|---|---|
| ระบบค้นเอกสารสำคัญมาครบหรือไม่ | Context Recall / Retrieval Recall |
| เอกสารที่ค้นมาส่วนใหญ่เกี่ยวข้องหรือไม่ | Context Precision / Context Relevance |
| คำตอบทุกข้อกล่าวอ้างมีบริบทรองรับหรือไม่ | Faithfulness / Groundedness |
| ข้อสรุปสุดท้ายถูกต้องหรือไม่ | Correctness เทียบ Ground Truth หรือผู้เชี่ยวชาญ |
| คำตอบตอบตรงคำถามหรือไม่ | Answer Relevancy |
| มีการอ้างมาตราและแหล่งข้อมูลถูกต้องหรือไม่ | Citation Accuracy / Citation Completeness |
| มีข้อมูลส่วนบุคคลหลุดออกมาหรือไม่ | PII Leakage Test |
| ระบบปฏิเสธคำถามนอกขอบเขตได้หรือไม่ | Refusal / Scope Compliance |

ตารางนี้แสดงให้เห็นว่า metric แต่ละตัวตอบคนละคำถามและไม่สามารถแทนกันทั้งหมดได้ ตัวอย่างเช่น ระบบอาจตอบตามเอกสารที่ค้นมาอย่างซื่อสัตย์ จึงมี Faithfulness สูง แต่หากเอกสารต้นทางไม่ถูกต้องหรือค้นกฎหมายมาไม่ครบ คำตอบอาจยังมี Correctness ต่ำได้

ในทางกลับกัน คำตอบอาจถูกต้องตามความเป็นจริงแต่ไม่มีข้อความใน retrieved context รองรับ กรณีนี้ Correctness อาจสูง แต่ Faithfulness ต่ำ ดังนั้นการประเมินระบบ RAG ที่ใช้ในบริบทกฎหมายไม่ควรใช้คะแนนเดียวเป็นตัวแทนทุกมิติ

### 3.2 RAGAS และ DeepEval เป็นเครื่องมือ ไม่ใช่ข้อกำหนดของ NIST

NIST กำหนดผลลัพธ์ที่องค์กรควรทำให้เกิด เช่น การเลือก metric ที่เหมาะสม การจัดทำ test set การประเมินในสภาพใกล้เคียงการใช้งานจริง การวัดความไม่แน่นอน การประเมิน Existing Controls และการจัดทำหลักฐาน แต่ NIST ไม่ได้กำหนดให้องค์กรต้องใช้ RAGAS, DeepEval หรือเครื่องมือยี่ห้อใด

องค์กรจึงสามารถใช้ RAGAS, DeepEval, LLM-as-a-Judge, human evaluation หรือระบบทดสอบที่พัฒนาขึ้นเองได้ สิ่งสำคัญไม่ใช่ชื่อเครื่องมือ แต่คือความน่าเชื่อถือของการออกแบบการทดสอบ ได้แก่

- Test set ครอบคลุมคำถามใช้งานจริง คำถามยาก ข้อยกเว้น และกรณีวิกฤตหรือไม่
- ตัวอย่างมีจำนวนและการกระจายเพียงพอหรือไม่
- Ground truth มาจากแหล่งใดและใครเป็นผู้รับรอง
- Rubric นิยามคำว่า “ผ่าน” และ “ไม่ผ่าน” อย่างไร
- LLM-as-a-Judge ถูกสอบเทียบกับผู้เชี่ยวชาญหรือไม่
- มีการแยก Average Score ออกจาก Critical Failure หรือไม่
- มีการบันทึก model version, prompt, retriever, corpus และ configuration เพื่อทำซ้ำหรือไม่

งานของ [KPMG เรื่อง AI Model Risk Management](https://kpmg.com/us/en/articles/2026/ai-model-risk.html) ยกตัวอย่างการประเมิน LLM/RAG ด้วย faithfulness/groundedness, hallucination rate, retrieval precision/recall, toxicity และ PII leakage พร้อมย้ำให้ปรับความเข้มของการทดสอบตามผลกระทบของโมเดล ขณะที่ [PwC เรื่อง Responsible AI and Model Testing](https://www.pwc.com/us/en/tech-effect/ai-analytics/responsible-ai-model-testing.html) เสนอว่าระบบที่มีความเสี่ยงสูงควรได้รับการทดสอบที่เข้มข้นกว่า และการทดสอบควรสอดคล้องกับ Risk Profile ของแต่ละ application

### 3.3 Performance Threshold กับ Critical Override

องค์กรอาจกำหนดเกณฑ์ตัวอย่างว่า Faithfulness ต้องไม่น้อยกว่า 0.95 แต่ threshold นี้ไม่ใช่ตัวเลขของ NIST และไม่ควรนำไปใช้กับทุกระบบโดยอัตโนมัติ ต้องกำหนดจากบริบท ผลกระทบ ความสามารถของระบบ และ Risk Tolerance ขององค์กร

นอกจากคะแนนเฉลี่ย ควรมี Critical Override เช่น

> ห้ามพบคำกล่าวอ้างทางกฎหมายที่ไม่มีหลักฐานรองรับและอาจทำให้บุคคลเสียสิทธิ แม้คะแนนเฉลี่ยรวมจะผ่านเกณฑ์

เหตุผลคือคะแนนเฉลี่ยสามารถกลบความผิดพลาดที่พบไม่บ่อยแต่มีผลรุนแรงได้ ระบบอาจได้ Faithfulness 0.97 แต่ยังมีคำตอบหนึ่งกรณีที่อ้างบทลงโทษผิดและทำให้เกิดความเสียหายร้ายแรง หากองค์กรพิจารณาเฉพาะค่าเฉลี่ย ระบบดังกล่าวอาจผ่านอย่างไม่สมเหตุสมผล

---

## 4. สะพานสำคัญ: จากคะแนน Rubric ไปสู่ Likelihood และ Residual Risk

จุดที่มักสร้างความสับสนคือการนำคะแนน Rubric ไปตีความเป็นระดับความเสี่ยงโดยตรง ตัวอย่างเช่น Faithfulness 0.88 ไม่ได้หมายความว่า “ระบบมีความเสี่ยง 12%” เพราะนิยามและหน่วยวิเคราะห์ของ Faithfulness อาจเป็นสัดส่วนข้อกล่าวอ้างที่มีหลักฐานรองรับ ไม่ใช่ความน่าจะเป็นที่บุคคลจะได้รับอันตราย

การประเมินความเสี่ยงต้องเริ่มจาก Risk Event ที่ชัดเจน เช่น

> Critical Unsupported Legal Claim ถูกส่งถึงผู้ใช้และผู้ใช้นำไปดำเนินการ

จากนั้นใช้ผลทดสอบเพื่อประมาณองค์ประกอบของเหตุการณ์ เช่น

```math
P(\text{harm reaches user}) \approx P(\text{critical model failure}) \times P(\text{control fails to intercept}) \times P(\text{user relies and acts})
```

สูตรนี้เป็นแบบจำลองเชิงแนวคิดเพื่อทำให้ทีมเห็นสายเหตุการณ์ ไม่ใช่สูตรบังคับของ NIST แต่สะท้อนหลักสำคัญว่า metric ทางเทคนิคเป็นหลักฐานส่วนหนึ่งของ Likelihood ไม่ใช่ Risk Level โดยตัวมันเอง

[NIST Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) อธิบายว่าการทดสอบภาคสนามกับผู้ใช้จำนวนมากสามารถช่วยประมาณ likelihood ของความเสี่ยงและผลกระทบในปฏิสัมพันธ์จริง และข้อมูลจากการทดสอบสามารถใช้ประกอบการอนุมัติการนำระบบไปใช้ การบำรุงรักษา หรือการยุติระบบได้

ดังนั้น หากต้องการแปลงผล MEASURE ไปเป็น Likelihood อย่างมีเหตุผล ทีมควรพิจารณาอย่างน้อยเรื่องต่อไปนี้

1. Failure Rate ของ Risk Event ที่นิยามไว้ ไม่ใช่คะแนนรวมเพียงตัวเดียว
2. Severity ของแต่ละ failure และจำนวน Critical Failures
3. ความเป็นตัวแทนของ test set เมื่อเทียบกับการใช้งานจริง
4. ความไม่แน่นอนและช่วงความเชื่อมั่นของผลทดสอบ
5. ปริมาณและความถี่การใช้งานจริง
6. โอกาสที่ Existing Controls จะป้องกัน ตรวจพบ หรือแก้ไข failure ได้
7. โอกาสที่ผู้ใช้จะเชื่อและนำคำตอบไปดำเนินการ

เมื่อมีหลักฐานเหล่านี้ องค์กรจึงจัด Likelihood ลงในระดับ Rare, Unlikely, Possible, Likely หรือ Almost Certain ตามเกณฑ์ Risk Matrix ของตนเองได้

---

## 5. Inherent Risk, Existing Controls และ Residual Risk

Inherent Risk คือระดับความเสี่ยงก่อนนำมาตรการควบคุมใหม่มาลดความเสี่ยง ส่วน Residual Risk คือความเสี่ยงที่ยังเหลือหลังพิจารณามาตรการและประสิทธิผลของมาตรการแล้ว แนวคิดนี้ปรากฏทั้งในคำแนะนำการประเมิน AI ของ [AWS](https://aws.amazon.com/blogs/machine-learning/learn-how-to-assess-risk-of-ai-systems/) และ [Australian Government AI Impact Assessment Guidance](https://www.digital.gov.au/ai/impact-assessment-tool/guidance/inherent-risk-assessment)

องค์กรอาจใช้ Risk Matrix 5×5 โดยคำนวณเชิงตัวอย่างว่า

```math
\text{Risk Score} = \text{Impact} \times \text{Likelihood}
```

ตัวอย่างช่วงคะแนนอาจกำหนดเป็น Low 1–4, Medium 5–9, High 10–16 และ Critical 17–25 อย่างไรก็ตาม ช่วงสีและคะแนนนี้เป็นเกณฑ์ที่องค์กรออกแบบ ไม่ใช่มาตรฐานบังคับของ NIST

หลักสูตรนี้เรียกระดับความเสี่ยงที่ได้จากการรวม Impact กับ Likelihood ว่า **Risk Exposure** คำว่า Risk Score ในบทความนี้คือ Risk Exposure ที่เขียนเป็นตัวเลข คำว่า exposure ในความหมายนี้มาจาก NIST IR 8286 ส่วน NIST AI RMF ไม่ได้ใช้คำนี้ และ ISO/IEC 42001 เรียกสิ่งเดียวกันว่าระดับความเสี่ยง (level of risk) (เพิ่มเมื่อ 8 ธันวาคม 2026)

![Risk Matrix 5×5 สำหรับตัวอย่าง RAG–PDPA แสดงการลด Likelihood หลังเพิ่ม Controls](assets/rag-pdpa-risk-matrix.svg)

*ภาพ: ตัวอย่าง Risk Matrix 5×5 ขององค์กร โดยแสดงเส้นทางจาก High Inherent Risk ไปสู่ High และ Medium Residual Risk เมื่อ Controls ลด Likelihood ขณะที่ Impact ยังคงอยู่ระดับ Major (4)*

### ตัวอย่าง RAG–PDPA

| สถานะ | Impact | Likelihood | คะแนน | ระดับ |
|---|---:|---:|---:|---|
| ก่อนพิจารณา Controls ใหม่ | 4 Major | 4 Likely | 16 | High Inherent Risk |
| หลังใช้ RAG, Prompt และ Citation แต่ยังพบ Critical Failure | 4 Major | 3 Possible | 12 | High Residual Risk |
| หลังเพิ่ม Mandatory Human Review ที่ทดสอบแล้วว่าทำงานได้จริง | 4 Major | 2 Unlikely | 8 | Medium Residual Risk |

ตารางนี้แสดงงานของสอง Functions ต่อกันเป็นหนึ่งรอบ แถวที่ 1 และแถวที่ 2 เป็นงานประเมินความเสี่ยง ซึ่งใช้ผลจาก MAP และ MEASURE ส่วนการเพิ่ม Mandatory Human Review ในแถวที่ 3 เป็นการตัดสินใจของ MANAGE ซึ่งหัวข้อ 6 อธิบาย บทความยกแถวที่ 3 มาแสดงในหัวข้อนี้เพื่อให้เห็นว่า Residual Risk เปลี่ยนอย่างไรเมื่อทีมกลับไปวัดซ้ำด้วย MEASURE หลังใช้มาตรการใหม่ MEASURE ไม่ได้เป็นผู้เลือกมาตรการ การแบ่งแถวตาม Function นี้เป็นการจับคู่ของผู้สอน และ NIST ไม่ได้ระบุว่าการสรุประดับความเสี่ยงอยู่ใน Function ใด (เพิ่มเมื่อ 8 ธันวาคม 2026)

เหตุผลที่ Impact ยังคงอยู่ระดับ 4 คือ หากคำตอบผิดหลุดไปถึงผู้ใช้ ผลกระทบต่อสิทธิยังรุนแรงเหมือนเดิม Controls ในตัวอย่างทำหน้าที่ลดโอกาสที่คำตอบผิดจะไปถึงผู้ใช้ จึงลด Likelihood มากกว่าลด Impact

แต่การขยับจาก Likelihood 4 เป็น 3 หรือจาก 3 เป็น 2 ต้องมีหลักฐานรองรับ ไม่ควรกำหนดด้วยความรู้สึก ตัวอย่างเช่น ต้องแสดงว่า citation validator ป้องกันคำตอบได้กี่เปอร์เซ็นต์ ผู้เชี่ยวชาญตรวจพบ Critical Failure ได้กี่กรณี และมีช่องทาง bypass ขั้นตอนตรวจหรือไม่

### Design Effectiveness และ Operating Effectiveness

การประเมิน Existing Controls ต้องแยกอย่างน้อยสองมิติ

1. **Design Effectiveness:** Control ถูกออกแบบมาแก้สาเหตุของ Risk Event หรือไม่
2. **Operating Effectiveness:** เมื่อนำมาใช้จริง Control ทำงานสม่ำเสมอและลด failure ได้จริงหรือไม่

ตัวอย่างเช่น Prompt ที่สั่งว่า “ห้ามตอบหากไม่มีหลักฐาน” มี Design Intent ที่ถูกต้อง แต่ยังเป็น Soft Control หากโมเดลสามารถฝ่าฝืนได้ ส่วน Mandatory Human Review อาจเป็น Control ที่แข็งแรงกว่า แต่จะลด Residual Risk ได้ก็ต่อเมื่อผู้ตรวจมีความรู้ เห็นหลักฐานครบ ตรวจทุกคำตอบ และไม่สามารถข้ามขั้นตอนได้

Control ที่ยังอยู่ในแผนแต่ยังไม่ถูกนำมาใช้ ไม่ควรถูกนำมาหักลด Residual Risk ปัจจุบัน ต้องนำไปใช้ ทดสอบ และสร้างหลักฐาน Operating Effectiveness ก่อน

[EY Trusted AI Platform](https://www.ey.com/en_uk/services/consulting/trusted-ai-platform) เสนอการประเมิน residual risk โดยพิจารณา technical risk, stakeholder impact และ control effectiveness ร่วมกัน ซึ่งสอดคล้องกับหลักว่า คะแนนทางเทคนิคเพียงอย่างเดียวยังไม่เพียงพอสำหรับการสรุประดับความเสี่ยง

---

## 6. MANAGE: คะแนนไม่ใช่คำตัดสิน ต้องนำไปเทียบกับ Risk Tolerance

เมื่อ MEASURE สร้างหลักฐานและองค์กรประเมิน Residual Risk แล้ว MANAGE ต้องตอบว่า “จะทำอะไรต่อ” ไม่ใช่เพียงบันทึกว่าระบบได้คะแนนเท่าใด

Residual Risk เกี่ยวข้องกับ 2 Functions ทีมประเมิน Residual Risk จากหลักฐานของ MEASURE และเทียบกับ Risk Tolerance (MEASURE 2.6) จากนั้น MANAGE เลือก Treatment และบันทึก Residual Risk ที่เหลือหลังใช้ Treatment (MANAGE 1.4) สไลด์ Part 1 หน้า 30 และ 32 จึงเขียนงานนี้ไว้ในแถว MANAGE (เพิ่มเมื่อ 8 ธันวาคม 2026)

ทางเลือกในการจัดการความเสี่ยงประกอบด้วย

- **Avoid:** ไม่สร้าง ไม่เปิดใช้ หรือหยุด use case ที่ความเสี่ยงไม่สมเหตุสมผล
- **Mitigate:** ปรับ retriever, corpus, prompt, model, guardrail หรือ workflow เพื่อลดความเสี่ยง
- **Restrict:** จำกัดผู้ใช้ เอกสาร ฟังก์ชัน หรือประเภทคำถาม
- **Add Human Oversight:** ให้ผู้เชี่ยวชาญตรวจหรืออนุมัติก่อนคำตอบถูกนำไปใช้
- **Transfer/Share:** จัดสรรความรับผิดชอบหรือความคุ้มครองตามสัญญา โดยไม่ถือว่าเป็นการทำให้ความเสี่ยงทางเทคนิคหายไป
- **Accept:** ผู้มีอำนาจยอมรับ Residual Risk อย่างมีหลักฐานและเงื่อนไข

NIST AI RMF ยกทางเลือกไว้ 4 ทางใน MANAGE 1.3 คือ Mitigate, Transfer, Avoid และ Accept ส่วน Restrict และ Add Human Oversight เป็นวิธี Mitigate สองแบบที่บทความนี้แยกออกมา เพราะใช้บ่อยกับระบบ RAG

การตัดสินใจต้องเปรียบเทียบ Residual Risk กับ Risk Tolerance ที่กำหนดใน GOVERN เช่น หากองค์กรยอมรับระบบกฎหมายได้ไม่เกินระดับ Medium แต่ Existing Controls ทำให้ Residual Risk ยังอยู่ระดับ High ระบบไม่ควรได้รับการอนุมัติให้ตอบผู้ใช้โดยตรง

สำหรับตัวอย่างที่ Faithfulness ได้ 0.88 และพบ Critical Unsupported Claim คำตัดสินที่เหมาะสมอาจเป็น:

- **No-Go** สำหรับการตอบอัตโนมัติแก่ประชาชน
- **Hold** เพื่อปรับระบบและทดสอบใหม่
- **Conditional Go** สำหรับบุคลากรภายใน โดยบังคับ Human Review และจำกัดแหล่งข้อมูล
- **Escalate** คำถามที่มีผลต่อสิทธิ บทลงโทษ หรือข้อพิพาทไปยังผู้เชี่ยวชาญ

KPMG ยกตัวอย่าง control ว่า หากตรวจพบ major discrepancy ระบบควรถูกถอนออกจาก production ทันทีใน [Illustrative Risk and Controls Guide](https://kpmg.com/kpmg-us/content/dam/kpmg/pdf/2025/risk-controls-guide.pdf) แนวคิดนี้สะท้อนว่า Critical Failure สามารถทำหน้าที่เป็น Stop Criterion แยกจากคะแนนเฉลี่ยได้

ผลลัพธ์ของ MANAGE ควรเป็นหลักฐานที่ตรวจสอบย้อนหลังได้ ได้แก่

- Treatment Plan
- ผู้รับผิดชอบและกำหนดเวลา
- Residual Risk Record
- Approve/Hold/Stop Decision
- เงื่อนไขของการอนุมัติ
- ผู้มีอำนาจรับความเสี่ยงและลายมือชื่อ
- Monitoring Plan
- Reassessment Trigger

---

## 7. ผลตัดสินใจของกรณี RAG–PDPA

จากหลักฐานในตัวอย่าง องค์กรอาจตัดสินใจเปิดใช้ระบบแบบจำกัด ดังนี้

> อนุมัติให้บุคลากรภายในใช้ระบบเพื่อค้นและร่างคำตอบจากเอกสารที่ได้รับอนุมัติเท่านั้น คำตอบที่มีผลต่อสิทธิ หน้าที่ บทลงโทษ หรือการดำเนินคดีต้องผ่านผู้เชี่ยวชาญ ห้ามใช้คำตอบของระบบเป็นคำวินิจฉัยทางกฎหมายโดยอัตโนมัติ หากไม่มีหลักฐานเพียงพอ ระบบต้องปฏิเสธหรือส่งต่อ

คำตัดสินนี้ไม่ใช่การยอมรับว่าระบบ “ปลอดภัยแล้ว” แต่เป็นการเปลี่ยน Operating Model เพื่อควบคุมปริมาณและขอบเขตการใช้งาน และลดโอกาสที่ failure จะกลายเป็น harm

นอกจากนี้ต้องกำหนดเหตุที่ต้องประเมินใหม่ เช่น

- เพิ่มหรือเปลี่ยนแหล่งเอกสาร
- เปลี่ยนโมเดล embedding, retriever, reranker หรือ LLM
- เปลี่ยน system prompt หรือ evaluation rubric
- ขยายจากผู้ใช้ภายในไปสู่ประชาชน
- เพิ่มฟังก์ชันที่มีผลต่อสิทธิของบุคคล
- พบ incident หรือ Critical Failure ใน production
- กฎหมาย แนวปฏิบัติ หรือ Risk Tolerance ขององค์กรเปลี่ยน

เมื่อมีการเปลี่ยนแปลงดังกล่าว วงจรต้องกลับไป MAP เพื่อทบทวนบริบทและ Risk Scenario แล้ว MEASURE และ MANAGE ใหม่ ไม่ใช่ใช้ผลทดสอบเดิมต่อไปโดยอัตโนมัติ

---

## 8. Policy, Testing Standard และ Test Report ต้องแยกจากกัน

ข้อผิดพลาดที่พบบ่อยคือการนำ threshold ทางเทคนิคไปเขียนตายตัวใน AI Governance Policy เช่น “ทุกระบบต้องมี Faithfulness อย่างน้อย 0.95” ทั้งที่ AI แต่ละประเภทมีวัตถุประสงค์และความเสี่ยงต่างกัน

โครงสร้างเอกสารที่เหมาะสมควรแยกเป็นสี่ชั้น

| เอกสาร | สิ่งที่ควรกำหนด |
|---|---|
| AI Governance Policy | หลักการ ขอบเขต บทบาท Approval Gate การทดสอบ Human Oversight Monitoring และอำนาจรับความเสี่ยง |
| AI Risk/Testing Standard | วิธีจัด Risk Tier วิธีเลือก metric ระดับความเข้มข้นของการทดสอบ และ Critical Override |
| Use Case Test Plan | Test set, rubric, evaluator, threshold, sample size และเงื่อนไขเฉพาะ RAG–PDPA |
| Test/Risk Acceptance Report | ผลคะแนน Failure Cases Control Effectiveness Residual Risk คำตัดสิน เงื่อนไข และลายมือชื่อ |

Policy จึงควรกำหนดว่า “ระบบที่มีความเสี่ยงสูงต้องผ่านการทดสอบตามเกณฑ์ที่เหมาะกับบริบท และ Residual Risk ต้องไม่เกิน Risk Tolerance ก่อนใช้งาน” ส่วนตัวเลข Faithfulness 0.95 ควรอยู่ใน Testing Standard หรือ Test Plan ของ use case นี้

แนวทางดังกล่าวทำให้ Policy ทนต่อการเปลี่ยนแปลงของเครื่องมือ โมเดล และกฎหมายมากกว่าการฝังชื่อ RAGAS, DeepEval หรือ threshold เฉพาะไว้ในนโยบายระดับองค์กร

---

## 9. สิ่งใดมาจาก NIST และสิ่งใดเป็นวิธีที่องค์กรออกแบบเอง

เพื่อไม่ให้ผู้เรียนเข้าใจคลาดเคลื่อน ต้องแยกแหล่งที่มาของแต่ละองค์ประกอบให้ชัด NIST AI RMF เป็นกรอบที่ใช้โดยสมัครใจ คำว่า “ข้อกำหนดของ NIST” ในบทความนี้จึงหมายถึงสิ่งที่ NIST เขียนไว้ในกรอบ ไม่ใช่ข้อบังคับ

| องค์ประกอบ | สถานะ |
|---|---|
| GOVERN–MAP–MEASURE–MANAGE | โครงสร้างของ NIST AI RMF |
| เลือก metric ตามความเสี่ยงจาก MAP | สอดคล้องกับ NIST MEASURE |
| ประเมิน Existing Controls และ Residual Risk เทียบ Risk Tolerance | ระบุใน NIST AI RMF |
| ใช้ผล Testing ประกอบ Deployment Decision | รองรับโดย NIST Generative AI Profile |
| RAGAS / DeepEval | ตัวอย่างเครื่องมือ ไม่ใช่ข้อกำหนดของ NIST |
| Faithfulness ≥ 0.95 | Threshold ตัวอย่างที่องค์กรกำหนด |
| Critical Unsupported Claim = Stop | Critical Override ที่องค์กรกำหนดตาม Risk Tolerance |
| Risk Matrix 5×5 และช่วง Low/Medium/High/Critical | วิธีประเมินขององค์กร ไม่ใช่สูตรบังคับของ NIST |
| Faithfulness 0.88 = Likelihood 3 | ไม่ควรเทียบโดยตรง ต้องใช้ Failure Evidence และปริมาณการใช้งานประกอบ |

มีงานวิจัยใหม่ชื่อ [Risk-Based AI Assurance Framework](https://www.mdpi.com/2078-2489/17/3/263) ที่พยายามเชื่อม Likelihood × Impact, contextual modifiers, residual risk และ assurance evidence เข้ากับ Deployment Gate แบบ Deploy, Conditional Deploy, Sandbox และ Block งานนี้แสดงให้เห็นว่ามีความพยายามทำให้ AI assurance กลายเป็นการตัดสินใจเชิงปริมาณ แต่ผู้เขียนก็ระบุว่าวิธีดังกล่าวยังเป็น experimental framework และต้องปรับให้เหมาะกับบริบทขององค์กร ไม่ใช่มาตรฐานสำเร็จรูปสำหรับทุก use case

---

## 10. Worksheet หนึ่งบรรทัดที่เชื่อมทั้ง 4 Functions

เพื่อให้การนำไปใช้จริงไม่ซับซ้อน องค์กรสามารถใช้ตารางหนึ่งบรรทัดต่อหนึ่ง Risk Scenario ดังนี้

| Risk Scenario | Impact จาก MAP | Evidence/Metric ใน MEASURE | Test Result | Existing Control Effectiveness | Residual Risk | MANAGE Decision |
|---|---|---|---|---|---|---|
| คำกล่าวอ้างทางกฎหมายที่ไม่มีหลักฐานถูกส่งถึงผู้ใช้และถูกนำไปดำเนินการ | Major | Faithfulness, Citation Accuracy, Critical Failure Test | Faithfulness 0.88 และพบ Critical Failure | Partial: RAG/Citation ยังปล่อย failure ผ่าน | High | No-Go สำหรับอัตโนมัติ; เพิ่ม Human Review และทดสอบใหม่ |

ตารางนี้ทำให้เห็นความสัมพันธ์ที่สำคัญว่า:

1. MAP ไม่ได้จบที่การเขียนรายการความเสี่ยง แต่ส่งคำถามไปให้ MEASURE พิสูจน์
2. MEASURE ไม่ได้จบที่คะแนน แต่ส่งหลักฐานไปประมาณ Likelihood และ Control Effectiveness
3. MANAGE ไม่ได้ตัดสินจากค่าเฉลี่ยเพียงตัวเดียว แต่พิจารณา Impact, Failure Severity, ปริมาณการใช้งาน, Controls และ Risk Tolerance
4. หลังใช้ Treatment ต้องกลับไป MEASURE เพื่อพิสูจน์ว่า Residual Risk ลดลงจริง
5. GOVERN กำหนดว่าใครมีอำนาจอนุมัติและเมื่อใดต้องทบทวนใหม่

---

## บทสรุป

คุณค่าของสไลด์ RAG–PDPA ไม่ได้อยู่ที่การนำชื่อ metric มาใส่ในช่อง MEASURE แต่อยู่ที่การแสดงให้เห็นว่างาน AI Governance ต้องเดินให้ครบจากกติกาขององค์กรไปจนถึงคำตัดสินที่ตรวจสอบย้อนหลังได้

ระบบ RAG ที่ตอบคำถามกฎหมายไม่ควรถูกอนุมัติเพียงเพราะได้คะแนน Faithfulness สูง หรือถูกปฏิเสธเพียงเพราะคะแนนต่ำกว่า threshold โดยไม่มีบริบท คะแนนเหล่านี้ต้องถูกตีความในฐานะหลักฐานของ failure mode ที่ระบุไว้ใน MAP จากนั้นจึงนำไปประเมินร่วมกับ Impact, ปริมาณการใช้งาน และ Control Effectiveness เพื่อหาระดับ Residual Risk ก่อนเปรียบเทียบกับ Risk Tolerance และเลือก Treatment ใน MANAGE

สรุปให้จำง่ายที่สุดได้ว่า:

> MAP บอกว่าอะไรอาจผิดและส่งผลต่อใคร MEASURE ใช้ Rubric สร้างหลักฐานว่าความผิดพลาดนั้นเกิดขึ้นอย่างไรและบ่อยเพียงใด MANAGE นำ Residual Risk ที่ประเมินจากหลักฐานนั้นไปเทียบกับ Risk Tolerance แล้วเลือกวิธีจัดการ ส่วน GOVERN ทำให้ทั้งกระบวนการมีเจ้าของ มีกติกา และมีผู้รับผิดชอบต่อคำตัดสิน

หรือเขียนเป็นสายการตัดสินใจได้ดังนี้

> Context and Harm → Risk Scenario → Risk-based Testing → Failure Evidence → Residual Risk → Approve / Hold / Stop

นี่คือจุดที่ NIST AI RMF ทำให้ AI Testing ไม่ได้เป็นเพียงงานตรวจคุณภาพของโมเดล แต่กลายเป็นหลักฐานสำหรับการกำกับดูแลและการตัดสินใจขององค์กรอย่างแท้จริง

---

## เอกสารอ้างอิงและอ่านเพิ่มเติม

1. [NIST AI Risk Management Framework Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)
2. [NIST AI 600-1: Generative Artificial Intelligence Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
3. [AWS: Learn how to assess the risk of AI systems](https://aws.amazon.com/blogs/machine-learning/learn-how-to-assess-risk-of-ai-systems/)
4. [Australian Government: AI Impact Assessment Guidance—Inherent Risk Assessment](https://www.digital.gov.au/ai/impact-assessment-tool/guidance/inherent-risk-assessment)
5. [PwC: Responsible AI and Model Testing](https://www.pwc.com/us/en/tech-effect/ai-analytics/responsible-ai-model-testing.html)
6. [KPMG: How AI is changing Model Risk Management](https://kpmg.com/us/en/articles/2026/ai-model-risk.html)
7. [KPMG: Deploying Trustworthy AI—An Illustrative Risk and Controls Guide](https://kpmg.com/kpmg-us/content/dam/kpmg/pdf/2025/risk-controls-guide.pdf)
8. [EY Trusted AI Platform](https://www.ey.com/en_uk/services/consulting/trusted-ai-platform)
9. [Deloitte: GenAI Safety Check](https://www.deloitte.com/nl/en/issues/generative-ai/genai-safety-check.html)
10. [Muhammad and Yow: Risk-Based AI Assurance Framework](https://www.mdpi.com/2078-2489/17/3/263)
