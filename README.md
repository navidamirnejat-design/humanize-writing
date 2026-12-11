# humanize-writing

اسکیل آماده برای ایجنت‌های هوش مصنوعی تا متن فارسی و انگلیسی شبیه نوشتهٔ آدمیزاد شود، نه خروجی مدل.

متن خوب از جزئیات ساخته می‌شود: نام، عدد، مثال، محدودیت و تجربهٔ واقعی. این اسکیل به ایجنت یاد می‌دهد همین جزئیات را پیدا کند، جمله‌ها را متنوع بنویسد و عبارت‌های کلیشه‌ای را کنار بگذارد.

> این اسکیل برای دور زدن تشخیص هوش مصنوعی نیست. هدفش این است که متن دقیق‌تر، روشن‌تر و طبیعی‌تر باشد؛ نه اینکه ادعای بی‌منبع را پنهان کند.

## چه چیزی را اصلاح می‌کند

- اهمیت‌سازی‌های توخالی مثل «نقش بسزایی دارد» و «گواهی بر اهمیت آن است»
- اسم‌های انتزاعی مثل «چشم‌انداز»، «تاروپود» و «هم‌افزایی»
- نسبت‌دادن مبهم ادعاها به «کارشناسان» و «گزارش‌های صنعتی»
- بخش‌های قالبی «چرا مهم است؟» و «چالش‌ها و آینده»
- جمله‌های هم‌طول و ریتم یکنواخت
- تحلیل‌های سطحی با عبارت‌های «ـکننده» در پایان جمله
- صفت‌های تبلیغاتی مثل «تحول‌آفرین»، «چشمگیر» و «پیشگامانه»
- خط تیرهٔ بلند، ایموجی و صمیمیت زورکی
- در انگلیسی: `delve`، `leverage`، `showcase`، `testament`، `landscape`، `game changer` و مشابه آن‌ها

## نصب

### OpenCode

```bash
git clone https://github.com/navidamirnejat-design/humanize-writing.git \
  ~/.agents/skills/humanize-writing
```

اگر از قبل نصب شده:

```bash
cd ~/.agents/skills/humanize-writing && git pull
```

بعد از نصب، یک سشن جدید باز کن.

### Claude Code

```bash
git clone https://github.com/navidamirnejat-design/humanize-writing.git \
  ~/.claude/skills/humanize-writing
```

یا اگر OpenCode را هم نصب کرده‌ای، یک سیملینک بساز:

```bash
ln -s ~/.agents/skills/humanize-writing ~/.claude/skills/humanize-writing
```

### سایر ایجنت‌ها

- محتوای `SKILL.md` را به‌عنوان custom instructions یا system prompt بده.
- پوشهٔ `references/` را در پروژه یا knowledge base آپلود کن.
- ۲ تا ۳ نمونه از نوشتهٔ خودت را در `references/my-voice/samples/` بگذار تا لحن نزدیک‌تر شود.

## استفاده

```text
این مقاله رو انسانی کن:
[متن]

با این کیووردها یک مقالهٔ انسانی برای زدپوش بنویس:
[کیووردها]

این متن انگلیسی رو humanize کن:
[متن]
```

اسکیل قبل از نوشتن، مخاطب، هدف، لحن و تجربهٔ شخصی را روشن می‌کند. اگر اطلاعات ندهی، با فرض‌های صریح جلو می‌رود و در پایان می‌گوید چه چیزی باید تأیید شود.

## گردش کار

1. **ورودی‌ها:** مخاطب، هدف، لحن، نمونهٔ نوشته و تجربهٔ شخصی.
2. **برگهٔ واقعیت:** چه چیزی واقعاً می‌دانیم؟ چه چیزی را نباید بسازیم؟
3. **ساختار:** از دل محتوا، نه از روی قالب ثابت.
4. **پیش‌نویس:** پاسخ اول، جزئیات عینی، جمله‌های کوتاه و بلند.
5. **پاس انسانی‌سازی:** حذف کلیشه‌ها، جایگزینی انتزاع با رابطهٔ واقعی، اصلاح ریتم.
6. **کنترل کیفیت:** صدا، دقت، منبع، حفظ اطلاعات در بازنویسی.

## قلم اختصاصی (Voice)

`references/my-voice/STYLE-GUIDE.md` پروفایل قلم نمونه‌های ارسالی است: اول‌شخص جمع، خطاب مستقیم، میانگین جمله ۲۳ تا ۲۵ کلمه با ضربه‌های کوتاه، مثال و تمثیل کاربردی، مراحل عملی، سؤال بلاغی و پایان «سخن آخر».

