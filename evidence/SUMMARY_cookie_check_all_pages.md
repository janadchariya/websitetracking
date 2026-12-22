# สรุป: หน้าไหนของ nayoo.co โดนหน้าเช็ค cookie (และทำให้ Organic กลายเป็น Direct)

ตรวจเมื่อ 22 ธ.ค. 2026

## วิธีตรวจ

1. **จาก sitemap ทั้งหมด**
   - ดึง `sitemap.xml` และ sitemap ย่อยทั้ง 103 ไฟล์ ได้ 904,077 URL
   - แบ่งกลุ่มตาม ภาษา × section × ประเภทหน้า ได้ 567 กลุ่ม
   - สุ่มกลุ่มละ 4 URL รวม 1,890 URL แล้วเปิดดูทีละ URL
2. **จาก GA4 landing page จริง** (2–21 ธ.ค., ไทย)
   - มี 19,287 landing page
   - เลือก 3 URL ที่มี session สูงสุดของแต่ละประเภทหน้า รวม 709 URL
   - ตรวจเพิ่มหน้า `/<จังหวัด>/projects/*` อีก 13 URL
3. **วิธีเปิดแต่ละ URL:** ใช้ user-agent ของ Chrome บน Mac และไม่มี cookie
   - นับว่า "โดน" เมื่อหน้าที่ได้กลับมามีโค้ด `nyv=` และ `location.reload()`
   - หน้านั้นคือหน้า "กำลังโหลด…" ขนาด 814 bytes
4. **ทดสอบ user-agent อื่น:** Googlebot, Bingbot, Facebook, iPhone Safari, LINE in-app และ curl

ผลรายตัวอยู่ใน `10_cookie_check_probe_results.csv` (2,613 แถว)

## ผล: หน้าที่โดนมีมากกว่าที่รายงานไว้ก่อนหน้า

ทุก section ที่โดน โดนครบ 100% ของ URL ที่ตรวจ ทั้ง TH, `/en`, `/zh` และทุกประเภทหน้าย่อย

| Section | URL ใน sitemap | Sessions ไทย 2–21 ธ.ค. | เคยรายงาน? |
|---|---:|---:|---|
| `/property-for-sale/*` | 458,625 | 18,129 | รายงานแล้ว |
| `/rent/*` | 260,040 | 22,170 | รายงานแล้ว |
| `/property-project/*` | 156,654 | 26,656 | รายงานแล้ว |
| `/home-design/*` | 15,465 | 1,426 | รายงานแล้ว |
| `/home-builder/*` | 2,514 | 1,362 | รายงานแล้ว |
| **`/register-interest/*`** | 33 | 5 | **ใหม่** |
| **`/<จังหวัด>/projects/*`** (เช่น `/khonkaen/projects/14626`) | ไม่อยู่ใน sitemap | 26 | **ใหม่** |

- **ที่เจอเพิ่ม 2 กลุ่ม** มี traffic น้อยมาก รวม 31 sessions ใน 20 วัน
- **ภาพรวม:** หน้าที่โดนรวม 69,774 sessions หรือ 43% ของ session ไทยทั้งหมด (161,441) ถ้าไม่นับ `(not set)` จะเป็น 51%

## หน้าที่ไม่โดน

- `/blogs/*` (section ที่ traffic Organic ใหญ่ที่สุด)
- หน้าแรก `/`
- หน้าจังหวัด เช่น `/khonkaen`, `/ubon`
- `/mortgage-calculator/*`, `/sale-or-rent/*`, `/post-listing/*`, `/reviews/*`
- `/cookie-policy`, `/privacy_policy`, `/terms_and_condition`, `/legal-advice`, `/map-events`

## ผลตาม user-agent

| User-agent | ได้หน้าเช็ค cookie? |
|---|---|
| Chrome desktop, iPhone Safari, LINE in-app browser, curl | **ได้** |
| Googlebot (desktop และ smartphone), Bingbot, facebookexternalhit | ไม่ได้ (ได้หน้าเต็ม) |

- **คนจริง:** ทุกคนที่เข้ามาครั้งแรก (ไม่มี cookie `nyv`) ผ่าน browser จะเจอ reload
- **บอทของ search engine:** ได้หน้าเต็มทันที จึงไม่น่าจะกระทบการ index แต่เป็นการตัดสินจาก user-agent เท่านั้น ยังไม่ได้ตรวจว่าเว็บเช็ค IP ของ Google จริงด้วยหรือไม่

## ผลกระทบใน GA4 (property 277325545, ไทย, เฉลี่ยต่อวัน)

| | 9–30 พ.ย. | 2–21 ธ.ค. | เปลี่ยน |
|---|---:|---:|---:|
| หน้าที่โดน: Organic | 2,027 | 726 | −1,301 |
| หน้าที่โดน: Direct | 241 | 1,634 | +1,393 |
| หน้าอื่น: Organic | 2,772 | 2,782 | +10 |
| หน้าอื่น: Direct | 213 | 194 | −19 |

เริ่มเปลี่ยนวันที่ 1 ธ.ค. และเปลี่ยนเต็มที่ตั้งแต่ 2 ธ.ค. ดูกราฟได้ที่ `09_ga4_direct_vs_organic_gated_pages.png`

## ข้อจำกัด / ยังไม่ได้ยืนยัน

- **ตรวจแบบสุ่ม ไม่ใช่ทุก URL:** ทุก section ที่โดน โดน 100% ของตัวอย่าง จึงน่าจะเป็นกฎระดับ path prefix แต่ยังไม่เห็นโค้ดฝั่ง server ที่ยืนยัน
- **ตรวจจาก IP ของ cloud ต่างประเทศ:** คนไทยบนมือถืออาจได้ผลต่างกัน ถ้าเว็บใช้ IP หรือประเทศในการตัดสิน ซึ่งยังไม่ได้ทดสอบ
- **วันที่ deploy:** ยังต้องขอวันที่ deploy ระบบเช็ค cookie จากทีม dev เพื่อยืนยันว่าตรงกับ 1 ธ.ค.
- **Direct จากต่างประเทศ:** ตั้งแต่ประมาณ 10 ธ.ค. มี Direct จากต่างประเทศเพิ่มขึ้นมาก เป็นอีกเรื่องหนึ่ง ยังไม่ได้ตรวจ และกรองออกจากตัวเลขข้างบนแล้ว

## แนวทางแก้ (อ้างอิง Analytics Mania)

Analytics Mania อธิบายว่า redirect หรือ reload ด้วย JavaScript ทำให้ referrer หายเสมอ: https://www.analyticsmania.com/post/how-to-reduce-direct-traffic-in-google-analytics/

1. **ทางที่ดีที่สุด:** ตรวจ cookie หรือบอทที่ฝั่ง server หรือ CDN (เช่น bot management ของ CDN) แทนการส่งหน้า JS แล้ว reload
2. **ถ้ายังต้องใช้หน้าเช็คนี้:** ในหน้า 814 bytes ให้เก็บ `document.referrer` ลง `sessionStorage` ก่อนสั่ง `location.reload()` แล้วใน GTM ส่งค่านี้เป็น `page_referrer` ใน GA4 config เฉพาะ page_view แรก
3. **ขอบเขต:** ทั้งสองทางต้องครอบคลุมทุก section ในตารางด้านบน ไม่ใช่แค่ `/property-project`
