# Динамическое низкоуровневое проектирование: диаграммы последовательности

## 1. Цель и границы

Диаграммы показывают маршрут запроса сквозь слои контейнера Backend API и проверяют, что элементов из [диаграммы классов](./13_Class_Diagram_LLD.md) достаточно для выполнения сценария, а границы слоёв не нарушены.

Рассматривается тот же поток, что и на диаграмме классов. Он состоит из двух запросов, поэтому диаграмм две:

| № | Сценарий | Входящий порт | Требования |
|---|---|---|---|
| 1 | Расчёт Skill Gap | `CalculateSkillGapUseCase` | FR-16...FR-19 |
| 2 | Построение карьерного трека | `BuildCareerTrackUseCase` | FR-22...FR-26, US-5 |

Сценарий 2 использует результат сценария 1.

**Общие условия:** пользователь уже аутентифицирован, `userId` извлекается из JWT. Карьерная цель выбрана и прошла анализ вакансий. Внешний API вакансий в этих сценариях не вызывается (ADR-002): используются сохранённые данные.

---

## 2. Сценарий 1. Расчёт Skill Gap

```mermaid
sequenceDiagram
    autonumber
    actor S as Студент
    participant Web as Web-приложение
    box transparent adapter.in.web
        participant C as SkillGapController
    end
    box transparent application.service
        participant Svc as CalculateSkillGapService
    end
    box transparent domain
        participant Calc as SkillGapCalculator
    end
    box transparent adapter.out
        participant Req as ReferenceServiceAdapter
        participant Prof as ProfileServiceAdapter
        participant Gaps as JpaSkillGapRepository
    end
    participant PS as ProfileService
    participant Ref as ReferenceService
    participant DB as База данных

    S->>Web: Запустить анализ разрыва
    Web->>C: POST /goals/{goalId}/skill-gap
    activate C
    C->>Svc: execute(goalId, userId)
    Note over C,Svc: вызов через порт CalculateSkillGapUseCase
    activate Svc

    Svc->>Req: findByGoal(goalId)
    Note over Svc,Req: порт SkillRequirementProvider
    Req->>Ref: требования профессии для цели
    Ref->>DB: SELECT
    DB-->>Ref: строки требований
    Ref-->>Req: требования профессии
    Req-->>Svc: List#lt;SkillRequirement#gt;

    alt требований нет
        Svc-->>C: RequirementsNotFound
        C-->>Web: 422 Недостаточно данных
        Web-->>S: Сообщение об ошибке
    else требования найдены
        Svc->>Prof: findSkillsByUser(userId)
        Note over Svc,Prof: порт UserProfileRepository
        Prof->>PS: навыки пользователя
        PS->>DB: SELECT
        DB-->>PS: строки навыков
        PS-->>Prof: навыки пользователя
        Prof-->>Svc: List#lt;UserSkill#gt;

        Svc->>Calc: calculate(requirements, userSkills)
        activate Calc
        loop для каждого SkillRequirement
            Calc->>Calc: gap = max(0, requiredLevel - level)
            Calc->>Calc: определение kind и priority, создание SkillGap
        end
        Calc-->>Svc: List#lt;SkillGap#gt;
        deactivate Calc

        Svc->>Gaps: saveAll(userId, goalId, gaps)
        Note over Svc,Gaps: порт SkillGapRepository
        Gaps->>DB: замена прежнего расчёта
        DB-->>Gaps: OK
        Gaps-->>Svc: готово

        Svc-->>C: List#lt;SkillGap#gt;
        C-->>Web: 200 OK, таблица Skill Gap
        Web-->>S: Показ таблицы
    end
    deactivate Svc
    deactivate C
```

Если у пользователя нет навыка из требований, его текущий уровень считается равным 0. Освоенные навыки (`gap = 0`) тоже сохраняются: так пустой результат чтения однозначно означает, что расчёт ещё не выполнялся.

---

## 3. Сценарий 2. Построение карьерного трека

