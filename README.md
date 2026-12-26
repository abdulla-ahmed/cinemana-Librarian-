# Cinemana Librarian + Links Player

**تطوير: Al-Kawaz**

بلكن **Cinemana Librarian** لإضافة الأفلام والمسلسلات والبث المباشر من الموبايل وتحميل الترجمة والبوستر، مع هوست **Links Player** لبرنامج E2iPlayer.

## المتطلبات

- جهاز Enigma2 بصورة تعمل بـ Python 3
- برنامج E2iPlayer (IPTVPlayer) منصب مسبقاً
- هارد مركب على `/media/hdd`

## التثبيت

عن طريق التلنت:

```bash
wget -O /tmp/cinemana.ipk "https://raw.githubusercontent.com/abdulla-ahmed/cinemana-Librarian-/main/enigma2-plugin-extensions-cinemanalibrarian_1.0_all.ipk" && opkg install --force-reinstall /tmp/cinemana.ipk && init 4 && sleep 5 && init 3
```

الأمر ينزّل الحزمة ويثبتها ثم يعيد تشغيل الواجهة (بدون ريبوت).

## Cinemana Librarian

1. افتح البلكن من قائمة البلكنات.
2. افتح العنوان الظاهر على الشاشة من متصفح الموبايل (على نفس الشبكة)، مثل `http://192.168.1.10:8008`
3. اختر النوع واكتب الاسم، ثم أضف روابط الفيديو والترجمة والبوستر.

| المحتوى | مكان الحفظ |
|---|---|
| الروابط | `/media/hdd/cinemana/links.txt` |
| البوسترات | `/media/hdd/cinemana/posters` |
| الترجمة | `/media/hdd/IPTVCache/Subtitles` |

## Links Player

يعرض داخل E2iPlayer أقسام الأفلام والمسلسلات والبث المباشر وكل المحتوى.

- يقرأ الروابط من `/media/hdd/IPTVCache/links.txt`
- يقرأ البوسترات من `/media/hdd/IPTVCache/posters`
- صيغة السطر: `الاسم,الوصف,النوع,الرابط` والنوع `Movie` أو `Series` أو `Live`

## حذف البرنامج

```bash
opkg remove enigma2-plugin-extensions-cinemanalibrarian && init 4 && sleep 5 && init 3
```

الروابط والبوسترات والترجمات المحفوظة لا تُحذف.
