<p align="center">
  <img src="https://raw.githubusercontent.com/JaysonKhan/livebridge/main/docs/assets/logo.png" width="110" alt="LiveBridge — real vaqtli sun'iy intellekt sinxron tarjimoni">
</p>

<h2 align="center">LiveBridge — video qo'ng'iroqlar uchun real vaqtli sinxron tarjimon</h2>

<p align="center">
  <b>O'z tilingizda gapiring — suhbatdoshingiz sizni o'z tilida eshitadi.</b><br>
  Zoom, Google Meet va boshqa qo'ng'iroqlar uchun ochiq kodli sun'iy intellekt tarjimoni: Google orqali kiring va 5 daqiqani bepul sinab ko'ring. macOS va Windows uchun.
</p>

<p align="center">
  <a href="https://github.com/JaysonKhan/livebridge/releases/latest"><b>Yuklab olish</b></a> ·
  <a href="https://github.com/JaysonKhan/livebridge/blob/main/docs/setup-guide.md"><b>To'liq o'zbekcha qo'llanma</b></a> ·
  <a href="Home">English</a>
</p>

---

## Til to'sig'i — 1,4 soniyada yo'q

Nima demoqchi ekaningizni aniq bilasiz. Faqat til xalaqit beradi.

**LiveBridge shu to'siqni olib tashlaydi.** Siz o'zbekcha bemalol gapirasiz. Gapingiz tugagach taxminan **1,4 soniyada**
suhbatdoshingiz sizni *o'z tilida* — tabiiy sintez qilingan ovozda, o'zi ishlatib yurgan Zoom yoki Google Meet orqali
eshitadi. Uning javobi esa sizga **o'zbekcha subtitr va ovoz** bo'lib qaytadi.

Suhbatdosh hech narsa o'rnatmaydi. Qo'ng'iroqqa hech qanday bot qo'shilmaydi. Zoom yoki Meet uchun LiveBridge — oddiy
mikrofon, xolos.

> **90 tildan istalgan ikkitasini tanlang:** o'zbek, ingliz, rus, turk, arab, xitoy, ispan, nemis, koreys, yapon,
> qozoq, qirg'iz, tojik va yana o'nlab tillar. Bir bepul dasturda 4 000 dan ortiq til juftligi.

## Nega aynan LiveBridge?

| | |
|---|---|
| **Ikki tomonlama — faqat subtitr emas** | Sizning gapingiz tarjima qilinib qo'ng'iroqqa *ovoz bilan* uzatiladi, suhbatdoshniki esa naushnikingizda o'zbekcha yangraydi. Ikkala tomon jonli subtitr bo'lib ham chiqadi |
| **Jonli suhbatga yetarlicha tez** | Gap tugagandan tarjima ovozigacha o'rtacha **1,35–1,41 soniya**; provayderlarga yaqin joylashgan gateway'da — **0,81 soniya** (ilovaning o'z serveri shunday) |
| **Odatdagi dasturlaringiz bilan** | Zoom, Google Meet va mikrofon tanlashga ruxsat beradigan istalgan dastur |
| **Ovozni o'zingiz tanlaysiz** | Qaysi ovozda eshitilishingizni va suhbatdoshni qaysi ovozda eshitishingizni tanlang — namunalarni tinglab ko'ring yoki o'z ovozingiz klonini ishlating |
| **Maxfiylik birinchi o'rinda** | Ovoz yozib olinmaydi. Subtitrlar faqat xotirada turadi. Kalitlar serverda diskka yozilmaydi: hisob bilan ularni o'zingiz kiritmaysiz, o'z kalitlaringiz bilan esa ular faqat bitta sessiya davomida xotirada turadi |
| **Halollik — dizayn qoidasi** | Suhbatdoshlar AI tarjimon ishlatilayotganidan xabardor ekanini tasdiqlamaguningizcha sessiya boshlanmaydi |
| **Uch xil ulanish** | Google hisobi (eng oson, 5 daqiqa bepul), o'z API kalitlaringiz yoki o'z gateway'ingiz — kodni o'zingiz yurgizsangiz hech qanday to'lov yo'q |
| **Ochiq kodli** | MIT litsenziyasi. Har bir qatorni o'qing, serverni o'zingiz yuriting, o'z kalitlaringizdan foydalaning |

## Qanday ishlaydi

```mermaid
flowchart LR
    siz["🎙️ Siz gapirasiz<br/>(o'zbekcha)"] --> engine["LiveBridge<br/>audio dvigateli"]
    engine --> gw["Gateway"]
    gw --> stt["Nutqni matnga<br/>ElevenLabs Scribe"]
    stt --> tr["Tarjima<br/>Google Gemini"]
    tr --> tts["Matnni nutqqa<br/>ElevenLabs Eleven v4"]
    tts --> gw
    gw --> engine
    engine --> vmic["Virtual mikrofon"]
    vmic --> call["📞 Suhbatdosh eshitadi<br/>(o'z tilida)"]
```

Teskari yo'nalish ham xuddi shunday: suhbatdoshning ovozi faqat siz tanlagan uchrashuv dasturidan olinadi (butun
kompyuter ovozi emas), tarjima qilinadi va naushnikingizda subtitr bilan yangraydi. Ikki yo'nalish bir-biridan mustaqil
ishlaydi — biri band bo'lsa, ikkinchisi kutib qolmaydi.

