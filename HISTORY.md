# История команды

Событие засчитывается, только если в issue есть ссылка на хеш/PR/review и короткое объяснение.
Парная интеграция засчитывается обоим, если оба указали один хеш/PR и свою роль.

- [x] атомарные коммиты (по одному от каждого участника): `c98c2d2`, `2101798`, `ef9040f`, `681d5a5`, `b8d6bb0`, `b29eaaa`, `39c0fe5`, `549b31d`, `ec9a293`
- [x] естественный конфликт разрешён: `a79fffd` (канон и оглавление, серия 7), `48393ff` (серия 8), `ccafb94` (серия 9)
- [x] найдена внутренняя несогласованность: S6 сломался после `549b31d`
- [x] git bisect: good=`5f8667a`, bad=`a0fda5a`, culprit=`549b31d`
- [x] решение: fix — https://github.com/wedyza/p105/pull/11
- [ ] rebase: <old> → <new>
- [x] PR + review: https://github.com/wedyza/p105/pull/2 (changes requested → approved)
- [x] cherry-pick / backport: https://github.com/wedyza/p105/pull/12 (`781c55a` → `8db635f`)
- [x] тег v0.4 и release notes: тег `v0.4` → `689b65e`, release notes — https://github.com/wedyza/p105/pull/13
- [x] TBD-шаг: короткая ветка, сразу в main — `343d2dd` (`fix/s6-shares`, merge `9666b7a`)
- [x] GitFlow-шаг: release-ветка + backport — https://github.com/wedyza/p105/pull/12

## Рефлексия

Самым трудным оказался merge train: девять веток стартовали от одного канона и правили одни и те же
`canon.md` и `index.md`, поэтому серии 2, 7, 8 и 9 пришлось подтягивать к `main` и разрешать конфликты
вручную. Подтяжка была в серии 6: первая версия оставила пробоину без ремонта (S3), и автор ещё до мержа
дописал фразу, что её «по быстрому заштопали» (`d6a9afb`). Настоящее исправление — серия 8: bisect указал
на `549b31d`, где неравный дележ не привёл к бунту (S6), и fix-коммит `343d2dd` переписал развязку так,
чтобы бунт начался, а доли в итоге уравнялись. Обновлённое описание сезона 1 перенесли в `release/v0.3`
через `cherry-pick -x`, не трогая новый сезон.

## Схема истории

Упрощённая схема `git log --graph --oneline --all` (squash-мержи #4 и #7 показаны коммитами в `main`):

```mermaid
gitGraph
  commit id: "64c39dc init"
  commit id: "7152014 сезон 1" tag: "v0.3"
  branch release/v0.3
  checkout main
  commit id: "f93024b каркас"
  commit id: "7d12e1a CC0"
  branch canon/v1
  commit id: "781c55a v0.3.md"
  checkout main
  commit id: "5f8667a канон v1 (#1)"
  branch scene/onetells
  commit id: "c98c2d2 серия 1"
  checkout main
  branch scene/wedyza
  commit id: "2101798 серия 2"
  checkout main
  branch scene/tmakotoii
  commit id: "ef9040f серия 3"
  checkout main
  branch scene/kirazilts-code
  commit id: "681d5a5 серия 4"
  checkout main
  branch scene/iomoio-hub
  commit id: "39c0fe5 серия 7"
  commit id: "9f5f290 Сидор"
  checkout main
  branch scene/polya-krupina
  commit id: "549b31d серия 8" type: REVERSE
  checkout main
  branch scene/amekhrza
  commit id: "ec9a293 серия 9"
  checkout main
  merge scene/onetells id: "72ab557 (#6)"
  checkout scene/wedyza
  merge main id: "296a8c1"
  checkout main
  merge scene/wedyza id: "733c473 (#5)"
  merge scene/tmakotoii id: "23ebefc (#8)"
  merge scene/kirazilts-code id: "7133140 (#9)"
  commit id: "5663b73 серия 5 (#4)"
  commit id: "f39eba8 серия 6 (#7)"
  checkout scene/iomoio-hub
  merge main id: "a79fffd конфликт"
  checkout main
  merge scene/iomoio-hub id: "c04e7af (#3)"
  checkout scene/polya-krupina
  merge main id: "48393ff"
  checkout main
  merge scene/polya-krupina id: "e20e6bf (#2)"
  checkout scene/amekhrza
  merge main id: "ccafb94 конфликт"
  checkout main
  merge scene/amekhrza id: "a0fda5a (#10)"
  branch fix/s6-shares
  commit id: "343d2dd fix S6" type: HIGHLIGHT
  checkout main
  merge fix/s6-shares id: "9666b7a (#11)"
  branch docs/release-notes-v0.4
  commit id: "2b2b49a release notes"
  checkout main
  merge docs/release-notes-v0.4 id: "689b65e (#13)" tag: "v0.4"
  checkout release/v0.3
  branch backport/v03-domain
  cherry-pick id: "781c55a v0.3.md"
  checkout release/v0.3
  merge backport/v03-domain id: "3198a16 (#12)"
```
