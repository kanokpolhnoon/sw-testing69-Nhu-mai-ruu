# นักสืบ Software Failure

Microsoft ระบบล่มทั่วโลก(Global Outage) ในวันที่ 12 พฤศจิกายน 2569

## 1 เกิดอะไรขึ้น

- วันที่ 12 พฤศจิกายน 2569 Microsoft 365 ล่มทั่วโลกโดยเริ่มจาก Outlook เข้าเมลไม่ได้และแอปที่ทำงานอื่นๆทั่วโลกล่มลง โดยมีรายงานการบันทึก Downdetector จาก 74 ประเทศภายในประมาณหนึ่งชั่วโมง
- วันพฤหัสบดี 12 พฤจิกายน 2569 ช่วงบ่าย(เวลาตะวันออกสหรัฐ)
- เวลาเดียวกัยตรงนี้ตรงกับเวลาไทย 13 พฤศจิกายน 2569 ช่วงเช้า

แหล่งอ้างอิง Yahoo Finance(2026),BTimes(2026)
  
## 2 ผลกระทบ
- Microsoft365 : เผชิญกับปัญหาการการใช้งานระบบอีเมลบนเครือข่ายของ Microsoft และบริการบางส่วนของ Microsoft365 ก็ได้รับผลกระทบ
- ผู้เดือนร้อน : สถาบันการเงิน โรงพยาบาล บริษัทเอกชน และอื่นๆ 
- ความเสียหายเป็นเงิน : บริษัทของคุณจ่ายเงินสําหรับ Microsoft 365 อาจเป็นหนี้เงิน Microsoft สัญญาว่าสถานะการออนไลน์ 99.9% การหยุดทํางานประมาณ 43 นาทีต่อเดือน พร้อมเครดิต 25% ถึง 100% ของค่าธรรมเนียมรายเดือนเมื่อไม่เพียงพอ
- ตัวอย่างที่ได้รับผลกระทบ : บริษัทหลักทรัพย์ บริษัทประกันชีวิต และกองทุนรวมในไต้หวันได้รับผลกระทบต้องหันกลับมาใช้เครื่องแฟกซ์ Fax เพื่อส่งเอกสารยืนยันการซื้อขายแทนอีเมล

แหล่งอ้างอิง Yahoo Finance(2026),BTimes(2026),Natiot(2026)
  
## 3 Error, Defect และ Failure
- **Error:** ทีมพัฒนามีช่องว่างในการทดสอบ เนื่องจากสภาพแวดล้อมที่ใช้ทดสอบไม่ครอบคลุมรูปแบบ Traffic และฮาร์ดแวร์ที่ใช้งานจริง
- **Defect:** มีข้อบกพร่องในกระบวนการจัดการการเชื่อมต่อภายใน Windows Server ทำให้เกิดการรอใช้ทรัพยากรร่วมกัน จน CPU และ Memory ทำงานหนักเกินไป
- **Failure:** เซิร์ฟเวอร์ไม่ตอบสนอง ส่งผลให้ผู้ใช้งานไม่สามารถเข้าถึง Outlook และบริการ Microsoft 365 ที่เกี่ยวข้องได้

## 4 หลุดจากขั้นไหนของ V-Model
- High Level Design (ฝั่งซ้าย) การออกแบบระบบจัดการเครือข่ายและกระจายภาระงานไม่สามารถจำกัดความเสียหายได้อย่างมีประสิทธิภาพ เมื่อเซิร์ฟเวอร์บางส่วนหยุดทำงาน ภาระงานจึงถูกส่งไปยังเซิร์ฟเวอร์ที่เหลือ ทำให้เกิดความล้มเหลวต่อเนื่อง (Cascading Failure) จนส่งผลกระทบต่อบริการ Outlook และ Microsoft 365 ในหลายภูมิภาคทั่วโลก
- System Testing (ฝั่งขวา) การทดสอบประสิทธิภาพและการรองรับภาระงาน (Load Testing) ไม่ครอบคลุมสภาพแวดล้อมการใช้งานจริง โดยเฉพาะกรณีที่มีปริมาณการใช้งานสูงร่วมกับการสลับไปใช้ระบบสำรองและจำนวนเซิร์ฟเวอร์ที่พร้อมให้บริการลดลง ทำให้ไม่สามารถตรวจพบข้อบกพร่องที่แฝงอยู่ก่อนนำระบบไปใช้งานจริง
เหตุผลที่ไม่เลือกขั้น Business Requirement คือ ความต้องการเพิ่มขีดความสามารถในการรองรับปริมาณการใช้งานของเครือข่ายมีความเหมาะสมอยู่แล้ว แต่ปัญหาเกิดจากการออกแบบระบบและการทดสอบที่ไม่ครอบคลุมสถานการณ์จริง


