# Kurulum (18 yaşından küçüksen bir yetişkinle yap)
1. console.firebase.google.com: proje aç. Authentication'da "Email/Password" ve "Google" seç.
2. Firestore Database oluştur. "Rules" sekmesine `firestore.rules` içeriğini yapıştırıp yayınla.
3. Proje ayarları > web uygulaması ekle. 4 değeri `site/index.html` içindeki FIREBASE satırına yaz.
4. **site klasörünün tamamını** (index.html + _redirects) Netlify'a sürükle.
5. Netlify adresini Firebase > Authentication > Authorized domains listesine ekle.
6. İlk girişten sonra FormSubmit'in gönderdiği onay mailini onayla (loglar için).

## Yetkili eklemek
Firestore'da `staff` koleksiyonu aç. Belge kimliği = yetkilinin e-postası (küçük harf). İçine herhangi bir alan yaz.
emir65.esen@gmail.com zaten yetkili.
