خطوات سريعة (التفاصيل في github-upload-guide.ar.md خارج هذا المجلد):

1) سجّل دخول GitHub ثم افتح https://github.com/new
2) اسم المستودع: got-test-cars-ios  |  اختر Public (بناء مجاني غير محدود) أو Private
   لا تضف README ولا .gitignore ولا license. اضغط Create repository.
3) من صفحة المستودع: Add file -> Upload files  ثم اسحب source.zip هنا وأكمل Commit changes.
4) Add file -> Create new file  واكتب اسم الملف:
   .github/workflows/build-ios.yml
   ثم Ctrl+V (المحتوى جاهز في الحافظة) ثم Commit changes.
5) افتح تبويب Actions وانتظر ✅ (5-15 دقيقة)، ثم من قسم Artifacts نزّل
   GotTestCars-unsigned-ipa وفك ضغطه لتحصل على GotTestCars-unsigned.ipa.
6) ثبّت SideloadlySetup64.exe من مجلد التنزيلات، وصّل الآيفون عبر USB،
   اختر IPA، اكتب Apple ID المجاني، Start، ثم على الآيفون:
   Settings > General > VPN & Device Management > Trust.
   وفي حال طلب Developer Mode: Settings > Privacy & Security > Developer Mode > On > Restart.

إذا فشل البناء: أرسل صورة الخطأ من سجل الـ job.
