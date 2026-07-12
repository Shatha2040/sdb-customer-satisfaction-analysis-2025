# تحليل قياس رضا المستفيدين لخدمات بنك التنمية الاجتماعية لعام 2025  
# Beneficiary Satisfaction Analysis for Social Development Bank Services - 2025
<img width="2766" height="1544" alt="image" src="https://github.com/user-attachments/assets/ab84fcf2-d14a-4993-bea5-bb848526583d" />

---

<div dir="rtl">

## نظرة عامة عن المشروع

يهدف المشروع إلى تحليل وقياس مستوى رضا المستفيدين عن خدمات بنك التنمية الاجتماعية لعام 2025 من خلال تحليل البيانات وبناء لوحة تحكم تفاعلية باستخدام Power BI لدعم اتخاذ القرارات وتحسين تجربة المستفيد.

</div>

## Project Overview

This project aims to analyze and measure beneficiary satisfaction levels with Social Development Bank services during 2025 by analyzing data and developing an interactive dashboard using Power BI to support decision-making and improve beneficiary experience.

---

<div dir="rtl">

## أهداف المشروع

- تحليل مستوى رضا المستفيدين عن خدمات بنك التنمية الاجتماعية لعام 2025.
- تقييم أداء الخدمات المختلفة بناءً على بيانات رضا المستفيدين.
- تحديد نقاط القوة وفرص التحسين في الخدمات المقدمة.

</div>

## Project Objectives

- Analyze beneficiary satisfaction levels for Social Development Bank services in 2025.
- Evaluate service performance based on satisfaction data.
- Identify strengths and improvement opportunities in provided services.

---

<div dir="rtl">

## مصدر البيانات

- البيانات المفتوحة | سدايا.
- بيانات التقييم للربع الأول، الثاني، الثالث، والرابع لعام 2025.

</div>

## Data Source

- Open Data Platform | SDAIA.
- Satisfaction survey data for Q1, Q2, Q3, and Q4 of 2025.

---

<div dir="rtl">

## الأدوات المستخدمة

- **Power BI**: بناء لوحة التحكم التفاعلية وتحليل البيانات.

</div>

## Tools Used

- **Power BI**: Used to build the interactive dashboard and perform data analysis.

---

<div dir="rtl">

# خطوات تنفيذ المشروع

## 1. معالجة البيانات

- استيراد بيانات التقييم لكل ربع سنوي.
- دمج جميع البيانات باستخدام `Append` في جدول موحد باسم `Fact Satisfaction`.
- إعادة تسمية الأعمدة وتوحيد هيكل البيانات.
- تعديل أنواع البيانات (`Data Types`).

</div>

# Project Implementation Steps

## 1. Data Processing

- Imported quarterly satisfaction survey data.
- Combined all datasets using `Append` into a unified table named `Fact Satisfaction`.
- Renamed and standardized columns.
- Adjusted data types (`Data Types`).

---

<div dir="rtl">

## 2. تحويل البيانات

- تحويل عمود التقييم النصي إلى قيم رقمية (درجة الرضا) لاستخدامها في التحليل.
- إنشاء أعمدة زمنية تشمل:
  - الشهر.
  - اسم الشهر.
  - الربع السنوي.

</div>

## 2. Data Transformation

- Converted text-based satisfaction ratings into numerical values for analysis.
- Created time-based columns:
  - Month.
  - Month Name.
  - Quarter.

---

<div dir="rtl">

## 3. بناء نموذج البيانات

تم بناء نموذج البيانات باستخدام **Star Schema** لتحسين أداء التحليل وتنظيم العلاقات بين الجداول.

تم إنشاء جداول الأبعاد (`Dimensions`) باستخدام خاصية `Reference` في `Power Query` لضمان:

- الحفاظ على اتساق البيانات.
- تحديث الجداول المرتبطة تلقائياً عند تحديث المصدر.

### هيكل النموذج:

