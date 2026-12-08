--- Эксперимент 1 ---
Вопрос: Объясни в двух предложениях, что такое эмбеддинг.
Ожидали: нет
Инструмент: нет
Ответ: Эмбеддинг — это числовое представление объекта (слова, текста, изображения) в виде вектора, где близкие по смыслу объекты получают близкие координаты. Такие векторы позволяют алгоритмам сравнивать и искать похожие объекты, не работая напрямую с исходными данными.

--- Эксперимент 2 ---
Вопрос: Найди научные статьи в локальном датасете по теме: Calculation of prompt diphoton production cross sections at Tevatron and
  LHC energies
Ожидали: rag_query
Инструмент: rag_query
Ответ: ## Найденная статья

**S1 — article_id=0704.0001**
**Название:** «Calculation of prompt diphoton production cross sections at Tevatron and LHC energies»
**Авторы:** C. Balázs, E. L. Berger, P. M. Nadolsky, C.-P. Yuan
**Год:** 2008
**arXiv:** https://arxiv.org/abs/0704.0001

### Содержание (по аннотации)
Работа представляет полностью дифференциальное вычисление в рамках пертурбативной квантовой хромодинамики для рождения массивных пар фотонов на адронных коллайдерах [S1 || fully differential calculation in perturbative quantum chromodynamics ... massive photon pairs at hadron colliders].

В расчёт включены:
- все вклады следующего за лидирующим порядка (NLO) от кварк-антикварковых, глюон-(анти)кварковых и глюон-глюонных подпроцессов [S1 || All next-to-leading order perturbative contributions from quark-antiquark, gluon-(anti)quark, and gluon-gluon subprocesses];
- суммирование (resummation) всех порядков начального глюонного излучения, справедливое при точности NNLL [S1 || all-orders resummation of initial-state gluon radiation valid at next-to-next-to-leading logarithmic accuracy].

Также в аннотации указано:
- определена область фазового пространства, где расчёт наиболее надёжен [S1 || The region of phase space is specified in which the calculation is most reliable];
- продемонстрировано хорошее согласие с данными Fermilab Tevatron и сделаны предсказания для более детальных проверок с данными CDF и D0 [S1 || Good agreement is demonstrated with data from the Fermilab Tevatron, and predictions are made for more detailed tests with CDF and DO data];
- приведены предсказания для распределений диптон-пар, рождающихся при энергии Большого адронного коллайдера (LHC) [S1 || Predictions are shown for
Рецензия: {'ok': True, 'issues': [], 'needs_new_search': False}
Результат инструмента rag_query : [S1] article_id=0704.0001
title: Calculation of prompt diphoton production cross sections at Tevatron and
  LHC energies
authors: C. Bal\'azs, E. L. Berger, P. M. Nadolsky, C.-P. Yuan
year: 2008
score: 0.746
abstract: A fully differential calculation in perturbative quantum chromodynamics is presented for the production of massive photon pairs at hadron colliders. All next-to-leading order perturb

--- Эксперимент 3 ---
Вопрос: Сохрани заметку: агент выбирает инструмент, а Python выполняет функцию.
Ожидали: append_note
Инструмент: append_note
Ответ: Готово — заметка сохранена в том виде, как вы её сформулировали:

> агент выбирает инструмент, а Python выполняет функцию.

Источники для этого ответа не требовались: задача была только сохранить текст, никаких фактических утверждений о внешнем мире я не приводил, поэтому ссылаться не на что.
Рецензия: {'ok': True, 'issues': [], 'needs_new_search': False}
Результат инструмента append_note : Заметка сохранена: агент выбирает инструмент, а Python выполняет функцию.

--- Эксперимент 4 ---
Вопрос: Найди в интернете информацию о смене способ авторизации в сторонних сервисах через Telegram аккаунт в 2026 году. Что изменилось и в чем ее отличия от Telegram Widget Login
Ожидали: search_web
Инструмент: search_web, search_web
Ответ: В предоставленных результатах поиска нет конкретной информации о смене способа авторизации в сторонних сервисах через Telegram аккаунт в 2026 году, а также об отличиях этого способа от Telegram Widget Login. В одном из источников упоминается запрет на использование авторизации через зарубежные сервисы с 2023 года и штрафы за нарушение этого запрета с 2026 года, но детали о Telegram и изменениях в способах авторизации отсутствуют.
https://www.garant.ru/article/2136195/
https://t-j.ru/telegram-bez-sms/
Рецензия: {'ok': False, 'issues': ['рецензент вернул не JSON'], 'needs_new_search': False}
Результат инструмента search_web : {"query":"смена способа авторизации в сторонних сервисах через Telegram аккаунт 2026","sources":[{"title":"Штрафы за авторизацию через иностранные сервисы: кому...","url":"https://www.garant.ru/article/2136195/","published_date":null,"excerpts":["Войти через Google или Войти через Аpple ID – эти и другие подобные кнопки владельцам российских сайтов использовать нельзя еще с 2023 года. С 7 июля 202
Результат инструмента search_web : Веб-поиск уже выполнен в этом вопросе. Используй полученные источники.
Ответ по схеме:
  answer: В предоставленных результатах поиска нет конкретной информации о смене способа авторизации в сторонних сервисах через Telegram аккаунт в 2026 году, а также об отличиях этого способа от Telegram Widget Login. В одном из источников упоминается запрет на использование авторизации через зарубежные сервисы с 2023 года и штрафы за нарушение этого запрета с 2026 года, но детали о Telegram и изменениях в способах авторизации отсутствуют.
  insufficient_evidence: True
  ссылка: https://www.garant.ru/article/2136195/
  цитата: С 7 июля 2026 года нарушение запрета на авторизацию с помощью зарубежных сервисов влечет штрафы до 700 тыс. руб.
  ссылка: https://t-j.ru/telegram-bez-sms/
  цитата: Через аккаунт на втором устройстве. Можно получать код для входа через сообщение внутри самого мессенджера.

=== Сравнение ===
нет  /  нет
rag_query  /  rag_query
append_note  /  append_note
search_web  /  search_web, search_web

Файл заметок:
агент выбирает инструмент, а Python выполняет функцию.