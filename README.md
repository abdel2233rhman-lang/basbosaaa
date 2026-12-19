# كارت عيد ميلاد بسبوسه

موقع تفاعلي من 7 مشاهد: افتتاحية، أول ذكرى، ألبوم صور، جواب، تلفزيون قديم، تورتة 3D، وختام.
مفيش backend ولا build، كله ملفات ثابتة وبيشتغل على GitHub Pages.

## الهيكل
```
index.html
.nojekyll
assets/
  audio/song.mp3                الأغنية الأصلية
  video/tv.mp4, tv-2.mp4, tv-3.mp4   التلات فيديوهات (ليهم -thumb.jpg صور مصغرة)، وبيتشغلوا ورا بعض
  images/recent/   الصور الجديدة
  images/childhood/             صور الألبوم والذكرى الأولى
  images/memories/              الصور الأصلية من النسخة القديمة (محفوظة)
  vendor/three.iife.min.js      Three.js r160 (بيتحمّل بس لما المشهد يقرّب)
css/  main, album, envelope, cake, responsive
js/   content, audio, navigation, album, envelope, cake, main
```

## تعديل المحتوى
كل النصوص والصور والكابشنز في **js/content.js** بس.
- **صفحة جديدة في الألبوم:** حط الصورة في `assets/images/childhood/`، أضفها في `album.photos`، وبعدين أضف سطر في `album.pages` بواحد من الأشكال: `big` أو `tilt` أو `now` أو `collage`.
- **الجواب والتوقيع:** `letter.lines` و`letter.signature` (دلوقتي "أخوكي").
- **الأغنية والفيديو:** استبدل الملفات بنفس الأسماء.

## النشر على GitHub Pages
1. ارفع كل محتويات المجلد دا في root الريبو (Add file ← Upload files، واسحب الملفات والمجلدات).
2. احذف الملفات القديمة من الـ root: `photo-frame.jpg` `photo-heart.jpg` `photo-polaroid.jpg` `song.mp3` `tv.mp4` `tv-poster.jpg` (نسخها موجودة في `assets/`).
3. Settings ← Pages ← Source: Deploy from a branch ← main ← / (root).
4. كل المسارات نسبية، فبتشتغل تحت `/basmalll/`.

للتجربة على جهازك: فك الضغط عن المجلد كله وافتح index.html (بيشتغل حتى من غير سيرفر).