## Kimlar uchun

- **Frilanserlar va masofaviy mutaxassislar** — chet ellik mijoz bilan o'z tilingizda fikr yuritib gaplashing.
- **Tadbirkorlar** — xorijdagi hamkor, yetkazib beruvchi va mijozlar bilan tarjimon yollamasdan muloqot qiling.
- **Oila va do'stlar** — tili boshqa bo'lgan qarindoshlar bilan bemalol suhbatlashing.
- **Til o'rganuvchilar** — subtitrlar asl gap va tarjimasini yonma-yon ko'rsatadi, suhbatni keyin qayta ko'rib chiqish
  uchun eksport qilish mumkin (suhbatdosh roziligi bilan).

## Ulanishning uch usuli

Ilovani birinchi ochganingizda **boshlang'ich ekran** chiqadi: tarjima xizmatiga qanday ulanishni tanlaysiz. Keyin
sozlamalar panelidagi **O'zgartirish** tugmasi shu ekranga qaytaradi.

| Usul | Kimga | Qanday |
|---|---|---|
| **Hisob** (**Google orqali kirish**) | Ko'pchilik uchun | Gateway ham, kalit ham kerak emas. Yangi hisobga **5 daqiqa bepul** beriladi, davomi uchun daqiqa paketlari ilovaning o'zidan sotib olinadi |
| **O'z API kalitlarim** | ElevenLabs va Gemini hisobi borlar | Ikkala kalitni ilovaga kiritasiz — hisob ham, gateway ham kerak emas; xarajat to'g'ridan-to'g'ri provayder hisobingizdan |
| **O'z gateway'im** | O'zi server yuritadiganlar | Avvalgi usul: gateway manzili va access token |

**Hisob bilan kirish:** «Google orqali kirish» ni bosing — ilova brauzerda jaysonkhan.com ni ochadi. Google bilan
kiring, brauzerdagi kod ilovadagi kod bilan bir xil ekanini tekshiring va ilovada **Ulanish** ni bosing. 5 bepul daqiqa
har bir Google hisobiga va har bir qurilmaga bir martadan beriladi.

**Balans va to'ldirish:** tepada hisob belgisi (pochta bosh harfi) va joriy rejim uchun qoldiq «≈ N daq» ko'rinishida
chiqadi. Uning menyusida: **Hisobni to'ldirish**, **Hisob sahifasi**, **Chiqish**. «Hisobni to'ldirish» paketlar
ro'yxatini ochadi, to'lov sahifasi brauzerda ochiladi (karta, Google Pay); narxlar soliqsiz ko'rsatiladi, soliq esa
to'lov sahifasida qo'shiladi. Ilova oynasi yana faol bo'lganda qoldiq yangilanadi. Narxlarni ilova va hisob sahifasidan
ko'ring — ular o'zgarishi mumkin. Qoldiq nol bo'lsa, «Balans tugadi — hisobni to'ldiring» chiqadi va Start bosilmaydi.

