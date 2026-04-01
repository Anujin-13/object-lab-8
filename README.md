## 1. Нэр үг болон Үйл үгийн шинжилгээ (Noun-Verb Analysis)

Класс болон атрибутуудыг тодорхойлохын тулд шаардлагаас дараах нэр үг болон үйл үгсийг ялгаж авсан.

### Нэр үг (Potential Classes/Attributes):
* **Агуулах (Warehouse)**
* **Нярав (Storekeeper)**
* **Бараа (Product)**
* **Орлогын падаан (InboundInvoice)**
* **Зарлагын падаан (OutboundInvoice)**
* **Огноо (Date)**
* **Тоо ширхэг (Quantity)**
* **Тооллого (InventoryAudit)**
* **Тайлан (Report)**

### Үйл үг (Potential Methods):
* **Бараа хүлээн авах (receiveProduct)**
* **Падаан үйлдэх/хэвлэх (generateInvoice/print)**
* **Бараа зарлагадах (releaseProduct)**
* **Үлдэгдэл хянах (checkStock)**
* **Тооллого хийх (performAudit)**
* **Тайлан гаргах (generateReport)**

---

## 2. CRC (Class-Responsibility-Collaborator) Карт

Системийн гол классуудын хариуцлага болон харилцан хамаарал:

### Class: Warehouse (Агуулах)
| Responsibility (Хариуцлага) | Collaborator (Хамтрагч) |
| :--- | :--- |
| Барааны жагсаалт болон үлдэгдлийг хадгалах | Product |
| Няравын мэдээллийг агуулах | Storekeeper |
| Орлого, зарлагын түүхийг удирдах | Invoice, Audit |

### Class: Storekeeper (Нярав)
| Responsibility (Хариуцлага) | Collaborator (Хамтрагч) |
| :--- | :--- |
| Бараа орлогодох, зарлагадах | Inbound/Outbound Invoice |
| Тайлан болон тооллого гүйцэтгэх | Report, Audit |

### Class: Product (Бараа)
| Responsibility (Хариуцлага) | Collaborator (Хамтрагч) |
| :--- | :--- |
| Барааны нэр, код, нэгж үнийг хадгалах | - |