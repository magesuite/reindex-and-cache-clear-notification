# MageSuite_ReindexAndCacheClearNotification

## Overview

- Module: `MageSuite_ReindexAndCacheClearNotification`
- Namespace: `MageSuite\ReindexAndCacheClearNotification`
- Package: `creativestyle/magesuite-reindex-and-cache-clear-notification`
- GitLab repo: `magesuite/reindex-and-cache-clear-notification`
- Project: reusable MageSuite module
- Depends on (composer only; `etc/module.xml` declares no sequence):
  - `MageSuite_NotificationDashboard`: collector repository, `AddNotification` command, collector created by the data patch
  - `MageSuite_IndexInvalidationLogger`, `MageSuite_Cache`: they define the config groups `system/index_invalidation_debugger` and `system/cache_cleanup_debugger` this module adds fields to
  - `creativestyle/magesuite-notification-dashboard-slack`: required in composer only (so notifications can go to Slack); no code of it is used
- Admin config: Stores > Configuration > Advanced > System, groups `index_invalidation_debugger` and `cache_cleanup_debugger`
- Config reader: `Helper/Configuration.php`

## Summary

Raises Notification Dashboard notifications (collector "Reindex or cache clear") when a full reindex or an important cache cleanup happens during business hours: full reindex of any indexer, admin "Flush Magento Cache" / "Flush Cache Storage", cleaning of the `full_page` / `block_html` cache types or the `cat_p` / `cat_c` / `block_html` tags, and, at any time, a cache clean with an empty tag list (which wipes the whole cache). The time window is configurable separately for reindex and cache, default 07:00–23:00.

## Features

### 1. Reindex notification (MGS-5037)

- Why: a full reindex during the day hurts the shop; the team wants to know when one happens
- Entry: `Plugin/Framework/Indexer/Indexer/ReindexNotification.php` `afterReindexAll` on `\Magento\Framework\Indexer\IndexerInterface` (`etc/di.xml`, global, no sortOrder) → `Service/ReindexNotifier.php`
- Config: `system/index_invalidation_debugger/is_notification_enabled`, default `0`; `opening_time` / `closing_time`, default `07,00,00` / `23,00,00`
- Logic:
  - notifies only inside the window; time is the store-locale time (`TimezoneInterface::date()`), compared as `H:i:s` strings

### 2. Cache cleanup notification (MGS-5037)

- Entry: plugins `Plugin/Framework/App/Cache/CacheTypeCleanupNotification.php` `afterCleanType` on `\Magento\Framework\App\Cache\TypeListInterface` and `Plugin/Framework/App/Cache/CacheTagCleanupNotification.php` `afterClean` on `\Magento\Framework\App\Cache` (`etc/di.xml`, global, no sortOrder); observers `Observer/NotifyAboutCacheFlush.php` on `adminhtml_cache_flush_system` and `Observer/NotifyAboutCacheClear.php` on `adminhtml_cache_flush_all` (`etc/events.xml`, global) → `Service/CacheNotifier.php`
- Config: `system/cache_cleanup_debugger/is_notification_enabled`, default `0`; `opening_time` / `closing_time`, default `07,00,00` / `23,00,00`
- Logic:
  - watched types and tags are the `cacheToWatch` argument of `Service/CacheNotifier` in `etc/di.xml` (types `full_page`, `block_html`; tags `cat_p`, `cat_c`, `block_html`, `empty_tags`); codes are lowercased and must match exactly, so entity tags like `cat_p_123` are ignored
  - `clean()` with no tags (or an empty tag) is reported as `empty_tags` and notifies regardless of the time window, as the ticket required
  - one notification per watched tag per `clean()` call
- Gotchas:
  - the observer names are swapped relative to their events (`storage_cache_flush_notify` on `adminhtml_cache_flush_system`, `system_cache_clear_notify` on `adminhtml_cache_flush_all`); the messages say "flushed" for Flush Magento Cache and "cleared" for Flush Cache Storage

### Shared gotchas

- Config is read in default scope only (`ScopeConfigInterface::getValue()` without scope), although the fields show on website and store level
- A window crossing midnight (opening later than closing) never matches
- `Service/Notifier::notify()` loads the collector by name and throws `NoSuchEntityException` when it is missing: if an admin deletes or renames the "Reindex or cache clear" collector, every watched reindex or cache clean inside the window (and every empty-tag clean at any time) fails with that exception
- The collector is created once by `Setup/Patch/Data/AddReindexAndCacheNotificationCollector.php` (severity notice, dashboard limit 10, no admin notification); its name is `Service/Notifier::COLLECTOR_NAME`

## Known inaccuracies

- `etc/module.xml` declares no `<sequence>` on `MageSuite_NotificationDashboard`, `MageSuite_Cache` and `MageSuite_IndexInvalidationLogger`, although it adds fields to their config groups and uses their classes
- `README.md` and `composer.json` speak of "index invalidation", but the module reacts to full reindexes (`reindexAll`), not to invalidation

## Tests

- `Test/Unit/Service/NotifierTest.php`: time window check (runs on the integration object manager)
- `Test/Integration/Service/`: cache notifier with case-insensitive tag match, reindex notifier inside the window
- `Test/Integration/Observer/`, `Test/Integration/Plugin/`: events and `reindexAll` reach the (mocked) observers and plugin; `ReindexNotificationTest` uses `\MagePal\Reindex\Model\Reindex`, a dependency not declared anywhere in the package
- Tests still use `@magento*` docblock annotations
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-reindex-and-cache-clear-notification/Test/` (run as in `mgs-cli`)
- Not covered: the empty-tags path, the type plugin, a missing collector
