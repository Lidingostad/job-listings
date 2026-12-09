# Job Listings

WordPress plugin that imports available jobs from Visma or ReachMee and publishes them as job listings in Municipio.

This repository is a fork of [helsingborg-stad/job-listings](https://github.com/helsingborg-stad/job-listings) with fixes for the Visma import.

## What it does

- Registers the `job-listing` post type with its archive at `/lediga-jobb/`, ordered by publish date.
- Registers the taxonomies `job-listing-category` and `job-listing-source`.
- Imports jobs hourly through WP-Cron for each configured source and removes jobs that are no longer in the feed.
- Adds a manual import button to the job listing admin list.
- Renders single job listings with its own Blade view (`views/single-job-listing.blade.php`) through `Municipio/viewPaths`.

## Usage

1. Activate the plugin.
2. Add one or more sources under Jobs > Import settings:
   - Visma: base URL, `guidGroup` and apply base link.
   - ReachMee: base URL, `id`, `InstallationID`, `CustomerName`, `lang`, `CustomerID` and application iframe settings.
3. Run the import manually from the job listing admin list, or wait for the hourly cron job.

## Fork changes

Compared with upstream, this fork:

- fixes the Visma import on PHP 8 and normalizes imported XML values before they are saved as post meta;
- stores Visma contact persons correctly;
- filters existing posts by `source_system` during import, so one source does not remove jobs imported by another.

Pull upstream changes with GitHub's "Sync fork" or by merging `upstream/main`.

## Deployment

- The WordPress deployment repository requires this plugin as `helsingborg-stad/job-listings` through its `composer.local.json`, pinned to a release tag (for example `4.1.8.1`).
- Release flow: merge to `main`, tag a new version, then update the version constraint in the deployment repository's `composer.local.json`.
- Assets are built with `php build.php`, which runs Composer and npm installs before `npm run build`.
