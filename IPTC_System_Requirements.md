# نظام الاختبارات المعرفية والأدائية IPTC - المتطلبات الشاملة

## 1. تحليل المتطلبات من ملف PDF

### أ. الاختبار المعرفي
- **الهدف**: قياس المعارف والمفاهيم (34% من الكفايات)
- **درجة النجاح**: 70%
- **الشرط**: اجتياز الاختبار المعرفي للوصول للاختبار الأدائي
- **الأمان**: نظام أمان عالي مع تشفير الأسئلة والإجابات

### ب. الاختبار الأدائي (مقياس الأداء)
- **الهدف**: قياس الأداءات المهنية (66% من الكفايات)
- **درجة النجاح**: 70%
- **المكونات**:
  1. **خطة درس** (30 درجة)
  2. **مقطع مرئي** (40 درجة) 
  3. **ملف إنجاز** (30 درجة)

## 2. الجداول المطلوبة في قاعدة البيانات

### أ. جداول الاختبار المعرفي المحسن

#### 1. `knowledge_exams` (اختبارات معرفية محسنة)
```sql
- id (primary key)
- title (string) - عنوان الاختبار
- description (text) - وصف الاختبار
- duration (integer) - مدة الاختبار بالدقائق
- passing_score (decimal) - درجة النجاح (70%)
- max_attempts (integer) - عدد المحاولات المسموحة
- is_active (boolean) - حالة الاختبار
- security_level (enum: 'basic', 'medium', 'high') - مستوى الأمان
- encryption_key (string) - مفتاح التشفير
- created_at, updated_at
```

#### 2. `knowledge_questions` (أسئلة معرفية مؤمنة)
```sql
- id (primary key)
- knowledge_exam_id (foreign key)
- question_text (text) - نص السؤال
- question_type (enum: 'multiple_choice', 'true_false', 'essay')
- difficulty_level (enum: 'easy', 'medium', 'hard')
- points (decimal) - نقاط السؤال
- is_encrypted (boolean) - هل السؤال مشفر
- created_at, updated_at
```

#### 3. `knowledge_question_options` (خيارات الأسئلة)
```sql
- id (primary key)
- knowledge_question_id (foreign key)
- option_text (text) - نص الخيار
- is_correct (boolean) - هل الإجابة صحيحة
- order_number (integer) - ترتيب الخيار
- created_at, updated_at
```

#### 4. `knowledge_exam_results` (نتائج الاختبارات المعرفية)
```sql
- id (primary key)
- user_id (foreign key)
- knowledge_exam_id (foreign key)
- score (decimal) - الدرجة المحققة
- total_score (decimal) - الدرجة الكلية
- percentage (decimal) - النسبة المئوية
- is_passed (boolean) - هل اجتاز الاختبار
- attempt_number (integer) - رقم المحاولة
- started_at (timestamp) - وقت بداية الاختبار
- completed_at (timestamp) - وقت انتهاء الاختبار
- created_at, updated_at
```

### ب. جداول الاختبار الأدائي

#### 5. `performance_exams` (اختبارات أدائية)
```sql
- id (primary key)
- title (string) - عنوان الاختبار الأدائي
- description (text) - وصف الاختبار
- total_score (decimal) - الدرجة الكلية (100)
- passing_score (decimal) - درجة النجاح (70)
- is_active (boolean) - حالة الاختبار
- created_at, updated_at
```

#### 6. `performance_criteria` (معايير التحكيم)
```sql
- id (primary key)
- performance_exam_id (foreign key)
- name (string) - اسم المعيار
- description (text) - وصف المعيار
- max_score (decimal) - الدرجة القصوى للمعيار
- weight (decimal) - وزن المعيار
- order_number (integer) - ترتيب المعيار
- created_at, updated_at
```

#### 7. `performance_indicators` (مؤشرات المعايير)
```sql
- id (primary key)
- performance_criteria_id (foreign key)
- name (string) - اسم المؤشر
- description (text) - وصف المؤشر
- max_score (decimal) - الدرجة القصوى للمؤشر
- weight (decimal) - وزن المؤشر
- order_number (integer) - ترتيب المؤشر
- created_at, updated_at
```

#### 8. `performance_submissions` (تقديمات الطلاب)
```sql
- id (primary key)
- user_id (foreign key)
- performance_exam_id (foreign key)
- lesson_plan_file (string) - ملف خطة الدرس
- video_file (string) - ملف المقطع المرئي
- portfolio_file (string) - ملف الإنجاز
- status (enum: 'pending', 'under_review', 'completed', 'rejected')
- total_score (decimal) - الدرجة الكلية
- is_passed (boolean) - هل اجتاز الاختبار
- submitted_at (timestamp) - وقت التقديم
- reviewed_at (timestamp) - وقت المراجعة
- created_at, updated_at
```

