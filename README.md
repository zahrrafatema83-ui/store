# متجر اسيد تيك

## الرفع على GitHub
1. أنشئي مستودع جديد **Public** (مثلاً `store`).
2. فكي الضغط، ثم من المستودع: **Add file ← Upload files** واسحبي كل المحتويات (مش المجلد نفسه) واضغطي Commit.
   تأكدي أن `index.html` و `store.json` و `admin.html` في الصفحة الرئيسية للمستودع، ومعهم مجلد `assets`.
3. **Settings ← Pages ← Deploy from a branch** واختاري `main` و `/ (root)` ثم Save.
4. بعد دقيقة أو دقيقتين: المتجر على `https://USERNAME.github.io/store/` ولوحة التحكم على `.../store/admin.html`

## مفتاح الدخول للوحة التحكم
1. من صورة حسابك: **Settings ← Developer settings ← Personal access tokens ← Fine-grained tokens ← Generate new token**
2. Repository access: **Only select repositories** واختاري مستودع المتجر فقط.
3. Permissions ← Repository permissions ← **Contents: Read and write**
4. اضغطي Generate وانسخي المفتاح (يظهر مرة واحدة).

- المفتاح مثل كلمة السر: لا ترسليه لأحد ولا تحطيه داخل ملفات المستودع.
- "تذكرني" فقط على جهازك الشخصي.
- لو ضاع أو تسرب: احذفيه من GitHub وأنشئي غيره. وكذلك لما تنتهي صلاحيته.
- المستودع العام يعني أن أي شخص يقدر يشوف ملفاته، بما فيها المنتجات المخفية.