**Daqiqa qanday sarflanadi:** asosan siz yuborgan nutq davomiyligiga (har yo'nalish bo'yicha) va ovozga aylantirilgan
matn uzunligiga qarab; tarjimaning o'zi narxga kiradi. Ovozli ikki tomonlama daqiqa taxminan 1 daqiqa sarflaydi, faqat
subtitrli rejim esa taxminan to'rtdan birini. Qoldiq noldan pastga tushmaydi. Apple orqali kirish hozircha yo'q.

**Sessiya qachon tugaydi:** qoldiq tugasa («Balans tugadi»), ikkala tomon 10 daqiqa jim bo'lsa («Seans 10 daqiqa gapirilmagani
uchun tugadi» — bir bosishda qayta boshlanadi), shu hisob boshqa qurilmada ishga tushirilsa («Seans boshqa qurilmada davom
ettirildi») yoki xizmat band bo'lsa («Xizmat band» — bir daqiqadan so'ng qayta urining).

Batafsil: [Accounts and Top-Up](Accounts-and-Top-Up).

## Uch rejim

| Rejim | Nima beradi | Nima kerak |
|---|---|---|
| **Captions only** (faqat subtitr) | Ikki tomonlama jonli subtitr, ovoz yo'q | Hech narsa — boshlash uchun eng xavfsiz yo'l |
| **Incoming audio** (kiruvchi ovoz) | Subtitr + suhbatdosh gapi naushnikda o'zbekcha | Uchrashuv dasturini manba sifatida tanlash |
| **Bidirectional speech** (ikki tomonlama ovoz) | Hammasi + sizning gapingiz qo'ng'iroqqa tarjima ovozida | Virtual mikrofon (macOS'da BlackHole, Windows'da VB-CABLE) |

