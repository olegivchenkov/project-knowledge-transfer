# SETERE Source Identification Standard 1.0

- Код: SETERE-SRC-1.0
- Версия: 1.0
- Дата утверждения: 20.12.2026 (Олег Ивченков)
- Статус: утверждён, обязателен для SETERE Knowledge Hub и SETERE Knowledge Base.

## 1. Назначение
Единая стабильная идентификация источников корпоративных знаний для реестра, коннекторов, хранения, журналов импорта и индексации. Идентификатор не является логином, URL, секретом или разрешением на доступ.

## 2. Формат
```text
SRC-TTTTTT-VVVVVV-AAAAAA
SRC-EMAILS-YANDEX-SALESBOX
```

| Блок | Смысл | Длина |
|---|---|---:|
| SRC | Постоянный префикс | 3 |
| TTTTTT | Тип источника | 6 |
| VVVVVV | Вендор или продукт | 6 |
| AAAAAA… | Алиас аккаунта или экземпляра системы | 6–10 |

Только ASCII A–Z, разделитель дефис, общая длина 24–28 символов.
Регулярное выражение: `^SRC-[A-Z]{6}-[A-Z]{6}-[A-Z]{6,10}$`.
Валидатор должен проверять полное совпадение строки (без пробелов, строковых переносов и иных символов), принадлежность типового и продуктового блоков справочникам и уникальность в реестре.

## 3. Жизненный цикл
- Идентификаторы присваиваются централизованно в реестре; алиас аккаунта не обязан совпадать с логином.
- Переезд, изменение URL, версии или учетных данных не меняют идентификатор существующего источника.
- Отдельному аккаунту или логически отдельному экземпляру присваивается собственный ID; тип различает виды данных одной системы.
- При конфликте алиасов назначается уникальный алиас в пределах допустимой длины. Не переиспользовать ID ранее выведенного из эксплуатации источника.
- Новые коды справочников добавлять с проверкой формата и уникальности. Исторические SRC-001 и аналогичные номера при необходимости хранить как прежние алиасы, не как новые ID.
- Использовать ID в путях хранения, метаданных, индексах и журналах. ID не заменяет права доступа. Не включать пароли, токены и секреты в идентификатор.
- Результаты ИИ-помощников с типом AIASSI являются производной информацией, а не подтвержденными первичными фактами; хранить связь с первоисточниками.

## 4. Справочник типов
| Код | Назначение |
|---|---|
| `EMAILS` | Email — электронная почта |
| `MSGSYS` | Messaging System — чаты |
| `TASKMG` | Task Management — задачи |
| `SUPPRT` | Support — техподдержка |
| `GITREP` | Git Repository — исходный код |
| `FILEST` | File Storage — файлы |
| `OBJSTO` | Object Storage — объектное хранение |
| `KNOWLG` | Knowledge — знания |
| `CALEND` | Calendar — календарь |
| `VIDEOC` | Video Conference — видеоконференции |
| `WEBSIT` | Website — сайты |
| `PORTAL` | Portal — порталы |
| `CRMSYS` | CRM System — клиенты |
| `ERPSYS` | ERP System — ресурсы |
| `ACCOUN` | Accounting — бухгалтерия |
| `HRDOCS` | HR Documents — кадровые документы |
| `EDOCMG` | Electronic Document Management — ЭДО |
| `DBASES` | Databases — БД |
| `SERVER` | Server — инфраструктура |
| `MCPAPI` | MCP / API — интерфейсы |
| `LOCFIL` | Local Files — локальные файлы |
| `AIASSI` | AI Assistant — результаты ИИ |

## 5. Справочник продуктов
| Код | Продукт |
|---|---|
| `YANDEX` | Яндекс |
| `MATTER` | Mattermost |
| `TELEMO` | Яндекс Телемост |
| `BITRIX` | Битрикс24 |
| `REDMIN` | Redmine |
| `OKDESK` | OKDesk |
| `GITHUB` | GitHub |
| `GITLAB` | GitLab |
| `GITFLI` | GitFlic |
| `GITVER` | GitVerse |
| `SELECT` | Selectel |
| `SETERE` | SETERE |
| `TILDAW` | Tilda |
| `MOYSKL` | МойСклад |
| `ONEFRS` | 1С:Фреш |
| `SBISRU` | СБИС |
| `DIADOC` | Диадок |
| `OPENAI` | OpenAI |
| `OLLAMA` | Ollama |
| `OPENWB` | Open WebUI |
| `SYNOLO` | Synology |

