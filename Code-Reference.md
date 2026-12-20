# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`2582774`](https://github.com/Ajimaru/OctoPrint-PrintJobHistoryExtended/commit/25827746203422c6709abfc6e92c52720233d3da)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_PrintJobHistoryExtended.CameraManager`](#octoprint_printjobhistoryextendedcameramanager) · [`octoprint_PrintJobHistoryExtended.DatabaseManager`](#octoprint_printjobhistoryextendeddatabasemanager) · [`octoprint_PrintJobHistoryExtended.WrappedLoggingHandler`](#octoprint_printjobhistoryextendedwrappedlogginghandler) · [`octoprint_PrintJobHistoryExtended`](#octoprint_printjobhistoryextended) · [`octoprint_PrintJobHistoryExtended.api.PrintJobHistoryExtendedAPI`](#octoprint_printjobhistoryextendedapiprintjobhistoryextendedapi) · [`octoprint_PrintJobHistoryExtended.api.TransformPrintJob2JSON`](#octoprint_printjobhistoryextendedapitransformprintjob2json) · [`octoprint_PrintJobHistoryExtended.api.TransformSlicerSettings2JSON`](#octoprint_printjobhistoryextendedapitransformslicersettings2json) · [`octoprint_PrintJobHistoryExtended.api`](#octoprint_printjobhistoryextendedapi) · [`octoprint_PrintJobHistoryExtended.common.CSVExportImporter`](#octoprint_printjobhistoryextendedcommoncsvexportimporter) · [`octoprint_PrintJobHistoryExtended.common.CameraSettingsMigration`](#octoprint_printjobhistoryextendedcommoncamerasettingsmigration) · [`octoprint_PrintJobHistoryExtended.common.DateTimeUtils`](#octoprint_printjobhistoryextendedcommondatetimeutils) · [`octoprint_PrintJobHistoryExtended.common.NoteSanitizer`](#octoprint_printjobhistoryextendedcommonnotesanitizer) · [`octoprint_PrintJobHistoryExtended.common.PendingDialogStore`](#octoprint_printjobhistoryextendedcommonpendingdialogstore) · [`octoprint_PrintJobHistoryExtended.common.PrintCalendar`](#octoprint_printjobhistoryextendedcommonprintcalendar) · [`octoprint_PrintJobHistoryExtended.common.PrintJobUtils`](#octoprint_printjobhistoryextendedcommonprintjobutils) · [`octoprint_PrintJobHistoryExtended.common.PrinterFileSlicerSettings`](#octoprint_printjobhistoryextendedcommonprinterfileslicersettings) · [`octoprint_PrintJobHistoryExtended.common.ResetAbleLogFileHandler`](#octoprint_printjobhistoryextendedcommonresetablelogfilehandler) · [`octoprint_PrintJobHistoryExtended.common.SettingsKeys`](#octoprint_printjobhistoryextendedcommonsettingskeys) · [`octoprint_PrintJobHistoryExtended.common.SlicerSettingsParser`](#octoprint_printjobhistoryextendedcommonslicersettingsparser) · [`octoprint_PrintJobHistoryExtended.common.StringUtils`](#octoprint_printjobhistoryextendedcommonstringutils) · [`octoprint_PrintJobHistoryExtended.common`](#octoprint_printjobhistoryextendedcommon) · [`octoprint_PrintJobHistoryExtended.models.BaseModel`](#octoprint_printjobhistoryextendedmodelsbasemodel) · [`octoprint_PrintJobHistoryExtended.models.CostModel`](#octoprint_printjobhistoryextendedmodelscostmodel) · [`octoprint_PrintJobHistoryExtended.models.FilamentModel`](#octoprint_printjobhistoryextendedmodelsfilamentmodel) · [`octoprint_PrintJobHistoryExtended.models.PluginMetaDataModel`](#octoprint_printjobhistoryextendedmodelspluginmetadatamodel) · [`octoprint_PrintJobHistoryExtended.models.PrintJobModel`](#octoprint_printjobhistoryextendedmodelsprintjobmodel) · [`octoprint_PrintJobHistoryExtended.models.PrintJobSpoolMapModel`](#octoprint_printjobhistoryextendedmodelsprintjobspoolmapmodel) · [`octoprint_PrintJobHistoryExtended.models.TemperatureModel`](#octoprint_printjobhistoryextendedmodelstemperaturemodel) · [`octoprint_PrintJobHistoryExtended.models`](#octoprint_printjobhistoryextendedmodels) · [`octoprint_PrintJobHistoryExtended.services.PrintJobService`](#octoprint_printjobhistoryextendedservicesprintjobservice) · [`octoprint_PrintJobHistoryExtended.services.SlicerSettingsService`](#octoprint_printjobhistoryextendedservicesslicersettingsservice) · [`octoprint_PrintJobHistoryExtended.services`](#octoprint_printjobhistoryextendedservices)