#### 9. `performance_submission_scores` (درجات التقديمات)
```sql
- id (primary key)
- performance_submission_id (foreign key)
- performance_criteria_id (foreign key)
- score (decimal) - الدرجة المحققة
- comments (text) - ملاحظات المحكم
- judged_by (foreign key to users) - المحكم
- judged_at (timestamp) - وقت التحكيم
- created_at, updated_at
```

#### 10. `performance_submission_indicator_scores` (درجات المؤشرات)
```sql
- id (primary key)
- performance_submission_id (foreign key)
- performance_indicator_id (foreign key)
- score (decimal) - الدرجة المحققة
- comments (text) - ملاحظات المحكم
- judged_by (foreign key to users) - المحكم
- judged_at (timestamp) - وقت التحكيم
- created_at, updated_at
```

### ج. جداول إدارة المحكمين

#### 11. `judges` (المحكمين)
```sql
- id (primary key)
- user_id (foreign key)
- specialization (string) - التخصص
- experience_years (integer) - سنوات الخبرة
- is_active (boolean) - حالة المحكم
- max_submissions_per_day (integer) - الحد الأقصى للتقديمات يومياً
- created_at, updated_at
```

#### 12. `judge_assignments` (توزيع المحكمين)
```sql
- id (primary key)
- judge_id (foreign key)
- performance_submission_id (foreign key)
- assignment_type (enum: 'all_criteria', 'specific_criteria') - نوع التوزيع
- assigned_criteria (json) - المعايير المخصصة
- status (enum: 'assigned', 'in_progress', 'completed')
- assigned_at (timestamp) - وقت التوزيع
- completed_at (timestamp) - وقت الانتهاء
- created_at, updated_at
```

### د. جداول الفالديشن

#### 13. `file_validations` (فالديشن الملفات)
```sql
- id (primary key)
- performance_submission_id (foreign key)
- file_type (enum: 'lesson_plan', 'video', 'portfolio')
- validation_type (enum: 'automatic', 'manual') - نوع الفالديشن
- validation_status (enum: 'pending', 'passed', 'failed')
- validation_notes (text) - ملاحظات الفالديشن
- validated_by (foreign key to users) - من قام بالفالديشن
- validated_at (timestamp) - وقت الفالديشن
- created_at, updated_at
```

## 3. Controllers المطلوبة

### أ. `KnowledgeExamController`
```php
- index() - عرض الاختبارات المعرفية
- show($id) - عرض اختبار معين
- start($id) - بدء الاختبار
- submit() - تقديم الإجابات
- results() - عرض النتائج
- admin_index() - لوحة إدارة الاختبارات المعرفية
- admin_create() - إنشاء اختبار جديد
- admin_edit($id) - تعديل اختبار
- admin_delete($id) - حذف اختبار
```

### ب. `PerformanceExamController`
```php
- index() - عرض الاختبارات الأدائية
- show($id) - عرض اختبار معين
- submit() - تقديم الملفات
- status() - حالة التقديم
- admin_index() - لوحة إدارة الاختبارات الأدائية
- admin_create() - إنشاء اختبار أدائي جديد
- admin_edit($id) - تعديل اختبار أدائي
- admin_delete($id) - حذف اختبار أدائي
```

### ج. `JudgeController`
```php
- dashboard() - لوحة تحكم المحكم
- assignments() - التوزيعات المخصصة
- review($id) - مراجعة تقديم
- score() - إعطاء الدرجات
- criteria_scores() - درجات المعايير
- indicator_scores() - درجات المؤشرات
```

### د. `AdminController`
```php
- judge_assignments() - توزيع المحكمين
- performance_reports() - تقارير الأداء
- validation_queue() - قائمة الفالديشن
- manage_judges() - إدارة المحكمين
- system_reports() - تقارير النظام
```

## 4. Models المطلوبة

### أ. `KnowledgeExam`
```php
- relationships: questions(), results()
- methods: isActive(), getPassingScore(), encryptQuestion()
```

### ب. `KnowledgeQuestion`
```php
- relationships: exam(), options()
- methods: getCorrectAnswer(), isEncrypted()
```

### ج. `PerformanceExam`
```php
- relationships: criteria(), submissions()
- methods: getTotalScore(), isActive()
```

### د. `PerformanceCriteria`
```php
- relationships: exam(), indicators(), submissionScores()
- methods: getMaxScore(), getWeight()
```

