# 6. Автоматизація

Складено за артефактами спринта 4 (SCRUM-174). Джерела чисел: [`docs/sprint4/README.md`](../sprint4/README.md), [`docs/sprint4/coverage.xlsx`](../sprint4/coverage.xlsx), [`docs/sprint5/surefire-v1/`](surefire-v1/).

## 6.1. Склад автонабору

| Тип | Кількість | Де |
|---|---|---|
| JUnit тест-методи (бізнес-логіка модуля) | **48** (140 запусків Surefire; разом з `ExampleTest` — 142) | `qa-shopline/src/test/java/ua/kpi/tzyapz/shopline/*Test.java` |
| UI-сценарії Selenium WebDriver (`@Tag("ui")`) | **6** | `qa-shopline/src/test/java/ua/kpi/tzyapz/shopline/ui/*UiTest.java` |
| Сценарії Selenium IDE (`.side`) + Java-експорт | 2 | `docs/sprint4/selenium-ide/` |

Норматив для команди з 4 осіб (≥16 юніт-тестів, ≥6 UI-сценаріїв) виконано: 48 і 6.

## 6.2. Структура репозиторію

- `qa-shopline/` — Maven-проєкт автотестів: модуль `ua.kpi.tzyapz.shopline` (v1 у спринті 4) і тести команди; UI-тести — у підпакеті `ui` з `@Tag("ui")`, за замовчуванням виключені (`<excludedGroups>ui</excludedGroups>`).
- `code/modules/shopline/v2/` — модуль v2 (спринт 5), до якого ті самі тести підключено без змін.
- `docs/sprint4/` — README, `coverage.xlsx`, протокол Surefire, Selenium IDE.
- `docs/sprint5/` — план регресії, журнал, Surefire v1 і v2, порівняння, звіт про регресійний дефект.

## 6.3. Як запустити (для повторення викладачем)

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)   # macOS; на Windows — через змінну середовища
cd code/modules/shopline/v2
mvn -B clean test                                   # 48 юніт-тестів (+ ExampleTest) → target/surefire-reports/
mvn -B test -DexcludedGroups=none -Dtest="*UiTest"  # 6 UI-сценаріїв на demo (потрібен Chrome)
```

Середовище: JDK Eclipse Temurin 17, Apache Maven 3.9, Chrome 156; demo `https://practicesoftwaretesting.com`.

## 6.4. Результати на v1

| Прогін | Результат |
|---|---|
| Юніти (`mvn test`) | `Tests run: 142, Failures: 28, Errors: 1, Skipped: 0` → 29 червоних, 113 зелених |
| UI (`-Dtest="*UiTest"`) | `Tests run: 6, Failures: 0, Errors: 0` |

Збірка v1 «червона» навмисно: модуль містить закладені дефекти, а тест, що їх фіксує, за методичкою (п. 4.9) лишається в наборі червоним до виправлення в наступній версії. Очікувані значення беруться з SRS 1.1, їх не підганяють під код і тести не вимикають (`@Disabled` немає). Кожен із 29 червоних запусків має звіт про дефект, номер якого вказано в коментарі тесту: #72–#74, #77, #80, #81, #87–#89.

---

# 7. Регресія

Складено за задачами SCRUM-167, SCRUM-168, SCRUM-170, SCRUM-173. Джерела: [`regression-plan.md`](regression-plan.md), [`surefire-comparison.md`](surefire-comparison.md), [`regression-log.xlsx`](regression-log.xlsx), [`surefire-v1/`](surefire-v1/), [`surefire-v2/`](surefire-v2/), [`defects-regression.md`](defects-regression.md).

## 7.1. План

Регресійний набір — 100 % кейсів спринта 3 (37 ручних) і 100 % автонабору спринта 4 (48 JUnit + 6 WebDriver), без вибірки; разом 91 рядок журналу. Докладно — у `regression-plan.md`. Прогін на v2 виконано 24.11.2026 (автонабір) і 25–26.11.2026 (ручні кейси) на модулі `shopline-module` 2.0.0 і на demo «v2.5 | Built 2026-10-11» (та сама збірка, що в спринті 3).

## 7.2. Зведення журналу «до / після» (по запусках)

