# C4. Уровень 3 -- компоненты.

[C4 Level 3](./C4_L3_Components.png)

Для детализации выбран C2 контейнер Backend API. 
Внутри монолита выделены модули с чёткими границами, взаимодействующие через внутренние интерфейсы.

## Модули

### `user_profile` -- Пользователи и профиль
| Компонент | Ответственность | Классы домена | FR / NFR |
|---|---|---|---|
| ProfileController | REST-эндпоинты профиля: создание, чтение, редактирование, удаление навыков | -- | FR-1, FR-2, FR-5, FR-6 |
| ProfileService | Бизнес-логика профиля: регистрация, редактирование, добавление/удаление UserSkill, история изменений | User, Student, Administrator, UserSkill, Email | FR-1...FR-7 |
| AuthAdapter | Делегирование входа и проверки сессии внешнему сервису аутентификации; выдача/проверка JWT | -- | NFR-S1, NFR-S2 |
| ProfileRepository | Доступ к таблицам пользователей и навыков пользователя | User, UserSkill | NFR-S3 |

Внутренние связи: ProfileController -> ProfileService -> ProfileRepository; ProfileService -> AuthAdapter (при входе).

### `reference` -- Справочник профессий и навыков
| Компонент | Ответственность | Классы домена | FR / NFR |
|---|---|---|---|
| ReferenceController | REST-эндпоинты справочников (чтение для всех, запись только администратор) | -- | FR-29...FR-31, NFR-S5 |
| ReferenceService | CRUD профессий, навыков, категорий; проверка дублей; управление зависимостями Skill -> Skill | Profession, Skill, SkillCategory, SkillRequirement | FR-29...FR-31, БП-2, БП-7 |
| ReferenceRepository | Доступ к справочным таблицам | Profession, Skill, SkillCategory, SkillRequirement | NFR-S3 |

Внутренние связи: ReferenceController -> ReferenceService -> ReferenceRepository.

Справочник -- центральная зависимость. Другие модули обращаются к нему только через ReferenceService (внутренний интерфейс), не напрямую к его репозиторию (NFR-M2).

### `skill_gap` -- Анализ разрыва и цель
| Компонент | Ответственность | Классы домена | FR / NFR |
|---|---|---|---|
| GoalController | REST-эндпоинты карьерной цели: выбрать, изменить, запустить анализ | -- | FR-3 |
| SkillGapController | REST-эндпоинты Skill Gap: получить таблицу, обновить | -- | FR-16, FR-20, FR-21 |
| GoalService | Жизненный цикл CareerGoal: выбор цели, валидация (порог >= 5 вакансий), переходы Selected -> Analyzing -> Valid/Invalid -> InProgress -> Achieved | CareerGoal, GoalStatus | FR-3, NFR-C1, State Machine "Career Goal" |
| SkillGapCalculator | Расчет разрыва по формуле gap = max(0, required - current), классификация GapKind (MASTERED / IMPROVE / MISSING), расчет приоритета | SkillGap, SkillRequirement, UserSkill, GapKind, Priority | FR-16...FR-19, БП-4, БП-5, FR-17 |
| GoalRepository | Доступ к таблицам цели и разрывов | CareerGoal, SkillGap | NFR-S3 |

Внутренние связи: GoalController -> GoalService -> SkillGapCalculator -> GoalRepository; SkillGapCalculator читает требования через ReferenceService и навыки пользователя через ProfileService (внутренние интерфейсы).

SkillGapCalculator не обращается к внешнему API вакансий -- работает по сохраненным данным (NFR-P2, NFR-R2).

