# Kite Bank — карта модулів

> Чернетка · 0.07 · хто кого викликає, хто на що підписаний, де живуть дані · тиждень 0

Десять модулів із [роадмапу](roadmap.md) плюс `shared` — спільні типи. Документ задає
межі, які на тижні 1 стануть тестами (Spring Modulith `verify()` + ArchUnit): якщо код
порушує карту, збірка червона.

## Прийняті рішення

1. **Два способи спілкування, і в кожного своя роль.**
   - **Прямий виклик** — коли потрібна відповідь зараз або все має статися в одній
     транзакції: «чи рахунок `OPEN`?», «запиши проводки».
   - **Подія** — коли модуль повідомляє «щось сталося», а реакція може бути пізніше
     й в іншій транзакції: «рахунок закрито → закрийте картки».
2. **Залежність має напрям, і подія теж його має.** Якщо `cards` слухає `AccountClosed`,
   то `cards` імпортує клас події з `accounts`, отже `cards → accounts`. Подія прибирає
   залежність у **часі** (виклик іде пізніше), але не в **коді**. Тому події не
   «безкоштовні»: на них теж перевіряємо цикли.
3. **Гроші рухають лише `transfers` і `cards`, а пише їх лише `ledger`.** `ledger` нічого
   не знає про рахунки, картки й перекази: він приймає операцію з проводками й перевіряє
   одне — сума в кожній валюті `0`, і на рахунку-джерелі вистачає доступного балансу.
4. **Hold живе в `ledger`.** Hold — це резерв на рахунку: доступний баланс = баланс −
   активні hold. `cards` викликає `ledger.hold / capture / release`, а `accounts` перед
   закриттям питає `ledger`, чи є активні hold. Так ми розриваємо цикл
   `accounts ⇄ cards`: якби hold жили в `cards`, `accounts` мусив би кликати `cards`,
   а `cards` вже кличе `accounts`.
5. **`fx` лише дає курси й котирування.** Обмін валют — це переказ між своїми рахунками
   в різних валютах, його робить `transfers` за котируванням із `fx`. `fx` — листок без
   залежностей, лише зовнішній API курсів.
6. **`auth` — найнижчий модуль ідентичності.** Він зберігає користувачів (клієнтів і
   співробітників), паролі, ролі й не залежить ні від кого. `customers` кличе `auth`
   напряму: при реєстрації (створити користувача `CLIENT` у тій самій транзакції) і при
   блокуванні (вимкнути вхід одразу). Подія тут дала б цикл `customers ⇄ auth`.
   Поточного користувача (`CurrentUser`, `Role`) інші модулі бачать лише через вузький
   іменований інтерфейс `auth::security`, а не весь API `auth`
   ([ADR-003](adr/003-auth-security.md)).
7. **`audit`, `notifications`, `statements` — верхні листки.** Вони слухають доменні події
   інших модулів, але **на них не залежить ніхто**. Модулі не знають, що їх аудитують.
8. **Кожен модуль — своя схема в PostgreSQL.** Жодних FK і JOIN між схемами: інший модуль
   згадується лише за ідентифікатором (`customerId`, `accountId`). Потрібні чужі дані —
   прямий виклик API модуля або власна копія з подій.

## Шари

Стрілка `A → B` — «A залежить від B» (викликає його або слухає його події). Стрілки йдуть
лише вниз або вбік у нижчий шар — тому циклів немає.

```mermaid
flowchart TB
    subgraph L4["Шар 4 — слухачі"]
        notifications
        statements
        audit
    end
    subgraph L3["Шар 3 — рух грошей"]
        transfers
        cards
    end
    subgraph L2["Шар 2"]
        accounts
    end
    subgraph L1["Шар 1"]
        customers
    end
    subgraph L0["Шар 0 — без бізнес-залежностей"]
        auth
        ledger
        fx
    end
    shared[["shared: Money, Currency, ID"]]
    security[["auth::security: CurrentUser, Role"]]

    L4 --> L3
    L4 --> L2
    L4 --> L1
    L4 --> L0
    L3 --> L2
    L3 --> L0
    L2 --> L1
    L2 --> L0
    L1 --> L0
    L0 -.-> shared
    L1 -.-> security
    L2 -.-> security
    L3 -.-> security
    L4 -.-> security
    ledger -.-> security
```

Усі модулі можуть залежати від `shared`; `shared` не залежить ні від кого (навіть від
Spring) — це прості `record` і `enum`. Єдиний виняток — підпакет `shared.jpa` із
JPA-мапінгом `Money` ([ADR-002](adr/002-money.md)).

`auth::security` — підпакет `auth.security` з `@NamedInterface`: поточний користувач для
контролерів ([ADR-003](adr/003-auth-security.md)). Його бачать модулі з HTTP-API, яким
потрібні «свої» або `actorId` (список — у таблиці R3); `fx` і `notifications` — ні.
Стрілка `ledger → auth::security` — єдина всередині шару 0; циклу немає, бо `auth`
залежить лише від `shared`.

## Прямі виклики

