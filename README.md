# https-github.com
https://abdualziz6363.github.io/moni-site/
<!DOCTYPE html><html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>موقع مني محمد إدريس</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f8f9fa; color: #333; margin: 0; padding: 0; }
    header, footer { background: #2c3e50; color: white; text-align: center; padding: 1em; }
    nav { background: #34495e; text-align: center; }
    nav a { color: white; text-decoration: none; padding: 1em; display: inline-block; }
    main { padding: 2em; }
    section { margin-bottom: 2em; background: white; padding: 1em; border-radius: 8px; box-shadow: 0 0 5px rgba(0,0,0,0.1); }
    label, input, textarea { display: block; width: 100%; margin-bottom: 1em; }
    input, textarea { padding: 0.5em; }
    button { background: #2980b9; color: white; padding: 0.5em 1em; border: none; border-radius: 4px; }
  </style>
</head>
<body>
  <header>
    <h1>مني محمد إدريس</h1>
    <p>أهلاً وسهلاً بكم في موقعي الشخصي</p>
  </header>
  <nav>
    <a href="#home">الرئيسية</a>
    <a href="#works">الأعمال</a>
    <a href="#tools">برامج حسابية</a>
    <a href="#contact">تواصل معنا</a>
  </nav>
  <main>
    <section id="home">
      <h2>الرئيسية</h2>
      <p>مرحباً بكم في الموقع الرسمي لمني محمد إدريس، هذا الموقع يحتوي على أعمالي وبعض الأدوات المفيدة بالإضافة إلى وسيلة للتواصل معي.</p>
    </section>
    <section id="works">
      <h2>أعمالي</h2>
      <h3>مطعم شعبي - تجربة ناجحة</h3>
      <p>قمت بإدارة مطعم شعبي يقدم أكلات سودانية تقليدية، وحقق نجاحاً واسعاً بفضل جودة الطعام وحسن التعامل مع الزبائن.</p>
    </section>
    <section id="tools">
      <h2>برامج حسابية</h2>
      <h3>حساب حجم الأسطوانة</h3>
      <input type="number" id="radius" placeholder="نصف القطر">
      <input type="number" id="height" placeholder="الارتفاع">
      <button onclick="calcCylinder()">احسب حجم الأسطوانة</button>
      <p id="cylinderResult"></p><h3>حساب مساحة الدائرة</h3>
  <input type="number" id="circleRadius" placeholder="نصف القطر">
  <button onclick="calcCircle()">احسب المساحة</button>
  <p id="circleResult"></p>

  <h3>حل معادلة من الدرجة الثانية</h3>
  <input type="number" id="a" placeholder="القيمة a">
  <input type="number" id="b" placeholder="القيمة b">
  <input type="number" id="c" placeholder="القيمة c">
  <button onclick="solveQuadratic()">احسب الجذور</button>
  <p id="quadResult"></p>
</section>
<section id="contact">
  <h2>تواصل معي</h2>
  <form>
    <label>الاسم</label>
    <input type="text" required>
    <label>البريد الإلكتروني</label>
    <input type="email" required>
    <label>الرسالة
