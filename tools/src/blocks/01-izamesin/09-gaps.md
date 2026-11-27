# Чего нет и чем дополнить

Обучение сильно в discovery и стратегии, но слабо в измерении результата.

| Пробел | Что видно в источниках | Чем закрывать |
| --- | --- | --- |
| Продуктовая аналитика | В главе про возвращаемость нет когорт и метрик; в курсе нет блока про воронки и дерево метрик | Когортный анализ, North Star и дерево метрик, связка работ с событиями |
| Эксперименты | A/B-тесты не разбираются; Кохави упомянут только в статье про PMF | Дизайн A/B, мощность и MDE, guardrail-метрики; книга Kohavi, Tang, Xu «Trustworthy Online Controlled Experiments» |
| Количественная валидация работ | Заявлена в курсе, в открытом доступе не раскрыта | Outcome-Driven Innovation Ульвика |
| Приоритизация и деливери | RICE и ROI; работа с разработкой, роадмап, стейкхолдеры не описаны | OKR, процесс роадмапа, opportunity solution tree |
| Динамика маркетплейсов | Один кейс ABCDX на исполнителях; ликвидность и баланс сторон не разобраны | Метрики ликвидности (доля заявок с откликом, время до мэтча) вместе с графами работ обеих сторон |

### Как применить к маркетплейсу услуг

Это мои гипотезы для проверки, а не выводы. Удобно потренировать на «Легенде продукта „Твой мастер“».

1. Строить два графа работ: клиента и специалиста. Ценность для одной стороны может создавать налоговые работы для другой.
1. Прогнать ABCDX отдельно по клиентам и по специалистам на фактической марже — самый дешёвый и проверяемый шаг методологии.
1. Любую гипотезу из графа работ закрывать экспериментом с заранее заданными метриками успеха и guardrail-метриками по второй стороне.

### Источники

- Книга «Как делать продукт»: [оглавление](https://zamesin.ru/books/product-howto/), [RAT](https://zamesin.ru/books/product-howto/riskiest-assumption-test/), [Типы работ](https://zamesin.ru/books/product-howto/types-of-jobs/), [JTBD-интервью](https://zamesin.ru/books/product-howto/jtbd-interview/), [Поиск сегмента](https://zamesin.ru/books/product-howto/how-to-find-customer-segment/), [ABCDX](https://zamesin.ru/books/product-howto/abcdx-segmentation/), [Шон Эллис](https://zamesin.ru/books/product-howto/sean-ellis-segmentation/), [Возвращаемость](https://zamesin.ru/books/product-howto/increase-retention-rate/)
- Новая книга: [Главное про JTBD](https://zamesin.ru/producthowto/book/about-jobs-to-be-done/), [Введение в AJTBD](https://zamesin.ru/producthowto/book/introduction-to-advanced-jobs-to-be-done/), [Почему проблема это проблема](https://zamesin.ru/producthowto/book/what-is-a-problem/)
- Школа: [Словарь AJTBD](https://zamesinschool.ru/knowledge_base/slovar-ajtbd), [Что такое AJTBD](https://zamesinschool.ru/articles/chto-takoe-ajtbd), [Курс 2.0](https://zamesinschool.ru/products/producthowto), [Открытый модуль](https://zamesin.ru/tg-zamesin-2583/)
- vc.ru: [PMF становится недолговечным](https://vc.ru/marketing/3043731-pochemu-product-market-fit-stanovitsya-nedolgovetchnym), [Как клиент принимает решение](https://vc.ru/marketing/3183770-kak-klient-prinimaet-reshenie-o-pokupke)
- [Полная версия конспекта](https://claude.ai/artifact/F25z2ASQSwmAFpvqa6ZuCy)
