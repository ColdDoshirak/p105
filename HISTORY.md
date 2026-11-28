# История команды «Колобок через вселенные»

Канон, оглавление и сценарии проверок фазы A вошли в `main` одним коммитом. Это отправная точка для проверки последующих изменений. [Коммит `7a8cf37`](https://github.com/ColdDoshirak/p105/commit/7a8cf37) · [Issue группы 3](https://github.com/AIProgramIngeneering2026/Zadania/issues/428)

## Чек-лист событий

Подтверждения есть для восьми событий, из них четыре уже описаны со ссылками в issue группы. Чекбоксы отражают то, что подтверждено в issue. При парной интеграции оба участника указывают один хеш или PR и свою роль.

- [ ] **Атомарные коммиты.** Для каждой серии найден отдельный коммит в таблице ниже. Участники прикладывают ссылки в своих комментариях.
- [ ] **Естественный конфликт.** При слиянии `main` в ветку шестой серии возник конфликт в `index.md`. В итоговой таблице сохранили изменения из `main` и статус «на ревью» для шестой серии. [Merge-коммит `f073fd6`](https://github.com/ColdDoshirak/p105/commit/f073fd6)
- [x] **Внутренняя несогласованность.** Во второй серии угол карты с дорогой домой улетает в портал. В третьей он появляется из кармана Колобка. Правило S8 требует объяснить, как вернулся потерянный фрагмент. Разрыв появляется при слиянии третьей серии и пока сохраняется в `main`. [Merge-коммит `b7d4b7a`](https://github.com/ColdDoshirak/p105/commit/b7d4b7a) · [Находка в issue](https://github.com/AIProgramIngeneering2026/Zadania/issues/428#issuecomment-7236677880)
- [x] **`git bisect`.** @IlyaSv1 вручную проверил S8 на последовательных ревизиях. `good=7a8cf37`, `bad=f50b70f`, `culprit=b7d4b7a`. [Команды и результат в issue](https://github.com/AIProgramIngeneering2026/Zadania/issues/428#issuecomment-7236677880)
- [x] **Исправление.** Отдельную несогласованность с ключом устранили в двух сценах. В шестой уточнили, что трещина косметическая (S3), а в седьмой показали, как Тони Старк её запаял (S7). В отдельном PR восстановили записи канона и ссылки в оглавлении, потерянные при интеграции. [Правка серии 6, `ac2844a`](https://github.com/ColdDoshirak/p105/commit/ac2844a) · [Правка серии 7, `1316149`](https://github.com/ColdDoshirak/p105/commit/1316149) · [Отчёт об исправлении](https://github.com/AIProgramIngeneering2026/Zadania/issues/428#issuecomment-7236685427) · [PR #10](https://github.com/ColdDoshirak/p105/pull/10)
- [ ] **Rebase.** Коммит седьмой серии `cd42cc9` перенесли с базы `7a8cf37` на `f073fd6`, получив `9c34124`. Правка файла сцены совпадает по `git patch-id`, а смена хеша видна в локальном reflog. [Коммит после rebase](https://github.com/ColdDoshirak/p105/commit/9c34124) · [PR #5](https://github.com/ColdDoshirak/p105/pull/5)
- [x] **PR и ревью.** Пятую серию проверили на стыковку с четвёртой и на S2–S3. После исправлений участник одобрил PR, и его влили в `main`. [Замечания](https://github.com/ColdDoshirak/p105/pull/4#pullrequestreview-6096678328) · [Одобрение](https://github.com/ColdDoshirak/p105/pull/4#pullrequestreview-6096690939) · [Merge-коммит `a9d96ab`](https://github.com/ColdDoshirak/p105/commit/a9d96ab) · [Отчёт о ревью](https://github.com/AIProgramIngeneering2026/Zadania/issues/428#issuecomment-7236656559)
- [ ] **Cherry-pick и backport.** Ветка `release/v0.3` указывает на исходный коммит `7152014`. PR с переносом исправления пока не найден. [Ветка `release/v0.3`](https://github.com/ColdDoshirak/p105/tree/release/v0.3)
- [ ] **Тег `v0.4` и заметки к релизу.** Тег ещё не опубликован, в [`release-notes.md`](release-notes.md) остался шаблон.
- [ ] **TBD.** Седьмую серию перенесли на свежую базу и влили в `main` примерно через 32 минуты после первого коммита сцены. [PR #5](https://github.com/ColdDoshirak/p105/pull/5) · [Ревью](https://github.com/ColdDoshirak/p105/pull/5#pullrequestreview-6096693932) · [Merge-коммит `f50b70f`](https://github.com/ColdDoshirak/p105/commit/f50b70f)
- [ ] **GitFlow.** Ветка старого сезона есть. Для зачёта шага нужен PR с backport в `release/v0.3`.

## Коммиты участников

Логины указаны по оглавлению сезона.

| Серия | Участник | Коммит | Интеграция |
| --- | --- | --- | --- |
| 1 | @IlyaSv1 | [`cb4ec65`](https://github.com/ColdDoshirak/p105/commit/cb4ec65) | [PR #3](https://github.com/ColdDoshirak/p105/pull/3) |
| 2 | @asrom11 | [`678e133`](https://github.com/ColdDoshirak/p105/commit/678e133) | [PR #7](https://github.com/ColdDoshirak/p105/pull/7) |
| 3 | @VladaAlmazova | [`274ece1`](https://github.com/ColdDoshirak/p105/commit/274ece1) | [PR #1](https://github.com/ColdDoshirak/p105/pull/1) |
| 4 | @ColdDoshirak | [`6c68cc8`](https://github.com/ColdDoshirak/p105/commit/6c68cc8) | [PR #2](https://github.com/ColdDoshirak/p105/pull/2) |
| 5 | @dara-rara | [`35fe89b`](https://github.com/ColdDoshirak/p105/commit/35fe89b) | [PR #4](https://github.com/ColdDoshirak/p105/pull/4) |
| 6 | @MeBelkaMe | [`9a5c5e1`](https://github.com/ColdDoshirak/p105/commit/9a5c5e1) | [PR #9](https://github.com/ColdDoshirak/p105/pull/9) |
| 7 | @helensusanina-ui | [`9c34124`](https://github.com/ColdDoshirak/p105/commit/9c34124) | [PR #5](https://github.com/ColdDoshirak/p105/pull/5) |
| 8 | @Shmakesh | [`ceebb38`](https://github.com/ColdDoshirak/p105/commit/ceebb38) | [PR #6](https://github.com/ColdDoshirak/p105/pull/6) |
| 9 | @Tabashi-T | [`eb6eb90`](https://github.com/ColdDoshirak/p105/commit/eb6eb90) | [PR #8](https://github.com/ColdDoshirak/p105/pull/8) |
| 10 | @ziperk | [`85968d2`](https://github.com/ColdDoshirak/p105/commit/85968d2) | [Коммит в `main`](https://github.com/ColdDoshirak/p105/commit/85968d2) |

## Рефлексия

Самым трудным оказалось сохранить изменения в каноне и оглавлении, пока участники параллельно обновляли сцены. При слиянии шестой серии вручную объединили изменения в таблице, а отдельный PR вернул потерянные записи и ссылки. Для ключа сюжетное уточнение о косметической трещине объяснило, почему он продолжал работать, а в седьмой серии Старк устранил повреждение. `git bisect` показал, что разрыв с картой возник только после соединения второй и третьей серий, поэтому проверка каждой ветки по отдельности его пропускала.

## Схема истории

Стрелки идут от родителя к потомку. Пунктир означает, что между показанными коммитами пропущены промежуточные.

```mermaid
flowchart TD
    v03["7152014 · release/v0.3"] -.-> base["7a8cf37 · канон фазы A"]
    base -.-> s10["85968d2 · серия 10"]
    base --> s4["6c68cc8 · серия 4"]
    s10 --> u4["950048a · main в ветку серии 4"]
    s4 --> u4
    s10 -.-> m1["465da0c · PR #3, серия 1"]
    m1 --> m4["6a4d3ac · PR #2, серия 4"]
    u4 --> m4
    m4 --> m5["a9d96ab · PR #4, серия 5"]
    s5["d2e3a8d · правки по ревью серии 5"] -.-> m5
    m5 --> m2["de62b55 · PR #7, серия 2"]
    m2 --> m3["b7d4b7a · PR #1, серия 3"]
    m1 -.-> s6["ac2844a · правки по ревью серии 6"]
    m3 --> m6["f073fd6 · PR #9, разрешение конфликта"]
    s6 --> m6
    m6 -.-> s7["1316149 · ремонт ключа в серии 7"]
    m6 --> m7["f50b70f · PR #5, серия 7"]
    s7 --> m7
    m7 --> m8["5f70f86 · PR #6, серия 8"]
    m8 --> m9["664d7d1 · PR #8, серия 9"]
    m9 --> index["debf249 · правка оглавления"]
    index --> fix["f6524fd · восстановление канона и оглавления"]
    index --> m10["7de1996 · PR #10"]
    fix --> m10
```
