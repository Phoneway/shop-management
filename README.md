<div align="center">

# **shop-management**

## **Phoneway Shop Management 1.1.0**

**Free Windows mobile repair shop management software for customers, stock, sales, and repair jobs.**

Phoneway Shop Management is a native offline Windows x64 app from Phoneway Technical Institute. Track customers, inventory, invoices, repair cases, labour, and payments from a portable EXE.

**Repository:** **[Phoneway/shop-management](https://github.com/Phoneway/shop-management)**

[![Download EXE](https://img.shields.io/badge/DOWNLOAD-EXE-D4AF37?style=for-the-badge&logo=windows&logoColor=111111)](https://github.com/Phoneway/shop-management/releases/latest)
[![All Phoneway tools](https://img.shields.io/badge/ALL-PHONEWAY%20TOOLS-111111?style=for-the-badge&logo=github&logoColor=D4AF37)](https://github.com/Phoneway/phoneway-open-source)
[![MIT License](https://img.shields.io/badge/LICENSE-MIT-D4AF37?style=for-the-badge)](LICENSE)

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-111111?style=for-the-badge&logo=windows&logoColor=D4AF37)
![C++](https://img.shields.io/badge/C%2B%2B-20%20Win32-111111?style=for-the-badge&logo=cplusplus&logoColor=D4AF37)
![Release](https://img.shields.io/github/v/release/Phoneway/shop-management?style=for-the-badge&color=D4AF37&labelColor=111111)

![Phoneway Shop Management mobile repair desk](docs/screenshots/app.png)

</div>

## Features

- Dashboard for sales, open repairs, outstanding balances, and low stock
- Customers, inventory, sales, and date-range reports
- Repair cases with mobile number, brand, model, IMEI, labour, and payments
- Search by customer name, mobile number, or any entry text
- JSON backup, D/E drive data copy, dark theme, and Light toggle
- Portable EXE for Windows 10 x64, Windows 11 x64, and later Windows

## Download

Get `PhonewayShopManagement.exe` from [GitHub Releases](https://github.com/Phoneway/shop-management/releases/latest).

## FAQ

**Does it need an installer?** No. The release is a portable Windows EXE.  
**Where is shop data stored?** In `%LOCALAPPDATA%\Phoneway\ShopManagement\shop.json` by default.  
**Which Windows versions are supported?** Windows 10 x64, Windows 11 x64, and later Windows.

## Keywords

mobile repair shop software, Windows shop management, free repair job tracker, customer mobile number search, Phoneway Shop Management.

---


Native offline Windows x64 development build. Runs on Windows 10 x64, Windows 11 x64, and later Windows. The portable executable uses Windows system DLLs and a statically linked C++ runtime. No installation or network connection is required. Open `PhonewayShopManagement.exe`.

Shop records are stored in `%LOCALAPPDATA%\Phoneway\ShopManagement\shop.json`. The `PHONEWAY_SHOP_FILE` environment variable selects a separate file for isolated test sessions.

## What it does

- Dashboard for today’s sales, this month’s sales, open repairs, outstanding balances and low stock
- Customers, inventory, stock adjustments and reorder status
- Sales with quantity, discount, tax from settings, payment and void
- Repair cases with customer or repair shop, brand, model, IMEI, appearance, issue, diagnosis, amount and delivery date
- Save, Save & Alert, and Save, Alert & Print for a repair case
- Repair jobs with status, parts, labour, payments, due today and overdue counts
- Date-range sales report
- Search box and Search button that show entries matching a customer name, mobile number or any other typed text
- Settings, sample shop, JSON backup export and import

Use the left buttons to change view. Select a row before paying, voiding, advancing a repair, adding a part or recording a job payment. Export a backup before clearing shop data.

This local build is unsigned. It is a development verification release, not a public signed release.

## Build

From a Visual Studio x64 developer prompt:

```powershell
powershell -File .\build.ps1
```
