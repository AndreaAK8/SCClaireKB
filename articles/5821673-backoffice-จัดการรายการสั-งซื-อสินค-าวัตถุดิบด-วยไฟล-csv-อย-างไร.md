# [BackOffice] จัดการรายการสั่งซื้อสินค้าวัตถุดิบด้วยไฟล์ CSV อย่างไร

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5821673` |
| Public URL | https://care.storehub.com/en/articles/5821673-backoffice-จัดการรายการสั-งซื-อสินค-าวัตถุดิบด-วยไฟล-csv-อย-างไร |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-12-17 09:26 UTC |
| Last updated in Intercom | 2026-03-11 05:44 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **3** |
| Share of all FIN citations | 0.01% |
| Resolution rate (FIN resolved on own) | **100.0%** |
| Routing rate (FIN routed to human) | 0.0% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 3 |
| Routed count | 0 |
| Abandoned count | 0 |
| Rated by customer | 0 convs |
| Average rating | — / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 0 |
| Avg FIN messages per conv | 16.3 |
| Avg customer messages per conv | 8.0 |
| First cited | 2026-03-11 05:52 UTC |
| Last cited | 2026-04-08 05:22 UTC |

## Body

```html
<p class="no-margin">สำหรับร้านค้าที่มีสินค้าในสต็อกจำนวนมาก การใช้ไฟล์ CSV เพื่อนำเข้าสินค้าไปยังระบบ StoreHub จะช่วยทำให้บริหารจัดการได้ง่ายขึ้น คุณสามารถใส่ไอเท็มทุกอย่างเข้าไปโดยใช้ฟีเจอร์เหล่านี้</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_2f45e1ca22"><b>การสั่งซื้อสินค้าวัตถุดิบ</b></h1><p class="no-margin">การนำเข้าสินค้าเข้าสู่รายการสั่งซื้อวัตถุดิบ อันดับแรกแรกเราต้องดาวน์โหลดไฟล์โดยเลือก ‘<b>นำเข้าไฟล์ CSV</b>’ และเลือก ‘<b>CSV</b> <b>template</b>’</p><p class="no-margin"><br>เปิดไฟล์ที่เราดาวน์โหลดและลบไอเท็มตัวอย่าง</p><p class="no-margin"></p>
<p class="no-margin">ตอนนี้คุณสามารถใส่สินค้าที่คุณต้องการจะสั่งซื้อได้แล้ว แต่ละรายการควรจะมี <b>SKU</b> หรือ <b>รหัสสินค้า</b></p><p class="no-margin">มีสองวิธีในการค้นหารหัสสินค้า :</p><p class="no-margin"></p>
<p class="no-margin"><b>แบบที่ 1</b></p><p class="no-margin">ไปที่ <b>สินค้า</b> &gt; <b>จัดการสินค้า</b> หาสินค้าที่คุณต้องการแก้ไข และเลือกส่ง<b>ออกไฟล์ไป CSV</b> ในไฟล์ที่คุณดาวน์โหลด ช่องขวาสุดจะเป็น<b>รหัสสินค้า</b></p><p class="no-margin"></p>
<p class="no-margin"><b>แบบที่ 2</b></p><p class="no-margin">ไปที่หน้า <b>สินค้า</b> &gt; <b>จัดการสินค้า</b> หาสินค้าที่คุณต้องการ เมื่อเจอแล้วให้กดเข้าไปและดูที่ URL ส่วนที่เขียนว่า ‘id=’ คือ รหัสสินค้าของสินค้านั้นๆ</p><p class="no-margin"></p>
<p class="no-margin">เมื่อการแก้ไขรายการสินค้าเสร็จแล้ว ตอนนี้คุณพร้อมที่จะนำเข้าไฟล์นั้นไปยัง Backoffice ในฟังก์ชั่นรายการสั่งซื้อสินค้าวัตถุดิบเลือก ‘<b>นำเข้าไฟล์ CSV</b>’ และเลือก ‘<b>Select File</b>’ เลือกไฟล์และกด ‘<b>Import</b>’</p><p class="no-margin"></p>
<p class="no-margin">หากรายการทำสำเร็จคุณจะเห็นรายการที่แก้ไขในรายการสั่งซื้อสินค้าวัตถุดิบ ลองตรวจสอบดูและกด<b>บันทึก</b>เมื่อคุณพอใจ</p><p class="no-margin"></p>
<p class="no-margin">อย่างไรก็ตามหากรายการของคุณทำไม่สำเร็จ ให้เลือก ‘<b>download this CSV</b>’ เพื่อดูสาเหตุของที่ไฟล์อัปโหลดไม่สำเร็จ เปิดดูในไฟล์ CSV แก้ไขข้อผิดพลาดแล้วอัปโหลดสินค้าใหม่อีกครั้ง</p>
```