متن کامل مقاله‌های نمونه در مخزن عمومی منتشر نشده است تا محتوای تکراری ساخته نشود. اگر نمونه‌های خودت را داری، در `references/my-voice/samples/` بگذار؛ این پوشه در git نادیده گرفته می‌شود.

اسکیل اول `STYLE-GUIDE.md` را می‌خواند، بعد ۲ نمونه از `samples/` را برای ریتم. قواعد ضد-AI همیشه اولویت دارند.

## ساختار مخزن

```text
.
├── SKILL.md
├── references/
│   ├── persian-writing-guide.md
│   ├── english-writing-rules.md
│   ├── custom-instructions-fa.md
│   ├── custom-instructions-en.md
│   ├── how-to-use.md
│   └── my-voice/
│       ├── STYLE-GUIDE.md
│       ├── README.md
│       └── samples/        # local only, gitignored
├── examples/
│   ├── before-after-fa.md
│   └── before-after-en.md
├── LICENSE
└── README.md
```

## نمونهٔ قبل و بعد

**قبل**

> در دنیای پرشتاب امروز، انتخاب لباس نقش بسزایی در اعتمادبه‌نفس دارد. علاوه بر این، رنگ‌ها نیز از اهمیت بالایی برخوردارند و می‌توانند تصویر شما را متحول کنند.

**بعد**

> لباسی که می‌پوشی روی طرز حرف‌زدنت هم اثر می‌گذارد. اگر رنگش با پوستت هماهنگ باشد، صبح‌ها کمتر جلوی آینه معطل می‌شوی.

**قبل**

> Our platform leverages cutting-edge AI to revolutionize workflow efficiency. Industry reports suggest that teams see significant gains.

**بعد**

> The tool reads your inbox, groups similar requests, and drafts replies. You still approve each message before it sends.

نمونه‌های بیشتر در `examples/` هست.

## شخصی‌سازی

- **لحن خودت:** ۲ تا ۳ مقالهٔ خوانا در `references/my-voice/samples/` بگذار. اسکیل ریتم و واژگان را از آن‌ها می‌گیرد، نه محتوا را. پروفایل قلم در `references/my-voice/STYLE-GUIDE.md` است.
- **واژه‌های برند:** فهرست واژه‌های ممنوع یا ترجیحی برندت را در `references/brand-voice.md` بنویس و در `SKILL.md` به آن اشاره کن.
- **مخاطب:** برای هر پروژه، مخاطب را دقیق بگو. «مدیر محصول ۳۰ ساله در تهران» خیلی بهتر از «کاربر» است.
- **زبان:** قواعد فارسی و انگلیسی جداست. اگر دو زبانه می‌نویسی، هر بخش را با قواعد خودش کنترل کن.

## مجوز

MIT. فایل `LICENSE` را ببین.

قواعد موجود در `references/` به‌عنوان متن منبع در مخزن نگه داشته شده‌اند. بسته‌بندی، ساختار و راهنما توسط [navidamirnejat-design](https://github.com/navidamirnejat-design) تهیه شده است.

---

## English

A portable writing skill for AI agents. It helps Persian and English content read like a person wrote it: concrete details, varied sentence length, no inflated significance, no vague attributions, and no formulaic "why it matters" sections.

### Install

```bash
git clone https://github.com/navidamirnejat-design/humanize-writing.git \
  ~/.agents/skills/humanize-writing
```

For Claude Code:

```bash
git clone https://github.com/navidamirnejat-design/humanize-writing.git \
  ~/.claude/skills/humanize-writing
```

### Use

```text
Humanize this article:
[paste text]

Write a natural-sounding article for these keywords:
[keywords]
```

The skill asks for the audience, goal, tone, writing samples, and personal experience. If those are missing, it proceeds with explicit assumptions and flags what needs verification.

### What it avoids

- Significance inflation ("plays a vital role", "is a testament to")
- Abstract nouns ("landscape", "tapestry", "synergy")
- Vague attribution ("experts say", "industry reports suggest")
- Formulaic "Why It Matters" and "Challenges and Future" sections
- Superficial "-ing" analysis
- Promotional adjectives and corporate jargon
- Uniform sentence length, em dashes, and emojis unless requested

### License

MIT. See `LICENSE`.
