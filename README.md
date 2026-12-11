# -P.M-Cosmetics (fork)

فورك من `shukrypeter102-arch/-P.M-Cosmetics`. **متقدّم 2 / متأخر 2** عن الأب.

## اللي هنا فقط

| الكوميت | الإصلاح |
|---|---|
| `01a0157` | منع إتمام الدفع المزوّر، المبلغ من الأوردر |
| `caf24ae` | فرض JWT + التحقق من `Bearer` |

## اللي هنا أقل من الفورك التاني

`apps/api/src/routes/auth.ts` هنا (2414 B) **أقدم** من نسخة
`shukrypeter79-max/PMCOSMETICSHUB` (3362 B): مافيش `role: 'CUSTOMER'`
مقفول، ولا bcrypt 12. والأب عنده `89f00d2` (إصلاح البناء و CI) اللي مش هنا،
فالفورك ده لسه فيه `.github/workflows/webpack.yml` فاشل.

## الحالة

- ناقص `prisma/schema.prisma` و`package.json` لكل تطبيق و`package-lock.json`
  — البناء لا يمرّ.
- `index.html` هنا صفحة تعريف مقفولة، مش قائمة أسعار.

## الهوية

- الماستر: `01277981581` / دولي `201277981581`
- إنستجرام: [@pm_cosmetics1](https://www.instagram.com/pm_cosmetics1/)