### ه. `PerformanceSubmission`
```php
- relationships: user(), exam(), scores(), indicatorScores()
- methods: getTotalScore(), isPassed(), getStatus()
```

### و. `Judge`
```php
- relationships: user(), assignments()
- methods: isActive(), getAssignments()
```

## 5. Views المطلوبة

### أ. الاختبار المعرفي
```
- knowledge-exams/index.blade.php
- knowledge-exams/show.blade.php
- knowledge-exams/start.blade.php
- knowledge-exams/results.blade.php
- admin/knowledge-exams/index.blade.php
- admin/knowledge-exams/create.blade.php
- admin/knowledge-exams/edit.blade.php
```

### ب. الاختبار الأدائي
```
- performance-exams/index.blade.php
- performance-exams/show.blade.php
- performance-exams/submit.blade.php
- performance-exams/status.blade.php
- admin/performance-exams/index.blade.php
- admin/performance-exams/create.blade.php
- admin/performance-exams/edit.blade.php
```

### ج. لوحة المحكم
```
- judge/dashboard.blade.php
- judge/assignments.blade.php
- judge/review.blade.php
- judge/scoring.blade.php
- judge/criteria-scores.blade.php
- judge/indicator-scores.blade.php
```

### د. لوحة الإدارة
```
- admin/judge-assignments.blade.php
- admin/performance-reports.blade.php
- admin/validation-queue.blade.php
- admin/manage-judges.blade.php
- admin/system-reports.blade.php
```

## 6. Routes المطلوبة

### أ. الاختبار المعرفي
```php
Route::get('/knowledge-exams', [KnowledgeExamController::class, 'index'])->name('knowledge-exams.index');
Route::get('/knowledge-exams/{id}', [KnowledgeExamController::class, 'show'])->name('knowledge-exams.show');
Route::post('/knowledge-exams/{id}/start', [KnowledgeExamController::class, 'start'])->name('knowledge-exams.start');
Route::post('/knowledge-exams/submit', [KnowledgeExamController::class, 'submit'])->name('knowledge-exams.submit');
Route::get('/knowledge-exams/results', [KnowledgeExamController::class, 'results'])->name('knowledge-exams.results');

// Admin routes
Route::prefix('admin')->middleware(['auth', 'admin'])->group(function () {
    Route::get('/knowledge-exams', [KnowledgeExamController::class, 'admin_index'])->name('admin.knowledge-exams.index');
    Route::get('/knowledge-exams/create', [KnowledgeExamController::class, 'admin_create'])->name('admin.knowledge-exams.create');
    Route::post('/knowledge-exams', [KnowledgeExamController::class, 'admin_store'])->name('admin.knowledge-exams.store');
    Route::get('/knowledge-exams/{id}/edit', [KnowledgeExamController::class, 'admin_edit'])->name('admin.knowledge-exams.edit');
    Route::put('/knowledge-exams/{id}', [KnowledgeExamController::class, 'admin_update'])->name('admin.knowledge-exams.update');
    Route::delete('/knowledge-exams/{id}', [KnowledgeExamController::class, 'admin_delete'])->name('admin.knowledge-exams.delete');
});
```

### ب. الاختبار الأدائي
```php
Route::get('/performance-exams', [PerformanceExamController::class, 'index'])->name('performance-exams.index');
Route::get('/performance-exams/{id}', [PerformanceExamController::class, 'show'])->name('performance-exams.show');
Route::post('/performance-exams/submit', [PerformanceExamController::class, 'submit'])->name('performance-exams.submit');
Route::get('/performance-exams/status', [PerformanceExamController::class, 'status'])->name('performance-exams.status');

// Admin routes
Route::prefix('admin')->middleware(['auth', 'admin'])->group(function () {
    Route::get('/performance-exams', [PerformanceExamController::class, 'admin_index'])->name('admin.performance-exams.index');
    Route::get('/performance-exams/create', [PerformanceExamController::class, 'admin_create'])->name('admin.performance-exams.create');
    Route::post('/performance-exams', [PerformanceExamController::class, 'admin_store'])->name('admin.performance-exams.store');
    Route::get('/performance-exams/{id}/edit', [PerformanceExamController::class, 'admin_edit'])->name('admin.performance-exams.edit');
    Route::put('/performance-exams/{id}', [PerformanceExamController::class, 'admin_update'])->name('admin.performance-exams.update');
    Route::delete('/performance-exams/{id}', [PerformanceExamController::class, 'admin_delete'])->name('admin.performance-exams.delete');
});
```