Суцільна стрілка `A → B: що` — «A викликає API модуля B».

```mermaid
flowchart LR
    customers -->|"createUser, disableUser, enableUser"| auth
    accounts -->|"KYC-статус клієнта"| customers
    accounts -->|"баланс, доступний баланс, чи є hold"| ledger
    transfers -->|"рахунок за IBAN / id: власник, валюта, стан"| accounts
    transfers -->|"записати операцію"| ledger
    transfers -->|"котирування, курс до UAH для ліміту"| fx
    cards -->|"рахунок: власник, валюта, стан"| accounts
    cards -->|"hold, capture, release"| ledger
    notifications -->|"email, ім'я клієнта"| customers
    statements -->|"рахунок належить клієнту?"| accounts
```

| Хто → кого                 | Навіщо                                                            | Чому не подія                                            |
| -------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------- |
| customers → auth           | Створити користувача при реєстрації; закрити / відкрити вхід       | Клієнт і користувач з'являються разом або не з'являються |
| accounts → customers       | Відкрити рахунок можна лише `VERIFIED` клієнту                    | Потрібна відповідь до створення рахунку                  |
| accounts → ledger          | Баланс у списку рахунків; закриття лише при `0` і без hold        | Баланс рахує лише ledger                                 |
| transfers → accounts       | Знайти рахунки, перевірити власника, валюту, стан                 | Без відповіді переказ не почати                          |
| transfers → ledger         | Записати операцію `TRANSFER`                                      | Переказ `COMPLETED` = проводки записано, в одній транзакції |
| transfers → fx             | Котирування для валютного переказу; гривневий еквівалент для ліміту | Курс потрібен до списання                              |
| cards → accounts           | Випустити картку до свого рахунку; hold лише з `OPEN`             | Те саме                                                  |
| cards → ledger             | Hold → capture / release                                          | Резерв має бути миттєвим, інакше подвійна витрата        |
| notifications → customers  | Кому й на яку адресу слати лист                                   | Читання, нічого не змінює                                |
| statements → accounts      | Перевірити, що клієнт бачить виписку лише своїх рахунків          | Читання, нічого не змінює                                |

## Події

Пунктирна стрілка `A -.подія.-> B` — «A публікує, B слухає». **Залежність у коді при цьому
`B → A`.**

```mermaid
flowchart LR
    customers -.->|"CustomerBlocked"| accounts
    accounts -.->|"AccountClosed"| cards
    ledger -.->|"OperationRecorded"| statements

    customers -.->|"CustomerRegistered, KycChanged"| notifications
    accounts -.->|"AccountFrozen"| notifications
    transfers -.->|"TransferCompleted"| notifications
    cards -.->|"CardPaymentCaptured"| notifications

    customers -.->|"усі події"| audit
    auth -.->|"LoginLockedOut, StaffUserBlocked"| audit
    accounts -.->|"усі події"| audit
    transfers -.->|"TransferCompleted, TransferRejected"| audit
    cards -.->|"усі події"| audit
```

| Модуль    | Публікує                                                                     | Хто слухає                                   |
| --------- | ---------------------------------------------------------------------------- | -------------------------------------------- |
| customers | `CustomerRegistered`, `KycChanged`, `CustomerBlocked`, `CustomerUnblocked`   | accounts (`CustomerBlocked`), notifications, audit |
| auth      | `LoginLockedOut`, `StaffUserBlocked`                                         | audit                                        |
| accounts  | `AccountOpened`, `AccountFrozen`, `AccountUnfrozen`, `AccountClosed`         | cards (`AccountClosed`), notifications, audit |
| ledger    | `OperationRecorded`                                                          | statements                                   |
| transfers | `TransferCompleted`, `TransferRejected`                                      | notifications, audit                         |
| cards     | `CardIssued`, `CardFrozen`, `CardClosed`, `CardPanViewed`, `CardPaymentCaptured` | notifications, audit                     |
| fx        | —                                                                            | —                                            |

Правила для подій:

- Подія — незмінний `record` у публічному пакеті модуля, назва в минулому часі.
- Подія несе ідентифікатори й факти, а не сутності: `AccountClosed(accountId, customerId,
  closedAt)`, без JPA-об'єкта `Account`.
- Кожна дія співробітника несе `actorId` і `reason` — з них audit будує запис.
- Слухач **ідемпотентний**: подію може бути доставлено двічі (ACC-4 «Повторна подія»).
- Між модулями — лише `@ApplicationModuleListener`: після коміту, в окремій транзакції,
  через таблицю публікацій Modulith (outbox, тиждень 8).

## Дані