```mermaid
sequenceDiagram
    autonumber
    actor S as Студент
    participant Web as Web-приложение
    box transparent adapter.in.web
        participant C as TrackController
    end
    box transparent application.service
        participant Svc as BuildCareerTrackService
    end
    box transparent domain
        participant B as CareerTrackBuilder
        participant T as CareerTrack
        participant Step as TrackStep
    end
    box transparent adapter.out
        participant Goals as GoalServiceAdapter
        participant Deps as ReferenceServiceAdapter
        participant Tracks as JpaTrackRepository
    end
    participant GS as GoalService
    participant Ref as ReferenceService
    participant DB as База данных

    S->>Web: Построить карьерный трек
    Web->>C: POST /goals/{goalId}/track
    activate C
    C->>Svc: execute(goalId, userId)
    Note over C,Svc: вызов через порт BuildCareerTrackUseCase
    activate Svc

    Svc->>Goals: findGoal(goalId, userId)
    Note over Svc,Goals: порт GoalAnalysisProvider
    Goals->>GS: цель пользователя
    GS->>DB: SELECT
    DB-->>GS: строка цели или пусто
    GS-->>Goals: цель или пусто
    Goals-->>Svc: CareerGoal или пусто

    alt цель не найдена
        Svc-->>C: GoalNotFound
        C-->>Web: 404 Not Found
        Web-->>S: Сообщение об ошибке
    else цель найдена
        Svc->>Goals: findGaps(goalId, userId)
        Goals->>GS: результат расчёта
        GS->>DB: SELECT
        DB-->>GS: строки разрывов
        GS-->>Goals: разрывы
        Goals-->>Svc: List#lt;SkillGap#gt;

        alt Skill Gap ещё не рассчитан
            Svc-->>C: SkillGapNotCalculated
            C-->>Web: 409 Conflict
            Web-->>S: Предложение запустить анализ
        else расчёт есть
            Svc->>Deps: findBySkills(skillIds)
            Note over Svc,Deps: порт SkillDependencyProvider
            Deps->>Ref: зависимости Skill - Skill
            Ref->>DB: SELECT
            DB-->>Ref: строки зависимостей
            Ref-->>Deps: зависимости
            Deps-->>Svc: List#lt;SkillDependency#gt;

            Svc->>B: build(goal, gaps, dependencies)
            activate B
            B->>B: отбор IMPROVE и MISSING
            B->>B: топологическая сортировка, при равенстве по priority
            alt в зависимостях есть цикл
                B-->>Svc: CyclicDependency
                Svc-->>C: CyclicDependency
                C-->>Web: 422 Ошибка справочника
                Web-->>S: Сообщение об ошибке
            else порядок определён
                B->>T: new CareerTrack(goal.id)
                loop для каждого отобранного разрыва по порядку
                    B->>Step: new TrackStep(SKILL_LEARNING, skillId, requiredLevel, order)
                    Step-->>B: step
                    B->>T: addStep(step)
                end
                opt есть хотя бы один шаг обучения
                    B->>Step: new TrackStep(PRACTICE_PROJECT, order)
                    Step-->>B: step
                    B->>T: addStep(step)
                    B->>Step: new TrackStep(INTERVIEW_PREP, order)
                    Step-->>B: step
                    B->>T: addStep(step)
                end
                B-->>Svc: CareerTrack

                Svc->>Tracks: save(track)
                Note over Svc,Tracks: порт TrackRepository
                Tracks->>DB: INSERT трека и шагов
                DB-->>Tracks: OK
                Tracks-->>Svc: готово

                Svc-->>C: CareerTrack
                C-->>Web: 201 Created, трек
                Web-->>S: Визуализация трека
            end
            deactivate B
        end
    end
    deactivate Svc
    deactivate C
```

Новые шаги получают статус `PLANNED`. У шагов `PRACTICE_PROJECT` и `INTERVIEW_PREP` нет навыка и целевого уровня. Зависимости от уже освоенных навыков порядок не ограничивают. Если все разрывы равны 0, строится трек без шагов (состояние `Empty`).

---

## 4. Проверка границ слоёв

Порты показаны пометками над вызовами: в коде сервис знает только интерфейс, а на диаграмме линией жизни изображён объект, который его реализует.

| Правило | Результат |
|---|---|
| Контроллер обращается только к входящему порту | Выполняется |
| Сервис приложения обращается наружу только через исходящие порты | Выполняется |
| Домен не обращается к репозиториям, БД и внешним сервисам | Выполняется: все данные передаются ему аргументами |
| Данные другого модуля доступны только через его сервис (NFR-M2) | Выполняется: `ProfileService`, `ReferenceService`, `GoalService` |
