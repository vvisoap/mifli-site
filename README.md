# mifli-site
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>مولاي — صفحة تعريفية</title>
  <meta name="description" content="الصفحة التعريفية الرسمية لِـ مولاي — عني، خدماتي، ومقالات مختارة." />
  <!-- Google Font (Arabic) -->
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#f7f8fb;
      --card:#ffffff;
      --muted:#72757b;
      --accent:#0b4d7a; /* لون رسمي */
      --accent-2:#0f6a9e;
      --radius:10px;
      --maxw:960px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family:"Tajawal", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background:var(--bg);
      color:#111;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.6;
      padding:24px;
      display:flex;
      justify-content:center;
    }
    .container{
      width:100%;
      max-width:var(--maxw);
    }

    header{
      display:flex;
      gap:16px;
      align-items:center;
      margin-bottom:20px;
    }
    .avatar{
      width:96px;
      height:96px;
      border-radius:14px;
      background:linear-gradient(135deg,var(--accent),var(--accent-2));
      display:flex;
      align-items:center;
      justify-content:center;
      color:white;
      font-weight:700;
      font-size:28px;
      flex-shrink:0;
      box-shadow:0 6px 18px rgba(11,77,122,0.12);
    }
    .head-info h1{
      margin:0;
      font-size:20px;
      font-weight:700;
      color:var(--accent);
    }
    .head-info p{margin:6px 0 0;color:var(--muted);font-size:14px;}

    /* layout */
    .grid{
      display:grid;
      grid-template-columns: 1fr 340px;
      gap:20px;
      align-items:start;
    }
    @media (max-width:900px){
      .grid{grid-template-columns:1fr;}
    }

    /* main card */
    .card{
      background:var(--card);
      border-radius:var(--radius);
      padding:20px;
      box-shadow:0 6px 18px rgba(16,24,40,0.04);
    }

    /* about */
    .about h2{margin:0 0 10px;font-size:16px;color:#0b3f61}
    .about p{margin:0;color:var(--muted)}

    /* articles */
    .articles-list{display:flex;flex-direction:column;gap:12px;margin-top:14px}
    article.post{
      border-radius:10px;
      padding:14px;
      background:#fbfdff;
      border:1px solid rgba(10,40,60,0.04);
    }
    article.post h3{margin:0 0 6px;font-size:15px}
    article.post .meta{color:var(--muted);font-size:13px;margin-bottom:8px}
    article.post p{margin:0;color:#222;font-size:14px}

    .btn{
      display:inline-block;
      padding:8px 12px;
      border-radius:8px;
      background:var(--accent);
      color:white;
      text-decoration:none;
      font-weight:600;
      font-size:13px;
    }

    /* sidebar */
    aside .box{margin-bottom:12px;padding:14px;border-radius:10px;background:linear-gradient(180deg,#fff,#fbfeff);border:1px solid rgba(10,40,60,0.03)}
    .contact-list{list-style:none;padding:0;margin:0}
    .contact-list li{margin-bottom:8px;color:var(--muted);font-size:14px}
    .skills{display:flex;flex-wrap:wrap;gap:8px}
    .skill{background:#f1f6fb;padding:6px 8px;border-radius:8px;font-size:13px;color:#0b4d7a}

    /* footer */
    footer{margin-top:18px;text-align:center;color:var(--muted);font-size:13px}

    /* article modal */
    .modal{
      position:fixed;
      inset:0;
      display:none;
      align-items:center;
      justify-content:center;
      background:rgba(8,12,20,0.45);
      padding:20px;
    }
    .modal.open{display:flex}
    .modal .modal-card{
      width:100%;
      max-width:780px;
      max-height:90vh;
      overflow:auto;
      background:var(--card);
      border-radius:10px;
      padding:20px;
      box-shadow:0 12px 36px rgba(11,77,122,0.18);
    }
    .modal .modal-card h2{margin-top:0}
    .close-btn{border:none;background:transparent;font-size:20px;color:var(--muted);cursor:pointer}
    .meta-line{color:var(--muted);font-size:13px;margin-bottom:12px}
  </style>
</head>
<body>
  <div class="container" role="main">
    <header>
      <div class="avatar" aria-hidden="true">م</div>
      <div class="head-info">
        <h1>مولاي — اسمك هنا</h1>
        <p>مطور / كاتب / مستشار رقمي — صفحة تعريفية رسمية وبسيطة</p>
      </div>
    </header>

    <div class="grid">
      <!-- MAIN -->
      <main>
        <section class="card about" aria-labelledby="about-title">
          <h2 id="about-title">نبذة مختصرة</h2>
          <p>
            السلام عليكم — أنا مولاي (أدخل تخصصك هنا). أقدّم خدمات احترافية في (برمجة / تصميم / كتابة) مع تركيز على الجودة والالتزام.
            هذه الصفحة تعرض نبذة عني، مهاراتي، وأحدث مقالاتي.
          </p>

          <div style="height:12px"></div>

          <h2 style="margin-bottom:8px">المقالات</h2>
          <div class="articles-list" id="articles">
            <!-- مقالات جاهزة — لتعديل أضف مقالة بنفس البنية -->
            <article class="post" data-title="كيف تبدأ مشروعك الرقمي" data-date="2025-08-01">
              <h3>كيف تبدأ مشروعك الرقمي</h3>
              <div class="meta">١ أغسطس ٢٠٢٥ · قراءة 4 دقائق</div>
              <p>خطوات عملية ومبسطة لتأسيس مشروع رقمي من الفكرة حتى الإطلاق.</p>
              <div style="margin-top:10px">
                <a href="#" class="btn" onclick="openArticle(event,this.closest('.post'))">اقرأ المزيد</a>
              </div>
            </article>

            <article class="post" data-title="أفضل ممارسات تصميم واجهات المستخدم" data-date="2025-07-20">
              <h3>أفضل ممارسات تصميم واجهات المستخدم</h3>
              <div class="meta">٢٠ يوليو ٢٠٢٥ · قراءة 6 دقائق</div>
              <p>قواعد ذهبية لتصميم واجهات واضحة وسهلة الاستخدام.</p>
              <div style="margin-top:10px">
                <a href="#" class="btn" onclick="openArticle(event,this.closest('.post'))">اقرأ المزيد</a>
              </div>
            </article>

            <article class="post" data-title="الكتابة التقنية بطريقة بسيطة" data-date="2025-06-10">
              <h3>الكتابة التقنية بطريقة بسيطة</h3>
              <div class="meta">١٠ يونيو ٢٠٢٥ · قراءة 5 دقائق</div>
              <p>كيف تكتب محتوى تقني يفهمه الجميع — نصائح وأمثلة عملية.</p>
              <div style="margin-top:10px">
                <a href="#" class="btn" onclick="openArticle(event,this.closest('.post'))">اقرأ المزيد</a>
              </div>
            </article>

          </div>
        </section>

        <footer>
          صنع للمشاهدة الرسمية — © <span id="year"></span> مولاي
        </footer>
      </main>

      <!-- SIDEBAR -->
      <aside>
        <div class="box card">
          <h3 style="margin:0 0 8px 0;color:#0b3f61">معلومات التواصل</h3>
          <ul class="contact-list">
            <li>📧 البريد: name@example.com</li>
            <li>📱 الجوال: +966 5X XXX XXXX</li>
            <li>🔗 لينكد إن: <a href="#" style="color:var(--accent)">رابط الملف</a></li>
          </ul>
        </div>

        <div class="box card">
          <h3 style="margin:0 0 8px 0;color:#0b3f61">المهارات</h3>
          <div class="skills">
            <span class="skill">HTML</span>
            <span class="skill">CSS</span>
            <span class="skill">JavaScript</span>
            <span class="skill">كتابة محتوى</span>
            <span class="skill">تصميم واجهات</span>
          </div>
        </div>

        <div class="box card">
          <h3 style="margin:0 0 8px 0;color:#0b3f61">خدمات سريعة</h3>
          <ul style="margin:0;padding:0 0 0 16px;color:var(--muted)">
            <li>استشارات تقنية</li>
            <li>تصميم موقع واحد الصفحات</li>
            <li>كتابة ونشر المقالات</li>
          </ul>
          <div style="margin-top:10px">
            <a class="btn" href="#contact">تواصل الآن</a>
          </div>
        </div>
      </aside>
    </div>
  </div>

  <!-- Article modal (عرض كامل للمقال) -->
  <div class="modal" id="modal" aria-hidden="true" role="dialog" aria-label="محتوى المقال">
    <div class="modal-card" role="document">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
        <div>
          <h2 id="modal-title">عنوان المقال</h2>
          <div class="meta-line" id="modal-meta">١ يناير ٢٠٢٥ · قراءة 3 دقائق</div>
        </div>
        <button class="close-btn" aria-label="إغلاق" onclick="closeModal()">✕</button>
      </div>
      <div id="modal-content">
        <p>محتوى المقال سيظهر هنا بعد الضغط على "اقرأ المزيد". استبدل هذا النص بمحتوى مقالاتك المفصّل.</p>
        <p>هذا مثال لمقطع ثانٍ من المقال لتوضيح تنسيق الفقرات والعناوين الفرعية.</p>
      </div>
    </div>
  </div>

  <script>
    // إعداد السنة تلقائياً
    document.getElementById('year').textContent = new Date().getFullYear();

    // دوال فتح وغلق المقالات (تشغل المودال)
    function openArticle(e, postEl){
      e.preventDefault();
      const title = postEl.getAttribute('data-title') || postEl.querySelector('h3').innerText;
      const date = postEl.getAttribute('data-date') || '';
      // للمثال نستخدم محتوى مختصر — استبدل هذه الفقرة بنص كامل لكل مقال أو اجلبه من سيرفر
      const sampleContent = {
        "كيف تبدأ مشروعك الرقمي": `
          <p>في هذا المقال نمر على خطوات عملية لبدء مشروعك الرقمي: تحديد الفكرة، دراسة السوق، بناء أول نسخة MVP، إطلاق تجريبي، وجمع الملاحظات.</p>
          <h4>الخطوة 1 — الفكرة</h4>
          <p>ابدأ بكتابة المشكلة التي تحلّها ومن هم المستفيدون.</p>
          <h4>الخطوة 2 — التنفيذ</h4>
          <p>بنّ الأقل واجهة عملية بسيطة ثم اختبرها مع 5 مستخدمين.</p>
        `,
        "أفضل ممارسات تصميم واجهات المستخدم": `
          <p>قواعد مهمة: البساطة، الاتساق، وضوح التفاعل، واختبار الاستخدام المبكر.</p>
          <h4>قابليّة الاستخدام</h4>
          <p>تجنّب العناصر المشتتة وركّز على الهدف الأساسي للمستخدم.</p>
        `,
        "الكتابة التقنية بطريقة بسيطة": `
          <p>كتابة المحتوى التقني تحتاج لغة واضحة، أمثلة عملية، وتقسيم إلى عناوين فرعية.</p>
          <ul>
            <li>استخدم جمل قصيرة.</li>
            <li>ضع أمثلة حقيقية.</li>
            <li>استعمل صور أو شروحات مساعدة إن أمكن.</li>
          </ul>
        `
      };

      document.getElementById('modal-title').textContent = title;
      document.getElementById('modal-meta').textContent = arabicDate(date) + ' · قراءة ~٤ دقائق';
      document.getElementById('modal-content').innerHTML = sampleContent[title] || '<p>المقال قيد التحرير — أضف المحتوى في ملف HTML أو اربطه من قاعدة بيانات.</p>';
      document.getElementById('modal').classList.add('open');
      document.getElementById('modal').setAttribute('aria-hidden','false');
    }

    function closeModal(){
      const m = document.getElementById('modal');
      m.classList.remove('open');
      m.setAttribute('aria-hidden','true');
    }

    // تحويل تاريخ YYYY-MM-DD إلى صيغة عربية بسيطة
    function arabicDate(iso){
      if(!iso) return '';
      const months = ['يناير','فبراير','مارس','أبريل','مايو','يونيو','يوليو','أغسطس','سبتمبر','أكتوبر','نوفمبر','ديسمبر'];
      const parts = iso.split('-');
      if(parts.length<3) return iso;
      const y=parts[0], m=parseInt(parts[1],10)-1, d=parts[2].replace(/^0/,'');
      return d + ' ' + months[m] + ' ' + y;
    }

    // إغلاق بالمفتاح ESC
    document.addEventListener('keydown', (e)=>{ if(e.key==='Escape') closeModal(); });
    // إغلاق بالنقر خارج البطاقة
    document.getElementById('modal').addEventListener('click', function(e){
      if(e.target === this) closeModal();
    });
  </script>
</body>
</html>
