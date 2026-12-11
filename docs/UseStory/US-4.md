# US-4: Просмотр Skill Gap

## Use Story
Как пользователь
я хочу увидеть Skill Gap между моими текущими уровнями навыков и требуемыми уровнями для выбранной карьерной цели,
чтобы понять, какие навыки нужно подтянуть и насколько.

## FR (функциональные требования)
1. FR1: Система должна сравнивать текущий уровень каждого навыка (UserSkill.level: SkillLevel) с требуемым уровнем (SkillRequirement.requiredLevel: SkillLevel) для выбранной цели (Profession + Grade);

2. FR2: Система должна рассчитывать величину разрыва по навыку как max(0, requiredLevel - currentLevel);

3. FR3: Система должна классифицировать навык по вычисляемому признаку (не по "галочке"):
    - уровень достаточен: currentLevel >= requiredLevel;
    - уровень ниже требуемого: 0 < currentLevel < requiredLevel;
    - навык отсутствует: currentLevel = 0.

## AC (критерии приёмки)

1. AC-1 (FR1)
    Given: У пользователя "JavaScript" = SkillLevel.HIGH (3), цель "Frontend Developer", grade JUNIOR, requiredLevel = SkillLevel.EXPERT (4)
    When: Пользователь открывает Skill Gap
    Then: Навык отображается как "уровень ниже требуемого", gap = 1

2. AC-2 (FR2)
    Given: "TypeScript" requiredLevel = 3, у пользователя не указан (currentLevel = NONE (0))
    When: Система рассчитывает Skill Gap
    Then: gap = 3, навык отображается как "отсутствует"

3. AC-3 (FR3)
    Given: "Git" requiredLevel = MEDIUM (2), currentLevel = MEDIUM (2)
    When: Пользователь открывает Skill Gap
    Then: Навык отображается как "уровень достаточен", gap = 0

## NFR (нефункциональные требования)
1. NFR1: Расчёт и отображение Skill Gap -- не более 2 с для цели с 30 навыками (NFR-P3).

2. NFR2: Экран Skill Gap доступен на мобильных и десктопе без потери читаемости таблицы (NFR-U3).
