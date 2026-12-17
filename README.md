# Higgsfield Filmmaking Skills

مهارتين (Agent Skills) لصناعة الأفلام والحلقات والإعلانات على Higgsfield بأعلى جودة وأقل تكلفة. بيشتغلوا مع Claude و Codex وأي وكيل بيدعم صيغة `SKILL.md` المفتوحة.

Two companion Agent Skills for making films, episodes and ads on Higgsfield at the highest quality for the lowest credit cost. The skill text is in Arabic (Egyptian dialect). They work with Claude, Codex and any agent that reads the open `SKILL.md` format.

| المهارة | بتستخدم إمتى |
|---|---|
| [`higgsfield-filmmaking`](skills/higgsfield-filmmaking/SKILL.md) | أول حاجة في أي شغل: اختيار الموديل، الأسعار المتحقق منها، ميزانية الكريديت، خطة المشهد، الأصول والشخصيات، المونتاج |
| [`higgsfield-shot-prompts`](skills/higgsfield-shot-prompts/SKILL.md) | كتابة برومبت الفيديو (Seedance 2.5 / Happy Wan)، تشخيص اللقطة البايظة، البريفيز، الحوار العربي، الكائنات والمعدات |

ثبّت الاتنين مع بعض، كل واحدة بتحيل على التانية.

## التثبيت

### Claude (التطبيق أو claude.ai)

1. نزّل الملفين من فولدر [`dist/`](dist): `higgsfield-filmmaking.zip` و `higgsfield-shot-prompts.zip`.
2. افتح صفحة Skills في إعدادات Claude وارفع كل ملف zip كمهارة جديدة.

### Claude Code

```bash
npx skills add Nawareg/higgsfield-filmmaking-skills -a claude-code -g
```

أو يدوي:

```bash
git clone https://github.com/Nawareg/higgsfield-filmmaking-skills
cp -r higgsfield-filmmaking-skills/skills/* ~/.claude/skills/
```

### Codex

```bash
npx skills add Nawareg/higgsfield-filmmaking-skills -a codex -g
```

أو يدوي (Codex بيقرا المهارات من `~/.agents/skills` أو من `.agents/skills` جوه المشروع):

```bash
git clone https://github.com/Nawareg/higgsfield-filmmaking-skills
mkdir -p ~/.agents/skills && cp -r higgsfield-filmmaking-skills/skills/* ~/.agents/skills/
```

### GitHub CLI

```bash
gh skill install Nawareg/higgsfield-filmmaking-skills --all --agent claude-code --scope user
```

غيّر `--agent` للوكيل بتاعك (`codex`، `cursor`، `gemini-cli`، وغيرهم).

### Muse (Meta)

- **Muse Code** (وكيل المطورين): حسب مصادر غير رسمية بيقرا المهارات من نفس مسارات Codex (`~/.agents/skills` أو `.agents/skills` جوه المشروع)، فاستخدم طريقة Codex اللي فوق. المعلومة دي مش مؤكدة من توثيق Meta الرسمي.
- **تطبيق Muse العادي**: صفحة المساعدة الرسمية بتقول إن المهارات فيه جاهزة من Meta، ومفيش طريقة لرفع مهارة من عندك. الحل: ارفع ملفي `SKILL.md` في المحادثة كمرجع أو الصق محتواهم، واطلب منه يشتغل بيهم.

### أي وكيل تاني

- لو الوكيل بيدعم Agent Skills: انسخ الفولدرين اللي جوه `skills/` لفولدر المهارات بتاعه.
- لو مبيدعمش: افتح المشروع ده عنده وهو هيقرا [`AGENTS.md`](AGENTS.md)، أو ادّيله ملفي `SKILL.md` كمرجع في أول المحادثة.

## ملاحظات مهمة

- **الأسعار وأسماء الموديلات بتاريخ 17 ديسمبر 2026** وبتتغير بسرعة. راجعها قبل أي ميزانية.
- كل معلومة في المهارتين متعلّم عليها: ✅ مؤكدة من مصدر مستقل، 📘 من مهارات الورشة الرسمية، ⚠️ نصيحة لسه محتاجة تجربة، ❌ معلومة اتصححت.
- أسماء الأدوات زي `models_explore` و `estimate_video_cost` تخص موصل Higgsfield (MCP). من غيره اعمل نفس الفحص من الموقع.
- نموذج برومبت الفيديو مكتوب لـ Seedance 2.5، ولسه متجربش على Happy Wan.

## المصادر

- ورشة Higgsfield «Ultimate AI Filmmaking Workshop» (بث 16 ديسمبر 2026): https://www.youtube.com/live/38f14vHSCFo
- مهارات الورشة الرسمية الست: https://higgsfield.ai/@adilinthewildtempo/blogs/free-higgsfield-workshop-skills
- توثيق Seedance 2.5 وكتالوج وأسعار Higgsfield.

المحتوى هنا ملخّص مكتوب من جديد ومتحقق منه، مش نسخة من ملفات الورشة. القوالب الحرفية الكاملة موجودة في المهارات الرسمية على الرابط اللي فوق.

## License

[MIT](LICENSE)

## Disclaimer

Unofficial community project. Not affiliated with or endorsed by Higgsfield.
