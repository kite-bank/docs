<img src="logo.svg" width="56" height="56" alt="Kite Bank">

# Kite Bank — документація

Нова документація проєкту. Поштова документація (`docs/`, `index.html`) лишається
до заміни і більше не актуальна.

- [Роадмап](roadmap.md) — модулі, план на ~11 тижнів, як працюємо
- [Глосарій](glossary.md) — єдина мова: терміни, «не плутати з», заборонені синоніми
- [Ролі й актори](roles.md) — CLIENT / OPERATOR / ADMIN, зовнішні системи, матриця прав
- [User stories: customers і auth](stories/customers-auth.md) — реєстрація, вхід, KYC, блокування клієнта
- [User stories: accounts](stories/accounts.md) — відкриття, заморозка, закриття рахунку, діаграма станів
- [User stories: transfers і ledger](stories/transfers-ledger.md) — перекази, проводки, ідемпотентність, ліміт, комісія
- [Карта модулів](modules.md) — хто кого викликає, події, схеми даних, правила для ArchUnit
- [ADR-001: модульний моноліт](adr/001-modular-monolith.md) — чому не мікросервіси, що втрачаємо, коли переглянути
