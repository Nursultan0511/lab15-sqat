# Лаб 15 — Git workflow, PR review, CI

**Оюутан:** Д.Нурсолтан

**Код:** В232270039

**GitHub repo:** [Nursultan0511/lab15-sqat](https://github.com/Nursultan0511/lab15-sqat)

## Орчны хувилбар (`results/versions.txt`)

```text
openjdk version "21.0.13.1" 2026-11-17
Apache Maven 3.9.9
Java version: 21.0.13.1, vendor: Debian
OS name: linux
```

## Хэсэг 1 — хамгаалагдсан `main`

`main` салбарын `main-protection` ruleset идэвхтэй. Тохиргоо нь:

- Pull Request шаардлагатай; required approvals: 0.
- `build` status check шаардлагатай; салбар шинэчлэгдсэн байх ёстой.
- Force push-ийг хориглосон; bypass list хоосон.

Шууд push хийхэд GitHub `GH013: Repository rule violations found` гэж татгалзсан. Хариунд `Changes must be made through a pull request` болон `Required status check "build" is expected` гэж гарсан; бүтэн гаралт [results/direct-push-rejected.txt](results/direct-push-rejected.txt)-д байна.

## Хэсэг 2 — PR #1: multiply, divide

[PR #1](https://github.com/Nursultan0511/lab15-sqat/pull/1) merge хийгдсэн. Тайлбар нь юу өөрчилсөн, яагаад хэрэгтэй, хэрхэн тестэлснийг тус тусад нь бичсэн. `multiply`, `divide` болон тэгээр хуваах үеийн `assertThrows` тест орсон; GitHub Actions `build` амжилттай.

## Хэсэг 3 — review-ийн олдвор ба шийдвэр

AI review-ийн тайлбар, авторын шийдвэр [review-ai.md](review-ai.md)-д бий. Олдворууд checklist-ийн чиглэл болон шийдвэртэйгээ:

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| Хоёр сөрөг тоог үржүүлэх тест дутуу байв. | Тест, BVA | **Зассан:** `multiplyTwoNegativeNumbers` тест нэмсэн. |
| Бүхэл хуваалтын тэг рүү таслах зан төлөв Javadoc-д тодорхойгүй байв. | Зөв байдал, уншигдах байдал | **Зассан:** Javadoc-ийг тодруулж, үлдэгдэлтэй сөрөг хуваалтыг тестэлсэн. |
| Том `int`-ийн үржвэр overflow болж болно. | Зөв байдал, дизайн | **Няцаасан:** overflow-ийн бодлого даалгаварт байхгүй; `add`/`subtract` ч Java-ийн энгийн `int` арифметик ашигладаг. |
| `Integer.MIN_VALUE / -1` хязгаарын тест дутуу. | Тест, BVA | **Няцаасан:** overflow-ийн тусгай шаардлага байхгүй тул Java-ийн `int` зан төлөвийг үлдээсэн. |

Өөрийн PR #2 дээрх бодит inline review-ийн хоёр олдвор, авторын хариу:

| Inline олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| `Percent_Of` нь camelCase нэршил зөрчсөн. | Уншигдах байдал, процесс | **Зассан:** `percentOf` болгон нэрлэж, `MethodName` Checkstyle-ийг тэнцүүлсэн. |
| `if`-ийн body `{}` хаалтгүй байв. | Уншигдах байдал, процесс | **Зассан:** хаалт нэмээд `NeedBraces` Checkstyle зөрчлийг арилгасан. |

## Хэсэг 4 — PR #2: percent ба CI-ийн гурван шат

[PR #2](https://github.com/Nursultan0511/lab15-sqat/pull/2) гурван дараалсан өөрчлөлтийн CI түүхтэй бөгөөд merge хийгдсэн:

| Commit | CI үр дүн | Нотолгоо |
|---|---|---|
| `feat: percent (deliberately bad)` | **Улаан — Checkstyle** | [GitHub run](https://github.com/Nursultan0511/lab15-sqat/actions/runs/50289757715), [локал лог](results/pr2-1-checkstyle.txt) |
| `style: fix percent method formatting` | **Улаан — JaCoCo** | [GitHub run](https://github.com/Nursultan0511/lab15-sqat/actions/runs/50290456070), [локал лог](results/pr2-2-coverage.txt) |
| `test: cover percent calculations` | **Ногоон — бүх хаалга тэнцсэн** | [GitHub run](https://github.com/Nursultan0511/lab15-sqat/actions/runs/50290699861), [локал лог](results/pr2-3-green.txt) |

Эхний логт Checkstyle-ийн гол мөрүүд:

```text
Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'. [MethodName]
'if' construct must use '{}'s. [NeedBraces]
You have 6 Checkstyle violations.
```

JaCoCo эхний логт гараагүй нь Maven lifecycle-ийн дарааллаас болсон. Checkstyle-ийн `check` goal `validate` шатанд ажиллаж, зөрчил гармагц build-ийг зогсоосон тул Maven `verify` шатанд холбогдсон JaCoCo check-д хүрээгүй.

Хэв маягийг зассан хоёр дахь commit дээр Checkstyle тэнцсэн боловч тестгүй percent код хамрагдаагүй тул JaCoCo унасан:

```text
Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
```

Гурав дахь commit-д 0 хуваарь, эерэг болон сөрөг хувийн тооцооны тест нэмэхэд 14 тест амжилттай болж, Checkstyle, JaCoCo болон `build` ногоон болсон.

## Дүгнэлт

Review нь сөрөг × сөрөг үржүүлэх тест дутуу, мөн бүхэл хуваалтын тэг рүү таслах зан төлөвийг тайлбарлах хэрэгтэйг олж харсан. CI эдгээр шаардлагыг таамаглаж илрүүлэхгүй, харин нэмсэн тестүүдийн үр дүнг давтагдахуйц шалгасан. Харин Checkstyle-ийн зургаан хэв маягийн зөрчлийг CI шууд илрүүлсэн. Хэв маягийг зассаны дараа JaCoCo-ийн 0.70 хамралт тусдаа хаалга болж унасан. CI-ийн улаан шалтгааныг үе шат бүрээр ялгахад жижиг өөрчлөлт, хурдан feedback тустай байв. Лекц 15-ын жижиг PR, түргэн эргэлтийн зарчим энэ ажлаар батлагдсан. Би энэ branch → PR → review → CI → merge урсгалыг курсын төслүүддээ ашиглана.

## CI-ийн хаалгууд

`mvn -B verify` дараах гурван шалгалтыг ажиллуулна:

1. **Checkstyle** — кодын хэв маяг.
2. **Surefire** — нэгжийн тестүүд.
3. **JaCoCo** — шугамын хамралт 80%-иас доошгүй байх.

```bash
mvn -B verify
```