## 6. Начальный реестр (предлагаемые алиасы аккаунтов)
Алиасы ниже не подтверждают фактические логины, доступ к системам, их инвентаризацию или готовность коннекторов. Уточнить при обследовании; после регистрации идентификаторы стабильны. Организация setere-mobile и личные проекты не включаются в корпоративную индексацию по умолчанию.
| ID | Источник |
|---|---|
| `SRC-EMAILS-YANDEX-SALESBOX` | Почта sales |
| `SRC-EMAILS-YANDEX-PARTNERS` | Почта partners |
| `SRC-EMAILS-YANDEX-SUPPORT` | Почта support |
| `SRC-EMAILS-YANDEX-INFOBOX` | Почта info |
| `SRC-EMAILS-YANDEX-SOFTBOX` | Почта soft |
| `SRC-MSGSYS-MATTER-CORPMAIN` | Mattermost |
| `SRC-MSGSYS-TELEMO-CORPMAIN` | Чаты Телемост |
| `SRC-MSGSYS-BITRIX-CORPMAIN` | Чаты Битрикс24 |
| `SRC-TASKMG-REDMIN-RNDMAIN` | Redmine разработки |
| `SRC-SUPPRT-OKDESK-CORPMAIN` | OKDesk |
| `SRC-TASKMG-BITRIX-CORPMAIN` | Задачи Битрикс24 |
| `SRC-CALEND-BITRIX-CORPMAIN` | Календарь Битрикс24 |
| `SRC-GITREP-GITHUB-OLEGIVCH` | GitHub — olegivchenkov |
| `SRC-GITREP-GITLAB-RNDMAIN` | Корпоративный GitLab |
| `SRC-GITREP-GITFLI-LITVINOV` | GitFlic — Литвинов |
| `SRC-GITREP-GITVER-KUCHAROV` | GitVerse — Кучаров |
| `SRC-FILEST-YANDEX-CORPMAIN` | Яндекс Диск |
| `SRC-KNOWLG-SETERE-KBMAIN` | SETERE Knowledge Base |
| `SRC-KNOWLG-SETERE-TREEFIND` | SETERE TreeFinder |
| `SRC-PORTAL-SETERE-PLATFORM` | SETERE Platform |
| `SRC-OBJSTO-SELECT-CORPMAIN` | Selectel S3 |
| `SRC-WEBSIT-TILDAW-GROUPWEB` | seteregroup.ru |
| `SRC-WEBSIT-TILDAW-STOREWEB` | seterestore.ru |
| `SRC-ERPSYS-MOYSKL-CORPMAIN` | МойСклад |
| `SRC-ACCOUN-ONEFRS-CORPMAIN` | 1С:Фреш |
| `SRC-EDOCMG-SBISRU-CORPMAIN` | СБИС |
| `SRC-EDOCMG-DIADOC-CORPMAIN` | Диадок |
| `SRC-HRDOCS-BITRIX-CORPMAIN` | КЭДО Битрикс24 |

### Производные источники — ИИ-помощники
| ID | Помощник |
|---|---|
| `SRC-AIASSI-OPENAI-GEORGIY` | Георгий |
| `SRC-AIASSI-OPENWB-ANGELINA` | Ангелина |
| `SRC-AIASSI-OPENWB-ARKHIP` | Архип |
| `SRC-AIASSI-OPENWB-NESTOR` | Нестор |
| `SRC-AIASSI-OPENWB-SAVVAA` | Савва |

## 7. Обязательное применение
Пример каталога оригиналов: `~/SETERE/Knowledge/01-raw/SRC-MSGSYS-MATTER-CORPMAIN/`.
Knowledge Hub обязан валидировать ID до регистрации источника и использовать его в операциях импорта. Knowledge Base должна сохранять ID в метаданных фрагментов, документах и ссылках на источник. Содержимое источников и секреты не помещаются в GitHub.

## 8. Контроль
На дату утверждения проверены 22 кодов типов, 21 код продуктов и 33 ID (28 корпоративных источников и 5 производных источников): формат, принадлежность справочникам и отсутствие дубликатов.

