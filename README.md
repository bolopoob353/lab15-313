# Лаб 15 — Git workflow, PR review, CI

Оюутны нэр: Ё.Болормаа
Оюутны код: B222270050
GitHub: https://github.com/bolopoob353/lab15-313.git (ганцаарчилсан хувилбар)

## Орчин (results/versions.txt)

```
openjdk version "17.0.21.0.3" 2026-10-24
OpenJDK Runtime Environment (build 17.0.21.0.3+1-1-26.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.0.3+1-1-26.04.1-Ubuntu, mixed mode, sharing)
Apache Maven 3.9.12
Maven home: /usr/share/maven
Java version: 17.0.21.0.3, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "7.0.0-42-generic", arch: "amd64", family: "unix"
```

## Хэсэг 1: Хамгаалагдсан main

Ruleset `protect-main` (Enforcement: Active, target: `main`):

- Require a pull request before merging (Required approvals: 0, ганцаарчилсан хувилбар)
- Require status checks to pass: `build`
- Require branches to be up to date before merging
- Block force pushes
- Bypass list: хоосон

main руу шууд push хийхэд татгалзсан (`results/direct-push-rejected.txt`):

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Хэсэг 2-3: PR #1 (multiply, divide)

PR: https://github.com/bolopoob353/lab15-313/pull/1

PR #1 нээгдсэний дараа 1 цагаас илүү завсарлаж, өөрийн PR-ыг checklist-ийн дагуу шалгасан. Нийт 2 inline олдвор бичсэн, хоёуланд нь хариулж `7bd1eb6` commit-ээр зассан. Тест 10-аас 12 болсон.

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| `divide`-ийн `return a / b;` мөр: `Integer.MIN_VALUE / -1` нь int overflow болж exception шидэхгүй, `Integer.MIN_VALUE` буцаана | 1. Зөв байдал | Зассан: Javadoc-д баримтжуулж, `divideMinValueByMinusOneOverflows` тест нэмсэн (`7bd1eb6`) |
| `divideNegativeTruncates` тест: хуваагч сөрөг тохиолдол (`divide(7, -2)`) шалгагдаагүй | 2. Тестүүд | Зассан: `divideNegativeDivisor` тест нэмсэн (`7bd1eb6`) |

## Хэсэг 4: PR #2 (улаан CI)

PR: https://github.com/bolopoob353/lab15-313/pull/2

| Commit | Hash | CI | Шалтгаан |
|---|---|---|---|
| `feat: percent (deliberately bad)` | `7a9743e` | улаан | Checkstyle: 6 зөрчил |
| `style: fix checkstyle violations` | `7faa26d` | улаан | JaCoCo: хамрал 0.70 |
| `test: add percentOf tests` | `e678fbd` | ногоон | |

**1-р commit, Checkstyle (`results/pr2-1-checkstyle.txt`):**

```
Calculator.java:38:23: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'. [MethodName]
Calculator.java:39:9: 'if' construct must use '{}'s. [NeedBraces]
Calculator.java:40:17: '*' is not followed by whitespace. [WhitespaceAround]
Calculator.java:40:17: '*' is not preceded with whitespace. [WhitespaceAround]
Calculator.java:40:23: '/' is not followed by whitespace. [WhitespaceAround]
Calculator.java:40:23: '/' is not preceded with whitespace. [WhitespaceAround]
You have 6 Checkstyle violations.
```

**2-р commit, JaCoCo (`results/pr2-2-coverage.txt`):**

```
You have 0 Checkstyle violations.
Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
```

**3-р commit, ногоон (`results/pr2-3-green.txt`):** `Tests run: 14, Failures: 0, Errors: 0`, `All coverage checks have been met.`

**Яагаад эхний логт JaCoCo гараагүй вэ?** Maven build нь lifecycle-ийн үе шатуудыг дарааллаар ажиллуулдаг. Checkstyle `validate` үе шатанд холбогдсон бөгөөд энэ нь хамгийн эхний үе шат. Зөрчил олдвол build тэнд зогсч, `test`, `verify` үе шатууд руу орохгүй. JaCoCo-ийн `check` нь хожим `verify` үе шатанд ажилладаг тул 1-р логт харагдахгүй. Checkstyle-ийг зассаны дараа л JaCoCo-ийн хаалга ажиллаж унасан.


## Дүгнэлт

PR #1 дээр CI ногоон, хамрал босгоо давсан байсан ч self-review-ээр `Integer.MIN_VALUE / -1` overflow болон сөрөг хуваагчийн (`divide(7, -2)`) тест дутуу байгааг олсон, CI эдгээрийг барьж чадаагүй. Харин PR #2 дээр CI нэг мөр бүрийг алдаагүй шалгаж, 6 хэв маягийн зөрчил (`MethodName`, `NeedBraces`, `WhitespaceAround`) болон 0.70 гэсэн хамралтыг 80%-ийн босготой автоматаар харьцуулж барьсан, үүнийг хүн нүдээр найдвартай хийж чадахгүй. Хоёр хаалга өөр өөр шалтгаанаар унасан бөгөөд Checkstyle `validate` үе шатанд эхэлж унадаг тул JaCoCo-ийн алдаа зөвхөн хэв маягийг зассаны дараа л харагдсан нь Maven lifecycle-ийн дарааллыг бодитоор ойлгууллаа. Мөн commit бүр өөрийн Checks-тэй тул алдаа аль commit-д гарсныг шууд харж чадсан. PR жижиг (хэдхэн мөр) байсан тул CI-ийн хариу минутын дотор гарч, алдааг засаад дахин шалгах эргэлт хурдан байсан, энэ нь "жижиг PR, түргэн эргэлт" зарчмыг батлав. Ганцаарчилсан review-ийн сул тал нь автор болон reviewer нэг хүн тул өөрийн кодын сохор цэгийг олоход хэцүү, хамтрагч байсан бол илүү олдвор гаргах байсан. Энэ процессыг курсын төслүүддээ хэрэглэнэ: main-ийг хамгаалж, CI-г шаардлагатай болгосноор эвдэрсэн код main руу орохгүй, review нь CI-ийн барьдаггүй логик, тестийн цоорхойг нөхдөг.
