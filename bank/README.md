<img src="logo.svg" width="56" height="56" alt="Kite Bank">

# Kite Bank — документація

Документація навчального необанку Kite Bank.

- [Роадмап](roadmap.md) — модулі, план на ~11 тижнів, як працюємо
- [Візія](vision.md) — хто клієнт, що він робить, чого свідомо не робимо
- [Глосарій](glossary.md) — єдина мова: терміни, «не плутати з», заборонені синоніми
- [Ролі й актори](roles.md) — CLIENT / OPERATOR / ADMIN, зовнішні системи, матриця прав
- [User stories: customers і auth](stories/customers-auth.md) — реєстрація, вхід, KYC, блокування клієнта
- [User stories: accounts](stories/accounts.md) — відкриття, заморозка, закриття рахунку, діаграма станів
- [User stories: transfers і ledger](stories/transfers-ledger.md) — перекази, проводки, ідемпотентність, ліміт, комісія
- [Карта модулів](modules.md) — хто кого викликає, події, схеми даних, правила для ArchUnit
- [ADR-001: модульний моноліт](adr/001-modular-monolith.md) — чому не мікросервіси, що втрачаємо, коли переглянути
- [ADR-002: як зберігаємо гроші](adr/002-money.md) — `Money` на `BigDecimal`, `HALF_EVEN`, `NUMERIC(19,2)`, сума рядком у JSON
- [ADR-003: поточний користувач](adr/003-auth-security.md) — іменований інтерфейс `auth::security`, а не `shared` і не весь `auth`
- [Тиждень 0: рев'ю й ретро](retro/week-0.md) — що виправлено, що відкрито, що змінити
