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
| `domain.model` | Доменные сущности и value objects | `CareerGoal`, `UserSkill`, `SkillRequirement`, `SkillGap`, `CareerTrack`, `TrackStep` |
| `domain.service` | Доменные сервисы (чистая бизнес-логика) | `SkillGapCalculator`, `CareerTrackBuilder` |
| `application.port.in` | Входящие порты (сценарии использования) | `BuildCareerTrackUseCase`, `CalculateSkillGapUseCase` |
| `application.port.out` | Исходящие порты (зависимости от внешнего мира) | `SkillGapRepository`, `TrackRepository`, `UserProfileRepository` |
| `application.service` | Реализация входящих портов (оркестрация) | `BuildCareerTrackService`, `CalculateSkillGapService` |
| `adapter.out.persistence` | Исходящие адаптеры (реализация портов) | `JpaSkillGapRepository`, `JpaTrackRepository`, `JpaUserProfileRepository` |
| `adapter.out.vacancy` | Адаптер внешнего API вакансий (ACL, ADR-003) | `VacancyApiAdapter` |

---

## 3. Диаграмма классов (PlantUML)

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
            -int gap
            -int priority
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
            -int order
        }
    }

    %% ===== Доменные сервисы =====
    namespace domain.service {
        class SkillGapCalculator {
            +calculate(List~SkillRequirement~ requirements, List~UserSkill~ userSkills) List~SkillGap~
        }

        class CareerTrackBuilder {
            +build(CareerGoal goal, List~SkillGap~ gaps) CareerTrack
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
            +saveAll(List~SkillGap~ gaps) void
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
    }

    %% ===== Сервисы приложения =====
    namespace application.service {
        class CalculateSkillGapService {
            -UserProfileRepository userProfileRepository
            -SkillGapCalculator skillGapCalculator
            +execute(UUID goalId, UUID userId) List~SkillGap~
        }

        class BuildCareerTrackService {
            -UserProfileRepository userProfileRepository
            -SkillGapRepository skillGapRepository
            -TrackRepository trackRepository
            -CareerTrackBuilder careerTrackBuilder
            +execute(UUID goalId, UUID userId) CareerTrack
        }
    }

    %% ===== Адаптеры =====
    namespace adapter.out.persistence {
        class JpaSkillGapRepository
        class JpaTrackRepository
        class JpaUserProfileRepository
    }

    namespace adapter.out.vacancy {
        class VacancyApiAdapter
    }

    %% ===== Реализация (Realization) =====
    CalculateSkillGapUseCase <|.. CalculateSkillGapService
    BuildCareerTrackUseCase <|.. BuildCareerTrackService

    SkillGapRepository <|.. JpaSkillGapRepository
    TrackRepository <|.. JpaTrackRepository
    UserProfileRepository <|.. JpaUserProfileRepository

    %% ===== Ассоциации (ссылка в поле) =====
    CalculateSkillGapService --> UserProfileRepository
    CalculateSkillGapService --> SkillGapCalculator
    BuildCareerTrackService --> UserProfileRepository
    BuildCareerTrackService --> SkillGapRepository
    BuildCareerTrackService --> TrackRepository
    BuildCareerTrackService --> CareerTrackBuilder

    %% ===== Зависимости (использует временно) =====
    SkillGapCalculator ..> SkillRequirement
    SkillGapCalculator ..> UserSkill
    SkillGapCalculator ..> SkillGap
    CareerTrackBuilder ..> CareerGoal
    CareerTrackBuilder ..> SkillGap
    CareerTrackBuilder ..> CareerTrack

    %% ===== Композиция =====
    CareerTrack "1" *-- "0..*" TrackStep : contains
```