## 5 การทดสอบระดับใดควรจับได้
System Testing (การทดสอบระบบ)
- ควรตรวจพบปัญหาในขั้นตอน System Testing เพราะเป็นการทดสอบระบบโดยรวมก่อนนำไปใช้งานจริง เพื่อดูว่าระบบสามารถรองรับผู้ใช้งานจำนวนมากและทำงานได้อย่างปกติหรือไม่

วิธีการทดสอบ

- Load Testing: ทดสอบให้มีผู้ใช้งานจำนวนมากเข้าใช้งานพร้อมกัน เพื่อดูว่าระบบรองรับได้หรือไม่

- Stress Testing: ทดสอบโดยเพิ่มจำนวนผู้ใช้งานให้มากกว่าปกติ เพื่อดูว่าระบบจะรับภาระได้แค่ไหน

- Failover Testing: ทดสอบกรณีเซิร์ฟเวอร์บางส่วนล่ม เพื่อดูว่าระบบสำรองสามารถทำงานแทนได้หรือไม่

- Performance Testing: ทดสอบความเร็วและประสิทธิภาพของระบบขณะมีผู้ใช้งานจำนวนมาก

สรุป: - เหตุการณ์นี้ควรตรวจพบได้จากการทำ System Testing โดยเฉพาะการทดสอบ Load Testing และ Failover Testing เพื่อให้มั่นใจว่าระบบรองรับผู้ใช้งานจำนวนมากได้ และไม่ล่มตามกันเมื่อเซิร์ฟเวอร์บางส่วนมีปัญหา

## แหล่งอ้างอิง
- Reuters. (2026, November 12). *Microsoft 365, Outlook down for thousands of US users, Downdetector shows.*  
https://www.reuters.com/technology/microsoft-365-outlook-down-thousands-us-users-downdetector-shows-2026-11-12/

- Yahoo Finance. (2026, November 12). *Global outage hits Microsoft Outlook.*  
https://uk.finance.yahoo.com/news/global-outage-hits-microsoft-outlook-020022976.html

- BleepingComputer. (2026, November 12). *Massive Microsoft 365 outage disrupts Outlook, Teams, Copilot worldwide.*  
https://www.bleepingcomputer.com/news/microsoft/massive-microsoft-365-outage-disrupts-outlook-teams-copilot-worldwide/

- Reuters. (2026, November 13). *Faxes, phones and Bluetooth: Microsoft outage forces businesses to find fixes.*  
https://www.reuters.com/business/finance/faxes-phones-bluetooth-microsoft-outage-forces-businesses-find-fixes-2026-11-13/

- Microsoft. (2026). *Service Level Agreements (SLA) for Online Services.*  
https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services

- The Nation Thailand. (2026, November 13). *Microsoft outage disrupts Outlook and KTB-SET email services.*  
https://www.nationthailand.com/news/world/40073461

- BTimes(2026).
https://btimes.biz/whatsup/เครือข่ายระบบไมโครซอฟท/?fbclid=IwY2xjawWSZCdleHRuA2FlbQIxMABwZG9mAWJyaWQRMWpJaXgxcUMxZUdhUHVJdXVzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEf5BxdFJ3sa4hA4vIg3psTYf60m5XdON65GXa34PAetXtgRwhxd3prIVhnzoU_aem_Qudnl4Vbi3mf8nRiHCYNPg#google_vignette

- Natiot(2026).
https://www.nationtv.tv/news/foreign/378986147

-J. Blikre, “Microsoft says AI didn’t break Outlook — its own network upgrade did,” Yahoo Finance, Nov. 14, 2026. 
(https://finance.yahoo.com/markets/article/microsoft-says-ai-didnt-break-outlook--its-own-network-upgrade-did-133858185.html). Available: อ่านข่าวต้นฉบับ

-Microsoft Corporation, “Post Incident Report for Microsoft 365,” Incident ID: EX1550543/MO1550821, Nov. 20, 2026. 
[https://tianyin.github.io/misc/pir_microsoft_365_11-12-2026.pdf]. Available: อ่านรายงานฉบับเต็ม (PDF)

## การใช้ AI
- กลุ่มใช้ AI ช่วย 2 เรื่อง คือค้นหาข้อมูลเกี่ยวกับเหตุการณ์ Microsoft 365 ล่มทั่วโลก และอธิบายคำว่า Error, Defect และ Failure รวมถึงการทดสอบใน V-Model เป็นภาษาไทย จากนั้นสมาชิกในกลุ่มนำข้อมูลไปตรวจสอบกับแหล่งอ้างอิงด้วยตนเอง ส่วนการวิเคราะห์ในหัวข้อ 3 ถึง 5 เป็นความเห็นของกลุ่ม
- ผู้จัดทำใช้ ChatGPT (OpenAI) เป็นเครื่องมือช่วยศึกษาข่าวและค้นหาเอกสารอ้างอิงเพิ่มเติม วิเคราะห์สาเหตุของข้อบกพร่องโดยเชื่อมโยงกับขั้นตอนของ V-Model รวมถึงช่วยเรียบเรียงคำตอบให้มีความชัดเจน