| Модуль        | Схема           | Що зберігає                                                                  | Особливість                              |
| ------------- | --------------- | ---------------------------------------------------------------------------- | ---------------------------------------- |
| customers     | `customers`     | Профіль, KYC-статус, статус доступу                                          |                                          |
| auth          | `auth`          | Користувачі, хеші паролів, ролі, лічильники невдалих входів, refresh-токени  | Співробітники теж тут                    |
| accounts      | `accounts`      | Рахунки: IBAN, валюта, стан, власник, причина заморозки                      | **Без балансу** — баланс у ledger        |
| ledger        | `ledger`        | Рахунки ledger (клієнтські за `accountId` + технічні), операції, проводки, hold | Проводки лише додаються, не змінюються |
| transfers     | `transfers`     | Перекази зі станом і причиною відмови, ключі ідемпотентності                 | Ліміт рахується з власних переказів      |
| fx            | `fx`            | Курси (кеш і історія), видані котирування                                    |                                          |
| cards         | `cards`         | Картки: зашифрований PAN, маска, стан, `accountId`, зв'язок авторизація → hold | PAN зашифрований                       |
| notifications | `notifications` | Журнал відправлених листів                                                   |                                          |
| statements    | `statements`    | Рядки виписки — власна read-модель з `OperationRecorded`                     | Копія, яку можна перебудувати з ledger   |
| audit         | `audit`         | Журнал дій                                                                   | Лише додається, не змінюється            |

Технічні рахунки («зовнішні платежі», «комісії») — рахунки ledger, створені міграцією
Flyway у схемі `ledger`. У `accounts` їх немає: клієнт їх не бачить і не відкриває.

## Правила → тести

Кожне правило — майбутній тест на тижні 1. `M` — перевіряє Spring Modulith
(`ApplicationModules.of(...).verify()`), `A` — окреме правило ArchUnit.

| #   | Правило                                                                                         | Чим  |
| --- | ----------------------------------------------------------------------------------------------- | ---- |
| R1  | Між модулями немає циклів — ні через виклики, ні через події.                                   | M    |
| R2  | Модуль звертається до іншого лише через його публічний пакет; `internal` чужого модуля недоступний. | M |
| R3  | Кожен модуль залежить лише від дозволених (`allowedDependencies`), список — у таблиці нижче.    | M    |
| R4  | `shared` не залежить ні від якого модуля і не імпортує `org.springframework..` та `jakarta.persistence..`. Виняток — підпакет `shared.jpa` з JPA-мапінгом `Money` (ADR-002). | A |
| R5  | Від `audit`, `notifications`, `statements` не залежить жоден модуль.                            | A    |
| R6  | `@Entity` і `Repository` модуля лежать в `internal` — чужий модуль їх не бачить, тож JPA-зв'язків між модулями немає. | A |
| R7  | Класи подій — `record` у публічному пакеті модуля.                                              | A    |
| R8  | Слухач події іншого модуля позначений `@ApplicationModuleListener`, а не голим `@EventListener`. | A   |
| R9  | Записувати проводки й hold може лише `ledger`: таблиці `ledger.*` змінюють тільки класи `ledger.internal`. ArchUnit бачить типи, а не SQL, тож сирий `insert into ledger.…` з іншого модуля закриють ролі БД на схему (тиждень 2). | A |
| R10 | Модулі шару 4 викликають API інших модулів лише для читання: query-сервіси — публічні типи з назвою `*Queries` (`AccountQueries`), плюс аксесори подій. | A |

Дозволені залежності (R3):

| Модуль        | Може залежати від                                                      |
| ------------- | ---------------------------------------------------------------------- |
| shared        | —                                                                      |
| auth          | shared                                                                 |
| ledger        | auth :: security, shared                                               |
| fx            | shared                                                                 |
| customers     | auth, auth :: security, shared                                         |
| accounts      | customers, ledger, auth :: security, shared                            |
| transfers     | accounts, ledger, fx, auth :: security, shared                         |
| cards         | accounts, ledger, auth :: security, shared                             |
| notifications | customers, accounts, transfers, cards, shared                          |
| statements    | ledger, accounts, auth :: security, shared                             |
| audit         | customers, auth, accounts, transfers, cards, auth :: security, shared  |

> `auth :: security` — іменований інтерфейс модуля `auth` з поточним користувачем, а не
> весь `auth` ([ADR-003](adr/003-auth-security.md)). Основний API `auth` бачать лише
> `customers` (`createUser`, `disableUser`) і `audit` (події `auth`). У `package-info`
> рядок пишеться саме так, з пробілами навколо `::`; з'явиться в коді на тижні 2 разом з
> першим контролером.

## Свідомі компроміси

- **Перевірка стану й запис проводок — у різних модулях.** `transfers` питає `accounts`
  «рахунок `OPEN`?», потім пише в `ledger`. Між цими кроками оператор може заморозити
  рахунок, і переказ пройде. У справжньому банку стан блокування дублюють у ledger;
  тут приймаємо цю гонку й повернемося до неї на тижні 4–5, коли вчитимемо блокування.
  Цільова поведінка вже записана в TR-5 «Заморозка під час переказу».
- **Баланс у списку рахунків — виклик ledger.** Наївна реалізація дасть N+1 (виклик на
  кожен рахунок). API ledger одразу приймає список: `balances(accountIds)`.
- **Виписка відстає.** `statements` будується з подій після коміту, тож щойно зроблений
  переказ може з'явитися у виписці із затримкою. Баланс при цьому вже правильний —
  він рахується з ledger.
