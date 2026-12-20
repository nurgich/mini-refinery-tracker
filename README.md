# Mini Refinery Tracker

**Open-source operations tracker for small oil refineries and tank farms.**
Crude processing, product output, tank inventory, receiving and supply requests — in one simple web dashboard.

> Status: **early stage**. The first version was built for a working mini-refinery in Kazakhstan (≈66,000 t/year) and is now being generalized so any small plant can use it.

[Русская версия ниже ↓](#mini-refinery-tracker-ru)

---

## Why

There are dozens of mini-refineries and hundreds of tank farms across Kazakhstan and Central Asia. Most of them still run daily operations in Excel and paper journals. Commercial refinery software (MES/ERP) is built for large plants: too expensive and too complex for a 50-person site.

Mini Refinery Tracker aims to be the free, simple, adaptable alternative.

## Planned features

| Module | What it does | Status |
|---|---|---|
| Processing (Переработка) | Daily crude intake into the unit, product yields, losses | prototype |
| Tank farm (Нефтебаза) | Vertical tanks (RVS): level, volume, mass, product, fill % | prototype |
| Intermediate tanks (РГС) | Horizontal tanks for products awaiting lab approval | prototype |
| Receiving (Приёмка) | Incoming crude by batch, supplier, field | planned |
| Supply requests (Заявки) | Kanban board for purchase requests | planned |
| Forecast & balances | Remaining stock and days-of-supply forecast | planned |
| Excel import | Import from typical plant report templates | planned |

## Design principles

- **Configurable plant.** Tanks, capacities, products and units are set in a config file, not hard-coded.
- **Works from existing reports.** Import from the Excel files plants already produce.
- **Bilingual.** Russian and English UI.
- **No vendor lock-in.** Runs in a browser; data stays with the plant.

## Configuration example

See [`config/plant.example.json`](config/plant.example.json). All values are sample data.

## Roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md).

## Contributing

Issues and pull requests are welcome, especially from people who work at refineries, tank farms or petroleum depots. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

---

<a id="mini-refinery-tracker-ru"></a>
# Mini Refinery Tracker (RU)

**Открытая система учёта для мини-НПЗ и нефтебаз.**
Переработка, выпуск продукции, остатки в резервуарах, приёмка сырья и заявки снабжения в одной простой веб-панели.

> Статус: **ранняя стадия**. Первая версия сделана для действующего мини-НПЗ в Казахстане (≈66 000 т/год), сейчас она обобщается, чтобы её мог использовать любой небольшой завод.

## Зачем

В Казахстане и Центральной Азии работают десятки мини-НПЗ и сотни нефтебаз. Большинство ведут учёт в Excel и бумажных журналах. Коммерческие MES/ERP-системы рассчитаны на крупные заводы: они слишком дорогие и сложные для площадки на 50 человек.

Mini Refinery Tracker задуман как бесплатная, простая и настраиваемая альтернатива.

## Модули

- **Переработка**: суточная загрузка установки, выход продукции, потери
- **Нефтебаза (РВС)**: уровень, объём, масса, продукт, % заполнения
- **РГС**: промежуточные ёмкости для продукции до одобрения лаборатории
- **Приёмка**: поступление нефти по партиям, поставщикам, месторождениям
- **Заявки снабжения**: канбан-доска заявок
- **Прогноз и остатки**: на сколько дней хватит сырья
- **Импорт из Excel**: загрузка из типовых заводских отчётов

## Участие

Будем рады issues и pull request'ам, особенно от тех, кто работает на НПЗ, нефтебазах и складах ГСМ.

## Лицензия

[MIT](LICENSE)
