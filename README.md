# Отчёт о настройке CI/CD в TeamCity и Nexus (`example-teamcity`)

## 1. Общие сведения о проекте
* **Репозиторий:** `https://github.com/netolearning777/example-teamcity.git`
* **Сборочный артефакт:** `org.netology:plaindoll` (Maven)
* **Репозиторий артефактов:** Sonatype Nexus (`http://217.198.168.214:8081/repository/maven-releases`)
* **Формат хранения настроек TeamCity (Versioned Settings):** XML (`.teamcity/`)

---

## 2. Выполненные этапы работы

### Этап 1. Сборка по ветке `master` и публикация в Nexus
1. Настроена аутентификация в **VCS Root** (`Git-example-teamcity`) с использованием GitHub Personal Access Token (PAT) с правами `repo` для чтения и записи в репозиторий.
2. Запущена сборка по ветке `master` с целью `mvn clean deploy`.
3. Подтверждено успешное завершение сборки (`Success`) и загрузка собранного артефакта в репозиторий `maven-releases` в Sonatype Nexus.
4. Проверено отсутствие дублирования артефактов в локальном хранилище TeamCity до включения `artifactRules` (`No user-defined artifacts in this build`, `Total size: 0 B`).

### Этап 2. Миграция конфигурации сборки в репозиторий (Versioned Settings)
1. В настройках проекта включена синхронизация **Versioned Settings** (`Synchronization enabled`, режим `PREFER_VCS`, формат `XML`).
2. Конфигурация проекта и сборочных шагов сохранена в директорию `.teamcity/` в ветке `master`:
   * `.teamcity/project-config.xml` — основные параметры проекта и синхронизации;
   * `.teamcity/vcsRoots/Git-example-teamcity.xml` — параметры подключения к Git и отслеживание всех веток (`+:refs/heads/*`);
   * `.teamcity/buildTypes/ExampleTeamcity_Build.xml` — сборочные шаги, условия ветвления, триггеры и правила артефактов.

### Этап 3. Работа с веткой `feature/add_reply` и автозапуск сборки
1. От ветки `master` создана отдельная ветка `feature/add_reply`.
2. В класс `plaindoll.Welcomer` (`src/main/java/plaindoll/Welcomer.java`) добавлен новый метод, возвращающий реплику со словом `hunter`, а в `plaindoll.WelcomerTest` (`src/test/java/plaindoll/WelcomerTest.java`) — соответствующий юнит-тест.
3. В конфигурацию сборки добавлен **VCS Trigger** (`branchFilter = +:*`), а для веток, отличных от `master`, настроена цель `mvn clean test` (без попытки публикации в `maven-releases`).
4. Подтверждён автоматический запуск сборки при `git push` в ветку `feature/add_reply` и успешное прохождение всех юнит-тестов.

### Этап 4. Слияние изменений в `master` и публикация `.jar` в артефакты сборки
1. Изменения из ветки `feature/add_reply` перенесены в `master` через `Merge`.
2. Версия артефакта в `pom.xml` обновлена для корректной публикации нового релиза в Nexus без конфликта с политикой `Disable redeploy`.
3. В `.teamcity/buildTypes/ExampleTeamcity_Build.xml` добавлено правило `artifactRules` со значением `target/*.jar` для сохранения собранного `.jar`-файла во вкладке **Artifacts** сборки TeamCity.
4. Выполнена финальная сверка: конфигурация в `.teamcity/` полностью соответствует настройкам проекта на сервере TeamCity.

---

## 3. Итоговая конфигурация сборки (`.teamcity/buildTypes/ExampleTeamcity_Build.xml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<build-type xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" uuid="1bb98f1b-6d6e-4eae-bdd3-d628a9471c3e" xsi:noNamespaceSchemaLocation="https://www.jetbrains.com/teamcity/schemas/2025.3/project-config.xsd">
  <name>Build</name>
  <description />
  <settings>
    <options>
      <option name="artifactRules" value="target/*.jar" />
    </options>
    <build-runners>
      <runner id="Maven2" name="Clean deploy, Maven" type="Maven2">
        <conditions>
          <equals name="teamcity.build.branch" value="master" />
        </conditions>
        <parameters>
          <param name="goals" value="clean deploy" />
          <param name="localRepoScope" value="agent" />
          <param name="maven.path" value="%teamcity.tool.maven.DEFAULT%" />
          <param name="pomLocation" value="pom.xml" />
          <param name="teamcity.step.mode" value="execute_if_success" />
          <param name="userSettingsSelection" value="settings.xml" />
        </parameters>
      </runner>
      <runner id="Maven2_1" name="Clean test, Maven" type="Maven2">
        <conditions>
          <does-not-match name="teamcity.build.branch" value="^(master)$" />
        </conditions>
        <parameters>
          <param name="goals" value="clean test" />
          <param name="localRepoScope" value="agent" />
          <param name="maven.path" value="%teamcity.tool.maven.DEFAULT%" />
          <param name="pomLocation" value="pom.xml" />
          <param name="teamcity.step.mode" value="execute_if_success" />
          <param name="userSettingsSelection" value="settings.xml" />
        </parameters>
      </runner>
    </build-runners>
    <vcs-settings>
      <vcs-entry-ref root-id="ExampleTeamcity_GitExampleTeamcity" />
    </vcs-settings>
    <build-triggers>
      <build-trigger id="vcsTrigger" type="vcsTrigger">
        <parameters>
          <param name="branchFilter" value="+:*" />
          <param name="quietPeriodMode" value="DO_NOT_USE" />
        </parameters>
      </build-trigger>
    </build-triggers>
  </settings>
</build-type>
```