### `career_track` -- Карьерный трек и прогресс
| Компонент | Ответственность | Классы домена | FR / NFR |
|---|---|---|---|
| TrackController | REST-эндпоинты трека: построить, получить, отметить шаг выполненным | -- | FR-22, FR-27, FR-28 |
| TrackBuilder | Построение последовательности шагов: учет SkillGap, зависимостей Skill -> Skill, порядка TrackStep.order, добавление шагов PRACTICE_PROJECT и INTERVIEW_PREP | CareerTrack, TrackStep, StepType | FR-22...FR-26, БП-6, БП-7, БП-8 |
| TrackService | Жизненный цикл трека и шагов: Draft -> Building -> Active/Empty -> InProgress -> Completed -> Archived; Planned <-> InProgress -> Completed | CareerTrack, TrackStep, TrackStatus, StepStatus | State Machine "Career Track", "Track Step" |
| ProgressCalculator | Пересчет прогресса при изменении статуса шага (percent, completedSteps, totalSteps) | Progress | FR-28, NFR-P5 |
| TrackRepository | Доступ к таблицам трека, шагов, прогресса | CareerTrack, TrackStep, Progress | NFR-S3 |

Внутренние связи: TrackController -> TrackService -> TrackBuilder -> TrackRepository; TrackService -> ProgressCalculator; TrackBuilder читает SkillGap через SkillGapCalculator и зависимости навыков через ReferenceService.

### `visualisation` -- Визуализация
| Компонент | Ответственность | FR / NFR |
|---|---|---|
| VisualizationController | REST-эндпоинт, отдающий данные для визуализации трека и таблицы Skill Gap (JSON для Web-приложения) | FR-27, FR-20 |
| VisualizationAssembler | Сборка DTO: последовательность шагов, приоритеты, прогресс, статусы в форме, удобной для отрисовки | FR-27, NFR-U3 |

Внутренние связи: VisualizationController -> VisualizationAssembler; ассемблер читает данные через TrackService и SkillGapCalculator (не напрямую к БД).

Сама отрисовка происходит в Web-приложении

### Сквозные компоненты (инфраструктура)
| Компонент | Ответственность | NFR |
|---|---|---|
| AnalysisJobPublisher | Создание записи AnalysisJob со статусом PENDING в БД при запуске анализа вакансий; чтение статуса задачи | ADR-002, NFR-R2, NFR-R5 |
| ApiGateway / Router | Маршрутизация REST-запросов к контроллерам модулей, аутентификация по JWT | NFR-S2, NFR-M4 |
| OpenApiSpec | Генерация/поддержка OpenAPI-документации | NFR-M4 |

## Связи между компонентами
| От -> К | Что передается | Протокол / механизм |
|---|---|---|
| Web-приложение -> ApiGateway / Router | HTTP-запросы | JSON / HTTPS |
| ApiGateway / Router -> контроллеры модулей | Маршрутизация | внутренний вызов |
| ProfileController -> ProfileService -> ProfileRepository | Данные профиля | внутренний интерфейс |
| ProfileService -> AuthAdapter -> Сервис аутентификации | Проверка входа/сессии | HTTPS / API |
| GoalController -> GoalService -> SkillGapCalculator | Расчет разрыва | внутренний интерфейс |
| SkillGapCalculator -> ProfileService | Текущие навыки пользователя | внутренний интерфейс |
| SkillGapCalculator -> ReferenceService | Требования профессии | внутренний интерфейс |
| GoalService -> AnalysisJobPublisher | Создание задачи анализа (PENDING) | запись в БД |
| AnalysisJobPublisher -> База данных | INSERT analysis_jobs, SELECT статуса | SQL |
| TrackController -> TrackService -> TrackBuilder | Построение трека | внутренний интерфейс |
| TrackBuilder -> SkillGapCalculator | Список разрывов | внутренний интерфейс |
| TrackBuilder -> ReferenceService | Зависимости навыков | внутренний интерфейс |
| TrackService -> ProgressCalculator | Пересчет прогресса | внутренний интерфейс |
| VisualizationController -> VisualizationAssembler | Сборка DTO | внутренний интерфейс |
| VisualizationAssembler -> TrackService, SkillGapCalculator | Данные для отрисовки | внутренний интерфейс |
| Repository -> База данных | Чтение/запись | SQL (только через сервисный слой, NFR-S3) |
| ReferenceController -> ReferenceService | CRUD справочников (роль администратора) | внутренний интерфейс, проверка роли (NFR-S5) |
