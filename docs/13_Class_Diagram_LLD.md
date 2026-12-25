# Задание. Статическое низкоуровневое проектирование

## Проект: «Интерактивный конструктор карьерного трека»

---

## 1. Цель и границы

На данном этапе мы переходим от компонентов (C4 L3) к коду (C4 L4).  
Задача: **составить диаграмму классов для контейнера Backend API**, применяя:
- инверсию зависимостей (DIP) через интерфейсы/порты;
- разделение ответственности (SRP);
- открытость для расширения (OCP);
- корректные виды связей UML (реализация, зависимость, ассоциация, композиция);
- принципы гексагональной архитектуры (порты и адаптеры).

Рассматривается **один поток** — расчёт Skill Gap и построение карьерного трека (как наиболее показательный), но с заделом на расширение.

---

## 2. Пакеты (физические границы модулей)

Согласно лекции, пакет задаёт физические границы модулей:

| Пакет | Назначение | Что внутри |
|---|---|---|
| `domain.model` | Доменные сущности и value objects | `CareerGoal`, `UserSkill`, `SkillRequirement`, `SkillGap`, `CareerTrack`, `TrackStep`, `SkillDependency`; перечисления `GapKind`, `Priority`, `StepType`, `StepStatus` |
| `domain.service` | Доменные сервисы (чистая бизнес-логика) | `SkillGapCalculator`, `CareerTrackBuilder` |
| `application.port.in` | Входящие порты (сценарии использования) | `BuildCareerTrackUseCase`, `CalculateSkillGapUseCase` |
| `application.port.out` | Исходящие порты (зависимости от внешнего мира) | `SkillGapRepository`, `TrackRepository`, `UserProfileRepository`, `SkillRequirementProvider`, `SkillDependencyProvider`, `GoalAnalysisProvider` |
| `application.service` | Реализация входящих портов (оркестрация) | `BuildCareerTrackService`, `CalculateSkillGapService` |
| `adapter.in.web` | Входящие адаптеры (REST) | `SkillGapController`, `TrackController` |
| `adapter.out.persistence` | Исходящие адаптеры (реализация портов) | `JpaSkillGapRepository`, `JpaTrackRepository`, |
| `adapter.out.profile` | Доступ к модулю профиля (NFR-M2) | `ProfileServiceAdapter` |
| `adapter.out.skillgap` | Доступ к модулю Skill Gap (NFR-M2) | `GoalServiceAdapter` |
| `adapter.out.reference` | Доступ к модулю справочника (NFR-M2) | `ReferenceServiceAdapter` |
| `adapter.out.vacancy` | Адаптер внешнего API вакансий (ACL, ADR-003) | `VacancyApiAdapter` |

---

## 3. Диаграмма классов

