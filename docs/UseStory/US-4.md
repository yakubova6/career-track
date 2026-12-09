# US-4: Просмотр Skill Gap

## Use Story
Как студент
я хочу увидеть Skill Gap между моими текущими навыками и требованиями выбранной карьерной цели,
чтобы понять, каких навыков мне не хватает и какие нужно подтянуть.

## FR (функциональные требования)
1. FR1: Система должна сравнивать текущий уровень каждого навыка студента (UserSkill.level) с требуемым уровнем (SkillRequirement.requiredLevel) для выбранной цели (Profession + Grade);

2. FR2: Система должна рассчитывать величину разрыва по навыку как max(0, requiredLevel - currentLevel);

3. FR3: Система должна классифицировать каждый навык по GapKind: MASTERED (разрыв = 0), IMPROVE (разрыв > 0, навык указан), MISSING (навык не указан, currentLevel = 0).

## AC (критерии приёмки)

1. AC-1 (FR1)
    Given: У студента указан навык "JavaScript" с уровнем 3 (SkillLevel.HIGH), карьерная цель -- "Frontend Developer", grade = JUNIOR, требуемый уровень -- 4 (SkillLevel.EXPERT)
    When: Студент открывает экран Skill Gap
    Then: Навык "JavaScript" отображается с GapKind.IMPROVE, текущий уровень 3, требуемый 4, gap = 1

2. AC-2 (FR2)
    Given: Для навыка "TypeScript" требуемый уровень 3, студент его не указывал (currentLevel = 0, SkillLevel.NONE)
    When: Система рассчитывает Skill Gap
    Then: Величина разрыва по "TypeScript" равна 3, GapKind = MISSING

3. AC-3 (FR3)
    Given: По навыку "Git" требуемый уровень 2 (SkillLevel.MEDIUM) и текущий уровень студента 2 (SkillLevel.MEDIUM)
    When: Студент открывает экран Skill Gap
    Then: Навык "Git" отображается с GapKind.MASTERED, разрыв равен 0

## NFR (нефункциональные требования)
1. NFR1: Расчёт и отображение Skill Gap занимают не более 2 секунд для цели с 30 навыками (NFR-P3).

2. NFR2: Экран Skill Gap доступен на мобильных устройствах и десктопе без потери читаемости таблицы (NFR-U3).
