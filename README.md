# Win Skills

คลังสกิลสำหรับ Codex ครอบคลุมงานพัฒนา Frappe/ERPNext การปรับความเร็วเว็บ และการส่งต่องานข้ามเซสชัน

## สกิลที่สร้างเอง

| สกิล | ใช้เมื่อ |
| --- | --- |
| [Session Handoff](skills/session-handoff/) | บันทึกสิ่งที่ตรวจสอบแล้ว แนวทางที่ลองแล้ว และขั้นตอนถัดไปเพื่อกลับมาทำงานต่อ |
| [Perceived Web Performance](skills/perceived-web-performance/) | หน้า ERP โหลดหรือโต้ตอบช้า ต้องวัดเส้นทางการใช้งานและปรับโดยรักษาการยืนยันจากเซิร์ฟเวอร์ เรียกด้วย `$perceived-web-performance` |

## สกิลเสริมที่คัดไว้

| สกิล | ใช้กับงาน |
| --- | --- |
| [Grill Me](skills/grill-me/) | ถามให้ชัดเรื่องกฎธุรกิจ เช่น การแบ่งบรรจุ สต็อก และสิทธิ์อนุมัติ เรียกด้วย `$grill-me` |
| [Spec-Driven Development](skills/spec-driven-development/) | กำหนดขอบเขตและเกณฑ์ตรวจรับสำหรับฟีเจอร์ใหญ่หรือโมดูลที่เกี่ยวข้องกันหลายส่วน |
| [Source-Driven Development](skills/source-driven-development/) | ตรวจเอกสารและ API ให้ตรงเวอร์ชัน Frappe/ERPNext ก่อนลงมือ |
| [Debugging and Error Recovery](skills/debugging-and-error-recovery/) | หาต้นเหตุของบั๊กจากอาการ ข้อมูล และผลทดสอบที่ทำซ้ำได้ |
| [Test-Driven Development](skills/test-driven-development/) | เขียนเทสต์ให้จับบั๊กและยืนยันกฎธุรกิจ เช่น การเปลี่ยนสถานะเอกสารหรือการคำนวณยอด |
| [Performance Optimization](skills/performance-optimization/) | วัดคอขวดฝั่ง API ฐานข้อมูล หรือรันไทม์ ถ้าเริ่มจาก Perceived Web Performance ให้ใช้ผลวัดชุดเดียวกัน |

## ใช้กับ Codex

คัดลอกทั้งโฟลเดอร์ของสกิลที่เลือกจาก `skills/` ไปที่ `.agents/skills/` ในโปรเจกต์ หรือไปที่ `$HOME/.agents/skills/` สำหรับใช้ข้ามโปรเจกต์ แล้วเรียกด้วย `$ชื่อสกิล` ในแชต Codex [เอกสาร Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

ตัวอย่างติดตั้ง Session Handoff สำหรับใช้ข้ามโปรเจกต์ รันจากรากรีโปใน PowerShell

```powershell
$skill = Get-Item -LiteralPath '.\skills\session-handoff'
$destination = Join-Path $HOME '.agents\skills'
$target = Join-Path $destination $skill.Name
if (Test-Path -LiteralPath $target) {
    throw "Skill already exists at $target"
}
New-Item -ItemType Directory -Path $destination -Force | Out-Null
Copy-Item -LiteralPath $skill.FullName -Destination $target -Recurse
```

## ต้นทางและไลเซนส์

- สกิลที่สร้างเองทั้งสองชุดมาจาก ZIP ที่เจ้าของรีโปส่งให้ โดยเก็บไฟล์จากแพ็กเกจตามต้นฉบับ
- สกิลเสริมจาก Addy Osmani ใช้ MIT และมีไฟล์ `LICENSE` ในแต่ละโฟลเดอร์ ปรับการอ้างถึงเครื่องมือและสกิลอื่นใน Source-Driven Development และ Spec-Driven Development ให้ใช้แยกได้ [ต้นฉบับ Agent Skills](https://github.com/addyosmani/agent-skills/tree/57d90c8b288b6d87787e6451f24af6e095ef4488)
- Grill Me ใช้ MIT โดยรวมขั้นตอนจาก Grilling เป็นไฟล์อ้างอิงในแพ็กเกจเดียว และเรียกใช้ผ่าน Codex ได้ [ต้นฉบับ Grill Me](https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/productivity/grill-me) · [ต้นฉบับ Grilling](https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/productivity/grilling)

## แหล่งอ้างอิงตามงาน

- ตรวจ API และพฤติกรรมให้ตรงกับเวอร์ชันที่โปรเจกต์ใช้ [Frappe Framework Docs](https://docs.frappe.io/framework/user/en/introduction) · [ERPNext source](https://github.com/frappe/erpnext)
- ตรวจ UX ของฟอร์มและแดชบอร์ด [Impeccable](https://github.com/pbakaus/impeccable)
- ทำแผนภาพกระบวนการหรืออธิบายสถาปัตยกรรม [Diagram Design](https://github.com/cathrynlavery/diagram-design)