### ج. المحكمين
```php
Route::prefix('judge')->middleware(['auth', 'judge'])->group(function () {
    Route::get('/dashboard', [JudgeController::class, 'dashboard'])->name('judge.dashboard');
    Route::get('/assignments', [JudgeController::class, 'assignments'])->name('judge.assignments');
    Route::get('/review/{id}', [JudgeController::class, 'review'])->name('judge.review');
    Route::post('/score', [JudgeController::class, 'score'])->name('judge.score');
    Route::get('/criteria-scores', [JudgeController::class, 'criteria_scores'])->name('judge.criteria-scores');
    Route::get('/indicator-scores', [JudgeController::class, 'indicator_scores'])->name('judge.indicator-scores');
});
```

### د. الإدارة
```php
Route::prefix('admin')->middleware(['auth', 'admin'])->group(function () {
    Route::get('/judge-assignments', [AdminController::class, 'judge_assignments'])->name('admin.judge-assignments');
    Route::get('/performance-reports', [AdminController::class, 'performance_reports'])->name('admin.performance-reports');
    Route::get('/validation-queue', [AdminController::class, 'validation_queue'])->name('admin.validation-queue');
    Route::get('/manage-judges', [AdminController::class, 'manage_judges'])->name('admin.manage-judges');
    Route::get('/system-reports', [AdminController::class, 'system_reports'])->name('admin.system-reports');
});
```

## 7. الميزات الأمنية المطلوبة

### أ. تشفير الأسئلة والإجابات
- تشفير نص السؤال في قاعدة البيانات
- تشفير خيارات الإجابة
- مفتاح تشفير فريد لكل اختبار

### ب. حماية من النسخ والطباعة
- منع النسخ من الصفحة
- منع الطباعة
- منع فتح أدوات المطور
- منع التصوير الشاشة

### ج. تتبع محاولات الاختبار
- تسجيل وقت بداية الاختبار
- تسجيل وقت انتهاء الاختبار
- منع إعادة فتح الاختبار بعد الانتهاء
- تسجيل عدد المحاولات

### د. تشفير الملفات المرفوعة
- تشفير ملفات خطة الدرس
- تشفير ملفات الفيديو
- تشفير ملفات الإنجاز
- التحقق من نوع الملف

### ه. نظام صلاحيات متقدم
- صلاحيات الطالب
- صلاحيات المحكم
- صلاحيات الإدارة
- صلاحيات المشرف العام

## 8. خطة التنفيذ

### المرحلة الأولى: قاعدة البيانات
1. إنشاء جداول الاختبار المعرفي
2. إنشاء جداول الاختبار الأدائي
3. إنشاء جداول المحكمين
4. إنشاء جداول الفالديشن

### المرحلة الثانية: Controllers و Models
1. إنشاء Models مع العلاقات
2. إنشاء Controllers الأساسية
3. إنشاء Controllers الإدارية
4. إنشاء Controllers المحكمين

### المرحلة الثالثة: Views
1. إنشاء صفحات الاختبار المعرفي
2. إنشاء صفحات الاختبار الأدائي
3. إنشاء لوحة المحكم
4. إنشاء لوحة الإدارة

### المرحلة الرابعة: الأمان
1. تطبيق التشفير
2. تطبيق الحماية من النسخ
3. تطبيق نظام الصلاحيات
4. تطبيق تتبع المحاولات

### المرحلة الخامسة: الاختبار والتحسين
1. اختبار الوظائف الأساسية
2. اختبار الأمان
3. تحسين الأداء
4. إصلاح الأخطاء

## 9. المتطلبات التقنية

### أ. Laravel Framework
- Laravel 10.x
- PHP 8.1+
- MySQL 8.0+

### ب. المكتبات المطلوبة
- Laravel Sanctum (للمصادقة)
- Laravel Encryption (للتشفير)
- Laravel File Storage (للملفات)
- Laravel Queue (للعمليات الخلفية)

### ج. متطلبات الخادم
- مساحة تخزين كافية للملفات
- معالج قوي للعمليات الخلفية
- ذاكرة كافية للعمليات المتزامنة

## 10. ملاحظات مهمة

1. **الطلاب الحاليين**: وضع فلاج أن جميع الطلاب الحاليين اجتازوا الاختبار المعرفي
2. **الأمان العالي**: تطبيق أعلى معايير الأمان للاختبار المعرفي
3. **المرونة**: إمكانية توزيع المحكمين بطرق مختلفة
4. **التتبع**: تتبع كامل لجميع العمليات
5. **التقارير**: تقارير شاملة لجميع العمليات

---

**ملاحظة**: هذا الملف يحتوي على جميع المتطلبات والخطة الشاملة لتطوير نظام الاختبارات المعرفية والأدائية IPTC. يمكن البدء في التنفيذ حسب الأولويات المحددة.