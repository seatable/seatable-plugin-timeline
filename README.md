# seatable-plugin-timeline

[简体中文](README.zh-CN.md)

Timeline is a SeaTable Base plugin that displays records from a table view as bars on a timeline. Each bar starts at a record's start date and ends at its end date or after a duration in days.

- Create, rename, reorder, and delete timeline views. Each timeline view saves its configuration in the Base's plugin settings.
- Switch between day, week, month, quarter, and year scales. Choose a label field and color the bars by row color or a single-select field.
- Export the timeline for a selected date range as a PNG image.

## Local development

### Install and configure

Use a test Base on a SeaTable instance that your browser can reach. Create an API token for that Base with read and write access so you can save timeline settings. Prepare a table view with visible date fields for the start and end dates and at least one record with both dates filled in.

From the repository root, install the locked dependencies and copy the [local configuration template](src/setting.local.dist.js). The copy command preserves any existing local config.

```sh
npm ci
cp -n src/setting.local.dist.js src/setting.local.js
```

Edit `src/setting.local.js` with your test Base details. Git ignores this file.

```js
export default {
  APIToken: '<base-api-token>',
  server: 'https://seatable.example.com',
  workspaceID: '1',
  dtableName: 'Timeline Test',
  lang: 'en',
};
```

| Setting | Purpose |
| --- | --- |
| `APIToken` | API token created for the test Base. |
| `server` | Base URL of the SeaTable instance, including the scheme and port if needed. |
| `workspaceID` | ID of the workspace containing the Base, as a string. |
| `dtableName` | Name of the Base as shown in the workspace. You select the source table and view in the plugin. |
| `lang` | UI language. Supported values are `de`, `en`, `es`, `fr`, `pt`, `ru`, and `zh-cn`. |
| `loadVerbose` | Optional. Set to `false` to hide the console message confirming that the local configuration was loaded. |

The [development entry point](src/index.js) loads the local configuration and connects to the Base through the SeaTable SDK. The [production entry point](src/entry.js) registers Timeline with SeaTable and uses the Base already open in the browser.

### Start and verify

```sh
npm start
```

Open the local URL printed in the terminal. The default is `http://localhost:3000`. Use `PORT=3001 npm start` to choose a different port.

In **Settings**, select the source **Table** and **View**, then map **Start date** and **End date** to the test date fields. Navigate to the record's dates and check that its bar appears on the timeline. To verify export, use the download button, select a date range that includes the record, and click **Export**. Check that the downloaded PNG includes the bar.

### Update translations

After editing the JSON files in [`public/locale/`](public/locale/), regenerate the runtime translation modules in `src/locale/lang/`.

```sh
npm run translate
```

## Tests

```sh
npm test -- --watchAll=false
```

The Jest suite contains a placeholder test. Use the test Base steps above to verify timeline rendering and export.

## Build and install

```sh
# Compile the production bundle into build/
npm run build

# Rebuild and write timeline-<version>.zip to a clean plugin-zip/ directory
npm run build-plugin
```

The ZIP filename uses the name and version from [`plugin-config/info.json`](plugin-config/info.json). For a new release, update the version in that file, [`package.json`](package.json), and [`package-lock.json`](package-lock.json).

Upload the ZIP through SeaTable's plugin administration. Open **Timeline** in a Base where the plugin is enabled.

## Plugin directory structure

```text
config/           Webpack and development server configuration
plugin-config/    Plugin metadata and icon
public/           Local development assets and translation source JSON
scripts/          Development, build, packaging, and translation scripts
src/
  app.js         Timeline view management and Base data loading
  timeline.js    Timeline scales, navigation, and image export
  components/    Timeline settings, grid, toolbar, and dialogs
  locale/        Runtime translations
  model/         Timeline events, rows, groups, and views
  entry.js       Entry point inside SeaTable
  index.js       Local development entry point
tests/           Jest test setup and placeholder test
build/           Generated production assets (ignored by Git)
plugin-zip/      Generated plugin ZIP (ignored by Git)
```