- `Fact Satisfaction`: جدول الحقائق الرئيسي الذي يحتوي على بيانات التقييم.
- `Dim Service`: جدول أبعاد الخدمات بعد إزالة التكرارات.
- `Dim Service Level`: جدول أبعاد مستويات الخدمة والأسئلة.
- `Dim Date`: جدول الأبعاد الزمنية.

تم إنشاء العلاقات باستخدام `One-to-Many Relationships`.

</div>

## 3. Data Modeling

The data model was developed using **Star Schema** to improve analytical performance and organize relationships between tables.

Dimension tables (`Dimensions`) were created using the `Reference` feature in `Power Query` to ensure:

- Full data consistency.
- Automatic updates across related tables when source data changes.

### Model Structure:

- `Fact Satisfaction`: Main fact table containing all satisfaction records.
- `Dim Service`: Dimension table containing service types.
- `Dim Service Level`: Dimension table containing service levels and questions.
- `Dim Date`: Time dimension table.

Relationships were created using `One-to-Many Relationships`.

---

<div dir="rtl">

## 4. المقاييس

تم إنشاء المقاييس التالية باستخدام DAX:

- متوسط درجة الرضا.
- عدد المستفيدين.
- مؤشرات الأداء الرئيسية (`KPI`).
- التلوين الديناميكي لمستوى الرضا (`Satisfaction Color`).
- تحديد أعلى وأقل خدمة ومستوى خدمة.

</div>

## 4. Measures

The following DAX measures were created:

- Average Satisfaction Score.
- Number of Beneficiaries.
- Key Performance Indicators (`KPIs`).
- Dynamic satisfaction coloring (`Satisfaction Color`).
- Highest and lowest performing services.

---

<div dir="rtl">

## 5. تصميم لوحة التحكم

### الصفحة الأولى: نظرة عامة

- متوسط الرضا العام.
- عدد المستفيدين.
- تحليل الرضا حسب الأشهر والأرباع.
<img width="2776" height="1560" alt="image" src="https://github.com/user-attachments/assets/886a34e4-8e48-4806-9e71-87ff7f3d104b" />

### الصفحة الثانية: التحليل التفصيلي

- تحليل مستويات الخدمة.
- عرض البيانات التفصيلية.
<img width="2768" height="1546" alt="image" src="https://github.com/user-attachments/assets/bdaa427a-023e-4323-9fb3-d4a5ff2b43ae" />
---
<img width="2786" height="1556" alt="image" src="https://github.com/user-attachments/assets/dd8a1d4b-c2dd-46ca-bae6-41b2d2f56d6e" />


</div>

## 5. Dashboard Design

### Page 1: Overview

- Overall satisfaction score.
- Number of beneficiaries.
- Satisfaction trends by months and quarters.

### Page 2: Detailed Analysis

- Service level analysis.
- Detailed data view.

---

<div dir="rtl">

## 6. تحسين تجربة المستخدم

- إضافة `Slicers` لتصفية البيانات.
- استخدام `Tooltips` لعرض معلومات إضافية.
- تطبيق `Conditional Formatting`.
- إضافة أزرار تنقل بين صفحات التقرير.

</div>

## 6. User Experience Enhancement

- Added `Slicers` for interactive filtering.
- Used `Tooltips` to display additional details.
- Applied `Conditional Formatting`.
- Added navigation buttons between report pages.
<img width="2780" height="1550" alt="image" src="https://github.com/user-attachments/assets/e879ab07-c8fd-4173-b2c4-9ecb9584e2c6" />

---
## 📌 عرض المشروع | Project Showcase

<div dir="rtl">

يمكن الاطلاع على العرض المرئي الكامل للمشروع والتفاصيل التصميمية من خلال Behance:

🔗 [مشاهدة المشروع على Behance](https://www.behance.net/gallery/248235917/-%282025%29)

</div>

For the complete visual presentation and project details, visit the Behance showcase:

🔗 [View Project on Behance](https://www.behance.net/gallery/248235917/-%282025%29)


---
## 🦅 Shatha khaled 

