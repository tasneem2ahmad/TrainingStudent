# Educational Management System | نظام الإدارة التعليمية

[English](#english) | [العربية](#arabic)

<a id="english"></a>

## English

An ASP.NET Core 8 MVC application for managing students, teachers, departments, courses, enrollments, and student results. The project combines SQL Server persistence with ASP.NET Core Identity, role management, and permission-based access to administrative actions.

### Features

- Maintain student, teacher, department, and course records.
- Enroll students in courses and record midterm, practical, and final grades.
- Display student result reports.
- Register accounts, sign in, and sign out using ASP.NET Core Identity.
- Manage users, roles, and permission claims.
- Authorize individual actions through policies such as student viewing, creation, editing, and deletion.
- Soft-delete students and exclude them from the default student list.
- Validate form input using view models and data annotations.

### Technology stack

| Area | Technology |
| --- | --- |
| Runtime | .NET 8 / C# |
| Web application | ASP.NET Core MVC and Razor views |
| Database | SQL Server |
| ORM | Entity Framework Core 8.0.4 and Code-First migrations |
| Authentication | ASP.NET Core Identity and cookies |
| Authorization | Roles, permission claims, custom policy provider and handler |
| Mapping | AutoMapper dependency-injection integration 12.0.1 |
| UI | HTML, CSS, Bootstrap, jQuery |

### Solution structure

| Path | Responsibility |
| --- | --- |
| `TrainingStudent/` | MVC application, controllers, view models, views, and startup |
| `TrainingStudent/Filters/` | Permission policy provider, requirements, and authorization handler |
| `TrainingStudent/Helpers/` | Permission definitions, upload helpers, email helper, and table metadata |
| `Training.BLL/` | Repository contracts, implementations, and Unit of Work |
| `Training.DAL/` | Entities, `SchoolingContext`, Identity persistence, and migrations |
| `WinFormsApp1/` | Additional Windows Forms application included in the solution |

The MVC application uses the BLL and DAL projects. The Windows Forms application is not required to launch the web application.

### Run locally

#### Prerequisites

- .NET 8 SDK.
- SQL Server accessible from your development machine.
- EF Core CLI 8.0.4 for database setup.
- Visual Studio with ASP.NET development support, or a terminal and editor.

#### 1. Clone and restore the web project

```powershell
git clone https://github.com/tasneem2ahmad/TrainingStudent.git
cd TrainingStudent
dotnet restore TrainingStudent/TrainingStudent.csproj
```

#### 2. Configure SQL Server

The connection-string key is `ConnectionStrings:DefaultConnection`; the committed database name is `Schooling`. To use a local SQL Server instance with Windows authentication:

```powershell
$env:ConnectionStrings__DefaultConnection = "Server=localhost;Database=Schooling;Trusted_Connection=True;Encrypt=True;TrustServerCertificate=True"
```

Adjust the server or instance name for your installation. Set the variable in the terminal used for both migrations and startup. The certificate option shown is for a local development database.

#### 3. Apply migrations

If needed, install the matching EF Core CLI:

```powershell
dotnet tool install --global dotnet-ef --version 8.0.4
```

Then run:

```powershell
dotnet ef database update --project Training.DAL/Training.DAL.csproj --startup-project TrainingStudent/TrainingStudent.csproj --context SchoolingContext
```

#### 4. Prepare development roles and permissions

`AccountsController.Register` assigns new accounts to a role named `User`, and the role-management controller requires the `Manager` role. The current web startup does not create these roles or an initial manager account.

Before completing registration on a fresh database, provision the `User`, `Admin`, and `Manager` roles using ASP.NET Core Identity's `RoleManager<IdentityRole>`. Create or select your own development account, assign its intended role using `UserManager<ApplicationUser>`, and configure the required permission claims. Do not assume that a fresh database contains a working administrator login.

The custom permission handler checks claims whose type is `Permission`. Membership in a role alone does not satisfy every action-level permission policy.

#### 5. Launch

```powershell
dotnet run --project TrainingStudent/TrainingStudent.csproj --launch-profile TrainingStudent
```

Open `https://localhost:7139/`. The default route opens account registration.

### Main routes

| Route | Purpose |
| --- | --- |
| `/Accounts/Register` | Account registration |
| `/Accounts/LogIn` | Sign-in form |
| `/Students` | Student records and search |
| `/Teachers` | Teacher management |
| `/Departments` | Department management |
| `/Courses` | Course management |
| `/CourseStudents` | Enrollments and grades |
| `/Students/ResultReport/{id}` | Result report for a student |
| `/Roles` | Manager-only role and permission administration |
| `/Users` | User administration |

Protected actions require the corresponding role or permission claims.

### Current scope

The current version covers academic records, course enrollment, grades, and Identity-based access management. Its student repository includes soft deletion for the default listing.

### Roadmap

These improvements are planned and remain outside the completed feature set.

- [ ] Add repeatable first-run initialization for roles and a development manager account.
- [ ] Apply a consistent soft-delete filter to student search and related queries.
- [ ] Externalize SMTP configuration and remove inline credentials from the email helper.
- [ ] Consolidate legacy package references around the ASP.NET Core stack.
- [ ] Add integration tests for enrollment, grade reporting, permissions, and deletion behavior.

### Setup notes

- Provision development roles and permissions as described in the setup section; automatic initialization is a roadmap item.
- The current student name-search query does not exclude soft-deleted records. Account for this behavior until the query filters are updated.
- `Helpers/EmailSettings.cs` currently contains inline SMTP configuration and credentials. Replace the configuration and rotate any previously published credential before enabling email with real data.
- Package references include legacy ASP.NET/MVC dependencies; compatibility may require attention when restoring or building.
- Setup instructions were checked against source. Builds, migrations, and browser workflows were not executed for this documentation update.

### Author

[Tasneem Shehata](https://github.com/tasneem2ahmad)

---

<a id="arabic"></a>

## العربية

### نبذة عن المشروع

نظام لإدارة العملية التعليمية مبني باستخدام ASP.NET Core 8 MVC، يتيح تنظيم بيانات الطلاب والمدرسين والأقسام والمقررات، وتسجيل الطلاب في المقررات ومتابعة درجاتهم ونتائجهم.

يجمع النظام بين تخزين البيانات في SQL Server، وإدارة الحسابات باستخدام ASP.NET Core Identity، والتحكم في الوصول من خلال الأدوار وصلاحيات محددة لكل عملية.

### المميزات

- إدارة بيانات الطلاب والمدرسين والأقسام والمقررات الدراسية.
- تسجيل الطلاب في المقررات وإدخال درجات أعمال منتصف الفصل والعملي والاختبار النهائي.
- عرض تقارير نتائج الطلاب.
- إنشاء الحسابات وتسجيل الدخول والخروج باستخدام Identity.
- إدارة المستخدمين والأدوار وصلاحيات الوصول.
- تطبيق Permission Policies على عمليات العرض والإضافة والتعديل والحذف.
- تنفيذ الحذف المنطقي للطلاب واستبعادهم من القائمة الافتراضية.
- التحقق من البيانات باستخدام ViewModels وData Annotations.

### التقنيات المستخدمة

| الجزء | التقنية |
| --- | --- |
| لغة البرمجة وإطار التشغيل | C# و.NET 8 |
| تطبيق الويب | ASP.NET Core MVC وRazor |
| قاعدة البيانات | SQL Server |
| إدارة البيانات | Entity Framework Core 8.0.4 وCode-First Migrations |
| الحسابات | ASP.NET Core Identity وCookies |
| التحكم في الوصول | Roles وPermission Claims وCustom Authorization Handler |
| تحويل الكائنات | AutoMapper DI Integration 12.0.1 |
| الواجهة | HTML وCSS وBootstrap وjQuery |

### تنظيم المشروع

| المسار | المسؤولية |
| --- | --- |
| `TrainingStudent/` | تطبيق MVC وControllers وViewModels وViews وإعداد بدء التشغيل |
| `TrainingStudent/Filters/` | مزود سياسات الصلاحيات ومتطلبات ومعالج التحقق منها |
| `TrainingStudent/Helpers/` | تعريف الصلاحيات ورفع الملفات والبريد وبيانات الجداول |
| `Training.BLL/` | واجهات وتنفيذ Repositories وUnit of Work |
| `Training.DAL/` | الكيانات وSchoolingContext وIdentity وMigrations |
| `WinFormsApp1/` | تطبيق Windows Forms إضافي داخل الحل |

تطبيق Windows Forms ليس مطلوبًا لتشغيل تطبيق الويب.

### التشغيل محليًا

#### المتطلبات

- .NET 8 SDK.
- SQL Server يمكن الوصول إليه من جهاز التطوير.
- أداة EF Core CLI بالإصدار 8.0.4.
- Visual Studio مع أدوات ASP.NET أو محرر نصوص وطرفية أوامر.

#### ١. تنزيل المشروع واستعادة الحزم

```powershell
git clone https://github.com/tasneem2ahmad/TrainingStudent.git
cd TrainingStudent
dotnet restore TrainingStudent/TrainingStudent.csproj
```

#### ٢. إعداد قاعدة البيانات

اسم مفتاح الاتصال هو `ConnectionStrings:DefaultConnection`، واسم قاعدة البيانات في الإعدادات هو `Schooling`. المثال التالي لخادم SQL Server محلي باستخدام Windows Authentication:

```powershell
$env:ConnectionStrings__DefaultConnection = "Server=localhost;Database=Schooling;Trusted_Connection=True;Encrypt=True;TrustServerCertificate=True"
```

عدّل اسم الخادم أو Instance حسب جهازك. خيار الشهادة في المثال مخصص لقاعدة تطوير محلية. استخدم الطرفية التي تحتوي هذا المتغير عند تشغيل Migrations والتطبيق.

#### ٣. تطبيق Migrations

لو أداة EF Core غير مثبتة، نفّذ أمر التثبيت مرة واحدة، ثم حدّث قاعدة البيانات:

```powershell
dotnet tool install --global dotnet-ef --version 8.0.4
dotnet ef database update --project Training.DAL/Training.DAL.csproj --startup-project TrainingStudent/TrainingStudent.csproj --context SchoolingContext
```

#### ٤. تجهيز الأدوار وأول حساب إداري

عملية التسجيل تضيف المستخدم إلى دور باسم `User`، بينما إدارة الأدوار تتطلب دور `Manager`. ملف بدء تطبيق الويب الحالي لا ينشئ هذه الأدوار أو أول حساب مدير تلقائيًا.

قبل إكمال التسجيل على قاعدة بيانات جديدة، جهّز أدوار `User` و`Admin` و`Manager` باستخدام `RoleManager<IdentityRole>`. أنشئ حساب تطوير خاصًا بك أو اختر حسابًا موجودًا، وأسند إليه الدور المطلوب باستخدام `UserManager<ApplicationUser>`، ثم أضف Permission Claims اللازمة.

معالج الصلاحيات يفحص Claims من النوع `Permission`. وجود المستخدم في دور وحده لا يحقق جميع سياسات الصلاحيات الخاصة بالعمليات، ولا توجد بيانات دخول إدارية جاهزة موثقة في هذا الملف.

#### ٥. تشغيل تطبيق الويب

```powershell
dotnet run --project TrainingStudent/TrainingStudent.csproj --launch-profile TrainingStudent
```

افتح `https://localhost:7139/`. المسار الافتراضي يعرض صفحة إنشاء الحساب.

### الصفحات الرئيسية

| المسار | الوظيفة |
| --- | --- |
| `/Accounts/Register` | إنشاء حساب |
| `/Accounts/LogIn` | تسجيل الدخول |
| `/Students` | إدارة الطلاب والبحث |
| `/Teachers` | إدارة المدرسين |
| `/Departments` | إدارة الأقسام |
| `/Courses` | إدارة المقررات |
| `/CourseStudents` | التسجيل في المقررات والدرجات |
| `/Students/ResultReport/{id}` | تقرير نتيجة طالب |
| `/Roles` | إدارة الأدوار والصلاحيات للمستخدم صاحب دور Manager |
| `/Users` | إدارة المستخدمين |

العمليات المحمية تحتاج الأدوار أو Permission Claims المناسبة.

### نطاق النسخة الحالية

تغطي النسخة الحالية السجلات التعليمية والتسجيل في المقررات والدرجات وإدارة الوصول باستخدام Identity. ويتضمن مستودع بيانات الطلاب حذفًا منطقيًا مع فلترة القائمة الافتراضية.

### خطط التطوير القادمة

هذه تحسينات مخططة، ولا تُحسب ضمن المميزات المكتملة حاليًا.

- [ ] إضافة تهيئة قابلة للتكرار للأدوار وأول حساب مدير للتطوير.
- [ ] توحيد فلتر الحذف المنطقي في البحث عن الطلاب والاستعلامات المرتبطة.
- [ ] نقل إعدادات SMTP خارج الكود وإزالة بيانات الدخول المكتوبة في مساعد البريد.
- [ ] مراجعة مراجع الحزم القديمة وتوحيدها مع تقنيات ASP.NET Core.
- [ ] إضافة اختبارات تكامل للتسجيل والدرجات والصلاحيات وسلوك الحذف.

### ملاحظات الإعداد

- تُجهّز أدوار التطوير وصلاحياتها وفق قسم التشغيل؛ التهيئة التلقائية ضمن الخطة القادمة.
- استعلام البحث بالاسم لا يستبعد المحذوف منطقيًا في النسخة الحالية؛ ينبغي مراعاة هذا السلوك إلى حين تحديث الفلاتر.
- ملف `Helpers/EmailSettings.cs` يحتوي حاليًا إعدادات وبيانات SMTP داخل الكود؛ يلزم استبدال الإعدادات وتغيير أي بيانات دخول سبق نشرها قبل تفعيل البريد ببيانات حقيقية.
- توجد مراجع لحزم ASP.NET/MVC قديمة قد تحتاج معالجة توافق أثناء الاستعادة أو البناء.
- روجعت خطوات التشغيل من المصدر، ولم يُنفّذ البناء أو Migrations أو اختبار الواجهات أثناء تحديث التوثيق.

### المطوّرة

[تسنيم شحاتة](https://github.com/tasneem2ahmad)
