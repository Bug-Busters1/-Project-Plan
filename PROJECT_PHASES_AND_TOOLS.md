# 🏗️ هيكل العمل والمراحل (WBS & Project Phases)

`Project Planner` **Ahmed Omar** | `Team` **Bug Busters1**

> **ملاحظة (4 ديسمبر 2026):** قائمة الأدوات أدناه هي خطة M1 الأصلية. التقنيات التي بُني بها الـ MVP فعلا موصوفة في [README_MVP.md](https://github.com/Bug-Busters1/qa-ai-bug-triage/blob/main/README_MVP.md): React + Vite، وFastAPI، وSQLite، وscikit-learn. لم يُستخدم Jira ولا PostgreSQL ولا NLTK في النسخة المبنية.

---

## 📌 1. هيكل تقسيم العمل (Work Breakdown Structure - WBS)
تم تقسيم المشروع إلى 5 مراحل رئيسية لضمان سير العمل بشكل منهجي (Agile-inspired):

### 🔹 المرحلة الأولى: التأسيس والمتطلبات (Initiation & Requirements)
* تحديد نطاق المشروع (Scope) والمشكلة والحل.
* كتابة مقترح المشروع (Project Proposal).
* إعداد خطة المشروع (Project Plan) وتوزيع المهام (Task Assignment).
* تحديد مؤشرات الأداء (KPIs) وتحليل المخاطر (Risk Assessment).

### 🔹 المرحلة الثانية: التصميم والتحليل (Design & Analysis)
* تصميم واجهة المستخدم (UI/UX) للوحات التحكم (Dashboards).
* تصميم هيكل قاعدة البيانات (Database Schema) لتخزين الباجات والـ Test Cases.
* تحديد بنية النظام (System Architecture) وتدفق البيانات لنموذج الـ AI.

### 🔹 المرحلة الثالثة: التطوير والبرمجة (Development & AI Integration)
* **Backend:** بناء الـ APIs الخاصة بإدارة المستخدمين والباجات.
* **Frontend:** تطوير واجهات الويب وربطها بالـ APIs.
* **AI Module:** تدريب ودمج نموذج معالجة اللغات الطبيعية (NLP) لاقتراح الـ Severity واكتشاف الباجات المكررة.

### 🔹 المرحلة الرابعة: الاختبار وضمان الجودة (Testing & QA)
* تنفيذ حالات الاختبار (Test Cases).
* اختبار دقة وتجاوب نموذج الذكاء الاصطناعي (AI Validation).
* إصلاح العيوب المكتشفة وإعادة الاختبار (Regression Testing).

### 🔹 المرحلة الخامسة: التسليم النهائي (Deployment & Final Delivery)
* استضافة النظام (Hosting/Deployment).
* مراجعة التوثيق النهائي (Final Documentation).
* تجهيز العرض التقديمي (Presentation).

---

## 🛠️ 2. الأدوات والتقنيات المستخدمة (Tools & Technologies)
تم الاستقرار على الأدوات التالية لإنجاز المهام بكفاءة:

* **إدارة المهام والمشروع (Project Management):** Jira Software.
* **التحكم في الإصدارات (Version Control):** Git & GitHub.
* **التصميم (Prototyping & Design):** Figma.
* **التطوير (Development):** Python (FastAPI), React.js, PostgreSQL, NLTK/Scikit-Learn.
* **الاختبار وضمان الجودة (Testing):** Postman, Manual Testing Tools.