```mermaid
classDiagram
    direction TB

    %% ===== Пакет доменных сущностей =====
    namespace domain.model {
        class CareerGoal {
            -UUID id
            -String profession
            -String level
        }

        class UserSkill {
            -UUID skillId
            -int level
            +getLevel() int
        }

        class SkillRequirement {
            -UUID skillId
            -int requiredLevel
            -int weight
        }

        class SkillGap {
            -UUID skillId
            -int requiredLevel
            -int currentLevel
            -int gap
            -GapKind kind
            -Priority priority
            +getGap() int
        }

        class CareerTrack {
            -UUID id
            -UUID goalId
            -List~TrackStep~ steps
            +addStep(TrackStep step) void
        }

        class TrackStep {
            -UUID id
            -UUID skillId
            -int targetLevel
            -int order
            -StepType type
            -StepStatus status
        }

        class SkillDependency {
            -UUID skillId
            -UUID prerequisiteSkillId
        }

        class GapKind {
            <<enumeration>>
            MASTERED
            IMPROVE
            MISSING
        }

        class Priority {
            <<enumeration>>
            HIGH
            MEDIUM
            LOW
        }

        class StepType {
            <<enumeration>>
            SKILL_LEARNING
            PRACTICE_PROJECT
            INTERVIEW_PREP
        }

        class StepStatus {
            <<enumeration>>
            PLANNED
            IN_PROGRESS
            COMPLETED
        }
    }

    %% ===== Доменные сервисы =====
    namespace domain.service {
        class SkillGapCalculator {
            +calculate(List~SkillRequirement~ requirements, List~UserSkill~ userSkills) List~SkillGap~
        }

        class CareerTrackBuilder {
            +build(CareerGoal goal, List~SkillGap~ gaps, List~SkillDependency~ dependencies) CareerTrack
        }
    }

    %% ===== Входящие порты =====
    namespace application.port.in {
        class CalculateSkillGapUseCase {
            <<interface>>
            +execute(UUID goalId, UUID userId) List~SkillGap~
        }

        class BuildCareerTrackUseCase {
            <<interface>>
            +execute(UUID goalId, UUID userId) CareerTrack
        }
    }

    %% ===== Исходящие порты =====
    namespace application.port.out {
        class SkillGapRepository {
            <<interface>>
            +findByUserAndGoal(UUID userId, UUID goalId) List~SkillGap~
            +saveAll(UUID userId, UUID goalId, List~SkillGap~ gaps) void
        }

        class TrackRepository {
            <<interface>>
            +save(CareerTrack track) void
            +findById(UUID id) CareerTrack
        }

        class UserProfileRepository {
            <<interface>>
            +findSkillsByUser(UUID userId) List~UserSkill~
        }

        class GoalAnalysisProvider {
            <<interface>>
            +findGoal(UUID goalId, UUID userId) CareerGoal
            +findGaps(UUID goalId, UUID userId) List~SkillGap~
        }

        class SkillDependencyProvider {
            <<interface>>
            +findBySkills(List~UUID~ skillIds) List~SkillDependency~
        }

        class SkillRequirementProvider {
            <<interface>>
            +findByGoal(UUID goalId) List~SkillRequirement~
        }
    }

    %% ===== Сервисы приложения =====
    namespace application.service {
        class CalculateSkillGapService {
            -UserProfileRepository userProfileRepository
            -SkillGapCalculator skillGapCalculator
            -SkillRequirementProvider skillRequirementProvider
            -SkillGapRepository skillGapRepository
            +execute(UUID goalId, UUID userId) List~SkillGap~
        }

        class BuildCareerTrackService {
            -GoalAnalysisProvider goalAnalysisProvider
            -SkillDependencyProvider skillDependencyProvider
            -TrackRepository trackRepository
            -CareerTrackBuilder careerTrackBuilder
            +execute(UUID goalId, UUID userId) CareerTrack
        }
    }

    %% ===== Адаптеры =====
    namespace adapter.in.web {
        class SkillGapController
        class TrackController
    }

    namespace adapter.out.persistence {
        class JpaSkillGapRepository
        class JpaTrackRepository
    }

    namespace adapter.out.profile {
        class ProfileServiceAdapter
    }

    namespace adapter.out.skillgap {
        class GoalServiceAdapter
    }

    namespace adapter.out.reference {
        class ReferenceServiceAdapter
    }

    namespace adapter.out.vacancy {
        class VacancyApiAdapter
    }

    %% ===== Реализация (Realization) =====
    CalculateSkillGapUseCase <|.. CalculateSkillGapService
    BuildCareerTrackUseCase <|.. BuildCareerTrackService

    SkillGapRepository <|.. JpaSkillGapRepository
    TrackRepository <|.. JpaTrackRepository
    UserProfileRepository <|.. ProfileServiceAdapter

    GoalAnalysisProvider <|.. GoalServiceAdapter
    SkillDependencyProvider <|.. ReferenceServiceAdapter
    SkillRequirementProvider <|.. ReferenceServiceAdapter

    %% ===== Ассоциации (ссылка в поле) =====
    SkillGapController --> CalculateSkillGapUseCase
    TrackController --> BuildCareerTrackUseCase
    CalculateSkillGapService --> SkillRequirementProvider
    CalculateSkillGapService --> SkillGapRepository
    CalculateSkillGapService --> UserProfileRepository
    CalculateSkillGapService --> SkillGapCalculator
    BuildCareerTrackService --> GoalAnalysisProvider
    BuildCareerTrackService --> SkillDependencyProvider
    BuildCareerTrackService --> TrackRepository
    BuildCareerTrackService --> CareerTrackBuilder

    %% ===== Зависимости (использует временно) =====
    SkillGapCalculator ..> SkillRequirement
    SkillGapCalculator ..> UserSkill
    SkillGapCalculator ..> SkillGap
    CareerTrackBuilder ..> CareerGoal
    CareerTrackBuilder ..> SkillGap
    CareerTrackBuilder ..> CareerTrack
    CareerTrackBuilder ..> SkillDependency
    SkillGap --> GapKind
    SkillGap --> Priority
    TrackStep --> StepType
    TrackStep --> StepStatus

    %% ===== Композиция =====
    CareerTrack "1" *-- "0..*" TrackStep : contains
```

---

Динамика этих классов показана на [диаграммах последовательности](./14_Sequence_Diagrams.md).
