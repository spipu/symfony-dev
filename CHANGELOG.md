# Changelog

Changes of the Spipu Bundles, since the version 5.0.0.

- [5.3.0](#530---unreleased): all the bundles are released with the same version, and must be updated together.
- [From 5.0.0 to 5.2.x](#from-500-to-52x): each bundle has its own version numbers.

## 5.3.0 - Unreleased

### Breaking changes

#### Entity interfaces and traits moved from UiBundle to CoreBundle

`EntityInterface`, `TimestampableInterface`, `TimestampableTrait`, `PositionInterface` and `PositionTrait` are now in `Spipu\CoreBundle\Entity`. They have been removed from `Spipu\UiBundle\Entity`, without any compatibility layer.

The namespace must be changed in the application at the same time as the update of the bundles. From the root folder of the Symfony application:

```bash
grep -rlE 'Spipu\\UiBundle\\Entity\\(Entity|Timestampable|Position)(Interface|Trait)' src tests config \
    | xargs -r sed -i -E 's/Spipu\\UiBundle\\Entity\\((Entity|Timestampable|Position)(Interface|Trait))/Spipu\\CoreBundle\\Entity\\\1/g'
```

The database schema does not change. More details: [Entity Interfaces and Traits](https://github.com/spipu/symfony-bundle-core/blob/master/doc/entities.md).

#### ProcessBundle constructors

Only for the applications that extend or instantiate these services:

| Service | New argument |
|---------|--------------|
| `Logger` | `EntityDirectUpdater $entityDirectUpdater`, in second position, before `$mailer` |
| `TaskManager` | `EntityDirectUpdater $entityDirectUpdater`, in last position |
| `ProcessManager` | `EntityDirectUpdater $entityDirectUpdater`, in last position |

#### ProcessBundle behaviors

- A process is marked as failed if one of its steps ignores an error that closed the Doctrine entity manager (failed `flush()`). The next steps are not executed. Before, the process could be marked as finished.
- A transaction left open by a failed step is rolled back.

### CoreBundle

- Added: entity interfaces and traits, moved from the UiBundle.
- Added: `EntityDirectUpdater` service, to save some fields of an entity with a direct SQL query when the entity manager is closed.

### UiBundle

- Removed: entity interfaces and traits, moved to the CoreBundle.
- Changed: `GridConfig` implements `EntityInterface` and `TimestampableInterface`.
- Fixed: the color badges display their color again in grids and show pages (Bootstrap 5).
- Fixed: obsolete Bootstrap 4 markup in the loading popup spinner.

### ConfigurationBundle

- Fixed: the color badges display their color again in the configuration grid (Bootstrap 5).

### UserBundle

- Fixed: invalid column classes in the login and waiting pages.

### ProcessBundle

- Fixed: when a step fails during a Doctrine `flush()`, the log and the task are saved as failed with the original error, and the alert email is sent. Before, the task stayed in running status, without any message.
- Fixed: PHP errors (`TypeError`, ...) thrown by a step are handled like exceptions.
- Fixed: `spipu:process:cron-manager rerun` stops cleanly when a task closed the entity manager, instead of crashing. The remaining tasks are executed by the next run. The command no longer returns an error code in this case.
- Fixed: error 500 on the page of a task whose process does not exist anymore. The task can be deleted, but not rerun.

### DashboardBundle

- Changed: `DashboardConfig` implements `EntityInterface` and `TimestampableInterface`.
- Fixed: the widget configuration popup uses the native Bootstrap 5 API instead of the removed jQuery plugin.
- Fixed: obsolete CSS classes in the configuration and show pages.

### ApiPartnerBundle

- Fixed: obsolete Bootstrap 4 classes in the swagger templates.

## From 5.0.0 to 5.2.x

Before 5.3.0, the versions are independent: the same number does not mean the same date or the same content from one bundle to another.

The breaking changes are marked as **Breaking**. The ones about constructors only concern the applications that extend or instantiate these classes, and the ones about interfaces only concern the applications that implement them.

### CoreBundle 5.0.0 to 5.2.2

#### 5.2.2 - 2026-11-25

- Changed: Doctrine DBAL pinned to `~4.5.0` and Doctrine ORM to `~3.7.0`.

#### 5.2.1 - 2026-11-01

- Fixed: the text part of the emails is built without the head and style blocks, and with decoded entities.

#### 5.2.0 - 2026-10-07

- No functional change.

#### 5.1.1 - 2026-10-07

- **Breaking**: `AsynchronousCommand::create()` is now private.
- Fixed: zombie processes left by `AsynchronousCommand`.

#### 5.1.0 - 2026-09-30

- Changed: Doctrine DBAL `^4.5` is required.

#### 5.0.5 - 2026-09-23

- No functional change (tests only).

#### 5.0.4 - 2026-09-16

- Changed: Doctrine ORM `^3.7` is required.
- Fixed: Doctrine ORM deprecations.

#### 5.0.3 - 2026-05-27

- Changed: Doctrine DBAL `^4.4` is required.
- Added: `ConnectionQuoter` service, to quote the DBAL identifiers and values.

#### 5.0.2 - 2026-05-20

- Fixed: commands launched by `AsynchronousCommand` from PHP-FPM (the CGI/HTTP environment variables are removed).

#### 5.0.1 - 2026-04-29

- Removed: orphan duplicate of `Model/MailHeader.php`.

#### 5.0.0 - 2026-04-12

- **Breaking**: PHP 8.3, Symfony 7.4, Doctrine ORM 3 and Doctrine DBAL 4 are required.

### UiBundle 5.0.0 to 5.2.4

#### 5.2.4 - 2026-11-25

- Changed: Doctrine DBAL pinned to `~4.5.0` and Doctrine ORM to `~3.7.0`.

#### 5.2.3 - 2026-11-18

- Changed: the "Hidden" marker of the personal data is displayed as light grey text, without background.

#### 5.2.2 - 2026-11-01

- Added: optional full confirmation message in the button macros.
- Fixed: French labels.

#### 5.2.1 - 2026-10-28

- Added: the active grid filters are displayed as badges.
- Fixed: the datetime range filters include the whole last day.

#### 5.2.0 - 2026-10-28

- **Breaking**: `ShowManagerInterface` has a new method `isHiddenValue(string $field): bool`.
- **Breaking**: new last constructor argument `PersonalDataProtection` in `FormFactory`, `FormManager`, `GridFactory`, `GridManager`, `ShowFactory`, `ShowManager`, `UiExtension` and the `Doctrine` grid data provider.
- Added: personal data protection in grids, show pages and Twig templates, with one rule per entity (`PersonalDataRuleInterface`, tag `spipu.ui.personal-data.rule`).

#### 5.1.1 - 2026-10-26

- Fixed: `file_widget` form theme with Bootstrap 5.

#### 5.1.0 - 2026-09-30

- Fixed: Doctrine ORM 3.7 deprecation on `QueryBuilder::orderBy()`.

#### 5.0.7 - 2026-09-30

- Fixed: Twig 3.29 deprecation on the optional arguments of the button macros.

#### 5.0.6 - 2026-09-24

- Added: global color mode on `<html>`, theme-aware navbar and styles, `spipu-navbar-on-*` classes.
- Added: `postButton` macro, for the POST action buttons protected by a CSRF token.

#### 5.0.5 - 2026-09-16

- Changed: Doctrine ORM `^3.7` is required.
- Fixed: Doctrine ORM deprecations.

#### 5.0.4 - 2026-05-20

- Added: `window.SpipuUiCheckboxTree`, with a static `init(container)` method.
- Fixed: French translation of the boolean values.

#### 5.0.3 - 2026-04-29

- Added: donut graph library.

#### 5.0.2 - 2026-04-13

- Fixed: Bootstrap 5 display.

#### 5.0.1 - 2026-04-12

- Fixed: Bootstrap 5 display.

#### 5.0.0 - 2026-04-12

- **Breaking**: PHP 8.3, Symfony 7.4 and Doctrine ORM 3 are required.
- **Breaking**: migration to Bootstrap 5, jQuery 4 and FontAwesome 7: the templates, styles and scripts of the application must be migrated.
- **Breaking**: the `Popper` asset is removed, it is now included in the Bootstrap bundle.

### ConfigurationBundle 5.0.0 to 5.2.1

#### 5.2.1 - 2026-11-25

- Changed: Doctrine DBAL pinned to `~4.5.0` and Doctrine ORM to `~3.7.0`.

#### 5.2.0 - 2026-10-26

- No functional change (tests only).

#### 5.1.2 - 2026-10-19

- No functional change (tests only).

#### 5.1.1 - 2026-10-14

- No functional change (tests only).

#### 5.1.0 - 2026-09-30

- No functional change (documentation only).

#### 5.0.2 - 2026-09-30

- No functional change (tests only).

#### 5.0.1 - 2026-09-16

- Changed: Doctrine ORM `^3.7` is required.
- Fixed: Doctrine ORM deprecations.

#### 5.0.0 - 2026-04-08

- **Breaking**: PHP 8.3, Symfony 7.4 and Doctrine ORM 3 are required.
- **Breaking**: migration to Bootstrap 5, jQuery 4 and FontAwesome 7: the templates, styles and scripts of the application must be migrated.

### UserBundle 5.0.0 to 5.2.2

#### 5.2.2 - 2026-11-25

- Changed: Doctrine DBAL pinned to `~4.5.0` and Doctrine ORM to `~3.7.0`.

#### 5.2.1 - 2026-11-01

- Changed: full confirmation message for the password reset.
- Added: French translations.

#### 5.2.0 - 2026-10-02

- No functional change.

#### 5.1.1 - 2026-10-02

- **Breaking**: `ModuleConfigurationInterface` has a new method `hasAllowRememberMe(): bool`, and `ModuleConfiguration` a new mandatory last constructor argument `bool $allowRememberMe`.
- Added: the "remember me" feature is enabled or disabled by the module configuration.

#### 5.1.0 - 2026-09-30

- No functional change (documentation only).

#### 5.0.6 - 2026-09-30

- Fixed: Twig 3.29 deprecation on the `treeLabel` macro.

#### 5.0.5 - 2026-09-24

- Changed: the reset, enable and disable actions use the `postButton` macro of the UiBundle.

#### 5.0.4 - 2026-09-16

- Changed: Doctrine ORM `^3.7` is required.
- Fixed: Doctrine ORM deprecations.

#### 5.0.3 - 2026-07-08

- **Breaking**: the routes `spipu_user_admin_enable`, `spipu_user_admin_disable` and `spipu_user_admin_reset` only accept POST requests with a CSRF token. The `backTo` parameter is removed.
- **Breaking**: the routes `spipu_user_admin_mass_enable` and `spipu_user_admin_mass_disable` are removed.
- **Breaking**: constructors: new second argument `AuthorizationCheckerInterface` in `RoleService`, argument `TokenStorageInterface` removed from `UserGrid`.
- Security: the edition of the user roles is restricted to the allowed roles and users, and protected by a CSRF token.
- Security: the enable, disable and reset actions use POST requests protected by a CSRF token. They are only available on the user page, no longer in the grid.

#### 5.0.2 - 2026-04-17

- Added: "create" action in the user grid.

#### 5.0.1 - 2026-04-13

- Fixed: Bootstrap 5 display.

#### 5.0.0 - 2026-04-08

- **Breaking**: PHP 8.3, Symfony 7.4 and Doctrine ORM 3 are required.
- **Breaking**: migration to Bootstrap 5, jQuery 4 and FontAwesome 7: the templates, styles and scripts of the application must be migrated.

### ProcessBundle 5.0.0 to 5.2.3

#### 5.2.3 - 2026-11-27

- Changed: the execute page of a task displays the `can_be_rerun_automatically` option instead of `can_be_put_in_queue`.

#### 5.2.2 - 2026-11-25

- Changed: Doctrine DBAL pinned to `~4.5.0` and Doctrine ORM to `~3.7.0`.

#### 5.2.1 - 2026-11-01

- Changed: full confirmation message to kill a task.
- Added: French translations.

#### 5.2.0 - 2026-10-23

- No functional change.

#### 5.1.4 - 2026-10-23

- Changed: `spipu:process:run` puts the process in queue when the execution is disabled.
- Fixed: English translation.

#### 5.1.3 - 2026-10-19

- **Breaking**: new last constructor argument `ModuleConfiguration` in `TaskManager`.
- **Breaking**: with several servers, only the main one runs `check-pid` without option, the others must use `--is-child`.
- Added: the main `check-pid` marks as failed the running tasks lost on the other hosts (`process.task.pid_not_seen_fail_after`), and the `--is-child` option for the other hosts.

#### 5.1.2 - 2026-10-07

- **Breaking**: the database schema must be updated (new column for the host of the task PID).
- **Breaking**: new last constructor argument `TaskManager` in `ProcessManager`, and new mandatory argument `?string $currentHost` in `TaskRepository::getRunningIdsToCheck()`.
- **Breaking**: with several servers, each server executing tasks must run `check-pid`.
- Changed: the PID of a task is saved with its host, and only in CLI context. `check-pid` and the kill action only act on the current host.

#### 5.1.1 - 2026-09-30

- Fixed: Symfony Validator 7.3 deprecation on the `File` constraint.

#### 5.1.0 - 2026-09-30

- Changed: Doctrine DBAL `^4.5` is required.
- Fixed: Doctrine DBAL 4.5 deprecations on the temporary tables.

#### 5.0.8 - 2026-09-30

- **Breaking**: new last constructor argument `EventDispatcherInterface` in `CronManager`.
- Added: `WaitingTasksEvent`, dispatched by the `check-pid` cron action when tasks wait for too long (`process.task.waiting_alert_after`).

#### 5.0.7 - 2026-09-16

- Changed: Doctrine ORM `^3.7` is required.
- Fixed: Doctrine ORM deprecations.

#### 5.0.6 - 2026-09-03

- Changed: the process lists are sorted by name instead of code.

#### 5.0.5 - 2026-09-02

- Changed: the `check-pid` cron action is allowed when the execution is disabled.

#### 5.0.4 - 2026-06-01

- Fixed: CSV `RowReader` when the rows do not have the same number of columns.

#### 5.0.3 - 2026-05-27

- **Breaking**: new constructor argument `ConnectionQuoterFactoryInterface` in `AbstractDatabase` (last position), `ImportFileToTable` and `AbstractRowReader` (second position).
- Changed: use the `ConnectionQuoter` of the CoreBundle instead of the deprecated `Connection::quoteIdentifier()`.

#### 5.0.2 - 2026-04-28

- Fixed: Bootstrap 5 display.

#### 5.0.1 - 2026-04-27

- Fixed: `ImportFileToTable` skips the UTF-8 BOM of the CSV files.

#### 5.0.0 - 2026-04-10

- **Breaking**: PHP 8.3, Symfony 7.4 and Doctrine ORM 3 are required.
- **Breaking**: migration to Bootstrap 5, jQuery 4 and FontAwesome 7: the templates, styles and scripts of the application must be migrated.
- **Breaking**: the database steps and `ImportFileToTable` extend `AbstractDatabase`, and receive a `ConnectionManagerInterface` instead of a `Connection` in their constructor.
- Changed: strict PHP types.
- Added: `ConnectionManagerInterface`, to use several connections in the process steps.

### DashboardBundle 5.0.0 to 5.2.3

#### 5.2.3 - 2026-11-25

- Changed: Doctrine DBAL pinned to `~4.5.0` and Doctrine ORM to `~3.7.0`.

#### 5.2.2 - 2026-11-07

- Changed: the entity manager of `DoctrineDql` is protected.

#### 5.2.1 - 2026-11-01

- Fixed: missing French translation and French spelling mistakes.

#### 5.2.0 - 2026-09-30

- No functional change.

#### 5.1.0 - 2026-09-30

- Changed: Doctrine DBAL `^4.5` is required.
- Fixed: Doctrine ORM 3.7 deprecation on `QueryBuilder::orderBy()`.

#### 5.0.5 - 2026-09-24

- Changed: the styles follow the color mode.

#### 5.0.4 - 2026-09-16

- Changed: Doctrine ORM `^3.7` is required.
- Fixed: Doctrine ORM deprecations.

#### 5.0.3 - 2026-05-27

- **Breaking**: new last constructor argument `ConnectionQuoterFactoryInterface` in the `DoctrineSql` data provider.
- Changed: use the `ConnectionQuoter` of the CoreBundle instead of the deprecated `Connection::quoteIdentifier()`.

#### 5.0.2 - 2026-04-29

- **Breaking**: new third constructor argument `WidgetTypeService` in `SourceList`.
- Added: donut widget type.

#### 5.0.1 - 2026-04-12

- Fixed: Bootstrap 5 display.

#### 5.0.0 - 2026-04-08

- **Breaking**: PHP 8.3, Symfony 7.4 and Doctrine ORM 3 are required.
- **Breaking**: migration to Bootstrap 5, jQuery 4 and FontAwesome 7: the templates, styles and scripts of the application must be migrated.

### ApiPartnerBundle 5.0.0 to 5.2.2

#### 5.2.2 - 2026-11-25

- Changed: Doctrine DBAL pinned to `~4.5.0` and Doctrine ORM to `~3.7.0`.

#### 5.2.1 - 2026-11-06

- **Breaking**: `ParameterInterface` has the new methods `isPrivacy(): bool` and `setPrivacy(bool $privacy): self`.
- **Breaking**: the constructors of `LogBuilder`, `LogBuilderFactory` and `RouteService` receive a `SensitiveParameterService` instead of a `SecretParameterService`.
- Added: privacy parameters, masked in the API logs like the secret ones.

#### 5.2.0 - 2026-10-23

- No functional change.

#### 5.1.2 - 2026-10-23

- **Breaking**: `ParameterInterface` has the new methods `isSecret(): bool` and `setSecret(bool $secret): self`.
- **Breaking**: new last constructor argument `SecretParameterService` in `LogBuilder`, `LogBuilderFactory` and `RouteService`.
- Added: secret parameters, forbidden in path and query, masked in the API logs and shown in swagger.

#### 5.1.1 - 2026-10-14

- **Breaking**: the database schema must be updated (new index on the date of the API logs).
- Added: `CleanLogs` process step and `api_partner_clean_logs` process, to purge the API logs after a configurable delay. Disabled by default.

#### 5.1.0 - 2026-09-30

- Changed: Doctrine DBAL `^4.5` is required.

#### 5.0.3 - 2026-09-25

- Changed: the response format is validated only on HTTP 200 responses.

#### 5.0.2 - 2026-09-16

- Changed: Doctrine ORM `^3.7` is required.
- Fixed: Doctrine ORM deprecations.

#### 5.0.1 - 2026-08-25

- Added: `Response::setLogNeeded()`, to force the log of a response.

#### 5.0.0 - 2026-04-08

- **Breaking**: PHP 8.3 and Symfony 7.4 are required.
- **Breaking**: migration to Bootstrap 5, jQuery 4 and FontAwesome 7: the templates, styles and scripts of the application must be migrated.
