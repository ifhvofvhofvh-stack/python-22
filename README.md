# python-22
موفع لتعليم لغة بايثون تم بحمد الله وفضل الاشرار
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>الاشرار في كل مكان - تعلم بايثون</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
            color: #333;
            line-height: 1.6;
        }

        /* شريط التنقل */
        .navbar {
            background: #0a0a1a;
            color: white;
            padding: 1rem 2rem;
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
            border-bottom: 2px solid #e94560;
        }

        .navbar h1 {
            font-size: 1.5rem;
        }

        .navbar h1 span {
            color: #e94560;
            text-shadow: 0 0 10px rgba(233,69,96,0.5);
        }

        /* الحاوية الرئيسية */
        .container {
            display: flex;
            margin-top: 70px;
            min-height: calc(100vh - 70px);
        }

        /* القائمة الجانبية */
        .sidebar {
            width: 280px;
            background: #0f0f23;
            color: white;
            position: fixed;
            height: calc(100vh - 70px);
            overflow-y: auto;
            right: 0;
            border-left: 1px solid #e94560;
        }

        .sidebar h3 {
            padding: 1rem;
            background: #1a1a2e;
            text-align: center;
            color: #e94560;
        }

        .sidebar ul {
            list-style: none;
        }

        .sidebar li {
            padding: 0.8rem 1rem;
            border-bottom: 1px solid #1a1a3e;
            cursor: pointer;
            transition: all 0.3s;
        }

        .sidebar li:hover {
            background: #e94560;
            padding-right: 1.5rem;
        }

        .sidebar li.active {
            background: #e94560;
            border-right: 4px solid #ffd700;
        }

        /* محتوى الدرس */
        .content {
            flex: 1;
            margin-right: 280px;
            padding: 2rem;
            background: #f0f2f5;
        }

        .lesson-card {
            background: white;
            border-radius: 15px;
            padding: 2rem;
            margin-bottom: 2rem;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .lesson-card h2 {
            color: #e94560;
            margin-bottom: 1rem;
            font-size: 1.8rem;
        }

        .lesson-card h3 {
            color: #0f3460;
            margin: 1.5rem 0 0.8rem 0;
        }

        .code-block {
            background: #1e1e2f;
            color: #f8f8f2;
            padding: 1rem;
            border-radius: 10px;
            margin: 1rem 0;
            overflow-x: auto;
            font-family: 'Courier New', monospace;
            font-size: 0.9rem;
            direction: ltr;
            text-align: left;
        }

        .code-block pre {
            margin: 0;
        }

        .note {
            background: #fff3cd;
            border-right: 4px solid #ffc107;
            padding: 1rem;
            margin: 1rem 0;
            border-radius: 8px;
        }

        .tip {
            background: #d4edda;
            border-right: 4px solid #28a745;
            padding: 1rem;
            margin: 1rem 0;
            border-radius: 8px;
        }

        .exercise {
            background: #e7f3ff;
            border-right: 4px solid #2196f3;
            padding: 1rem;
            margin: 1rem 0;
            border-radius: 8px;
        }

        button {
            background: #e94560;
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1rem;
            transition: all 0.3s;
            margin-top: 1rem;
        }

        button:hover {
            background: #c73e56;
            transform: scale(1.05);
        }

        .output {
            background: #2d2d44;
            color: #a5d6ff;
            padding: 1rem;
            border-radius: 8px;
            margin-top: 1rem;
            font-family: monospace;
            direction: ltr;
            text-align: left;
        }

        /* تذييل الصفحة */
        .footer {
            background: #0a0a1a;
            color: #888;
            text-align: center;
            padding: 1.5rem;
            border-top: 1px solid #e94560;
        }

        .footer .telegram {
            margin-top: 0.5rem;
        }

        .footer .telegram a {
            color: #e94560;
            text-decoration: none;
            font-weight: bold;
        }

        .footer .telegram a:hover {
            text-decoration: underline;
        }

        @media (max-width: 768px) {
            .sidebar {
                width: 100%;
                position: relative;
                height: auto;
            }
            .content {
                margin-right: 0;
            }
            .container {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <h1>🐍 <span>الاشرار في كل مكان</span> | تعلم بايثون من الصفر</h1>
    </nav>

    <div class="container">
        <aside class="sidebar">
            <h3>📚 دروس البايثون</h3>
            <ul>
                <li class="active" data-lesson="0">🎯 الدرس 1: مقدمة عن بايثون</li>
                <li data-lesson="1">📦 الدرس 2: المتغيرات وأنواع البيانات</li>
                <li data-lesson="2">✏️ الدرس 3: المدخلات والمخرجات</li>
                <li data-lesson="3">🔢 الدرس 4: العمليات الحسابية</li>
                <li data-lesson="4">⚖️ الدرس 5: الجمل الشرطية (if/else)</li>
                <li data-lesson="5">🔄 الدرس 6: حلقات التكرار (for/while)</li>
                <li data-lesson="6">📝 الدرس 7: القوائم (Lists)</li>
                <li data-lesson="7">📖 الدرس 8: القواميس (Dictionaries)</li>
                <li data-lesson="8">🎯 الدرس 9: الدوال (Functions)</li>
                <li data-lesson="9">🏆 الدرس 10: مشروع عملي</li>
            </ul>
        </aside>

        <main class="content" id="content">
            <!-- سيتم ملء المحتوى هنا بواسطة JavaScript -->
        </main>
    </div>

    <footer class="footer">
        <div class="footer-content">
            <p>جميع الحقوق محفوظة © 2025 | الاشرار في كل مكان</p>
            <div class="telegram">
                📱 تيليجرام: <a href="https://t.me/K4P4P" target="_blank">@K4P4P</a>
            </div>
            <p style="margin-top: 0.8rem; color: #e94560;">تم بحمد الله ✅</p>
        </div>
    </footer>

    <script>
        // محتوى الدروس كاملاً
        const lessons = [
            {
                title: "🎯 الدرس 1: مقدمة عن بايثون",
                content: `
                    <h2>🎯 ما هي بايثون؟</h2>
                    <p>بايثون هي لغة برمجة عالية المستوى، سهلة التعلم، وتستخدم في مجالات عديدة مثل:</p>
                    <ul style="margin-right: 2rem; margin-top: 0.5rem;">
                        <li>تطوير المواقع والتطبيقات</li>
                        <li>تحليل البيانات والذكاء الاصطناعي</li>
                        <li>الأتمتة والروبوتات</li>
                        <li>الألعاب والتطبيقات العلمية</li>
                    </ul>

                    <h3>💻 تثبيت بايثون</h3>
                    <p>لبدء تعلم بايثون، يمكنك:</p>
                    <ol style="margin-right: 2rem;">
                        <li>تحميل بايثون من الموقع الرسمي: python.org</li>
                        <li>استخدام محرر أكواد مثل VS Code أو PyCharm</li>
                        <li>أو استخدام بيئة تفاعلية عبر الإنترنت مثل Replit</li>
                    </ol>

                    <div class="code-block">
                        <pre># أول برنامج في بايثون
print("مرحباً بك في عالم البرمجة!")
print("أنا أول برنامج لك في بايثون 🐍")</pre>
                    </div>

                    <div class="tip">
                        💡 <strong>نصيحة:</strong> يمكنك تجربة الكود فوراً! اكتب الكود أعلاه في أي محرر بايثون وشاهد النتيجة.
                    </div>

                    <button onclick="showNextLesson(1)">📖 انتقل إلى الدرس التالي ←</button>
                `
            },
            {
                title: "📦 الدرس 2: المتغيرات وأنواع البيانات",
                content: `
                    <h2>📦 المتغيرات في بايثون</h2>
                    <p>المتغير هو مكان في الذاكرة نستخدمه لتخزين البيانات. في بايثون، لا تحتاج لتحديد نوع المتغير مسبقاً!</p>

                    <h3>🔤 أنواع البيانات الأساسية:</h3>
                    <ul style="margin-right: 2rem;">
                        <li><strong>int</strong> : الأعداد الصحيحة (مثال: 10، -5، 1000)</li>
                        <li><strong>float</strong> : الأعداد العشرية (مثال: 3.14، 2.5، -0.75)</li>
                        <li><strong>str</strong> : النصوص (مثال: "مرحباً"، 'Python'، "123")</li>
                        <li><strong>bool</strong> : القيم المنطقية (True أو False)</li>
                    </ul>

                    <div class="code-block">
                        <pre># أمثلة على المتغيرات
name = "أحمد"          # متغير نصي (str)
age = 25               # متغير رقمي صحيح (int)
height = 1.75          # متغير رقم عشري (float)
is_student = True      # متغير منطقي (bool)

# طباعة المتغيرات
print("الاسم:", name)
print("العمر:", age)
print("الطول:", height)
print("طالب؟", is_student)</pre>
                    </div>

                    <div class="note">
                        📌 <strong>ملاحظة مهمة:</strong> اسم المتغير يجب أن يبدأ بحرف أو شرطة سفلية (_)، ويمكن أن يحتوي على أرقام ولكن ليس في البداية!
                    </div>

                    <div class="code-block">
                        <pre># قواعد تسمية المتغيرات
my_name = "سارة"       # ✅ صحيح (استخدام _ بين الكلمات)
myName = "سارة"        # ✅ صحيح (camelCase)
MyName = "سارة"        # ✅ صحيح (PascalCase)
name123 = "سارة"       # ✅ صحيح (يحتوي على أرقام)
123name = "سارة"       # ❌ خطأ (يبدأ برقم)</pre>
                    </div>

                    <div class="exercise">
                        🧪 <strong>تمرين:</strong> قم بإنشاء متغيرات تخزن اسمك، عمرك، مدينتك، ثم اطبعها باستخدام print()
                    </div>

                    <button onclick="showNextLesson(2)">📖 انتقل إلى الدرس التالي ←</button>
                `
            },
            {
                title: "✏️ الدرس 3: المدخلات والمخرجات",
                content: `
                    <h2>✏️ التعامل مع المدخلات والمخرجات</h2>
                    <p>في بايثون، نستخدم <code>print()</code> لإخراج البيانات إلى الشاشة، و <code>input()</code> لاستقبال مدخلات من المستخدم.</p>

                    <h3>📤 دالة print()</h3>
                    <div class="code-block">
                        <pre># طباعة نص
print("مرحباً بالجميع")

# طباعة متغيرات
name = "محمد"
print(name)

# طباعة أكثر من شيء
print("الاسم:", name, "العمر:", 30)</pre>
                    </div>

                    <h3>📥 دالة input()</h3>
                    <div class="code-block">
                        <pre># استقبال مدخلات من المستخدم
name = input("أدخل اسمك: ")
age = input("أدخل عمرك: ")

print("أهلاً بك يا", name)
print("عمرك هو", age, "سنة")</pre>
                    </div>

                    <div class="note">
                        📌 <strong>تنبيه:</strong> دالة input() دائماً ترجع قيمة نصية (str)، حتى إذا أدخل المستخدم أرقاماً!
                    </div>

                    <div class="code-block">
                        <pre># تحويل المدخلات إلى أرقام
age = input("أدخل عمرك: ")
age = int(age)  # تحويل النص إلى رقم صحيح

print("بعد 5 سنوات، سيكون عمرك", age + 5)</pre>
                    </div>

                    <div class="tip">
                        💡 <strong>تنسيق النصوص (f-strings):</strong> طريقة حديثة وسهلة لدمج النصوص والمتغيرات
                    </div>

                    <div class="code-block">
                        <pre># استخدام f-strings
name = "ليلى"
age = 22
print(f"اسمي {name} وعمري {age} سنة")

# يمكنك حتى كتابة تعابير داخل {}
price = 100
tax = 0.15
print(f"السعر مع الضريبة: {price + (price * tax)}")</pre>
                    </div>

                    <div class="exercise">
                        🧪 <strong>تمرين:</strong> اكتب برنامجاً يسأل المستخدم عن اسمه ومسقط رأسه، ثم يرحب به ويقول "أهلاً بك يا [الاسم] من [مسقط الرأس]"
                    </div>

                    <button onclick="showNextLesson(3)">📖 انتقل إلى الدرس التالي ←</button>
                `
            },
            {
                title: "🔢 الدرس 4: العمليات الحسابية",
                content: `
                    <h2>🔢 العمليات الحسابية في بايثون</h2>
                    <p>بايثون تدعم جميع العمليات الحسابية الأساسية والمتقدمة.</p>

                    <h3>➕ العمليات الأساسية:</h3>
                    <ul style="margin-right: 2rem;">
                        <li><strong>+</strong> : الجمع</li>
                        <li><strong>-</strong> : الطرح</li>
                        <li><strong>*</strong> : الضرب</li>
                        <li><strong>/</strong> : القسمة (تعيد عدد عشري)</li>
                        <li><strong>//</strong> : القسمة الصحيحة</li>
                        <li><strong>%</strong> : باقي القسمة</li>
                        <li><strong>**</strong> : الأس (القوة)</li>
                    </ul>

                    <div class="code-block">
                        <pre># أمثلة على العمليات الحسابية
x = 10
y = 3

print(x + y)   # 13
print(x - y)   # 7
print(x * y)   # 30
print(x / y)   # 3.333...
print(x // y)  # 3 (قسمة صحيحة)
print(x % y)   # 1 (باقي القسمة)
print(x ** y)  # 1000 (10^3)</pre>
                    </div>

                    <h3>📈 ترتيب العمليات (PEMDAS):</h3>
                    <div class="code-block">
                        <pre># بايثون تتبع ترتيب العمليات الحسابية
result = 2 + 3 * 4      # 14 (الضرب أولاً)
result = (2 + 3) * 4    # 20 (القوس أولاً)
print(result)

# مثال معقد
result = (5 + 3) * 2 ** 3 / 4
print(result)  # (8 * 8) / 4 = 64 / 4 = 16</pre>
                    </div>

                    <div class="code-block">
                        <pre># اختصارات مفيدة
counter = 0
counter += 5     # نفس counter = counter + 5
counter -= 2     # نفس counter = counter - 2
counter *= 3     # نفس counter = counter * 3
counter /= 2     # نفس counter = counter / 2

print(counter)   # 4.5</pre>
                    </div>

                    <div class="exercise">
                        🧪 <strong>تمرين:</strong> اكتب برنامجاً يحسب مساحة دائرة (π × نصف القطر²) حيث يقوم المستخدم بإدخال نصف القطر.
                    </div>

                    <button onclick="showNextLesson(4)">📖 انتقل إلى الدرس التالي ←</button>
                `
            },
            {
                title: "⚖️ الدرس 5: الجمل الشرطية (if/else)",
                content: `
                    <h2>⚖️ التحكم في تدفق البرنامج - الجمل الشرطية</h2>
                    <p>الجمل الشرطية تسمح للبرنامج باتخاذ قرارات مختلفة بناءً على شروط معينة.</p>

                    <h3>🔀 صيغة if/else:</h3>
                    <div class="code-block">
                        <pre># مثال بسيط
age = 18

if age >= 18:
    print("أنت بالغ")
    print("يمكنك التصويت")
else:
    print("أنت قاصر")
    print("لا يمكنك التصويت")</pre>
                    </div>

                    <h3>📊 مقارنات متعددة:</h3>
                    <div class="code-block">
                        <pre># استخدام elif (else if)
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
    grade = "F"

print(f"تقديرك هو: {grade}")</pre>
                    </div>

                    <h3>🤝 العمليات المنطقية:</h3>
                    <ul style="margin-right: 2rem;">
                        <li><strong>and</strong> : كل الشروط صحيحة</li>
                        <li><strong>or</strong> : شرط واحد على الأقل صحيح</li>
                        <li><strong>not</strong> : عكس القيمة المنطقية</li>
                    </ul>

                    <div class="code-block">
                        <pre># أمثلة على العمليات المنطقية
age = 20
has_license = True

if age >= 18 and has_license:
    print("يمكنك قيادة السيارة")

if age < 12 or age > 60:
    print("تذكرة مخفضة")

if not has_license:
    print("يجب الحصول على رخصة قيادة")</pre>
                    </div>

                    <div class="tip">
                        💡 <strong>الشرط الثلاثي (Ternary Operator):</strong> طريقة مختصرة للكتابة
                    </div>

                    <div class="code-block">
                        <pre># الطريقة المختصرة
age = 20
status = "بالغ" if age >= 18 else "قاصر"
print(status)  # "بالغ"</pre>
                    </div>

                    <div class="exercise">
                        🧪 <strong>تمرين:</strong> اكتب برنامجاً يطلب من المستخدم إدخال رقم، ثم يخبره إذا كان الرقم موجباً، سالباً، أم صفر.
                    </div>

                    <button onclick="showNextLesson(5)">📖 انتقل إلى الدرس التالي ←</button>
                `
            },
            {
                title: "🔄 الدرس 6: حلقات التكرار (for/while)",
                content: `
                    <h2>🔄 التكرار في بايثون</h2>
                    <p>الحلقات تسمح لنا بتنفيذ نفس الكود عدة مرات.</p>

                    <h3>🔁 حلقة for:</h3>
                    <div class="code-block">
                        <pre># التكرار على قائمة من الأرقام
for i in range(5):
    print(f"التكرار رقم {i}")

# التكرار على نص
for letter in "Python":
    print(letter)

# التكرار على قائمة
fruits = ["تفاح", "موز", "برتقال"]
for fruit in fruits:
    print(f"أنا أحب {fruit}")</pre>
                    </div>

                    <h3>🔄 دالة range():</h3>
                    <div class="code-block">
                        <pre># range(start, stop, step)
for i in range(1, 11):      # من 1 إلى 10
    print(i)

for i in range(0, 20, 2):   # الأعداد الزوجية
    print(i)

for i in range(10, 0, -1):  # تنازلياً
    print(i)</pre>
                    </div>

                    <h3>🔄 حلقة while:</h3>
                    <div class="code-block">
                        <pre># while تستمر طالما الشرط صحيح
count = 1
while count <= 5:
    print(f"العدد: {count}")
    count += 1

# مثال عملي: طلب إدخال حتى يحصل على إجابة صحيحة
password = ""
while password != "python123":
    password = input("أدخل كلمة المرور: ")
    if password != "python123":
        print("كلمة مرور خاطئة، حاول مرة أخرى")
print("تم الدخول بنجاح!")</pre>
                    </div>

                    <h3>⏸️ break و continue:</h3>
                    <div class="code-block">
                        <pre># break: يوقف الحلقة تماماً
for i in range(10):
    if i == 5:
        break
    print(i)  # سيطبع 0 1 2 3 4

# continue: يتخطى التكرار الحالي
for i in range(10):
    if i % 2 == 0:
        continue
    print(i)  # سيطبع الأعداد الفردية فقط</pre>
                    </div>

                    <div class="exercise">
                        🧪 <strong>تمرين:</strong> اكتب برنامجاً يطبع جدول ضرب الرقم 5 باستخدام حلقة for.
                    </div>

                    <button onclick="showNextLesson(6)">📖 انتقل إلى الدرس التالي ←</button>
                `
            },
            {
                title: "📝 الدرس 7: القوائم (Lists)",
                content: `
                    <h2>📝 القوائم في بايثون</h2>
                    <p>القائمة هي مجموعة من العناصر مرتبة وقابلة للتغيير.</p>

                    <h3>📋 إنشاء القوائم:</h3>
                    <div class="code-block">
                        <pre># قوائم بأنواع مختلفة
numbers = [1, 2, 3, 4, 5]
names = ["أحمد", "سارة", "محمد"]
mixed = [1, "مرحباً", 3.14, True]
empty = []  # قائمة فارغة</pre>
                    </div>

                    <h3>🎯 الوصول إلى العناصر:</h3>
                    <div class="code-block">
                        <pre>fruits = ["تفاح", "موز", "برتقال", "مانجو"]

print(fruits[0])    # أول عنصر: "تفاح"
print(fruits[2])    # العنصر الثالث: "برتقال"
print(fruits[-1])   # آخر عنصر: "مانجو"
print(fruits[-2])   # العنصر قبل الأخير: "برتقال"</pre>
                    </div>

                    <h3>✂️ التقطيع (Slicing):</h3>
                    <div class="code-block">
                        <pre>numbers = [0, 1, 2, 3, 4, 5]

print(numbers[1:4])   # [1, 2, 3]
print(numbers[:3])    # [0, 1, 2]
print(numbers[3:])    # [3, 4, 5]
print(numbers[::2])   # [0, 2, 4] (كل عنصرين)</pre>
                    </div>

                    <h3>🛠️ دوال مهمة للقوائم:</h3>
                    <div class="code-block">
                        <pre>my_list = [3, 1, 4, 1, 5]

my_list.append(9)     # إضافة عنصر في النهاية
my_list.insert(2, 10) # إضافة عنصر في موقع محدد
my_list.remove(1)     # حذف أول ظهور للقيمة 1
popped = my_list.pop() # حذف وإرجاع آخر عنصر
my_list.sort()        # ترتيب القائمة
my_list.reverse()     # عكس ترتيب القائمة
print(len(my_list))   # طول القائمة</pre>
                    </div>

                    <div class="tip">
                        💡 <strong>الاستيعاب (List Comprehension):</strong> طريقة مختصرة لإنشاء القوائم
                    </div>

                    <div class="code-block">
                        <pre># الطريقة التقليدية
squares = []
for x in range(10):
    squares.append(x**2)

# نفس الشيء باستخدام list comprehension
squares = [x**2 for x in range(10)]

# مع شرط
even_squares = [x**2 for x in range(10) if x % 2 == 0]</pre>
                    </div>

                    <div class="exercise">
                        🧪 <strong>تمرين:</strong> أنشئ قائمة بأسماء 5 أصدقاء، ثم اطبع كل اسم على سطر منفصل.
                    </div>

                    <button onclick="showNextLesson(7)">📖 انتقل إلى الدرس التالي ←</button>
                `
            },
            {
                title: "📖 الدرس 8: القواميس (Dictionaries)",
                content: `
                    <h2>📖 القواميس في بايثون</h2>
                    <p>القاموس يخزن البيانات على شكل أزواج (مفتاح: قيمة).</p>

                    <h3>📚 إنشاء القواميس:</h3>
                    <div class="code-block">
                        <pre># قاموس بسيط
person = {
    "name": "أحمد",
    "age": 25,
    "city": "القاهرة"
}

# قاموس فارغ
empty_dict = {}

# باستخدام دالة dict()
student = dict(name="سارة", grade=95)</pre>
                    </div>

                    <h3>🔍 الوصول إلى القيم:</h3>
                    <div class="code-block">
                        <pre>person = {"name": "أحمد", "age": 25}

print(person["name"])     # "أحمد"
print(person.get("age"))  # 25
print(person.get("city", "غير موجود"))  # "غير موجود"</pre>
                    </div>

                    <h3>➕ إضافة وتعديل العناصر:</h3>
                    <div class="code-block">
                        <pre>person = {"name": "أحمد"}

person["age"] = 25        # إضافة مفتاح جديد
person["name"] = "محمد"   # تعديل قيمة موجودة
person.update({"city": "القاهرة", "job": "مبرمج"})

print(person)
# {'name': 'محمد', 'age': 25, 'city': 'القاهرة', 'job': 'مبرمج'}</pre>
                    </div>

                    <h3>🗑️ حذف العناصر:</h3>
                    <div class="code-block">
                        <pre>person = {"name": "أحمد", "age": 25, "city": "القاهرة"}

del person["age"]         # حذف مفتاح محدد
city = person.pop("city") # حذف وإرجاع القيمة
person.clear()            # حذف كل العناصر</pre>
                    </div>

                    <h3>🔄 التكرار على القواميس:</h3>
                    <div class="code-block">
                        <pre>person = {"name": "أحمد", "age": 25, "city": "القاهرة"}

# طباعة المفاتيح
for key in person:
    print(key)

# طباعة القيم
for value in person.values():
    print(value)

# طباعة المفاتيح والقيم معاً
for key, value in person.items():
    print(f"{key}: {value}")</pre>
                    </div>

                    <div class="exercise">
                        🧪 <strong>تمرين:</strong> أنشئ قاموساً يمثل كتاباً (عنوان، مؤلف، سنة نشر، عدد صفحات)، ثم اطبع كل المعلومات.
                    </div>

                    <button onclick="showNextLesson(8)">📖 انتقل إلى الدرس التالي ←</button>
                `
            },
            {
                title: "🎯 الدرس 9: الدوال (Functions)",
                content: `
                    <h2>🎯 الدوال في بايثون</h2>
                    <p>الدوال هي كتل من الكود قابلة لإعادة الاستخدام.</p>

                    <h3>📝 تعريف دالة بسيطة:</h3>
                    <div class="code-block">
                        <pre>def say_hello():
    print("مرحباً بك!")

# استدعاء الدالة
say_hello()</pre>
                    </div>

                    <h3>📥 الدوال مع معاملات:</h3>
                    <div class="code-block">
                        <pre>def greet(name):
    print(f"مرحباً {name}!")

greet("أحمد")   # مرحباً أحمد!
greet("سارة")   # مرحباً سارة!</pre>
                    </div>

                    <h3>📤 الدوال مع قيمة إرجاع:</h3>
                    <div class="code-block">
                        <pre>def add(x, y):
    return x + y

result = add(5, 3)
print(result)  # 8

# دوال متعددة الإرجاع
def get_min_max(numbers):
    return min(numbers), max(numbers)

minimum, maximum = get_min_max([1, 5, 3, 9, 2])
print(f"الحد الأدنى: {minimum}, الحد الأقصى: {maximum}")</pre>
                    </div>

                    <h3>⚙️ معاملات افتراضية:</h3>
                    <div class="code-block">
                        <pre>def greet(name, greeting="مرحباً"):
    print(f"{greeting} {name}!")

greet("أحمد")                # مرحباً أحمد!
greet("سارة", "أهلاً")       # أهلاً سارة!</pre>
                    </div>

                    <h3>🌟 معاملات بأسماء:</h3>
                    <div class="code-block">
                        <pre>def create_profile(name, age, city):
    return f"{name}, {age} سنة, من {city}"

# استدعاء بترتيب مختلف
profile = create_profile(city="بيروت", name="ليلى", age=22)
print(profile)</pre>
                    </div>

                    <h3>🎨 نطاق المتغيرات (Scope):</h3>
                    <div class="code-block">
                        <pre>x = 10  # متغير عام (global)

def my_function():
    y = 5  # متغير محلي (local)
    print(x)  # يمكن الوصول للمتغير العام
    print(y)

my_function()
# print(y)  # خطأ! y غير معرف خارج الدالة</pre>
                    </div>

                    <div class="tip">
                        💡 <strong>Docstring:</strong> يمكنك إضافة توثيق للدالة باستخدام """ """
                    </div>

                    <div class="code-block">
                        <pre>def calculate_area(length, width):
    """
    تحسب مساحة المستطيل
    
    المعاملات:
    length: طول المستطيل
    width: عرض المستطيل
    
    الإرجاع:
    مساحة المستطيل
    """
    return length * width

# يمكنك عرض التوثيق
help(calculate_area)</pre>
                    </div>

                    <div class="exercise">
                        🧪 <strong>تمرين:</strong> اكتب دالة تستقبل قائمة أرقام وترجع متوسطها الحسابي.
                    </div>

                    <button onclick="showNextLesson(9)">📖 انتقل إلى الدرس التالي ←</button>
                `
            },
            {
                title: "🏆 الدرس 10: مشروع عملي",
                content: `
                    <h2>🏆 مشروع عملي: آلة حاسبة تفاعلية</h2>
                    <p>هيا نطبق كل ما تعلمناه في مشروع متكامل!</p>

                    <h3>📝 كود الآلة الحاسبة:</h3>
                    <div class="code-block">
                        <pre>def calculator():
    """آلة حاسبة بسيطة تدعم العمليات الأساسية"""
    
    print("=" * 40)
    print("      🧮 الآلة الحاسبة الذكية")
    print("=" * 40)
    
    while True:
        print("\\nالعمليات المتاحة:")
        print("1. جمع (+)")
        print("2. طرح (-)")
        print("3. ضرب (*)")
        print("4. قسمة (/)")
        print("5. خروج")
        
        choice = input("\\nاختر العملية (1-5): ")
        
        if choice == '5':
            print("شكراً لاستخدام الآلة الحاسبة. مع السلامة! 👋")
            break
        
        if choice not in ['1', '2', '3', '4']:
            print("❌ اختيار غير صحيح! حاول مرة أخرى.")
            continue
        
        try:
            num1 = float(input("أدخل الرقم الأول: "))
            num2 = float(input("أدخل الرقم الثاني: "))
        except ValueError:
            print("❌ خطأ: الرجاء إدخال أرقام صحيحة!")
            continue
        
        if choice == '1':
            result = num1 + num2
            operation = "+"
        elif choice == '2':
            result = num1 - num2
            operation = "-"
        elif choice == '3':
            result = num1 * num2
            operation = "*"
        elif choice == '4':
            if num2 == 0:
                print("❌ خطأ: لا يمكن القسمة على صفر!")
                continue
            result = num1 / num2
            operation = "/"
        
        print(f"\\n✅ {num1} {operation} {num2} = {result}")
        print("-" * 40)

# تشغيل الآلة الحاسبة
if __name__ == "__main__":
    calculator()</pre>
                    </div>

                    <h3>🎯 تحديات إضافية للمشروع:</h3>
                    <div class="exercise">
                        <strong>🚀 تحديات لتطوير الآلة الحاسبة:</strong>
                        <ul style="margin-right: 2rem; margin-top: 0.5rem;">
                            <li>أضف عملية حساب القوة (^)</li>
                            <li>أضف عملية إيجاد الجذر التربيعي</li>
                            <li>احتفظ بسجل لعمليات المستخدم</li>
                            <li>أضف خيار لحساب مساحة الأشكال الهندسية</li>
                            <li>قم بإنشاء واجهة رسومية بسيطة باستخدام tkinter</li>
                        </ul>
                    </div>

                    <h3>📚 ماذا بعد؟</h3>
                    <div class="tip">
                        🎉 <strong>مبروك!</strong> لقد أكملت أساسيات بايثون! الخطوات التالية:
                        <ul style="margin-right: 2rem; margin-top: 0.5rem;">
                            <li>📖 تعلم البرمجة الكائنية (OOP)</li>
                            <li>🔧 تعلم التعامل مع الملفات</li>
                            <li>🌐 تعلم إنشاء واجهات ويب باستخدام Flask أو Django</li>
                            <li>📊 تعلم تحليل البيانات باستخدام Pandas</li>
                            <li>🤖 تعلم الذكاء الاصطناعي باستخدام TensorFlow</li>
                        </ul>
                    </div>

                    <button onclick="showLesson(0)">🏠 العودة إلى البداية</button>
                `
            }
        ];

        let currentLesson = 0;

        function loadLesson(index) {
            currentLesson = index;
            const contentDiv = document.getElementById('content');
            contentDiv.innerHTML = `
                <div class="lesson-card">
                    ${lessons[index].content}
                </div>
            `;
            
            // تحديث القائمة الجانبية
            const items = document.querySelectorAll('.sidebar li');
            items.forEach((item, i) => {
                if (i === index) {
                    item.classList.add('active');
                } else {
                    item.classList.remove('active');
                }
            });
            
            // تمرير الصفحة للأعلى
            window.scrollTo(0, 0);
        }

        function showNextLesson(index) {
            if (index < lessons.length) {
                loadLesson(index);
            }
        }

        function showLesson(index) {
            loadLesson(index);
        }

        // إضافة مستمعات الأحداث للقائمة الجانبية
        document.querySelectorAll('.sidebar li').forEach((item, index) => {
            item.addEventListener('click', () => {
                loadLesson(index);
            });
        });

        // تحميل الدرس الأول عند بدء الصفحة
        loadLesson(0);
    </script>
</body>
</html>
