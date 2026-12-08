# Win Skills

[English](#english) · [ภาษาไทย](#ภาษาไทย)

## English

A Codex skill library for Frappe/ERPNext development, web performance, and handing off work between sessions.

### Original skills

| Skill | When to use it |
| --- | --- |
| [Session Handoff](skills/session-handoff/) | Record verified progress, approaches already tried, and the next step so work can resume in a new session. |
| [Perceived Web Performance](skills/perceived-web-performance/) | Measure and improve how quickly ERP pages load and respond while preserving server confirmation for business actions. Invoke with `$perceived-web-performance`. |

### Frappe and ERPNext workflows

| Skill | When to use it |
| --- | --- |
| [Frappe Customization](skills/frappe-customization/) | Add fields, DocType rules, or workflows using the extension points supported by the installed version. |
| [Frappe Permission Review](skills/frappe-permission-review/) | Verify who can read, edit, export, or approve records by role, scope, and document state. |
| [ERPNext Stock Validation](skills/erpnext-stock-validation/) | Check repacking, box-to-piece conversion, warehouse transfers, and batch or serial tracking against the stock ledger. |
| [Frappe Site Migration](skills/frappe-site-migration/) | Rehearse an upgrade, backfill, or site move and verify recovery and business data before release. |
| [Frappe Desk UX Review](skills/frappe-desk-ux-review/) | Review forms and reports for operator usability, Thai labels, keyboard access, and clear feedback. |
| [ERPNext Process Documentation](skills/erpnext-process-docs/) | Write an SOP or diagram for a verified warehouse, purchasing, or approval process. |
| [Frappe Change Review](skills/frappe-change-review/) | Review a diff before merge or release for lifecycle, permission, ledger, background job, and migration issues. |
| [Project Lessons](skills/project-lessons/) | Record a verified lesson or convention for later work in the same project. |

### Curated skills

| Skill | When to use it |
| --- | --- |
| [Grill Me](skills/grill-me/) | Clarify business rules for tasks such as repacking, inventory, and approval permissions. Invoke with `$grill-me`. |
| [Spec-Driven Development](skills/spec-driven-development/) | Define the scope and acceptance criteria for a major feature or several related modules. |
| [Source-Driven Development](skills/source-driven-development/) | Verify documentation and APIs against the Frappe/ERPNext version in use before implementing changes. |
| [Debugging and Error Recovery](skills/debugging-and-error-recovery/) | Find the root cause of a bug using observed behavior, relevant data, and reproducible tests. |
| [Test-Driven Development](skills/test-driven-development/) | Write tests that catch regressions and verify business rules such as document status transitions or total calculations. |
| [Performance Optimization](skills/performance-optimization/) | Measure API, database, or runtime bottlenecks. If you started with Perceived Web Performance, reuse the same baseline. |

### Use with Codex

Copy the entire skill folder from `skills/` into `.agents/skills/` in your project, or into `$HOME/.agents/skills/` for use across projects. Invoke it with `$skill-name` in a Codex chat. [Codex documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

To install Session Handoff for use across projects, run this from the repository root in PowerShell.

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

### Sources and licenses

- Both original skills retain the files from the repository owner's ZIP packages.
- The Frappe and ERPNext workflows were written for this library. They link to official documentation where relevant.
- The curated skills from Addy Osmani use the MIT license and include a `LICENSE` file in each folder. Source-Driven Development and Spec-Driven Development were adapted to work as standalone skills. [Upstream Agent Skills](https://github.com/addyosmani/agent-skills/tree/57d90c8b288b6d87787e6451f24af6e095ef4488)
- Grill Me uses the MIT license and includes the Grilling workflow as a reference in the same package for use with Codex. [Upstream Grill Me](https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/productivity/grill-me) · [Upstream Grilling](https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/productivity/grilling)

### Related references

- Check APIs and behavior against the version your project uses. [Frappe Framework Docs](https://docs.frappe.io/framework/user/en/introduction) · [ERPNext source](https://github.com/frappe/erpnext)
- Review the usability of forms and dashboards. [Impeccable](https://github.com/pbakaus/impeccable)
- Diagram a workflow or explain the system architecture. [Diagram Design](https://github.com/cathrynlavery/diagram-design)

## ภาษาไทย

คลังสกิลสำหรับ Codex ครอบคลุมงานพัฒนา Frappe/ERPNext การปรับความเร็วเว็บ และการส่งต่องานข้ามเซสชัน

### สกิลที่สร้างเอง

| สกิล | ใช้เมื่อ |
| --- | --- |
| [Session Handoff](skills/session-handoff/) | บันทึกสิ่งที่ตรวจสอบแล้ว แนวทางที่ลองแล้ว และขั้นตอนถัดไปเพื่อกลับมาทำงานต่อ |
| [Perceived Web Performance](skills/perceived-web-performance/) | หน้า ERP โหลดหรือโต้ตอบช้า ต้องวัดเส้นทางการใช้งานและปรับโดยรักษาการยืนยันจากเซิร์ฟเวอร์ เรียกด้วย `$perceived-web-performance` |

### สกิลสำหรับงาน Frappe และ ERPNext

| สกิล | ใช้กับงาน |
| --- | --- |
| [Frappe Customization](skills/frappe-customization/) | เพิ่มฟิลด์ กฎใน DocType หรือขั้นตอนงานผ่านช่องทางที่เวอร์ชันปัจจุบันรองรับ |
| [Frappe Permission Review](skills/frappe-permission-review/) | ตรวจว่าใครอ่าน แก้ไข ส่งออก หรืออนุมัติเอกสารได้ตามบทบาท ขอบเขตข้อมูล และสถานะเอกสาร |
| [ERPNext Stock Validation](skills/erpnext-stock-validation/) | ตรวจการแบ่งบรรจุ แปลงกล่องเป็นชิ้น โอนคลัง และติดตามล็อตหรือเลขซีเรียลเทียบกับบัญชีสต็อก |
| [Frappe Site Migration](skills/frappe-site-migration/) | ซ้อมอัปเกรด เติมข้อมูลย้อนหลัง หรือย้ายไซต์ พร้อมตรวจข้อมูลธุรกิจและวิธีกู้คืนก่อนขึ้นระบบ |
| [Frappe Desk UX Review](skills/frappe-desk-ux-review/) | ตรวจฟอร์มและรายงานให้พนักงานใช้งานง่าย อ่านป้ายภาษาไทยได้ ใช้คีย์บอร์ดได้ และเห็นผลของแต่ละการกระทำ |
| [ERPNext Process Documentation](skills/erpnext-process-docs/) | ทำคู่มือหรือแผนภาพจากกระบวนการคลัง จัดซื้อ หรืออนุมัติที่ตรวจสอบแล้ว |
| [Frappe Change Review](skills/frappe-change-review/) | ตรวจ diff ก่อนรวมโค้ดหรือขึ้นระบบ โดยดูสถานะเอกสาร สิทธิ์ บัญชีสต็อก งานเบื้องหลัง และการย้ายข้อมูล |
| [Project Lessons](skills/project-lessons/) | บันทึกบทเรียนหรือแนวทางที่ยืนยันแล้วสำหรับใช้กับงานครั้งถัดไปในโปรเจกต์เดียวกัน |

### สกิลเสริมที่คัดไว้

| สกิล | ใช้กับงาน |
| --- | --- |
| [Grill Me](skills/grill-me/) | ถามให้ชัดเรื่องกฎธุรกิจ เช่น การแบ่งบรรจุ สต็อก และสิทธิ์อนุมัติ เรียกด้วย `$grill-me` |
| [Spec-Driven Development](skills/spec-driven-development/) | กำหนดขอบเขตและเกณฑ์ตรวจรับสำหรับฟีเจอร์ใหญ่หรือโมดูลที่เกี่ยวข้องกันหลายส่วน |
| [Source-Driven Development](skills/source-driven-development/) | ตรวจเอกสารและ API ให้ตรงเวอร์ชัน Frappe/ERPNext ก่อนลงมือ |
| [Debugging and Error Recovery](skills/debugging-and-error-recovery/) | หาต้นเหตุของบั๊กจากอาการ ข้อมูล และผลทดสอบที่ทำซ้ำได้ |
| [Test-Driven Development](skills/test-driven-development/) | เขียนเทสต์ให้จับบั๊กและยืนยันกฎธุรกิจ เช่น การเปลี่ยนสถานะเอกสารหรือการคำนวณยอด |
| [Performance Optimization](skills/performance-optimization/) | วัดคอขวดฝั่ง API ฐานข้อมูล หรือรันไทม์ ถ้าเริ่มจาก Perceived Web Performance ให้ใช้ผลวัดชุดเดียวกัน |

### ใช้กับ Codex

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

### ต้นทางและไลเซนส์

- สกิลที่สร้างเองทั้งสองชุดมาจาก ZIP ที่เจ้าของรีโปส่งให้ โดยเก็บไฟล์จากแพ็กเกจตามต้นฉบับ
- สกิลสำหรับงาน Frappe และ ERPNext เขียนขึ้นสำหรับคลังนี้ โดยมีลิงก์อ้างอิงเอกสารทางการตามงานที่เกี่ยวข้อง
- สกิลเสริมจาก Addy Osmani ใช้ MIT และมีไฟล์ `LICENSE` ในแต่ละโฟลเดอร์ ปรับการอ้างถึงเครื่องมือและสกิลอื่นใน Source-Driven Development และ Spec-Driven Development ให้ใช้แยกได้ [ต้นฉบับ Agent Skills](https://github.com/addyosmani/agent-skills/tree/57d90c8b288b6d87787e6451f24af6e095ef4488)
- Grill Me ใช้ MIT โดยรวมขั้นตอนจาก Grilling เป็นไฟล์อ้างอิงในแพ็กเกจเดียว และเรียกใช้ผ่าน Codex ได้ [ต้นฉบับ Grill Me](https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/productivity/grill-me) · [ต้นฉบับ Grilling](https://github.com/mattpocock/skills/tree/9169c92c5e536f285f006f878095963b4afc675e/skills/productivity/grilling)

### แหล่งอ้างอิงตามงาน

- ตรวจ API และพฤติกรรมให้ตรงกับเวอร์ชันที่โปรเจกต์ใช้ [Frappe Framework Docs](https://docs.frappe.io/framework/user/en/introduction) · [ERPNext source](https://github.com/frappe/erpnext)
- ตรวจ UX ของฟอร์มและแดชบอร์ด [Impeccable](https://github.com/pbakaus/impeccable)
- ทำแผนภาพกระบวนการหรืออธิบายสถาปัตยกรรม [Diagram Design](https://github.com/cathrynlavery/diagram-design)
