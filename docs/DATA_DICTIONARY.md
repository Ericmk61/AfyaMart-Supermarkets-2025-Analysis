# Data Dictionary

The workbook contains eight principal data tables. The descriptions below summarize the fields as they appear in the uploaded workbook.

## Sales
| Field | Description |
|---|---|
| SalesLineID | Identifier for a sales line |
| TransactionID | Transaction identifier linking to Transactions |
| ProductID | Product identifier linking to Products |
| QuantitySold | Units sold on the line |
| UnitPrice | Unit selling price |
| DiscountAmount | Discount amount recorded on the sales line |
| UnitCost | Unit cost used for cost of goods sold |
| PromotionID | Promotion identifier where applicable; blank for non-promotion sales |

## Transactions
| Field | Description |
|---|---|
| TransactionID | Transaction identifier |
| TransactionDate | Date of the transaction |
| BranchID | Branch identifier linking to Branches |
| PaymentMethod | Payment method recorded |
| TransactionStatus | Transaction status |

## Products
`ProductID`, `ProductName`, `Category`, `Brand`, `PackageSize`, `UnitOfMeasure`, `ProductType`

## Branches
`BranchID`, `BranchName`, `Location`, `Region`, `OpeningDate`

## Calendar
`Date`, `Day`, `DayName`, `MonthNumber`, `MonthName`, `Quarter`, `Year`

## Branch Expenses
`ExpenseID`, `BranchID`, `ExpenseDate`, `ExpenseCategory`, `Amount`

## Promotions
`PromotionID`, `PromotionName`, `ProductID`, `BranchID`, `StartDate`, `EndDate`, `DiscountType`, `DiscountValue`

## Inventory
`InventoryRecordID`, `ProductID`, `BranchID`, `RecordDate`, `OpeningStock`, `StockReceived`, `ClosingStock`, `StockoutDays`

## Model note

The `Sales` table does not contain `BranchID`. Branch analysis is connected through `Sales[TransactionID]` → `Transactions[TransactionID]` → `Transactions[BranchID]` → `Branches[BranchID]`.