**JavaScript:** [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-APIClient.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-apiclientjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-Calendar.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-calendarjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-CalendarView.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-calendarviewjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-ComponentFactory.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-componentfactoryjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-EditJobDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-editjobdialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-ImportDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-importdialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-LegacyMigration.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-legacymigrationjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-MessageConfirmDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-messageconfirmdialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-PluginCheckDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-plugincheckdialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-SettingsCompareDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-settingscomparedialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-StatisticDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-statisticdialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextendedjs) · [`octoprint_PrintJobHistoryExtended/static/js/ResetSettingsUtilV3.js`](#octoprint_printjobhistoryextendedstaticjsresetsettingsutilv3js) · [`octoprint_PrintJobHistoryExtended/static/js/TableItemHelper.js`](#octoprint_printjobhistoryextendedstaticjstableitemhelperjs)

## Python

### `octoprint_PrintJobHistoryExtended.CameraManager`

Take, store and manage the snapshot images of print jobs.

#### class `CameraManager`

Take snapshots from the webcam or a plugin thumbnail and manage the image files.

<details>
<summary>Methods (14)</summary>

_staticmethod_ **`buildSnapshotFilename(startDateTime)`**

Return the snapshot file name of a print start time.

**`initCamera(pluginDataBaseFolder, pluginBaseFolder)`**

Create the snapshot folder in the plugin data folder.

**`getSnapshotFileLocation()`**

Return the snapshot folder.

**`isSnapshotPresent(snapshotFilename)`**

Return whether a snapshot file exists.

**`buildSnapshotFilenameLocation(snapshotFilename, returnDefaultImage=True)`**

Return the path of a snapshot; with ``returnDefaultImage`` the placeholder if
missing.

**`renameSnapshotFilename(oldStartDateTime, newStartDateTime)`**

Rename a snapshot after the print start time changed.

**`deleteSnapshot(snapshotFilename)`**

Delete a snapshot file, if it exists.

**`backupAllSnapshots(targetBackupFolder)`**

Copy all snapshots into a dated folder below ``targetBackupFolder``.

**`reCreateSnapshotFolder()`**

Delete the snapshot folder with all images and create it again.

**`getSnapshotWebcam()`**

The webcam OctoPrint takes snapshots with ("Webcam & Timelapse" settings), or None
when none of the configured webcams can take one.

Deliberately OctoPrint's webcam system and not the global "webcam.snapshot" URL:
that one is only a deprecated compatibility view of the default webcam since
OctoPrint 1.9. It lacks the orientation, ignores the chosen snapshot webcam and is
going away.

**`takeSnapshot(snapshotFilename, sendErrorMessageToClientFunction=None, callbackFunction=None)`**

Stores a snapshot of the snapshot webcam as the image of a print job. Returns
whether an image was stored, and hands the same answer to callbackFunction.

**`takeSnapshotAsync(snapshotFilename, sendErrorMessageToClientFunction=None, callbackFunction=None)`**

Take a webcam snapshot in a background thread.

**`storeThumbnail(snapshotFilename, imageData)`**

Stores a slicer preview image (bytes of any format PIL reads) as the image
of a print job.

**`takePluginThumbnail(snapshotFilename, thumbnailLocation)`**

Store the slicer thumbnail of the print file as snapshot.

</details>

### `octoprint_PrintJobHistoryExtended.DatabaseManager`

Database access of the plugin: local SQLite or external MySQL.

#### class `DatabaseManager`

Open the database, upgrade its schema and run all print job queries.

<details>
<summary>Methods (32)</summary>

**`upgradeDatabaseScheme()`**

Run the pending migration explicitly. Used for external databases, where the
automatic upgrade at startup is refused on purpose.

**`createLocalDatabaseBackup()`**

Back up the local SQLite database file.

**Returns:** A dict with ``success``, ``backupFileName`` and ``errorMessage``.

**`exportMySQLDatabaseDump()`**

Return a dump of the external MySQL database, if one is in use.

**`connectToDatabase(sendErrorPopUp=True)`**

(Re)build the connection from the current settings and bind the models to
it.

**`closeDatabase()`**

Close the database and all pooled connections.

**`releaseThreadConnection()`**

Give back a connection this thread holds outside any _connectionScope.

peewee's autoconnect opens a connection silently for any query that runs outside a
scope, and the thread then keeps it in threading.local for ever. On a long-lived
thread like OctoPrint's event dispatcher that connection idles for hours until
MySQL (or a router) drops it, and the next query on the thread fails with "server
has gone away". Returning it to the pool means the next checkout gets a pinged,
live one.

A no-op while a scope is active on this thread or a transaction is open.

**`isExternalDatabase()`**

Return whether an external database is in use.

**`isSchemeUpgradeNeeded()`**

Return whether the database schema needs an upgrade.

**`getDatabaseSettings()`**

Return a copy of the database settings.

**`assignNewDatabaseSettings(databaseSettings)`**

Use new database settings; they apply on the next connect.

**`setInstanceName(instanceName)`**

Set the name of this OctoPrint instance in a shared database.

**`getInstanceName()`**

Return the name of this OctoPrint instance.

**`testDatabaseConnection(databaseSettings)`**

Try the given settings without disturbing the live connection.

Returns None on success, otherwise an error message.

**`loadDatabaseMetaInformations(databaseSettings=None)`**

Report scheme version and job count for the local and (if configured) external
database.

databaseSettings: candidate external settings to probe, or None to use the stored
    ones.

This runs on every page load, concurrently with ordinary history queries in other
worker threads, so it must never rebind the global models. See
_readSchemeVersionAndJobCount.

**`initDatabase(databasePath, sendErrorMessageToClient, databaseSettings=None)`**

Open the database and create or upgrade its schema.

**Parameters**

- `databasePath`: Folder of the local database file.
- `sendErrorMessageToClient`: Callback that shows errors in the UI.
- `databaseSettings`: Connection settings; None for the local database.

**`showSQLLogging(enabled)`**

Switch the logging of peewee's SQL statements on or off.

**`backupDatabaseFile(backupFolder)`**

Copy the local database file to a backup folder; skipped for external
databases.

**`copyPrintJobDataToExternalDatabase(databaseSettings)`**

Copy the local print jobs into the external database, one copy at a time.

The lock only excludes a second copy (a double-clicked button, or two admins):
both contenders take it. It does NOT protect concurrent readers - see the hazard
note on _copyPrintJobDataToExternalDatabase.

**`getDatabase()`**

Return the peewee database object.

**`getDatabaseFileLocation()`**

Return the path of the local database file.

**`reCreateDatabase()`**

Drop all tables and create them again.

**`insertPrintJob(printJobModel)`**

Insert a new print job with its filament, costs and temperatures.

**`updatePrintJob(printJobModel, rollbackHandler=None, withTemperatures=False)`**

Update a print job, optionally with its temperatures.

**`calculatePrintJobsStatisticByQuery(tableQuery)`**

Return the statistics of the print jobs matching the table query.

**`countPrintJobsByQuery(tableQuery)`**

Return the number of print jobs matching the table query.

**`loadPrintJobsByQuery(tableQuery)`**

Return one page of print jobs matching the table query.

**`loadCalendarJobs(startDay, endDay, instanceName)`**

Jobs started from startDay to endDay (both included) and their filament in
grams.

Only the columns the calendar shows, in two queries: the full models would pull
filaments, temperatures and costs with three more queries per job.

**`loadKnownInstanceNames()`**

Distinct instance names present in the database, for the filter UI.

**`loadSelectedPrintJobs(selectedDatabaseIds)`**

Return the print jobs with the given comma-separated ids.

**`loadAllPrintJobs()`**

Return all print jobs, newest first.

**`loadPrintJob(databaseId)`**

Return a print job by id, or None if the id is invalid or unknown.

**`deletePrintJob(databaseId)`**

Delete a print job with its related rows.

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`filamentsForStatistic(filaments)`**

Filament entries of one job to count in the statistic.

Recorded jobs carry one entry per tool plus their "total"; counting both would count
everything twice. Imported jobs carry only the "total", which is then used.

</details>

### `octoprint_PrintJobHistoryExtended.WrappedLoggingHandler`

Logging handler that forwards records to another logger.

#### class `WrappedLoggingHandler`

Bases: `StreamHandler`

Stream handler that logs every record as debug message to a wrapped logger.

<details>
<summary>Methods (1)</summary>

**`emit(record)`**

Log the formatted record to the wrapped logger at debug level.

</details>

### `octoprint_PrintJobHistoryExtended`

OctoPrint-PrintJobHistoryExtended: record every print job with its details.

Stores file, duration, filament, costs, temperatures, slicer settings and a
snapshot per job, and offers statistics, a calendar, reports and exports.

#### class `PrintJobHistoryExtendedPlugin`

Bases: `PrintJobHistoryExtendedAPI`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.StartupPlugin`, `octoprint.plugin.EventHandlerPlugin`, `octoprint.plugin.SimpleApiPlugin`

OctoPrint plugin that records the print job history.

<details>
<summary>Methods (19)</summary>

**`initialize()`**

Open the database and set up the camera and dialog store after injection.

**`myInfoLogger(message)`**

Automatically log the current function details.

**`on_after_startup()`**

Clear the restart flag and look up the companion plugins after startup.

**`on_receivedActionHook(comm, line, action, *args, **kwargs)`**

Action command hook: ``pjhTakeSnapshot`` takes a snapshot, if enabled.

**`additional_permissions_hook()`**

Register the plugin's view, edit and delete permissions.

**`on_event(event, payload)`**

Track the print job lifecycle and related events.

**`on_settings_save(data)`**

Save the settings and reconnect when the database settings changed.

**`get_settings_restricted_paths()`**

Restrict the database password to admins.

**`is_api_protected()`**

Restrict the simple API to logged-in users.

**`on_api_get(request)`**

Return the default settings for the reset button; requires settings
permission.

**`get_settings_defaults()`**

Return the default plugin settings.

**`get_settings_version()`**

Return the current settings schema version.

**`on_settings_migrate(target, current)`**

Migrate the settings; version 1 moves the camera settings to the new keys.

**`get_template_configs()`**

Register the plugin's tab and settings templates.

**`is_template_autoescaped()`**

Enable autoescaping for the plugin's templates.

**`get_template_vars()`**

Expose the legacy migration state and other values to the templates.

**`get_assets()`**

Return the plugin's JavaScript and CSS assets.

**`get_update_information()`**

Provide the softwareupdate check configuration for this plugin.

**`bodysize_hook(current_max_body_sizes, *args, **kwargs)`**

Allow uploads of up to 20 MB on the plugin's upload routes.

</details>

#### class `MyHandler`

A simple handler for logging events. It runs in the listener process and
dispatches events to loggers based on the name in the received record,
which then get dispatched, by the logging system, to the handlers
configured for those loggers.

<details>
<summary>Methods (3)</summary>

**`resetTechnicalLog()`**

Clear the collected technical log.

**`getTechnicalLog()`**

Return the collected technical log.

**`handle(record)`**

Append the plugin's log records to the technical log.

</details>

#### class `MyQueueHandler`

Bases: `logging.handlers.QueueHandler`

Queue handler that hands the records on unchanged.

<details>
<summary>Methods (1)</summary>

**`enqueue(record)`**

Enqueue a record.

The base implementation uses put_nowait. You may want to override
this method if you want to use blocking, timeouts or custom queue
implementations.

</details>

### `octoprint_PrintJobHistoryExtended.api.PrintJobHistoryExtendedAPI`

Blueprint API mixin: print jobs, statistics, calendar, snapshots, database,
CSV import/export, reports and the legacy migration.

Read routes need the view permission, changes the edit, delete or settings
permission.

#### class `PrintJobHistoryExtendedAPI`

Bases: `octoprint.plugin.BlueprintPlugin`

Blueprint routes of the plugin, mixed into the plugin class.

<details>
<summary>Methods (44)</summary>

**`is_blueprint_csrf_protected()`**

Enable CSRF protection for the blueprint routes.

**`get_blueprint()`**

Blueprint as built by OctoPrint, plus a leak detector.

It only WARNS, it never closes: the CSV export streams its response after the view
has returned, so closing here would cut the download off mid-file. Connections are
released in DatabaseManager._connectionScope; this just makes a future regression
show up as a log line instead of as HTTP 500s weeks later.

**`put_confirmMessageDialog()`**

Route: `PUT /confirmMessageDialog`

Clear the pending message dialog so it is not shown again.

**`put_confirmPrintJobDialog()`**

Route: `PUT /confirmPrintJobDialog`

Clear the pending print job dialog so it is not shown again on the next page
load.

**`put_pluginDependencyCheck()`**

Route: `PUT /deactivatePluginCheck`

Turn off the plugin dependency check; requires the settings permission.

**`get_statisticByQuery()`**

Route: `GET /loadStatisticByQuery`

Return the statistics of the print jobs matching the query parameters.

**`get_compareSlicerSettings()`**

Route: `GET /compareSlicerSettings/`

Compare the slicer settings of the given print jobs.

**`get_printjobhistoryextendedByQuery()`**

Route: `GET /loadPrintJobHistoryByQuery`

Return a page of print jobs matching the filter and sort query parameters.

**`get_printCalendar()`**

Route: `GET /loadPrintCalendar`

Return the print calendar data of the requested period.

**`get_printJob(databaseId)`**

Route: `GET /loadPrintJob/<int:databaseId>`

Return one print job as JSON.

**Parameters**

- `databaseId`: Id of the print job.

**`get_printjob_reprintable(databaseId)`**

Route: `GET /printJobReprintable/<int:databaseId>`

Return whether the print job's file still exists and can be printed again.

**Parameters**

- `databaseId`: Id of the print job.

**`put_select_printjob(databaseId)`**

Route: `PUT /selectPrintJobForPrint/<int:databaseId>`

Select the print job's file for printing; 404 if the job is gone.

**Parameters**

- `databaseId`: Id of the print job.

**`delete_printjob(databaseId)`**

Route: `DELETE /removePrintJob/<int:databaseId>`

Delete a print job with its snapshot; requires the delete permission.

**Parameters**

- `databaseId`: Id of the print job.

**`put_printjob(databaseId)`**

Route: `PUT /storePrintJob/<databaseId>`

Update a print job from the request body; requires the edit permission.

**Parameters**

- `databaseId`: Id of the print job.

**`put_forceCloseEditDialog()`**

Route: `PUT /forceCloseEditDialog`

Tell all browsers to close the print job edit dialog.

**`get_snapshot(snapshotFilename)`**

Route: `GET /printJobSnapshot/<string:snapshotFilename>`

Return a snapshot image.

**Parameters**

- `snapshotFilename`: Name of the snapshot.

**`put_snapshot(snapshotFilename)`**

Route: `PUT /takeSnapshot/<string:snapshotFilename>`

Take a new snapshot with the camera.

**Parameters**

- `snapshotFilename`: Name of the snapshot.

**`post_snapshot(snapshotFilename)`**

Route: `POST /upload/snapshot/<string:snapshotFilename>`

Store an uploaded image as snapshot.

**Parameters**

- `snapshotFilename`: Name of the snapshot.

**`delete_snapshot(snapshotFilename)`**

Route: `DELETE /deleteSnapshotImage/<string:snapshotFilename>`

Delete a snapshot image; requires the delete permission.

**Parameters**

- `snapshotFilename`: Name of the snapshot.

**`get_download_database()`**

Route: `GET /downloadDatabase`

Download the local SQLite database file; requires the settings permission.

**`delete_database()`**

Route: `DELETE /deleteDatabase`

Delete and recreate the database; requires the settings permission.

**`put_test_database_connection()`**

Route: `PUT /testDatabaseConnection`

Test the given external database connection settings.

**`get_database_metadata()`**

Route: `GET /loadDatabaseMetaData`

Return the database metadata; requires the settings permission.

**`post_copy_database()`**

Route: `POST /copyDatabase`

Copy the print job data to the external database given in the request.

**`put_upgrade_database_scheme()`**

Route: `PUT /upgradeDatabaseScheme`

Upgrade the database schema to the current version.

**`put_create_database_backup()`**

Route: `PUT /createDatabaseBackup`

Create a backup of the local database.

**`get_download_database_backup(backupFileName)`**

Route: `GET /downloadDatabaseBackup/<string:backupFileName>`

Download a database backup file; the name may not leave the backup folder.

**Parameters**

- `backupFileName`: Name of the backup file.

**`get_export_database_dump()`**

Route: `GET /exportDatabaseDump`

Download a dump of the external MySQL database.

**`get_known_instances()`**

Route: `GET /loadKnownInstances`

Return the instance names in the database and the current instance's name.

**`get_exportPrintJobHistoryData(exportType)`**

Route: `GET /exportPrintJobHistory/<string:exportType>`

Export the print jobs matching the query as file.

**Parameters**

- `exportType`: Export format such as CSV.

**`get_sampleCSV()`**

Route: `GET /sampleCSV`

Download a sample CSV file for the import.

**`post_csvUpload()`**

Route: `POST /importCSV`

Import print jobs from an uploaded CSV file.

**`exportPrintHistoryData()`**

Read the jobs of the old PrintHistory plugin's database (route disabled).

**`get_createSinglePrintJobReport(databaseId)`**

Route: `GET /singlePrintJobReport/<databaseId>`

Render the report of one print job from the report template.

**Parameters**

- `databaseId`: Id of the print job.

**`get_createMultiPrintJobReport()`**

Route: `GET /multiPrintJobReport`

Render the report of several print jobs from the report template.

**`post_uploadPrintJobReportTemplate(reportType)`**

Route: `POST /uploadPrintJobReport/<reportType>`

Upload a custom report template.

**Parameters**

- `reportType`: Report kind (single or multi job).

**`get_download_printJobReportTemplate(reportType)`**

Route: `GET /downloadPrintJobReportTemplate/<reportType>`

**Parameters**

- `reportType`: single or multi


**Returns:**

**`put_resetPrintJobReportTemplate(reportType)`**

Route: `PUT /resetPrintJobReportTemplate/<reportType>`

Reset a report template to the default.

**Parameters**

- `reportType`: Report kind (single or multi job).

**`get_legacyMigrationStatus()`**

Route: `GET /legacyMigrationStatus`

Return the state of the migration from the legacy PrintJobHistory plugin.

**`get_legacyDatabasePreview()`**

Route: `GET /legacyDatabasePreview`

Return a preview of the legacy plugin's database.

**`get_legacySettingsComparison()`**

Route: `GET /legacySettingsComparison`

Compare the legacy plugin's settings with the current ones.

**`put_migrateFromLegacy()`**

Route: `PUT /migrateFromLegacy`

Migrate the data from the legacy plugin's database.

**`put_applyLegacySettings()`**

Route: `PUT /applyLegacySettings`

Apply the selected settings of the legacy plugin.

**`put_undoLegacyMigration(undoKind)`**

Route: `PUT /undoLegacyMigration/<undoKind>`

Undo the legacy migration of the database or the settings.

**Parameters**

- `undoKind`: ``database`` or ``settings``.

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`resolvedInside(path, folder)`**

Return path resolved to an absolute path if it lies inside folder, else None.

</details>

### `octoprint_PrintJobHistoryExtended.api.TransformPrintJob2JSON`

Convert print job models to JSON-ready dicts for the UI and exports.

#### Functions

<details>
<summary>Functions (3)</summary>

**`transformPrintJobModel(job, fileManager, deleteDateTimeFromDict=True)`**

Return a print job model as JSON-ready dict, notes cleaned.

**Parameters**

- `job`: Print job model.
- `fileManager`: OctoPrint's file manager, to check the file.
- `deleteDateTimeFromDict`: Drop the datetime fields.

**`transformAllPrintJobModels(allJobsModels, fileManager, deleteDateTimeFromDict=True)`**

Return a list of print job models as JSON-ready dicts.

**`convertMM2M(value)`**

Convert millimetres to metres; an empty string for no float value.

</details>

### `octoprint_PrintJobHistoryExtended.api.TransformSlicerSettings2JSON`

Convert slicer settings compare results to JSON.

#### Functions

<details>
<summary>Functions (1)</summary>

**`transformSlicerSettingsCompareResult(compareResult)`**

Return a slicer settings compare result as JSON string.

</details>

### `octoprint_PrintJobHistoryExtended.api`

Blueprint API of the plugin and the JSON transformations it uses.

### `octoprint_PrintJobHistoryExtended.common.CSVExportImporter`

Export print jobs to CSV and import them back.

Each column has a formatter/parser that turns a model field into CSV text and
parses it back into the model.

#### class `CSVColumn`

A CSV column: model field, label, description and its formatter/parser.

<details>
<summary>Methods (2)</summary>

**`getCSV(printJobModel)`**

Return the column value of a print job as CSV text.

**`parseAndAssignFieldValue(fieldValue, printJobModel, errorCollection, lineNumber)`**

Parse a CSV value and assign it to the print job; errors go to the
collection.

</details>

#### class `DefaultCSVFormattorParser`

Formatter/parser for plain text and number fields.

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

Return the field of a print job as CSV text, or "-" if it is missing.

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

Parse a CSV value and set the field of the print job.

Parse errors are added to ``errorCollection`` with the line number.

</details>

#### class `PrintStatusCSVFormattorParser`

Formatter/parser for the print status field.

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

Return the field of a print job as CSV text, or "-" if it is missing.

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

Parse a CSV value and set the field of the print job.

Parse errors are added to ``errorCollection`` with the line number.

</details>

#### class `DateTimeCSVFormattorParser`

Formatter/parser for date and time fields.

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

Return the field of a print job as CSV text, or "-" if it is missing.

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

Parse a CSV value and set the field of the print job.

Parse errors are added to ``errorCollection`` with the line number.

</details>

#### class `DurationCSVFormattorParser`

Formatter/parser for durations.

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

Return the field of a print job as CSV text, or "-" if it is missing.

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

Parse a CSV value and set the field of the print job.

Parse errors are added to ``errorCollection`` with the line number.

</details>

#### class `TemperaturCSVFormattorParser`

Formatter/parser for the bed and tool temperatures (``sensor:value`` pairs).

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

Return the field of a print job as CSV text, or "-" if it is missing.

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

Parse a CSV value and set the field of the print job.

Parse errors are added to ``errorCollection`` with the line number.

</details>

#### class `FilamentCSVFormattorParser`

Formatter/parser for filament fields of the total filament model.

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

Return the field of a print job as CSV text, or "-" if it is missing.

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

Parse a CSV value and set the field of the print job.

Parse errors are added to ``errorCollection`` with the line number.

</details>

#### class `CostsCSVFormattorParser`

Formatter/parser for cost fields.

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

Return the field of a print job as CSV text, or "-" if it is missing.

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

Parse a CSV value and set the field of the print job.

Parse errors are added to ``errorCollection`` with the line number.

</details>

#### Functions

<details>
<summary>Functions (3)</summary>

**`parseCSVDateTime(text)`**

Parse a CSV date or timestamp into a datetime.

Reads ISO 8601 (``2019-12-19 10:07``, also with ``T`` or seconds) and the
older ``19.12.2019 10:07`` / ``19.12.2019``. A date alone means midnight.

**`transform2CSV(allJobsDict)`**

Return the given print jobs as CSV text, header line first.

**`parseCSV(csvFile4Import, updateParsingStatus, errorCollection, logger, deleteAfterParsing=True)`**

Parse a CSV file into print job models.

**Parameters**

- `csvFile4Import`: Path of the CSV file.
- `updateParsingStatus`: Callback that reports the progress.
- `errorCollection`: List that collects parse errors.
- `logger`: Logger.
- `deleteAfterParsing`: Delete the file when done.

</details>

### `octoprint_PrintJobHistoryExtended.common.CameraSettingsMigration`

Migrate the old camera snapshot settings to the current keys.

#### Functions

<details>
<summary>Functions (1)</summary>

**`translateCameraSettings(values)`**

Returns the settings with the obsolete camera keys replaced by
SETTINGS_KEY_IMAGE_SOURCE.

Settings without any obsolete key come back as the very same object, so callers can
tell "nothing to do" from a translation. An image source that is already present wins
over the one derived from the old keys.

The result mirrors what the old keys effectively did: with both a camera trigger and
the thumbnail switched on, the preference decided.

</details>

### `octoprint_PrintJobHistoryExtended.common.DateTimeUtils`

Date and time helpers.

#### Functions

<details>
<summary>Functions (1)</summary>

**`calcDurationInSeconds(endDateTime, startDateTime)`**

Return the seconds between two datetimes.

</details>

### `octoprint_PrintJobHistoryExtended.common.NoteSanitizer`

Cleans the HTML of a rich-text note before it is stored or sent to the browser.

Only the formatting the note editor (Quill) produces is kept: paragraphs, bold, italic,
underline, strike, colours, lists and links to web and mail addresses. Scripts, event
handlers, images, frames and every other tag or attribute are removed.

#### Functions

<details>
<summary>Functions (2)</summary>

**`normalizeLinkUrl(url)`**

A link without a scheme points to another site, never to the OctoPrint page.

**`sanitizeNoteHtml(html)`**

The note HTML with only the editor's formatting; None stays None.

</details>

### `octoprint_PrintJobHistoryExtended.common.PendingDialogStore`

Remembers the print job whose edit dialog is still to be shown after a print.

Kept in a small file in the plugin data folder instead of config.yaml: every write there
changes OctoPrint's config hash, and open browsers then ask for a page reload on their
next reconnect.

#### class `PendingDialogStore`

Remember the print job whose dialog is still to be shown, across restarts.

<details>
<summary>Methods (3)</summary>

**`get()`**

The id of the job waiting for its dialog, or None.

**`set(databaseId)`**

Store the id of the job whose dialog is pending.

**`clear()`**

Forget the pending dialog.

</details>

### `octoprint_PrintJobHistoryExtended.common.PrintCalendar`

Day-by-day view of the print history for the calendar tab.

Days are the server's local calendar days of the print start, the same clock the job
table shows. Pure functions, so the aggregation is tested without a database.

#### Functions

<details>
<summary>Functions (9)</summary>

**`parseDay(text)`**

The date of a "YYYY-MM-DD" text; ValueError for anything else.

**`dayKey(value)`**

Return the calendar day key of a datetime.

**`dayRange(startDay, endDay)`**

Start of the first day and start of the day after the last, as datetimes.

**`checkSpan(startDay, endDay, maxDays)`**

ValueError unless the last day is not before the first and the span fits.

**`normalizeStatus(status)`**

Success and canceled as they are, anything else counts as failed (like the
table).

**`jobEntry(job, weight=None)`**

What the calendar needs of one job: no notes, images or slicer settings.

**`emptySummary()`**

Return a day summary with all counts and the duration at zero.

**`daySummaries(jobs, weights)`**

Per day: prints by status, print time (seconds) and filament (grams).

jobs are the models of jobEntry, weights maps a databaseId to its grams.

**`totals(summaries)`**

The summaries of all days added up.

</details>

### `octoprint_PrintJobHistoryExtended.common.PrintJobUtils`

Helpers to locate a print job's file and check whether it can be printed again.

#### Functions

<details>
<summary>Functions (4)</summary>

**`isPlaceholderFilePath(filePath)`**

Return whether the file path is empty or the placeholder for an unknown file.

**`fileOriginOrLocal(fileOrigin)`**

Return the file origin, or local storage when it is not set.

**`isPrinterHosted(fileOrigin)`**

Return whether the file lives on the printer rather than in local storage.

**`isPrintJobReprintable(fileManager, fileOrigin, filePathName, fileName, logger=None)`**

Check whether a print job's file still exists and can be selected for printing.

**Returns:** A dict with ``isRePrintable``, the full file location and a reason.

</details>

### `octoprint_PrintJobHistoryExtended.common.PrinterFileSlicerSettings`

Read slicer settings from files stored on the printer, including 3MF archives.

#### Functions

<details>
<summary>Functions (3)</summary>

**`resolvePrinterFilePath(fileExists, path)`**

Return the existing path of a printer file, trying 3MF suffixes too, or None.

**`selectPlateGcode(memberNames, plate)`**

Return the archive member with the G-code of a plate, or the only one, or None.

**`readSlicerSettingsFromStream(stream, plate, slicerSettingsExpressions, logger)`**

Return the slicer settings text of a G-code or 3MF stream, or None.

</details>

### `octoprint_PrintJobHistoryExtended.common.ResetAbleLogFileHandler`

Log file handler for the technical log of a single print.

#### class `ResetAbleLogFileHandler`

Bases: `logging.FileHandler`

File handler that captures one logger's records while logging is started.

<details>
<summary>Methods (5)</summary>

**`emit(record)`**

Write the record if logging is started and it comes from the captured
logger.

**`startLogging()`**

Start capturing records.

**`stopLogging()`**

Stop capturing records.

**`resetLog()`**

Delete the log file to start the log over.

**`readLogContent()`**

Return the content of the log file, or an empty string if there is none.

</details>

### `octoprint_PrintJobHistoryExtended.common.SettingsKeys`

Keys of the plugin settings and their fixed values.

#### class `SettingsKeys`

Constants for the plugin's settings keys and values.

### `octoprint_PrintJobHistoryExtended.common.SlicerSettingsParser`

Extract slicer settings from the comments of a G-code file.

#### class `SlicerSettings`

Extracted slicer settings, as text and as key/value dict.

<details>
<summary>Methods (3)</summary>

**`isKeyAlreadyExtracted(key)`**

Return whether a setting key was already extracted.

**`addKeyValueSetting(key, value)`**

Store a setting value.

**`addKeyValueSettingsAsText(settingsText)`**

Append text to the settings text.

</details>

#### class `SlicerSettingsParser`

Parse slicer settings from the head and tail comments of a G-code file.

<details>
<summary>Methods (3)</summary>

**`extractSlicerSettings(gcodeFilePath, slicerSettingsExpressions)`**

Extract the slicer settings matching the expressions from a G-code file.

**`extractSlicerSettingsFromHandle(fileHandle, slicerSettingsExpressions)`**

Extract the slicer settings matching the expressions from an open G-code
file.

**`nextReversedLine(fileHandle, lastTopFilePosition)`**

Read the line before the current position, for reading the file backwards.

**Returns:** The line as bytes; empty at the start or at ``lastTopFilePosition``.

</details>

### `octoprint_PrintJobHistoryExtended.common.StringUtils`

String, number and duration conversion helpers.

#### Functions

<details>
<summary>Functions (18)</summary>

**`multiple_replace(text, adict)`**

Replace every key of ``adict`` found in ``text`` with its value in one pass.

**`secondsToText(secs)`**

Return a number of seconds as compact text such as ``1d2h3m4s``.

**`durationToSeconds(duration)`**

Parse a duration such as ``1d2h3m4s`` into seconds, or None if it does not
match.

**`formatTimeDelta(tdelta, fmt='{D:02}d {H:02}h {M:02}m {S:02}s', inputtype='timedelta')`**

Format a timedelta with the ``{D}``, ``{H}``, ``{M}`` and ``{S}`` fields of
``fmt``.

Returns an empty string if ``tdelta`` is not a timedelta.

**`compactTimeDeltaFormatter(tdelta, inputtype='timedelta')`**

Format a timedelta compactly, leaving out leading zero units.

Returns an empty string if ``tdelta`` is not a timedelta.

**`transformToDateTimeOrNone(dateTimeString)`**

Parse ``dd.mm.yyyy`` or ``dd.mm.yyyy HH:MM`` into a datetime, or None if empty.

**`formatFloatSave(pattern, value, defaultString)`**

Format a float with ``pattern``; ``defaultString`` for anything else.

**`isEmpty(value)`**

Return whether a value is None or only whitespace.

**`isNotEmpty(value)`**

Return whether a value has non-whitespace content.

**`transformToFloatOrNone(floatValue)`**

Return the value as float, or None if it is empty or not a number.

**`transformToFloatOrZero(floatValue)`**

Return the value as float, or 0.0 if it is empty or not a number.

**`transformToIntOrNone(intValue)`**

Return the value as int, or None if it is empty or not a number.

**`shortenInTheMiddle(text, maxBytes, noteTemplate='[... {omitted} bytes left out ...]\n')`**

Cut a text to at most ``maxBytes`` UTF-8 bytes by leaving out its middle.

The left-out part is replaced by ``noteTemplate`` with the number of bytes.

**`get_formatted_size(num)`**

Formats the given byte count as a human readable rounded size expressed in the most
pressing unit among B(ytes), K(ilo)B(ytes), M(ega)B(ytes), G(iga)B(ytes) and
T(era)B(ytes), with one decimal place.

Based on http://stackoverflow.com/a/1094933/2028598

**Parameters**

- `num` (int): The byte count to format

**Returns:** string: The formatted byte count.

**`to_bytes(s_or_u, encoding='utf-8', errors='strict')`**

Make sure ``s_or_u`` is a bytestring.

**`to_unicode(s_or_u, encoding='utf-8', errors='strict')`**

Make sure ``s_or_u`` is a unicode string.

**`to_native_str(s_or_u)`**

Make sure ``s_or_u`` is a 'str'.

**`printMethodeFromClass(myclass)`**

Print the names of the methods of a class (debugging aid).

</details>

### `octoprint_PrintJobHistoryExtended.common`

Shared helpers: CSV import/export, parsing, formatting and settings keys.

### `octoprint_PrintJobHistoryExtended.models.BaseModel`

Base class of the plugin's database models.

#### class `BaseModel`

Bases: `Model`

Base model with an auto id and a creation time; tables get the ``pjh_`` prefix.

#### Functions

<details>
<summary>Functions (1)</summary>

**`make_table_name(model_class)`**

Return the table name of a model: ``pjh_`` plus the lower-case class name.

</details>

### `octoprint_PrintJobHistoryExtended.models.CostModel`

Database model of the costs of a print job.

#### class `CostModel`

Bases: `BaseModel`

Costs of a print job: filament, electricity, printer wear and other costs.

#### Functions

<details>
<summary>Functions (2)</summary>

**`costParts(costModel)`**

The stored values of the cost parts, None where a part is empty.

**`sumOfCostParts(costModel)`**

totalCosts as the sum of the cost parts; empty or unreadable parts count as
zero.

</details>

### `octoprint_PrintJobHistoryExtended.models.FilamentModel`

Database model of the filament use of a print job.

#### class `FilamentModel`

Bases: `BaseModel`

Filament used by one tool of a print job, or the total (tool id ``total``).

### `octoprint_PrintJobHistoryExtended.models.PluginMetaDataModel`

Database model of the plugin's metadata, such as the schema version.

#### class `PluginMetaDataModel`

Bases: `BaseModel`

A key/value pair of plugin metadata, such as plugin and schema version.

### `octoprint_PrintJobHistoryExtended.models.PrintJobModel`

Database model of a print job.

#### class `PrintJobModel`

Bases: `BaseModel`

A print job: file, user, times, status, notes, snapshot and settings.

Filament, costs and temperatures are separate models linked to it.

<details>
<summary>Methods (7)</summary>

**`getCosts()`**

Return the cost model, loading it from the database if needed.

**`setCosts(costModel)`**

Link a cost model to this print job.

**`addFilamentModel(filamentModel)`**

Link a filament model to this print job, keyed by its tool id.

**`getFilamentModels(withoutTotal=False)`**

Return the filament models; with ``withoutTotal`` without the total.

**`getFilamentModelByToolId(toolId)`**

Return the filament model of a tool id, or None.

**`addTemperatureModel(temperatureModel)`**

Link a temperature model to this print job.

**`getTemperatureModels()`**

Return the temperature models, loaded once from the database.

</details>

### `octoprint_PrintJobHistoryExtended.models.PrintJobSpoolMapModel`

Database model linking print jobs to SpoolManager spools.

#### class `PrintJobSpoolMapModel`

Bases: `BaseModel`

Link of a print job to a SpoolManager spool it used.

### `octoprint_PrintJobHistoryExtended.models.TemperatureModel`

Database model of the temperatures of a print job.

#### class `TemperatureModel`

Bases: `BaseModel`

Print temperature of one sensor of a print job (the target held longest).

### `octoprint_PrintJobHistoryExtended.models`

Peewee database models of the plugin.

### `octoprint_PrintJobHistoryExtended.services.PrintJobService`

Create, save and load print jobs.

#### class `PrintJobService`

Create, save and load print jobs through the database manager.

<details>
<summary>Methods (3)</summary>

**`createWithDefaults()`**

Return a new print job with an empty total filament model.

**`savePrintJob(printJobModel)`**

Insert a new print job or update an existing one.

**`loadPrintJob(databaseId)`**

Return a print job by id, or None.

</details>

### `octoprint_PrintJobHistoryExtended.services.SlicerSettingsService`

Compare the slicer settings of print jobs.

#### class `SlicerSettingsService`

Compare the slicer settings of several print jobs and mark the differences.

<details>
<summary>Methods (3)</summary>

**`compareSlicerSettings(slicerSettingsJobList, slicerSettingsExpressions)`**

Compare the slicer settings of the given jobs, limited to the expressions.

**`parseKeyValues(jobSettings, allKeys)`**

Parse ``key = value`` lines of a job's settings and collect all keys.

**`markDiff(allKeys, slicerSettingsJobList)`**

Build the compare result: every key with the values per job and a diff flag.

</details>

### `octoprint_PrintJobHistoryExtended.services`

Services with the print job and slicer settings logic.

## JavaScript

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-APIClient.js`

REST client for the Print Job History Extended blueprint routes.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `PrintJobHistoryExtendedAPIClient(pluginId, baseUrl)`

Builds the plugin's URLs and calls its blueprint routes.

**Parameters**

- `pluginId` (string): Plugin identifier.
- `baseUrl` (string): OctoPrint's base URL.

<details>
<summary>Members (35)</summary>

**`_buildRequestQuery(data)`**

Build a URL query string from a data object; a string is returned as-is.

**Parameters**

- `data` (Object|string): Query values.

**Returns (string):** Query string.

**`_addApiKeyIfNecessary(urlContext)`**

Append the UI API key to a URL, if there is one.

**Parameters**

- `urlContext` (string): URL.

**Returns (string):** URL with the API key.

**`getDownloadDatabaseUrl()`**

URL to download the SQLite database file.

**Returns (string):** URL, with the API key when the UI uses one.

**`getSampleCSVUrl()`**

URL of a sample CSV file with every column.

**Returns (string):** URL, with the API key when the UI uses one.

**`getDatabaseBackupDownloadUrl(backupFileName)`**

URL to download a database backup.

**Parameters**

- `backupFileName` (string): Backup file name.

**Returns (string):** URL, with the API key when the UI uses one.

**`getDatabaseDumpExportUrl()`**

URL to export a dump of the database.

**Returns (string):** URL, with the API key when the UI uses one.

**`getExportUrl(exportType)`**

URL to export the print jobs.

**Parameters**

- `exportType` (string): Export format, `CSV`.

**Returns (string):** URL, with the API key when the UI uses one.

**`getSnapshotUrl(snapshotFilename)`**

URL of a print job image.

**Parameters**

- `snapshotFilename` (string): Image name of the job.

**Returns (string):** URL, with the API key when the UI uses one.

**`callCreateSingleReportUrl(databaseId)`**

URL of the report of one print job.

**Parameters**

- `databaseId` ((number|string)): Job id, or `sample`.

**Returns (string):** URL, with the API key when the UI uses one.

**`callCreateMultiReportUrl(tableQuery)`**

URL of the report of several print jobs.

**Parameters**

- `tableQuery` ((Object|string)): Table query, or `sample`.

**Returns (string):** URL, with the API key when the UI uses one.

**`getPrintJobReportTemplateUrl(reportType)`**

URL to download a report template.

**Parameters**

- `reportType` (string): `single` or `multi`.

**Returns (string):** URL, with the API key when the UI uses one.

**`uploadSnapshotUrl(snapshotFilename)`**

URL to upload a print job image.

**Parameters**

- `snapshotFilename` (string): Image name of the job.

**Returns (string):** URL, with the API key when the UI uses one.

**`callLoadPrintJobsByQuery(tableQuery, responseHandler)`**

Loads one page of print jobs.

**Parameters**

- `tableQuery` (Object): Paging, sorting and filter of the table.
- `responseHandler` (function(Object)): Gets the answer.

**`callLoadPrintCalendar(params, responseHandler, errorHandler)`**

Loads the print calendar of some days.

**Parameters**

- `params` (Object): mode (`jobs` or `days`), startDay and endDay (`YYYY-MM-DD`), instanceName.
- `responseHandler` (function(Object)): Gets the answer.
- `[errorHandler]` (Function): Called when the request fails.

**`callLoadPrintJob(databaseId, responseHandler, errorHandler)`**

Loads one whole print job, as the edit dialog needs it.

**Parameters**

- `databaseId` (number): Database id of the job.
- `responseHandler` (function(Object)): Gets the job.
- `[errorHandler]` (Function): Called when the request fails (404: the job is gone).

**`callLoadStatisticsByQuery(tableQuery, responseHandler)`**

Loads the statistics of the jobs matching the table query.

**Parameters**

- `tableQuery` (Object): Filter of the table.
- `responseHandler` (function(Object)): Gets the answer.

**`callCompareSlicerSettings(selectedJobDatabaseIds, responseHandler)`**

Loads the slicer settings of several jobs side by side.

**Parameters**

- `selectedJobDatabaseIds` (string): Job ids, comma separated.
- `responseHandler` (function(Object)): Gets the answer.

**`callDeleteDatabase(responseHandler)`**

Deletes the database (a new, empty one is created).

**Parameters**

- `responseHandler` (function(Object)): Gets the answer.

**`callTestDatabaseConnection(databaseSettings, responseHandler, errorHandler)`**

Tests the connection to an external database.

**Parameters**

- `databaseSettings` (Object): Connection settings.
- `responseHandler` (function(Object)): Gets the answer.
- `[errorHandler]` (function()): Called when the request fails.

**`callLoadDatabaseMetaData(responseHandler)`**

Loads scheme version and job counts of the databases.

**Parameters**

- `responseHandler` (function(Object)): Gets the answer.

**`callCopyDatabase(databaseSettings, responseHandler, errorHandler)`**

Copies the local database into an external one.

**Parameters**

- `databaseSettings` (Object): Connection settings.
- `responseHandler` (function(Object)): Gets the answer.
- `[errorHandler]` (function()): Called when the request fails.

**`callCreateDatabaseBackup(responseHandler, errorHandler)`**

Creates a backup of the local database without upgrading it.

**Parameters**

- `responseHandler` (function(Object)): Gets the answer.
- `[errorHandler]` (function()): Called when the request fails.

**`callUpgradeDatabaseScheme(responseHandler, errorHandler)`**

Upgrades the scheme of the database in use.

**Parameters**

- `responseHandler` (function(Object)): Gets the answer.
- `[errorHandler]` (function()): Called when the request fails.

**`callLoadKnownInstances(responseHandler, errorHandler)`**

Loads the instance names stored in the database.

**Parameters**

- `responseHandler` (function(Object)): Gets the answer.
- `[errorHandler]` (function()): Called when the request fails.

**`callStorePrintJob(databaseId, printJobItem, responseHandler)`**

Creates or updates a print job.

**Parameters**

- `databaseId` ((number|string)): Job id.
- `printJobItem` (Object): Job data.
- `responseHandler` (function(Object)): Gets the answer.

**`callRemovePrintJob(databaseId, responseHandler)`**

Deletes a print job.

**Parameters**

- `databaseId` (number): Job id.
- `responseHandler` (function(Object)): Gets the answer.

**`callLoadPrintJobReprintable(databaseId, responseHandler, errorHandler)`**

Asks whether the job's file can still be selected for printing.

**Parameters**

- `databaseId` (number): Job id.
- `responseHandler` (function(Object)): Gets the answer.
- `[errorHandler]` (function()): Called when the request fails.

**`callSelectPrintJobForPrinting(databaseId, responseHandler, errorHandler)`**

Selects the job's file for printing.
A failed selection answers with an error status, not with 200: the dialog closes on
success, so treating a failure as success would throw away unsaved edits.

**Parameters**

- `databaseId` (number): Job id.
- `responseHandler` (function(Object)): Gets the answer.
- `[errorHandler]` (function()): Called when the request fails.

**`callConfirmMessageDialog()`**

Marks the message dialog as confirmed.

**`callConfirmPrintJobDialog()`**

Marks the dialog shown after a print as seen, so it does not come back.

**`callDeactivatePluginCheck()`**

Turns the optional plugin check off.

**`callResetPrintJobReportTemplate(reportType, responseHandler)`**

Resets a report template to the default.

**Parameters**

- `reportType` (string): `single` or `multi`.
- `responseHandler` (function(Object)): Gets the answer.

**`callTakeSnapshot(snapshotFilename, responseHandler)`**

Takes a webcam snapshot for a job now.

**Parameters**

- `snapshotFilename` (string): Image name of the job.
- `responseHandler` (function(Object)): Gets the answer.

**`callDeleteSnapshotImage(snapshotFilename, responseHandler)`**

Deletes the image of a job.

**Parameters**

- `snapshotFilename` (string): Image name of the job.
- `responseHandler` (function(Object)): Gets the answer.

**`callForceCloseEditDialog(responseHandler)`**

Tells the server the edit dialog shown after a print was closed.

**Parameters**

- `responseHandler` (function(Object)): Gets the answer.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-Calendar.js`

Date and layout helpers of the print calendar.
Pure functions, so they also run under Node for the tests; exported as
`PrintJobHistoryExtendedCalendar` in the browser and as a CommonJS module.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (18)</summary>

**`pad(value)`**

Pad a number below ten with a leading zero.

**Parameters**

- `value` (number): Number to pad.

**Returns (string):** Two-digit number.

**`dayKey(date)`**

"YYYY-MM-DD" of a local date, the key the server uses for a day.

**`keyDate(key)`**

The local date of a day key.

**`tableDate(key)`**

A day key as the job table's date filter writes it ("dd.mm.yyyy").

**`firstDayOfWeek(localeFirstDay)`**

0 = Sunday ... 6 = Saturday, from the language; Monday when unknown.

**`rotateWeekdays(names, firstDay)`**

Weekday names given Sunday first (as moment has them), starting at firstDay.

**`monthWeeks(year, month, firstDay, today)`**

The whole weeks a month (0-11) touches; each day with its key and day number,
and whether it lies in the month and is today.

**`weeksRange(weeks)`**

First and last day key shown by the weeks.

**`yearMonths(year, firstDay, today)`**

The twelve months of a year for the overview: leading blanks up to the first
weekday, then the days with their key and whether they are today or still to come.

**`heatLevel(count)`**

Shade of a day in the year view: 0 none, 1 one, 2 two or three, 3 four or five, 4 more.

**`fileLabel(fileName)`**

The file name without folders and without the g-code extensions.

**`jobsByDay(jobs)`**

Jobs by day key, in the order given (the server sorts them by start).

**`dayChips(jobs, max)`**

The first chips of a day and how many more prints the day has.

**`monthTotals(days, year, month)`**

The day summaries of one month (0-11) added up; the month view also loads the
days of the neighbouring months that fill its first and last week.

**`successRate(summary)`**

Successful share in whole percent, null without prints.

**`durationText(seconds)`**

"1 h 04 min", "26 min"; seconds below a minute count as 0 min.

**`numberText(value, digits, locale)`**

Format a number with a fixed number of decimals, using a cached format.

**Parameters**

- `value` (number): Number.
- `digits` (number): Number of decimals.
- `[locale]` (string): Locale tag; underscores are allowed.

**Returns (string):** Formatted number.

**`weightText(grams, locale)`**

Filament in grams up to a kilogram, then in kilograms.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-CalendarView.js`

The "Calendar" sub-tab: month and year view of the print history and the dialog
listing the prints of one day.

Author: Ajimaru
License: AGPLv3

#### `PrintJobHistoryExtendedCalendarView(options)`

State and actions of the calendar, bound below the plugin's view model as `calendar`.

**Parameters**

- `options` (Object): What the calendar needs from the plugin's view model.
- `options.apiClient` (Object): The plugin's API client.
- `options.instanceName` (Function): Observable with the instance filter (`all` or a name).
- `options.changeInstance` (Function): Sets the instance filter for table and calendar.
- `options.knownInstanceNames` (Function): Observable array of the instances in the database.
- `options.openJob` (function(number, Function)): Opens a job's dialog, then calls back once it is closed.
- `options.showDayInJobList` (function(string)): Shows one day ("YYYY-MM-DD") in the job table.
- `options.dayDialogSelector` (string): Selector of the day dialog.

<details>
<summary>Members (23)</summary>

**`firstDay()`**

Return the first day of the week of the current locale.

**Returns (number):** Weekday index.

**`statusText(status)`**

Return the translated text of a print status.

**Parameters**

- `status` (string): Print status.

**Returns (string):** Status text.

**`dayTitle(key)`**

Return the long title of a calendar day.

**Parameters**

- `key` (string): Day key.

**Returns (string):** Title such as "Monday, June 1, 2026".

**`printsText(count)`**

Return the translated number of prints.

**Parameters**

- `count` (number): Number of prints.

**Returns (string):** Text such as "3 prints".

**`summaryItems(total, failedTogether)`**

The figures of the summary line: a bold value and the text after it.

**`chip(job)`**

Build the calendar chip of a print job.

**Parameters**

- `job` (Object): Print job of the calendar data.

**Returns (Object):** Chip data.

**`load()`**

Loads what the current view shows; nothing while the sub-tab is not on screen.

**`shown()`**

The sub-tab came into view.

**`hidden()`**

The sub-tab left the view.

**`move(step)`**

Move the calendar by a number of months or years, depending on the view.

**Parameters**

- `step` (number): Steps to move; negative goes back.

**`previous()`**

Show the previous month or year.

**`next()`**

Show the next month or year.

**`goToday()`**

Show the current month or year.

**`showMonthView()`**

Switch the calendar to the month view.

**`showYearView()`**

Switch the calendar to the year view.

**`openMonth(month)`**

From the year view to one of its months.

**`dayDialog()`**

Return the day dialog element.

**Returns (jQuery):** Dialog.

**`afterHidden(dialog, then)`**

Runs then() once the dialog is fully closed: Bootstrap 2 cannot stack modals.

**`openJob(chipItem)`**

Opens a job from a chip; a change in its dialog reloads the calendar by itself.

**`showDay(key)`**

Opens the dialog with every print of one day ("YYYY-MM-DD"); not for a day without.

**`openJobFromDay(row)`**

A print in the day dialog: its own dialog, then back to the day.

**`showDayInJobList()`**

The day of the dialog in the job table.

**`closeDay()`**

Close the day dialog.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-ComponentFactory.js`

Small UI components for Print Job History Extended: the date and time pickers.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `PrintJobComponentFactory(pluginId)`

Creates UI components bound to knockout.

**Parameters**

- `[pluginId]` (string): Plugin identifier.

<details>
<summary>Members (1)</summary>

**`createDateTimePicker(elementId, showTimePicker)`**

Turns an input inside an `input-append` block into a date (and time) picker; the
`add-on` icon next to it opens the picker.

**Parameters**

- `elementId` (string): Id of the input.
- `[showTimePicker=true]` (boolean): Pick a time as well as a date.

**Returns ({currentDateTime: Function, isEnabled: Function, datePicker: Object):** } Picker state; isEnabled(false) keeps the icon from opening it.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-EditJobDialog.js`

Edit dialog of a print job: fields, costs, note, image and the actions on the job.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `PrintJobHistoryExtendedEditDialog()`

Dialog to view and edit one print job.

<details>
<summary>Members (44)</summary>

**`canEdit()`**

Supplied by the owning view model, which is the side that knows the permission
names. Defaults to denying, so a caller that forgets it cannot leak a request.

**Returns (boolean):** Whether the user may edit print jobs.

**`_webCamSettings()`**

Return the webcam settings, from the settings view model if available.

**Returns (Object):** Webcam settings.

**`webCamStreamUrl()`**

The templates must not reach into webCamSettings directly: OctoPrint withholds the
webcam settings from a user without SETTINGS, so the object stays null for them and
every such binding throws. Knockout then abandons the rest of that subtree without
an error on the console - which took out the whole modal footer, leaving a read-only
user with a visible Save button and a Close button that did nothing.

**Returns (string):** Stream URL, empty without access.

**`webCamRotate90()`**

Whether the webcam picture is rotated by 90°.

**Returns (boolean):** Setting value.

**`webCamFlipH()`**

Whether the webcam picture is flipped horizontally.

**Returns (boolean):** Setting value.

**`webCamFlipV()`**

Whether the webcam picture is flipped vertically.

**Returns (boolean):** Setting value.

**`_reauthenticateIfNecessary(callback)`**

Ask for the password again if OctoPrint requires it, then run the callback.

**Parameters**

- `callback` (Function): Runs once authenticated.

**`_setSnapshotImageSource(snapshotUrl)`**

Show a snapshot image, bypassing the browser cache.

**Parameters**

- `snapshotUrl` (string): Image URL.

**`init(apiClient, settingsViewModel, loginState, canEdit)`**

Binds the dialog to its elements and dependencies.

**Parameters**

- `apiClient` (Object): PrintJobHistoryExtendedAPIClient.
- `settingsViewModel` (Object): OctoPrint's settings view model.
- `loginState` (Object): OctoPrint's login state view model.
- `canEdit` (function(): boolean): Whether the user may edit print jobs.

**`showPrintStatusDialog()`**

Opens the dialog to change the print result.

**`closePrintStatusDialog()`**

Closes the print result dialog.

**`selectedPrintStatus(selectedColor)`**

Sets the print result and closes the dialog.

**Parameters**

- `selectedColor` (string): `green` for success, otherwise failed.

**`showSlicerSettingsDialog()`**

Shows the job's slicer settings as text.

**`showTechnicalLogDialog()`**

Shows the job's technical log as text.

**`showMaintenanceReportDialog()`**

Shows the job's maintenance report, as text when MaintenanceManagerProPlus is loaded.

**`_maintenanceReportText(stored)`**

Return the stored maintenance report as text, formatted by
MaintenanceManagerProPlus
if its formatter is loaded and supports the report.

**Parameters**

- `stored` (string): Report as stored (JSON).

**Returns (string):** Report text; the stored value if it is not JSON.

**`updateMaintenanceReportPresent()`**

Update whether the edited job has a maintenance report.

**`_showTextAreaDialog(title, content)`**

Show a dialog with a read-only text.

**Parameters**

- `title` (string): Dialog title.
- `content` (string): Text.

**`closeTextAreaDialog()`**

Closes the text dialog.

**`isInitialized()`**

Whether init() has run.

**Returns (boolean):** True once initialized.

**`setCurrentUser(currentUser)`**

Remembers the logged-in user for new jobs.

**Parameters**

- `currentUser` (Object): User of the login state.

**`showDialog(printJobItemForEdit, closeDialogHandler, fullEditMode)`**

Opens the dialog for a job.

**Parameters**

- `printJobItemForEdit` (Object): Print job item.
- `closeDialogHandler` (function(boolean)): Called on close; true when the table should reload.
- `[fullEditMode]` (boolean): Show every field for editing.

**`calcDuration()`**

Recalculate the duration from start and end time, in full edit mode only.

**`_takeChangeSnapshot()`**

Remember the editable fields and the note, to detect changes later.

**`_serializeEditableFields()`**

Serialize the editable fields of the job, for change detection.

**Returns (?string):** Serialized fields, or null without a job.

**`_serializeNote()`**

Serialize the note, for change detection.

**Returns (?string):** Serialized note, or null without an editor.

**`hasUnsavedChanges()`**

Whether fields or note differ from when the dialog opened.

**Returns (boolean):** True with unsaved changes.

**`closeDialog()`**

///////////////////////////////////////////////////////////////////////////////////////////////// CLOSE DIALOG
Forced close, triggered by the server rather than the user. No prompt here: the
dialog is being taken away regardless, and a confirm nobody asked for would just
hang on screen.

**`abortPrintJobItem()`**

Closes the dialog, asking first when there are unsaved changes.

**`_discardChangeSnapshot()`**

Forget the remembered field and note values.

**`isEmpty(value)`**

Check whether a value is null or blank.

**Parameters**

- `value` (any): Value.

**Returns (boolean):** True if empty.

**`savePrintJobItem()`**

Stores the job and closes the dialog.

**`deletePrintJobItem()`**

Deletes the job after asking.

**`reportPrintJobItem()`**

Opens the report of the job in a new tab.

**`_refreshReprintableState()`**

Ask the server whether the edited job's file can be printed again.

**`selectForPrinting()`**

Selects the job's file for printing and closes the dialog.

**`_buildTooltipForSelection()`**

Build the tooltip of the select-file button.

**Returns (string):** Tooltip.

**`deleteImage()`**

Deletes the job's image.

**`captureImage()`**

First click shows the webcam stream, the next takes the snapshot.

**`cancelCaptureImage()`**

Leaves the webcam stream and shows the stored image again.

**`refreshSnapshotImage(snapshotFilename)`**

The image of a finished print is taken in the background and may arrive while the
dialog for that print is already open.

**Parameters**

- `snapshotFilename` (string): Image name of the job.

**`performSnapshotUpload()`**

Uploads the chosen image file for the job.

**`perform()`**

Upload the chosen image as the job's snapshot.

**`toggleFullEditMode()`**

Switches between the short and the full edit form.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-ImportDialog.js`

Dialog that follows a CSV import: progress, backups made and messages.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `PrintJobHistoryExtendedImportDialog()`

Status dialog of the CSV import.

<details>
<summary>Members (5)</summary>

**`init(apiClient)`**

Keeps the API client for later calls.

**Parameters**

- `apiClient` (Object): PrintJobHistoryExtendedAPIClient.

**`isInitialized()`**

Whether init() has run.

**Returns (boolean):** True once initialized.

**`showDialog(closeDialogHandler)`**

Opens the dialog while the import runs.

**Parameters**

- `closeDialogHandler` (function(boolean)): Called on close; true when the table should reload.

**`updateText(importData)`**

Shows a status update pushed by the server (`csvImportStatus`).

**Parameters**

- `importData` (Object): Status, line number, backup paths and messages.

**`closeDialog()`**

Closes the dialog and calls the close handler.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-LegacyMigration.js`

Migration dialog for the data and settings of the original PrintJobHistory plugin.

Author: Ajimaru
License: AGPLv3

#### `PrintJobHistoryExtendedLegacyMigration()`

Adopting the data of a previous "PrintJobHistory" install.

All state lives here rather than in the main view model: the dialog is self-contained
and only needs the plugin id to build its urls.

<details>
<summary>Members (8)</summary>

**`init(currentPluginId)`**

Keeps the plugin id for the request URLs.

**Parameters**

- `currentPluginId` (string): Plugin identifier.

**`url(path)`**

Return the URL of a plugin route.

**Parameters**

- `path` (string): Route path.

**Returns (string):** URL.

**`formatSize(bytes)`**

File size as B, KB or MB.

**Parameters**

- `bytes` (?number): Size in bytes.

**Returns (string):** Text, empty without a size.

**`loadStatus(onDone)`**

Status is also read on startup, so the banner can appear without opening the dialog.

**`showDialog()`**

Loads status and preview of the old install and opens the migration dialog.

**`migrate()`**

Copies the chosen data and settings; asks first when this install already has jobs.

**`undo(undoKind)`**

Undoes the last migration of data or settings.

**Parameters**

- `undoKind` (string): `data` or `settings`.

**`restartServer()`**

Restarts the OctoPrint server through its own system command, so the plugin reopens
the migrated database. Only this makes the copied jobs visible - the plugin holds
its database open from startup, so a swapped file stays unseen until then.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-MessageConfirmDialog.js`

Dialog for a server message that has to be confirmed once.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `PrintJobHistoryExtendedPluginMessageConfirmDialog()`

Shows a message from the server until the user confirms it.

<details>
<summary>Members (4)</summary>

**`init(apiClient)`**

Keeps the API client and the plugin settings.

**Parameters**

- `apiClient` (Object): PrintJobHistoryExtendedAPIClient.

**`isInitialized()`**

Whether init() has run.

**Returns (boolean):** True once initialized.

**`hideDialog()`**

Closes the dialog.

**`showDialog(messageConfirmData)`**

Opens the dialog; confirming tells the server not to show it again.

**Parameters**

- `messageConfirmData` (Object): Title and message.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-PluginCheckDialog.js`

Dialog that names optional plugins that are missing.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `PrintJobHistoryExtendedPluginCheckDialog()`

Hint about missing optional plugins, with a switch to turn the check off.

<details>
<summary>Members (4)</summary>

**`init(apiClient, pluginSettings)`**

Keeps the API client and the plugin settings.

**Parameters**

- `apiClient` (Object): PrintJobHistoryExtendedAPIClient.
- `pluginSettings` (Object): The plugin's settings observables.

**`isInitialized()`**

Whether init() has run.

**Returns (boolean):** True once initialized.

**`hideDialog()`**

Closes the dialog.

**`showMissingPluginsDialog(dialogMessage)`**

Opens the dialog unless it is shown already.

**Parameters**

- `dialogMessage` (string): HTML list of the missing plugins from the server.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-SettingsCompareDialog.js`

Dialog that compares the slicer settings of several print jobs.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `CompareSlicerSettingsDialog()`

Compares the slicer settings of the selected print jobs.

<details>
<summary>Members (7)</summary>

**`init(apiClient, busyIndicatorActive)`**

Keeps the API client and the busy indicator.

**Parameters**

- `apiClient` (Object): PrintJobHistoryExtendedAPIClient.
- `busyIndicatorActive` (Function): Observable shown while loading.

**`isInitialized()`**

Whether init() has run.

**Returns (boolean):** True once initialized.

**`getDiffColor(settingsJob)`**

Colour of a value: red when it differs from the first job, blue when the job lacks the key.

**Parameters**

- `settingsJob` (Object): Value with its `isDifferent` flag.

**Returns (string):** CSS colour.

**`showDialog(selectedJobIds, closeDialogHandler)`**

Loads the comparison and opens the dialog.

**Parameters**

- `selectedJobIds` (string): Job ids, comma separated.
- `closeDialogHandler` (function(boolean)): Called on close.

**`_openDialog()`**

Open the slicer settings compare dialog.

**`loadSlicerSettingsCompareResult()`**

Loads the slicer settings of the selected jobs.

**`closeDialog()`**

Closes the dialog.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-StatisticDialog.js`

Dialog with the statistics of the print jobs matching the table filter.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `StatisticDialog()`

Statistics of the shown print jobs.

<details>
<summary>Members (5)</summary>

**`init(apiClient)`**

Keeps the API client for later calls.

**Parameters**

- `apiClient` (Object): PrintJobHistoryExtendedAPIClient.

**`isInitialized()`**

Whether init() has run.

**Returns (boolean):** True once initialized.

**`showDialog(tableQuery, closeDialogHandler)`**

Loads the statistics for the table's filter and opens the dialog.

**Parameters**

- `tableQuery` (Object): Filter and timeframe of the table.
- `closeDialogHandler` (function(boolean)): Called on close.

**`loadStatistics()`**

Loads the statistics for the stored query.

**`closeDialog()`**

Closes the dialog.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended.js`

View model of Print Job History Extended: print job table, dialogs, settings and the
messages from the server.

Author: Ajimaru, based on work of OllisGit and vojtakaniok
License: AGPLv3

<details>
<summary>Members (1)</summary>

**`toFloatOrZero(floatNumber)`**

Parse a float, falling back to 0.

**Parameters**

- `floatNumber` (any): Value.

**Returns (number):** Number.

</details>

#### `PrintJobItem(data)`

One print job of the table, with observables for every field.

**Parameters**

- `data` (Object): Print job as sent by the server.

<details>
<summary>Members (2)</summary>

**`recalculateTotalCosts()`**

Recalculate the total costs from the single costs.

**`update(data)`**

Fills the observables from a server answer.

**Parameters**

- `data` (Object): Print job as sent by the server.

</details>

#### `TableAttributeVisibility()`

Which columns of the table are shown.

#### `PrintjobhistoryExtendedViewModel(parameters)`

Print job table, dialogs and the plugin's settings page.

**Parameters**

- `parameters` (Array): loginStateViewModel, settingsViewModel and accessViewModel.

<details>
<summary>Members (56)</summary>

**`permissionOf(name)`**

Return a permission of the access view model.

**Parameters**

- `name` (string): Permission name.

**Returns (Object|undefined):** Permission, or undefined if unknown.

**`hasPermission(name)`**

Check whether the user has a permission; unknown permissions count as denied.

**Parameters**

- `name` (string): Permission name.

**Returns (boolean):** True if granted.

**`canView()`**

Mirrors _canViewHistory server-side: OctoPrint has no implication between
permissions, so a holder of a write permission would otherwise be refused the
table here while the API hands it over.

**Returns (boolean):** Whether the user may see the history.

**`canEdit()`**

Whether the user may edit print jobs.

**Returns (boolean):** Permission.

**`canChangeSettings()`**

Whether the user may change OctoPrint's settings.

**Returns (boolean):** Permission.

**`startFilamentUsagePending(databaseId)`**

Never leave the spinner running forever: an older SpoolManagerExtended never
sends the usage, and a promise we cannot keep is worse than no hint at all.

**Parameters**

- `databaseId` (number): Job waiting for its filament usage.

**`stopFilamentUsagePending()`**

Stops waiting for the filament usage.

**`loadSettingsFromBrowserStore()`**

Load the table settings stored in the browser.

**`showPopUp(popupType, popupTitle, message, hide)`**

Shows a notification.

**Parameters**

- `popupType` (string): PNotify type.
- `popupTitle` (string): Title.
- `message` (string): Text.
- `[hide=false]` (boolean): Hide it after a while.

**`deleteDatabaseAction()`**

Deletes all print jobs after asking.

**`buildDatabaseSettings()`**

Collect the database settings from the dialog, so they can be tested before saving.

**Returns (Object):** Database settings from the dialog.

**`handleDatabaseMetaDataResponse(metaData, reportOutcome)`**

reportOutcome is false when the metadata is just being refreshed in the background,
so opening the settings does not leave a "Connection successful." the user never asked for.

**Parameters**

- `metaData` (Object): Scheme versions and job counts.
- `reportOutcome` (boolean): Show the connection result.

**`loadDatabaseMetaData()`**

Refreshes scheme versions and job counts in the background.

**`testDatabaseConnection()`**

Tests the external database settings from the dialog.

**`copyDatabaseAction()`**

Opens the dialog to copy the local database to the external one.

**`cancelCopyDatabaseAction()`**

Closes the copy dialog.

**`confirmCopyDatabaseAction()`**

Copies the local database to the external one.

**`downloadBackupFile(url, downloadFileName)`**

Downloads a URL as a file, rejecting on a failed or empty download.

**Parameters**

- `url` (string): Download URL.
- `downloadFileName` (string): File name to save as.

**Returns (Promise):** Resolves once the file is saved.

**`upgradeDatabaseSchemeAction()`**

A scheme upgrade rewrites the database in place, so the backup is downloaded FIRST and
the migration only starts once it is safely on disk.

**`handleUpgradeResponse(responseData)`**

Show the result of a database schema upgrade.

**Parameters**

- `responseData` (Object): Server response.

**`handleUpgradeFailure()`**

Show that the database schema upgrade failed.

**`abortWithBackupError(error)`**

Stop the upgrade because the backup failed.

**Parameters**

- `error` (string): Error text.

**`pad(value)`**

Pad a number below ten with a leading zero.

**Parameters**

- `value` (number): Number to pad.

**Returns (string):** Two-digit number.

**`loadKnownInstances()`**

Loads the instance names for the instance filter.

**`initInstanceFilter(currentInstanceName)`**

Fill the instance filter once, preselecting the current instance.

**Parameters**

- `currentInstanceName` (string): Name of this instance.

**`performCSVImportFromUpload()`**

Starts the CSV import of the chosen file.

**`sampleCSVUrl()`**

URL of the sample CSV file.

**Returns (string):** URL.

**`resetPrintJobReportTemplate(reportType)`**

Resets a report template to the default after asking.

**Parameters**

- `reportType` (string): `single` or `multi`.

**`downloadPrintJobReportTemplateUrl(reportType)`**

URL to download a report template.

**Parameters**

- `reportType` (string): `single` or `multi`.

**Returns (string):** URL.

**`performSinglePrintJobReportTemplateUploadNameFromUpload()`**

Uploads the chosen single job report template.

**`performMultiPrintJobReportTemplateUploadNameFromUpload()`**

Uploads the chosen multi job report template.

**`reportSamplePrintJobItem(reportType)`**

Opens a report rendered with sample data.

**Parameters**

- `reportType` (string): `single` or `multi`.

**`reportMultiPrintJobItem(reportAll)`**

URL of the report of all shown jobs or of the selected ones.

**Parameters**

- `[reportAll]` (string): `all` for every shown job.

**Returns (string):** URL.

**`onBeforeBinding()`**

Takes the plugin settings, initializes the dialogs and the settings reset button.

**`loadWhatThisUserMaySee()`**

Load the data the user's permissions allow.

**`onUserPermissionsChanged()`**

OctoPrint calls this whenever the current user's needs change, which includes the
moment they first arrive. The core view models (files, connection) hook it for the
same reason.

**`onAfterBinding()`**

Loads what the user may see and opens dialogs that waited for the binding.

**`onUserLoggedIn(currentUser)`**

Remembers the user for new jobs.

**Parameters**

- `currentUser` (Object): Logged-in user.

**`onUserLoggedOut()`**

Clears the table.

**`onDataUpdaterPluginMessage(plugin, data)`**

Handles the plugin messages: table reloads, edit dialog, filament usage, import status,
optional plugins and pop-ups.

**Parameters**

- `plugin` (string): Plugin identifier.
- `data` (Object): Message with its `action`.

**`showStatisticDialog()`**

Opens the statistics of the shown jobs.

**`printJobDialogCloseHandler(shouldTableReload)`**

Refresh the snapshot and, if asked, the table after the edit dialog closed.

**Parameters**

- `shouldTableReload` (boolean): Reload the table.

**`showPrintJobDetailsDialogAction(selectedPrintJobItem, forceCloseDialog, afterClose)`**

Opens the edit dialog of a job.

**Parameters**

- `selectedPrintJobItem` (Object): Print job item.
- `[forceCloseDialog=false]` (boolean): Tell the server when the dialog shown after a print is closed.
- `[afterClose]` (Function): Called once the dialog is closed and gone from the screen.

**`whenModalHidden(dialog, then)`**

Runs then() once a modal is gone from the screen. Bootstrap 2 cannot stack
modals, so the next one may only open after the fade-out.

**Parameters**

- `dialog` (Object): jQuery element of the modal.
- `then` (Function): Called once.

**`initTableVisibilities()`**

Load the visible table columns from the browser store.

**`assignVisibility(attributeName)`**

Load the visibility of a table column, default visible.

**Parameters**

- `attributeName` (string): Column attribute.

**`addNewPrintJobItem()`**

Opens the edit dialog for a new job entered by hand.

**`openCalendarJob(databaseId, afterClose)`**

Opens a job from the calendar, which only has the slim entries.

**Parameters**

- `databaseId` (number): Database id of the job.
- `afterClose` (Function): Called once the job's dialog is closed.

**`showDayInJobList(key)`**

Switches to the job table, filtered to one day: custom timeframe on that day,
every result, no search. The instance filter is shared and stays.

**Parameters**

- `key` (string): The day, `YYYY-MM-DD`.

**`onAfterTabChange(current)`**

Reloads the calendar when the plugin's tab comes back into view.

**`exportUrl(exportType)`**

URL to export all jobs.

**Parameters**

- `exportType` (string): `CSV`.

**Returns ((string|boolean)):** URL, false without jobs.

**`deleteSelectedPrintJobs()`**

Deletes the selected jobs after asking.

**`compareSelectedPrintJobs()`**

Opens the slicer settings comparison of the selected jobs.

**`snapshotUrl(printJobItem)`**

URL of a job's image, with a cache breaker.

**Parameters**

- `printJobItem` (Object): Print job item.

**Returns (string):** URL.

**`snapshotImageId(printJobItem)`**

Element id of a job's image.

**Parameters**

- `printJobItem` (Object): Print job item.

**Returns (string):** Id.

**`clearTableSearchQuery()`**

Clears the search field and reloads the table.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/ResetSettingsUtilV3.js`

"Reset Settings" button of the plugin's settings page.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `PrintJobHistoryExtendedResetSettingsUtilV3(pluginSettings)`

Fills the plugin's default settings into the settings dialog.

Ported from OctoPrint-SpoolManagerExtended, whose version adopted the modernisation (const
over var, async/await, extracted settings-reset helper) and the confirmation before
resetting from mdziekon/OctoPrint-SpoolManager PR #19 (GH-18).

The reset only fills the defaults into the settings dialog; nothing is stored before the
user saves. The backend therefore only offers the read-only "getDefaultSettings" action.
The former "resetSettings" action stored the defaults on a plain GET request.

Deliberately separate from the "resetSettings" button and the global
"ResetSettingsUtilV3" the original PrintJobHistory and SpoolManager plugins share. With
several of them installed, the last util loaded replaced the others. Worse, the original
PrintJobHistory hooks every settings link starting with "#settings_plugin_PrintJobHistory"
- this plugin's included - and rebinds the shared button once its own request returns, so
"Reset Settings" on this plugin's page reset the other plugin's settings.

**Parameters**

- `pluginSettings` (Object): The plugin's settings observables.

<details>
<summary>Members (3)</summary>

**`resetPluginSettings(pluginSettingsStorage, newSettings)`**

Write new values into the plugin settings observables, one level of nesting deep.

**Parameters**

- `pluginSettingsStorage` (Object): Settings observables.
- `newSettings` (Object): New values.

**`assignResetSettingsFeature(PLUGIN_ID_string, mapSettingsToViewModel_function)`**

Shows the button on this plugin's settings page and binds it: after asking, it fills
the defaults into the dialog; nothing is stored until the user saves.

**Parameters**

- `PLUGIN_ID_string` (string): Plugin identifier.
- `mapSettingsToViewModel_function` (Function): Applies the loaded defaults to the view model.

**`updateResetButtonVisibility()`**

Show the reset button only on the plugin's settings pane.

</details>

### `octoprint_PrintJobHistoryExtended/static/js/TableItemHelper.js`

Paging, sorting, filtering and selection of the print job table.

Author: Ajimaru, based on work of OllisGit
License: AGPLv3

#### `PrintJobTableItemHelper(loadItemsFunction, defaultPageSize, defaultSortColumn, defaultFilterName, holdInitialLoad)`

Keeps the table state and asks for the matching items whenever it changes.

**Parameters**

- `loadItemsFunction` (Function): Called with the query and the observables for the items, the total and the current item count, which it fills.
- `defaultPageSize` ((number|string)): Rows per page, or `all`.
- `defaultSortColumn` (string): Column sorted by.
- `defaultFilterName` (string): `all`, `onlySuccess` or `onlyFailed`.
- `[holdInitialLoad]` (boolean): True: no query is sent until releaseLoad() is called.

<details>
<summary>Members (16)</summary>

**`_toPageSize(selectedPageSize)`**

Convert a page size choice to a number; "all" becomes 0.

**Parameters**

- `selectedPageSize` (string): Page size choice.

**Returns (number):** Page size.

**`releaseLoad()`**

Sends the query held back since start-up.

**`selectAll(checkedValue)`**

Selects or clears every row of the page.

**Parameters**

- `checkedValue` (boolean): State of the header checkbox.

**`singleSelect(checkedValue)`**

Keeps the header checkbox in step with a row checkbox.

**Parameters**

- `checkedValue` (boolean): State of the row checkbox.

**`_loadItems()`**

Load the current table page, unless loading is held.

**`getTableQuery()`**

The current query: paging, sort, filter, timeframe, search and instance.

**Returns (Object):** Query parameters for the server.

**`reloadItems()`**

Loads the items for the current query again.

**`changeSortOrder(newSortColumn)`**

Sorts by a column; the same column again flips the order.

**Parameters**

- `newSortColumn` (string): Column name.

**`sortOrderLabel(sortColumn)`**

Label of the sort order next to a column.

**Parameters**

- `sortColumn` (string): Column name.

**Returns (string):** `(ascending)`, `(descending)` or empty.

**`changeFilter(newFilterName)`**

Shows all, only successful or only failed prints.

**Parameters**

- `newFilterName` (string): `all`, `onlySuccess` or `onlyFailed`.

**`isFilterSelected(filterName)`**

Whether a result filter is active.

**Parameters**

- `filterName` (string): Filter name.

**Returns (boolean):** True when selected.

**`changeInstanceFilter(newInstanceName)`**

Shows the jobs of one instance, or of all, in a shared database.

**Parameters**

- `newInstanceName` (string): Instance name or `all`.

**`isInstanceFilterSelected(instanceName)`**

Whether an instance filter is active.

**Parameters**

- `instanceName` (string): Instance name.

**Returns (boolean):** True when selected.

**`changePage(newPage)`**

Shows a page of the table.

**Parameters**

- `newPage` (number): Page number, from 0.

**`prevPage()`**

Shows the previous page.

**`nextPage()`**

Shows the next page.

</details>
