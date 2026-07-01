# [BackOffice] จัดการรายการคืนสต็อกด้วยไฟล์ CSV อย่างไร

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5821722` |
| Public URL | https://care.storehub.com/en/articles/5821722-backoffice-จัดการรายการคืนสต-อกด-วยไฟล-csv-อย-างไร |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-12-17 09:52 UTC |
| Last updated in Intercom | 2026-03-11 05:44 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **3** |
| Share of all FIN citations | 0.01% |
| Resolution rate (FIN resolved on own) | **0.0%** |
| Routing rate (FIN routed to human) | 33.3% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 0 |
| Routed count | 1 |
| Abandoned count | 0 |
| Rated by customer | 0 convs |
| Average rating | — / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 0 |
| Avg FIN messages per conv | 10.7 |
| Avg customer messages per conv | 7.3 |
| First cited | 2026-04-08 13:57 UTC |
| Last cited | 2026-05-04 07:08 UTC |

## Body

```html
<p class="no-margin">สำหรับร้านค้าที่มีสินค้าในสต็อกจำนวนมาก การใช้ไฟล์ CSV เพื่อนำเข้าสินค้าไปยังระบบ StoreHub จะช่วยทำให้บริหารจัดการได้ง่ายขึ้น คุณสามารถใส่ไอเท็มทุกอย่างเข้าไปโดยใช้ฟีเจอร์เหล่านี้</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_67d3d254ee"><b>คืนสต็อก</b></h1><p class="no-margin">การทำรายการคืนสต็อก อันดับแรกเราต้องดาวน์โหลดไฟล์โดยเลือก ‘นำเข้าไฟล์ CSV’ และเลือก‘CSV Template’</p><p class="no-margin"></p>
<p class="no-margin">เปิดไฟล์ที่เราดาวน์โหลดและลบไอเท็มตัวอย่าง</p><p class="no-margin"></p>
<p class="no-margin">ตอนนี้คุณสามารถใส่สินค้าที่คุณต้องการจะคืนได้แล้ว แต่ละรายการควรจะมี SKU หรือ รหัสสินค้า</p><p class="no-margin">มีสองวิธีในการค้นหารหัสสินค้า :</p><p class="no-margin"></p>
<p class="no-margin"><b>แบบที่ 1</b></p><p class="no-margin">ไปที่ <b>สินค้า</b> &gt; <b>จัดการสินค้า</b> หาสินค้าที่คุณต้องการแก้ไข และเลือกส่ง<b>ออกไฟล์ไป CSV</b> ในไฟล์ที่คุณดาวน์โหลดในช่องขวาสุดจะเป็น<b>รหัสสินค้า (Product ID)</b></p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>แบบที่ 2</b></p><p class="no-margin"><b>ไปที่หน้า สินค้า &gt; จัดการสินค้า หาสินค้าที่คุณต้องการ เมื่อเจอแล้วให้กดเข้าไปและดูที่ URL ส่วนที่เขียนว่า ‘id=’ คือ รหัสสินค้าของสินค้านั้นๆ<br></b></p><p class="no-margin"></p>
<p class="no-margin">เมื่อการแก้ไขรายการสต็อคเสร็จแล้ว ตอนนี้คุณพร้อมที่จะนำเข้าไฟล์นั้นไปยัง Backoffice ตรงฟังก์ชั่นรายการคืนสต็อคเลือก ‘<b>นำเข้าไฟล์ CSV</b>’ และเลือก ‘<b>Select File’</b> เลือกไฟล์และกด ‘<b>Import</b>’</p><p class="no-margin"></p>
<p class="no-margin">หากรายการทำสำเร็จคุณจะเห็นรายการที่แก้ไขในรายการคืนสต็อค ลองตรวจสอบดูและกด<b>บันทึก</b>เมื่อคุณพอใจ</p><p class="no-margin"></p>
<p class="no-margin">อย่างไรก็ตามหากรายการของคุณทำไม่สำเร็จ ให้เลือก <b>‘download this CSV</b>’ เพื่อดูสาเหตุของที่ไฟล์อัปโหลดไม่สำเร็จ เปิดดูในไฟล์ CSV แก้ไขข้อผิดพลาดแล้วอัปโหลดสินค้าใหม่อีกครั้ง</p>
```
