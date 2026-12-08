--- Эксперимент 1 ---
Вопрос: Объясни в двух предложениях, что такое эмбеддинг.
Ожидали: нет
Инструмент: нет
Ответ: Эмбеддинг — это числовое представление объекта (например, слова или изображения) в виде вектора, где близкие по смыслу объекты имеют близкие координаты. Такие векторы позволяют моделям машинного обучения сравнивать объекты и находить сходство.

--- Эксперимент 2 ---
Вопрос: Найди научные статьи в локальном датасете по теме: Calculation of prompt diphoton production cross sections at Tevatron and
  LHC energies
Ожидали: rag_query
Инструмент: rag_query
Ответ: 
Рецензия: {'ok': False, 'issues': ['рецензент вернул не JSON'], 'needs_new_search': False}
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
Ответ: Готово — заметка сохранена: «агент выбирает инструмент, а Python выполняет функцию.»

Источников не привлекал: задача была только сохранить заметку, дополнительных фактов не требовалось.
Рецензия: {'ok': True, 'issues': [], 'needs_new_search': False}
Результат инструмента append_note : Заметка сохранена: агент выбирает инструмент, а Python выполняет функцию.

--- Эксперимент 4 ---
Вопрос: Найди в интернете информацию о смене способ авторизации в сторонних сервисах через Telegram аккаунт в 2026 году. Что изменилось и в чем ее отличия от Telegram Widget Login
Ожидали: search_web
Ошибка: Цитата отсутствует в полученных фрагментах страницы.

=== Сравнение ===
нет  /  нет
rag_query  /  rag_query
append_note  /  append_note
search_web  /  ошибка

Файл заметок:
агент выбирает инструмент, а Python выполняет функцию.