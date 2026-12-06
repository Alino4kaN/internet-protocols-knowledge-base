# 10. Источники и методика

## Основной источник

**Protocol Explorer — Learn how the internet works:**  
https://protocol-explorer-alpha.vercel.app/

Интерактивный справочник содержит 39 элементов, пошаговые сценарии работы, сведения об уровнях модели OSI и визуализацию движения сетевых пакетов. Его материалы использованы как основа для тематической систематизации.

## Технические стандарты и документация

Ссылки на документы RFC приведены для проверки основных характеристик протоколов.

### Сетевые протоколы
- RFC 9293 — TCP: https://www.rfc-editor.org/rfc/rfc9293
- RFC 768 — UDP: https://www.rfc-editor.org/rfc/rfc768
- RFC 791 — IPv4: https://www.rfc-editor.org/rfc/rfc791
- RFC 8200 — IPv6: https://www.rfc-editor.org/rfc/rfc8200
- RFC 4271 — BGP-4: https://www.rfc-editor.org/rfc/rfc4271
- RFC 2131 — DHCP: https://www.rfc-editor.org/rfc/rfc2131
- RFC 1034 — DNS concepts: https://www.rfc-editor.org/rfc/rfc1034
- RFC 1035 — DNS implementation: https://www.rfc-editor.org/rfc/rfc1035

### Веб и безопасность
- RFC 9110 — HTTP Semantics: https://www.rfc-editor.org/rfc/rfc9110
- RFC 9112 — HTTP/1.1: https://www.rfc-editor.org/rfc/rfc9112
- RFC 9114 — HTTP/3: https://www.rfc-editor.org/rfc/rfc9114
- RFC 9000 — QUIC: https://www.rfc-editor.org/rfc/rfc9000
- RFC 8446 — TLS 1.3: https://www.rfc-editor.org/rfc/rfc8446
- RFC 6455 — WebSocket: https://www.rfc-editor.org/rfc/rfc6455
- RFC 8484 — DNS over HTTPS: https://www.rfc-editor.org/rfc/rfc8484
- RFC 4033 — DNSSEC: https://www.rfc-editor.org/rfc/rfc4033

### Почта и другие технологии
- RFC 5321 — SMTP: https://www.rfc-editor.org/rfc/rfc5321
- RFC 9051 — IMAP: https://www.rfc-editor.org/rfc/rfc9051
- RFC 1939 — POP3: https://www.rfc-editor.org/rfc/rfc1939
- RFC 959 — FTP: https://www.rfc-editor.org/rfc/rfc959
- RFC 4251 — SSH: https://www.rfc-editor.org/rfc/rfc4251
- RFC 3261 — SIP: https://www.rfc-editor.org/rfc/rfc3261
- RFC 7826 — RTSP 2.0: https://www.rfc-editor.org/rfc/rfc7826
- RFC 8489 — STUN: https://www.rfc-editor.org/rfc/rfc8489
- RFC 7296 — IKEv2: https://www.rfc-editor.org/rfc/rfc7296
- RFC 2516 — PPPoE: https://www.rfc-editor.org/rfc/rfc2516
- Modbus Organization — specifications: https://modbus.org/specs.php

## Методика систематизации

1. Изучен перечень протоколов и интерактивные сценарии исходного справочника.
2. Выделены ключевые функции: подключение, адресация, транспорт, прикладной обмен и защита.
3. Элементы распределены по пяти тематическим разделам.
4. Для каждого элемента подготовлено краткое описание назначения, принципа работы, типичных портов и связей.
5. Составлены сценарии совместной работы протоколов, сравнительные таблицы и глоссарий.
6. Для проверки технических характеристик добавлены ссылки на RFC и документацию профильных организаций.

## Примечание о классификации

В исходном справочнике используются три группы: Core, Application и Security. В проекте применена собственная тематическая классификация из пяти разделов: сеть и передача данных; веб и коммуникации; электронная почта и файлы; безопасность; промышленные сети.

Такой подход помогает объединить элементы по практической роли и показать взаимосвязи. Некоторые элементы, например HTTPS, объединяют несколько протоколов, а Captive Portal и Reverse Proxy являются механизмами организации доступа, а не самостоятельными протоколами.

**Дата обращения к основному источнику:** 6 декабря 2026 г.
