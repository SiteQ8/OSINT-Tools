# <img src="about/mark.svg" width="36" height="36" alt="" align="center"> OSINT Tools

<!-- film -->
![Ten seconds of the list: a search for photo finds ExifTool, email finds Have I Been Pwned, and network finds Shodan and WiGLE](about/flow.gif)

Sites to start from in open source research.

**[How it works](https://github.3li.info/osint-tools/)** | [بالعربية](#بالعربية)
<!-- /film -->

A short list for people starting out in open source intelligence, or entering a competition in it: five places to look something up, four places to learn and three longer lists.

**Use them for lawful, defensive work, and for competitions within their rules.** Never use them to follow or harm a person.

## To look something up

| You have | The question | Ask |
|---|---|---|
| A photo | When, where and with what was it taken? | [ExifTool](https://exiftool.org/), a program for your own machine, so the photo stays with you |
| An email address | Is it in a known breach? | [Have I Been Pwned](https://haveibeenpwned.com/) |
| A network | Which of its devices and services can be seen from the internet? | [Shodan](https://www.shodan.io/) |
| A wireless network | Where has it been seen? | [WiGLE](https://wigle.net/). Searching needs a free account |
| A crime or a missing person | What have volunteers gathered about it? | [Websleuths](https://www.websleuths.com/), a forum |

Look up your own address, your own photos and your own network first. It is the quickest way to see what others can find.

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

## The file

[Resources](Resources) holds the same twelve as plain text, each as a question with its site on the line below. Search it for what you have in your hand, and `-A1` prints the site as well:

```bash
grep -A1 photo Resources
```

This prints the addresses alone, one on a line:

```bash
grep -o 'http[^ ]*' Resources
```

The list was last checked in December 2026. The two articles are from 2017 and 2018, and some of the sites they name may have closed since.

To practise on made-up data before you touch a real name, use the [OSINT practice console](https://siteq8.github.io/osint/). For programs that do this work, see the OSINT shelf of [CyberArsenal](https://siteq8.github.io/CyberArsenal/#osint).

<!-- about -->
## In my textbook

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="280" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

The workforce chapter of my textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/), sends students to competitions, where such skills are lawful. This list was made for people entering one.

OSINT Tools is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<br clear="both">

<div dir="rtl">

## بالعربية

<!-- film-ar -->
مواقع تبدأ منها البحث في المصادر العلنية.

**[شرحها](https://github.3li.info/osint-tools/ar/)**
<!-- /film-ar -->

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="280" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

في فصل المسيرة المهنية من كتابي [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/) حديث عن المسابقات الأمنية، وقد أعدت هذه القائمة لمن يدخل مسابقة في جمع المعلومات أول مرة.

&rlm;OSINT Tools من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

<br clear="both">

</div>
<!-- /about -->

## Licence

MIT, see [LICENSE](LICENSE). The sites belong to their owners.
