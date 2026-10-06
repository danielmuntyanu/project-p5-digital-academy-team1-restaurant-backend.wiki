# Bases de datos:
**Product**
* id (PK): Long
* name: string(255)
* cathegory: ENUM
* available: boolean
* stock: int
* description: string(255)
* image: string(255)
* price: BigDecimal

**User**
* id (PK): Long
* first_name: string(255)
* last_name: string(255)
* address: string(255)
* postal_code: string(255)
* city: string(255)
* email: string(255)
* password: string(255)
* typeId (FK): Long

**Type:**
* id (PK): Long
* name: string(255)

**Order_Product**
* productId (FK): Long
* orderId (FK): Long 
* quantity: int

**Order**
* id (PK): Long
* userId (FK): Long
* subtotal: BigDecimal
* discountRate: Integer (optional)—  percentage without decimals (e.g., 2 = 2%)
* discountAmount: BigDecimal
* vatRate: Integer — VAT percentage without decimals (e.g., 21 = 21%)
* vatAmount: BigDecimal
* total: BigDecimal
* chefNote: String (optional)

**Table**
* id (PK): Long
* deviceIdentifier: string

**Invoice**
* id (PK): Long
* orderId (FK): Long (UNIQUE)
* invoiceNumber: string(255)
* amount: decimal
* paidAt: datetime

***

# Proporcionalidad:
* User (N) - Type (1):
Un **usuario** solo puede tener un **tipo**, pero un mismo **tipo** puede repetirse en varios **usuarios**.
* User (1) - Order (N):
Un **usuario** puede tener varias **ordenes**, pero una **orden** es única para un **usuario**.
* Product (N) - Order (M):
En una sola **orden** pueden ir varios **productos**, y un mismo **producto** puede estar en varias **ordenes**.
* Invoice (1) - Order (1):
Una **orden** solo puede tener una **factura**, y lo mismo una **factura** solo puede estar en una **orden**.


***

# Diagramas:
## Diagrama chen
<img width="566" height="451" alt="Captura de pantalla 2026-09-09 122436" src="https://github.com/user-attachments/assets/056d530b-5c45-4ac1-a2af-b9b8d9d6c5cf" />

## Diagrama patas de gallo
<img width="392" height="511" alt="Captura de pantalla 2026-09-09 122100" src="https://github.com/user-attachments/assets/1036be5d-2fda-45ef-8712-1f44f958f8a0" />

