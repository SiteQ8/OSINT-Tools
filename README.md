<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="about/logo-dark.svg">
    <img src="about/logo.svg" height="84" alt="OSINT Tools">
  </picture>
</p>
<!-- /logo -->

# OSINT Tools

A short list for people starting out in open source intelligence, or entering a competition in it: four places to learn, three longer lists and five places to look something up.

**Use them for lawful, defensive work, and for competitions within their rules.** Never use them to follow or harm a person.

## To learn

| Site | What you find there |
|---|---|
| [Open Source Intelligence Gathering 101](https://www.exploit-db.com/papers/45359) | An article on where to begin: the records of a domain, search engines, subdomains and the source of a page, by Appsecco, 2017 |
| [Open Source Intelligence Gathering 201](https://www.exploit-db.com/papers/45360) | Twelve more techniques from the same writers, 2018 |
| [OSINT Curious](https://osintcurio.us/) | Posts, webcasts and ten-minute videos with one technique in each. The project closed in February 2023 and left them online |
| [OSINT Handbook](https://i-intelligence.eu/resources/osint-toolkit) | A long book of sites and tools, by i-intelligence, revised in 2025 |

## Longer lists

| Site | What you find there |
|---|---|
| [OSINT Framework](https://osintframework.com/) | A tree of tools: choose what you have, such as a name or a domain, and it shows where to look |
| [awesome-osint](https://github.com/jivoi/awesome-osint) | A list on GitHub, by subject |
| [IACA dark web tools](https://iaca-darkweb-tools.com) | A start page for the search engines of the dark web, by the International Anti Crime Academy |

## To look something up

| Site | What it answers |
|---|---|
| [Have I Been Pwned](https://haveibeenpwned.com/) | Whether an email address is in a known breach |
| [ExifTool](https://exiftool.org/) | What a photo says about when, where and with what it was taken. It is a program for your own machine, so the photo stays with you |
| [Shodan](https://www.shodan.io/) | Which devices and services of a network can be seen from the internet |
| [WiGLE](https://wigle.net/) | Where a wireless network has been seen. Searching needs a free account |
| [Websleuths](https://www.websleuths.com/) | What volunteers in a forum have gathered about a crime or a missing person |

Look up your own address, your own photos and your own network first. It is the quickest way to see what others can find.

## The file

[Resources](Resources) holds the same twelve addresses as plain text. This prints them alone, one on a line:

```bash
grep -o 'http[^ ]*' Resources
```

The list was last checked in December 2026. The two articles are from 2017 and 2018, and some of the sites they name may have closed since.

To practise on made-up data before you touch a real name, use the [OSINT practice console](https://siteq8.github.io/osint/).

<!-- about -->
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

OSINT Tools is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). Sites close and move. One that stops is taken off the list and out of the references of the chapter, and what replaces it goes into both. It adds:

- What a photo, an email address or a wireless network says to someone who knows where to look (chapter 2, Threat Actors and Landmark Incidents)
- What any visitor can see of an organisation’s devices on the internet before a test begins (chapter 20, Offensive Security and Assurance)
- Where to begin for someone who enters an OSINT competition for the first time (chapter 21, People, Culture and Workforce)

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

قائمة من 12 موقعا لمن يبدأ في جمع المعلومات من المصادر العلنية أو يدخل مسابقاتها، بعضها للتعلم وبعضها للبحث.

الأداة من إعداد [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

المواقع تغلق وتنتقل، فما توقف منها يحذف من القائمة ومن مراجع الفصل، وما ظهر بدلا منه يدخل فيهما معا.

- ما تقوله صورة أو عنوان بريد أو شبكة لاسلكية لمن يعرف أين يبحث (الفصل 2، التهديدات والمهاجمون)
- أجهزة الجهة كما تظهر لأي زائر على الإنترنت قبل أن يبدأ الاختبار (الفصل 2، التهديدات والمهاجمون)
- من أين يبدأ من يدخل مسابقة في جمع المعلومات لأول مرة (الفصل 19، المسيرة المهنية في أمن المعلومات)

<br clear="both">

</div>
<!-- /about -->

## Licence

MIT, see [LICENSE](LICENSE). The sites belong to their owners.
