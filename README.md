# AdentA — qeydiyyatsız rəy sistemi

GitHub-a `index.html`, `firestore.rules` və `assets` qovluğunu yükləyin.

## Firebase
Layihə: `adenat-21631`

1. Authentication → Sign-in method → **Anonymous** girişini aktiv edin. İstifadəçidən qeydiyyat, e-poçt və şifrə istənmir.
2. Firestore Database yaradın.
3. Firestore → Rules bölməsinə `firestore.rules` faylının məzmununu yapışdırıb Publish edin.
4. Authentication → Settings → Authorized domains bölməsində `denta-iunm.vercel.app` olmalıdır.

Rəylər hamıya açıqdır, 1–5 ulduzla qiymətləndirilir və orta bal avtomatik hesablanır. Hər anonim sessiya öz rəyini yeniləyə bilər. Anonim sistem spamı tam dayandırmır.