Gapni yuborish usuli: **Push-to-talk** (Space'ni bosib turib gapirish — eng ishonchli), **Auto: VAD** (pauza qilganingizda)
yoki **Auto: turn prediction** (fikringiz tugaganini model o'zi aniqlaydi).

## O'rnatish

1. **Ilovani yuklab oling:** [Releases sahifasi](https://github.com/JaysonKhan/livebridge/releases/latest) (hozirgi
   versiya — **1.2.2**).
   - **macOS** (14.2+): `JK-LiveBridge-1.2.2.dmg` ni oching, **JK - LiveBridge**'ni Applications'ga torting (oynadagi
     ko'rsatkich ham shuni ko'rsatadi). Birinchi ochishda: System Settings → Privacy & Security → **Open Anyway**.
     1.2.0 yoki undan eski versiyadan yangilasangiz, macOS bir marta ilova Keychain'dagi saqlangan tokendan
     foydalanishi mumkinmi, deb so'raydi — **Always Allow** ni bosing.
   - **Windows** (10/11, 64-bit): `JK-LiveBridge-1.2.2-windows-setup.exe` ni ishga tushiring (administrator huquqi
     shart emas). SmartScreen chiqsa: **More info → Run anyway**. Ilova ikkinchi marta ochilsa, ishlayotgan oyna
     oldinga chiqadi.
2. **Boshlang'ich ekranda ulanishni tanlang.** Eng oson yo'l — **Google orqali kirish** (yuqoridagi bo'limga qarang):
   5 daqiqa bepul, gateway va kalit kerak emas.
3. **Ilovada:** rejim, o'z tilingiz va suhbatdosh tilini tanlang, **Start session**, Space'ni bosib turib gapiring.
4. **O'z kalitlaringiz bilan:** boshlang'ich ekranda «Menda o'z API kalitlarim bor» ni tanlab, ElevenLabs va Gemini
   kalitlarini kiriting. Kalitlar Keychain (macOS) yoki Credential Manager'da (Windows) saqlanadi.

**O'z gateway'ingizni ishga tushirish** (ixtiyoriy; Node.js 22.18+). Bu faqat «O'z gateway'im» usuli uchun kerak.
Avval kalitsiz sinab ko'ring:

```bash
git clone https://github.com/JaysonKhan/livebridge.git && cd livebridge
npm install
export LB_TOKEN=$(openssl rand -base64 36) && echo "token: $LB_TOKEN"
PROVIDER_MODE=fake GATEWAY_ACCESS_TOKEN=$LB_TOKEN npm run gateway
```

Ilovada «Menda o'z API kalitlarim bor» ichidagi «O'z gateway'im» ni tanlang, rejim **Captions only**, gateway manzili
`http://127.0.0.1:8201`, tokenni qo'ying, **Start session**. `MOCK PROVIDERS` yozuvi — bu soxta rejim, haqiqiy tarjima
emas. Haqiqiy tarjima uchun: `cp .env.example .env`, `ELEVENLABS_API_KEY` va `GEMINI_API_KEY` ni yozing, `npm run probe`
bilan tekshiring va `npm run gateway`.

Batafsil, qadam-baqadam va muammolar jadvali bilan: **[docs/setup-guide.md — to'liq o'zbekcha qo'llanma](https://github.com/JaysonKhan/livebridge/blob/main/docs/setup-guide.md)**.

## Qo'ng'iroqda ishlatish

1. **Virtual mikrofonni bir marta o'rnating** va kompyuterni qayta yoqing: macOS'da `brew install blackhole-2ch`,
   Windows'da [VB-CABLE](https://vb-audio.com/Cable/).
2. **Uchrashuv dasturida:** Microphone → **BlackHole 2ch** (Windows'da **CABLE Output**), Speaker → naushnigingiz.
3. **LiveBridge'da:** o'z tilingiz va suhbatdosh tilini tanlang, rejim **Bidirectional speech**, **Meeting source**'da
   uchrashuv dasturini belgilang (avval qo'ng'iroqni oching, keyin **Refresh**).
4. **Suhbatdoshni ogohlantiring** va roziligini oling — ilova tayyor jumlani beradi:

   > “I use a live AI interpreter that translates my speech and speaks it in a synthesized voice. May I use it during this call?”

   Rozilik belgilanmaguncha sessiya boshlanmaydi. Yashirin ishlatish imkoniyati ataylab yo'q.

**Qo'ng'iroq paytida:** Space — gapirish; **Esc** — favqulodda to'xtatish (navbat tozalanadi, virtual mikrofon jim);
**Mute** — istalgan yo'nalishni o'chirish; **Bypass** — asl, tarjimasiz ovozingizga o'tish.

**Maslahat:** naushnik taqing, to'liq jumlalar bilan gapiring, bir xonada sinamang — ikki mikrofon ikkala ovozni ham
eshitadi.

## Tezlik — o'lchangan raqamlar

| Nima | Natija |
|---|---|
| Gap tugashidan tarjima ovozi eshitilguncha (haqiqiy qurilma, 24 navbat) | o'rtacha **1,35–1,41 s**, eng sekini 1,81 s |
| Gateway benchmark (120 navbat, 0 xato) | p50 **1,33 s**, p95 2,49 s |
| Provayderlarga yaqin gateway'da (xostlangan gateway) | median **0,81 s**, Mac'dagi gateway'da 1,03 s |

O'zbek ↔ ingliz va o'zbek ↔ rus uchun sun'iy nutq bilan o'lchangan. Boshqa juftliklar ishlaydi, lekin hali o'lchanmagan.
Batafsil: [Performance and Latency](Performance-and-Latency).

## Maxfiylik

- **Ovoz yozib olinmaydi** — na ilovada, na gateway'da.
- **Subtitrlar faqat xotirada**, sessiya tugashi bilan yo'qoladi. Faqat o'zingiz **Export conversation** bossangiz,
  Markdown faylga saqlanadi.
- **Faqat siz tanlagan uchrashuv dasturi** eshitiladi va faqat siz boshlagan sessiya davomida.
- **Analitika faqat raqamlardan iborat** va kompyuteringizda qoladi. Ishlab chiquvchi bilan ulashish ixtiyoriy va
  standart holatda o'chiq.
- **Xostlangan gateway** (hisob yoki o'z kalitlaringiz bilan) ovoz va matnni faqat o'tkazadi, saqlamaydi.
- **Hisobda** pochta manzili, Google id, balans yozuvlari va sarf hisoblagichlari (soniya va belgilar soni) turadi —
  aytilgan gaplar, audio yoki tarjima emas.
- **O'z kalitlaringiz** TLS orqali yuboriladi va gateway xotirasida faqat bitta sessiya davomida turadi; diskka
  yozilmaydi va jurnalga tushmaydi.
- Ovoz va matn ElevenLabs hamda Google Gemini'ga ularning o'z shartlari asosida boradi.

Batafsil: [Privacy and Security](Privacy-and-Security).

## Ko'p beriladigan savollar

**Suhbatdosh biror narsa o'rnatishi kerakmi?**
Yo'q. Tarjima ovozi virtual mikrofon orqali boradi — Zoom/Meet uchun bu oddiy mikrofon.

**Dastur bepulmi?**
Ilova va gateway ochiq kodli (MIT). Google hisobi bilan yangi foydalanuvchiga **5 daqiqa bepul** beriladi, davomi
daqiqa paketlari bilan ilovaning o'zidan to'lanadi. O'z API kalitlaringiz yoki o'z gateway'ingiz bilan esa ElevenLabs va
Google Gemini xizmatlariga o'z hisobingizdan to'laysiz; Voice Library ovozlari uchun pullik ElevenLabs tarifi kerak.

**Suhbatdosh kimning ovozini eshitadi?**
Standart holatda — loyiha muallifining o'z ovozi, **JaysonKhan – Natural Uzbek Voice**. Hisob bilan ilova tasdiqlangan
ovozlar ro'yxatini beradi; o'z kalitlaringiz yoki o'z gateway'ingiz bilan ElevenLabs hisobingizdagi istalgan ovozni yoki
o'z ovozingiz klonini tanlashingiz mumkin. Tanlov har ulanish usuli uchun alohida saqlanadi. O'z kalitlaringiz bilan
**Standart** ovoz sizning ElevenLabs hisobingizda bo'lmasligi mumkin — o'z hisobingizdagi ovozni tanlang. Suhbatdoshning
ovozi hech qachon klonlanmaydi. Batafsil: [Choosing Voices](Choosing-Voices).

**Qaysi dasturlar bilan ishlaydi?**
Mikrofon tanlashga ruxsat beradigan istalgan dastur bilan. Google Meet'da muallifning haqiqiy qo'ng'iroqlarida sinalgan;
Zoom xuddi shunday sozlanadi, lekin hali rasman sinalmagan.

**Telefonda ishlaydimi?**
Hozircha yo'q — faqat macOS va Windows.

**Kalitlarsiz, ro'yxatdan o'tib ishlatsa bo'ladimi?**
Ha (1.2.0 dan): «Google orqali kirish» — kalit ham, gateway ham kerak emas, 5 daqiqa bepul, davomi ilova ichidan to'lov.
Apple orqali kirish hozircha yo'q. Batafsil: [Accounts and Top-Up](Accounts-and-Top-Up), [Roadmap and Status](Roadmap-and-Status).

## Holat va cheklovlar

LiveBridge — ochiq holda qurilayotgan, ishlayotgan vosita. Haqiqiy qurilmada haqiqiy provayderlar bilan boshdan-oxir
tekshirilgan, muallif Google Meet qo'ng'iroqlarida ishlatadi, Windows ilovasi haqiqiy kompyuterda sinalgan. Zoom va
Upwork qo'ng'iroqlari hali sinalmagan; hech bir platforma bu vositani rasman tasdiqlamagan. Ilova kod imzosi va notarizatsiyadan
o'tmagan, shuning uchun birinchi ochishda tizim tasdiq so'raydi.

## Loyihani qo'llab-quvvatlang

LiveBridge'ni bitta dasturchi bepul qurmoqda. Eng katta yordam:

- ⭐ **[Repozitoriyga yulduzcha qo'ying](https://github.com/JaysonKhan/livebridge)** — boshqalar ham topishi uchun.
- 💬 **Fikringizni yozing** — ilovadagi *Send feedback* orqali yoki [issue oching](https://github.com/JaysonKhan/livebridge/issues).
- 🌍 **O'z til juftligingizni sinab ko'ring** va natijani ulashing — [Contributing](Contributing).
- ❤️ **[GitHub Sponsors orqali qo'llab-quvvatlang](https://github.com/sponsors/JaysonKhan)**.

<p align="center"><sub>Muallif: <a href="https://jaysonkhan.com">jaysonkhan.com</a> · <a href="https://jaysonkhan.com/services/livebridge/">jaysonkhan.com/services/livebridge</a></sub></p>