Порівняння на рівні запуску (клас + метод + індекс параметра), 148 запусків (142 юніти + 6 UI):

| Перехід | Що означає | Кількість |
|---|---|---|
| Passed → Passed | стабільно зелені | 118 |
| Failed → Passed | виправлено (кандидати на Closed) | 16 |
| Failed → Failed | не виправлено (кандидати на Reopened) | 13 |
| **Passed → Failed** | **регресія** | **1** |

Підсумок Surefire: v1 `142 / Failures 28 / Errors 1` → v2 `142 / Failures 13 / Errors 1`. За підсумком це виглядає як чисте покращення (29 → 14 червоних), але **регресію видно лише по класах і назвах тестів**, не за підсумковим числом.

## 7.3. Порівняння Surefire v1 / v2 по класах

| Тест-клас | Запусків | Червоних v1 | Червоних v2 | Passed→Failed |
|---|---|---|---|---|
| `CartRepeatedAddTest` | 10 | 9 | 0 | 0 |
| `CartTest` | 36 | 5 | 3 | 0 |
| `PromoCodeValidationTest` | 37 | 7 | 5 | 0 |
| `PromoCodeValidatorTest` | 11 | 2 | 1 | 0 |
| `ShippingFeeTest` | 11 | **0** | **1** | **1** ← регресія |
| `VolumeDiscountTest` | 35 | 6 | 4 | 0 |
| `ExampleTest` | 2 | 0 | 0 | 0 |
| UI (`*UiTest`) | 6 | 0 | 0 | 0 |

`ShippingFeeTest` на v1 був повністю зелений, на v2 має одне падіння — саме тут регресія.

## 7.4. Верифіковані дефекти

- **Verified → Closed** (виправлено на v2, підтверджено прогоном): **#72** (`MAX_QTY` 100→99), **#77** (повторне додавання сумує кількість), **#81** (перевірка використаного одноразового коду), **#87** (поріг 5000 — `≥`).
- **Reopened** (не виправлено, код у v2 у цих місцях **не змінювався**): **#73** (ціна 0.004), **#74** (порожнє `name`), **#80** (дата закінчення включно), **#88** (округлення DOWN замість HALF_UP), **#89** (ліміт FIXED без знижки BL-50).

4 Closed, 5 Reopened. Кожна зміна статусу має коментар із датою, тестом і фактичним результатом на v2 (журнал регресії, Issues).

## 7.5. Регресійний дефект BL-60

| Поле | Значення |
|---|---|
| Issue / severity / priority | #122 · Major · P3 |
| Тест, що виявив | `ShippingFeeTest.givenSubtotalAfterDiscount_whenShippingFee_returnsFeeByThreshold[4]` |
| Вхід | `subtotalAfterDiscount = 1500.00` |
| v1 → v2 | Passed `0.00` → Failed `120.00` |
| Причина | у `DiscountCalculator.shippingFee` умову порога змінено з `>= FREE_SHIPPING_FROM` на `>` |

У спринті 4 BL-60 була єдиною BL-вимогою без жодного дефекту, виправлення в цьому місці не замовлялось — тому це регресія. Докладно: `defects-regression.md`. Дефект відкритий, тож **безумовний критерій К4 (0 відкритих регресійних) не виконано**.

## 7.6. Доказова база Surefire

`142 = 140` (запуски 48 тест-методів команди) `+ 2` (`ExampleTest` — шаблон курсу, у 48 і в журнал не входить). Повні звіти: `surefire-v1/` і `surefire-v2/` (XML і TXT по кожному класу).

## 7.7. Ручні кейси на v2

- **Коротка К. (ІТ), 18 кейсів** (25–26.11.2026): 10 Passed / 8 Failed, 0 Blocked. Кейси з входом — на власному акаунті @example.com (план, Д7). Відтворено demo-дефекти #50, #51, #52, #53, #57, #67, #68 (усі Open).
- **Горбонос О. (СМ), 19 кейсів** — результати вносяться в журнал окремо; повний pass rate рахується в аркуші «Підсумок» після них.

**Критичний demo-дефект #50** (неавторизований гість потрапляє на крок 3 оформлення, S-20) відтворюється на v2 (кейс TC-032), тож **безумовний критерій К1 (0 відкритих Critical) не виконано**.
