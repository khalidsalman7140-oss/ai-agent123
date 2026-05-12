# Flask App

تطبيق Flask بسيط مع صفحات متعددة.

## كيفية التشغيل محلياً

1. قم بتثبيت المتطلبات:
   ```
   pip install -r requirements.txt
   ```

2. شغل التطبيق:
   ```
   python app.py
   ```

## النشر على السحابة

يمكن نشر هذا التطبيق على منصات مثل Render أو Heroku.

### على Render:
1. ارفع الكود إلى GitHub.
2. أنشئ حساب على Render.com.
3. أنشئ Web Service جديد واربطه بـ GitHub repo.
4. حدد Python كلغة، وأضف الأمر: `gunicorn wsgi:app`

### على Heroku:
1. أنشئ Procfile:
   ```
   web: gunicorn wsgi:app
   ```
2. ارفع إلى GitHub واربط بـ Heroku.