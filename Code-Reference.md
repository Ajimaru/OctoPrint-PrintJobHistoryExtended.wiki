# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`c8975ab`](https://github.com/Ajimaru/OctoPrint-PrintJobHistoryExtended/commit/c8975ab9cb420ff858685a4419caca4a16276a99)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_PrintJobHistoryExtended.CameraManager`](#octoprint_printjobhistoryextendedcameramanager) · [`octoprint_PrintJobHistoryExtended.DatabaseManager`](#octoprint_printjobhistoryextendeddatabasemanager) · [`octoprint_PrintJobHistoryExtended.WrappedLoggingHandler`](#octoprint_printjobhistoryextendedwrappedlogginghandler) · [`octoprint_PrintJobHistoryExtended`](#octoprint_printjobhistoryextended) · [`octoprint_PrintJobHistoryExtended.api.PrintJobHistoryExtendedAPI`](#octoprint_printjobhistoryextendedapiprintjobhistoryextendedapi) · [`octoprint_PrintJobHistoryExtended.api.TransformPrintJob2JSON`](#octoprint_printjobhistoryextendedapitransformprintjob2json) · [`octoprint_PrintJobHistoryExtended.api.TransformSlicerSettings2JSON`](#octoprint_printjobhistoryextendedapitransformslicersettings2json) · [`octoprint_PrintJobHistoryExtended.common.CSVExportImporter`](#octoprint_printjobhistoryextendedcommoncsvexportimporter) · [`octoprint_PrintJobHistoryExtended.common.CameraSettingsMigration`](#octoprint_printjobhistoryextendedcommoncamerasettingsmigration) · [`octoprint_PrintJobHistoryExtended.common.DateTimeUtils`](#octoprint_printjobhistoryextendedcommondatetimeutils) · [`octoprint_PrintJobHistoryExtended.common.NoteSanitizer`](#octoprint_printjobhistoryextendedcommonnotesanitizer) · [`octoprint_PrintJobHistoryExtended.common.PendingDialogStore`](#octoprint_printjobhistoryextendedcommonpendingdialogstore) · [`octoprint_PrintJobHistoryExtended.common.PrintCalendar`](#octoprint_printjobhistoryextendedcommonprintcalendar) · [`octoprint_PrintJobHistoryExtended.common.PrintJobUtils`](#octoprint_printjobhistoryextendedcommonprintjobutils) · [`octoprint_PrintJobHistoryExtended.common.PrinterFileSlicerSettings`](#octoprint_printjobhistoryextendedcommonprinterfileslicersettings) · [`octoprint_PrintJobHistoryExtended.common.ResetAbleLogFileHandler`](#octoprint_printjobhistoryextendedcommonresetablelogfilehandler) · [`octoprint_PrintJobHistoryExtended.common.SettingsKeys`](#octoprint_printjobhistoryextendedcommonsettingskeys) · [`octoprint_PrintJobHistoryExtended.common.SlicerSettingsParser`](#octoprint_printjobhistoryextendedcommonslicersettingsparser) · [`octoprint_PrintJobHistoryExtended.common.StringUtils`](#octoprint_printjobhistoryextendedcommonstringutils) · [`octoprint_PrintJobHistoryExtended.models.BaseModel`](#octoprint_printjobhistoryextendedmodelsbasemodel) · [`octoprint_PrintJobHistoryExtended.models.CostModel`](#octoprint_printjobhistoryextendedmodelscostmodel) · [`octoprint_PrintJobHistoryExtended.models.FilamentModel`](#octoprint_printjobhistoryextendedmodelsfilamentmodel) · [`octoprint_PrintJobHistoryExtended.models.PluginMetaDataModel`](#octoprint_printjobhistoryextendedmodelspluginmetadatamodel) · [`octoprint_PrintJobHistoryExtended.models.PrintJobModel`](#octoprint_printjobhistoryextendedmodelsprintjobmodel) · [`octoprint_PrintJobHistoryExtended.models.PrintJobSpoolMapModel`](#octoprint_printjobhistoryextendedmodelsprintjobspoolmapmodel) · [`octoprint_PrintJobHistoryExtended.models.TemperatureModel`](#octoprint_printjobhistoryextendedmodelstemperaturemodel) · [`octoprint_PrintJobHistoryExtended.services.PrintJobService`](#octoprint_printjobhistoryextendedservicesprintjobservice) · [`octoprint_PrintJobHistoryExtended.services.SlicerSettingsService`](#octoprint_printjobhistoryextendedservicesslicersettingsservice) · [`octoprint_PrintJobHistoryExtended.test.conftest`](#octoprint_printjobhistoryextendedtestconftest) · [`octoprint_PrintJobHistoryExtended.test.test_ApiDatabaseRoutes`](#octoprint_printjobhistoryextendedtesttest_apidatabaseroutes) · [`octoprint_PrintJobHistoryExtended.test.test_ApiPrintJobRoutes`](#octoprint_printjobhistoryextendedtesttest_apiprintjobroutes) · [`octoprint_PrintJobHistoryExtended.test.test_CSVCostColumns`](#octoprint_printjobhistoryextendedtesttest_csvcostcolumns) · [`octoprint_PrintJobHistoryExtended.test.test_CSVTemperatureFormat`](#octoprint_printjobhistoryextendedtesttest_csvtemperatureformat) · [`octoprint_PrintJobHistoryExtended.test.test_CameraSettingsMigration`](#octoprint_printjobhistoryextendedtesttest_camerasettingsmigration) · [`octoprint_PrintJobHistoryExtended.test.test_DatabaseManager`](#octoprint_printjobhistoryextendedtesttest_databasemanager) · [`octoprint_PrintJobHistoryExtended.test.test_LegacyMigration`](#octoprint_printjobhistoryextendedtesttest_legacymigration) · [`octoprint_PrintJobHistoryExtended.test.test_MaintenanceReport`](#octoprint_printjobhistoryextendedtesttest_maintenancereport) · [`octoprint_PrintJobHistoryExtended.test.test_NoteSanitizer`](#octoprint_printjobhistoryextendedtesttest_notesanitizer) · [`octoprint_PrintJobHistoryExtended.test.test_PendingPrintJobDialog`](#octoprint_printjobhistoryextendedtesttest_pendingprintjobdialog) · [`octoprint_PrintJobHistoryExtended.test.test_Permissions`](#octoprint_printjobhistoryextendedtesttest_permissions) · [`octoprint_PrintJobHistoryExtended.test.test_PluginDependencyVersions`](#octoprint_printjobhistoryextendedtesttest_plugindependencyversions) · [`octoprint_PrintJobHistoryExtended.test.test_PrintCalendar`](#octoprint_printjobhistoryextendedtesttest_printcalendar) · [`octoprint_PrintJobHistoryExtended.test.test_PrintJobEnd`](#octoprint_printjobhistoryextendedtesttest_printjobend) · [`octoprint_PrintJobHistoryExtended.test.test_PrintJobImage`](#octoprint_printjobhistoryextendedtesttest_printjobimage) · [`octoprint_PrintJobHistoryExtended.test.test_PrintJobModel`](#octoprint_printjobhistoryextendedtesttest_printjobmodel) · [`octoprint_PrintJobHistoryExtended.test.test_PrintJobReport`](#octoprint_printjobhistoryextendedtesttest_printjobreport) · [`octoprint_PrintJobHistoryExtended.test.test_PrintJobService`](#octoprint_printjobhistoryextendedtesttest_printjobservice) · [`octoprint_PrintJobHistoryExtended.test.test_PrintJobUtils`](#octoprint_printjobhistoryextendedtesttest_printjobutils) · [`octoprint_PrintJobHistoryExtended.test.test_PrinterFileSlicerSettings`](#octoprint_printjobhistoryextendedtesttest_printerfileslicersettings) · [`octoprint_PrintJobHistoryExtended.test.test_ResetAbleLogFileHandler`](#octoprint_printjobhistoryextendedtesttest_resetablelogfilehandler) · [`octoprint_PrintJobHistoryExtended.test.test_SelectionErrorDisclosure`](#octoprint_printjobhistoryextendedtesttest_selectionerrordisclosure) · [`octoprint_PrintJobHistoryExtended.test.test_SlicerSettingsParser`](#octoprint_printjobhistoryextendedtesttest_slicersettingsparser) · [`octoprint_PrintJobHistoryExtended.test.test_SnapshotRoutes`](#octoprint_printjobhistoryextendedtesttest_snapshotroutes) · [`octoprint_PrintJobHistoryExtended.test.test_SpoolManagerUsage`](#octoprint_printjobhistoryextendedtesttest_spoolmanagerusage) · [`octoprint_PrintJobHistoryExtended.test.test_StatisticFilament`](#octoprint_printjobhistoryextendedtesttest_statisticfilament) · [`octoprint_PrintJobHistoryExtended.test.test_StringUtils`](#octoprint_printjobhistoryextendedtesttest_stringutils) · [`octoprint_PrintJobHistoryExtended.test.test_StringUtilsConversions`](#octoprint_printjobhistoryextendedtesttest_stringutilsconversions) · [`octoprint_PrintJobHistoryExtended.test.test_TemplateAutoescape`](#octoprint_printjobhistoryextendedtesttest_templateautoescape) · [`octoprint_PrintJobHistoryExtended.test.test_UploadPaths`](#octoprint_printjobhistoryextendedtesttest_uploadpaths)

**JavaScript:** [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-APIClient.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-apiclientjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-Calendar.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-calendarjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-CalendarView.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-calendarviewjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-ComponentFactory.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-componentfactoryjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-EditJobDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-editjobdialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-ImportDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-importdialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-LegacyMigration.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-legacymigrationjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-MessageConfirmDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-messageconfirmdialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-PluginCheckDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-plugincheckdialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-SettingsCompareDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-settingscomparedialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended-StatisticDialog.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextended-statisticdialogjs) · [`octoprint_PrintJobHistoryExtended/static/js/PrintJobHistoryExtended.js`](#octoprint_printjobhistoryextendedstaticjsprintjobhistoryextendedjs) · [`octoprint_PrintJobHistoryExtended/static/js/ResetSettingsUtilV3.js`](#octoprint_printjobhistoryextendedstaticjsresetsettingsutilv3js) · [`octoprint_PrintJobHistoryExtended/static/js/TableItemHelper.js`](#octoprint_printjobhistoryextendedstaticjstableitemhelperjs)

## Python

### `octoprint_PrintJobHistoryExtended.CameraManager`

#### class `CameraManager`

<details>
<summary>Methods (14)</summary>

_staticmethod_ **`buildSnapshotFilename(startDateTime)`**

_No docstring._

**`initCamera(pluginDataBaseFolder, pluginBaseFolder)`**

_No docstring._

**`getSnapshotFileLocation()`**

_No docstring._

**`isSnapshotPresent(snapshotFilename)`**

_No docstring._

**`buildSnapshotFilenameLocation(snapshotFilename, returnDefaultImage=True)`**

_No docstring._

**`renameSnapshotFilename(oldStartDateTime, newStartDateTime)`**

_No docstring._

**`deleteSnapshot(snapshotFilename)`**

_No docstring._

**`backupAllSnapshots(targetBackupFolder)`**

_No docstring._

**`reCreateSnapshotFolder()`**

_No docstring._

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

_No docstring._

**`storeThumbnail(snapshotFilename, imageData)`**

Stores a slicer preview image (bytes of any format PIL reads) as the image
of a print job.

**`takePluginThumbnail(snapshotFilename, thumbnailLocation)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.DatabaseManager`

#### class `DatabaseManager`

<details>
<summary>Methods (32)</summary>

**`upgradeDatabaseScheme()`**

Run the pending migration explicitly. Used for external databases, where the
automatic upgrade at startup is refused on purpose.

**`createLocalDatabaseBackup()`**

_No docstring._

**`exportMySQLDatabaseDump()`**

_No docstring._

**`connectToDatabase(sendErrorPopUp=True)`**

(Re)build the connection from the current settings and bind the models to
it.

**`closeDatabase()`**

_No docstring._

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

_No docstring._

**`isSchemeUpgradeNeeded()`**

_No docstring._

**`getDatabaseSettings()`**

_No docstring._

**`assignNewDatabaseSettings(databaseSettings)`**

_No docstring._

**`setInstanceName(instanceName)`**

_No docstring._

**`getInstanceName()`**

_No docstring._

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

_No docstring._

**`showSQLLogging(enabled)`**

_No docstring._

**`backupDatabaseFile(backupFolder)`**

_No docstring._

**`copyPrintJobDataToExternalDatabase(databaseSettings)`**

Copy the local print jobs into the external database, one copy at a time.

The lock only excludes a second copy (a double-clicked button, or two admins):
both contenders take it. It does NOT protect concurrent readers - see the hazard
note on _copyPrintJobDataToExternalDatabase.

**`getDatabase()`**

_No docstring._

**`getDatabaseFileLocation()`**

_No docstring._

**`reCreateDatabase()`**

_No docstring._

**`insertPrintJob(printJobModel)`**

_No docstring._

**`updatePrintJob(printJobModel, rollbackHandler=None, withTemperatures=False)`**

_No docstring._

**`calculatePrintJobsStatisticByQuery(tableQuery)`**

_No docstring._

**`countPrintJobsByQuery(tableQuery)`**

_No docstring._

**`loadPrintJobsByQuery(tableQuery)`**

_No docstring._

**`loadCalendarJobs(startDay, endDay, instanceName)`**

Jobs started from startDay to endDay (both included) and their filament in
grams.

Only the columns the calendar shows, in two queries: the full models would pull
filaments, temperatures and costs with three more queries per job.

**`loadKnownInstanceNames()`**

Distinct instance names present in the database, for the filter UI.

**`loadSelectedPrintJobs(selectedDatabaseIds)`**

_No docstring._

**`loadAllPrintJobs()`**

_No docstring._

**`loadPrintJob(databaseId)`**

_No docstring._

**`deletePrintJob(databaseId)`**

_No docstring._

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

#### class `WrappedLoggingHandler`

Bases: `StreamHandler`

<details>
<summary>Methods (1)</summary>

**`emit(record)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended`

#### class `PrintJobHistoryExtendedPlugin`

Bases: `PrintJobHistoryExtendedAPI`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.StartupPlugin`, `octoprint.plugin.EventHandlerPlugin`, `octoprint.plugin.SimpleApiPlugin`

<details>
<summary>Methods (19)</summary>

**`initialize()`**

_No docstring._

**`myInfoLogger(message)`**

Automatically log the current function details.

**`on_after_startup()`**

_No docstring._

**`on_receivedActionHook(comm, line, action, *args, **kwargs)`**

_No docstring._

**`additional_permissions_hook()`**

_No docstring._

**`on_event(event, payload)`**

_No docstring._

**`on_settings_save(data)`**

_No docstring._

**`get_settings_restricted_paths()`**

_No docstring._

**`is_api_protected()`**

_No docstring._

**`on_api_get(request)`**

_No docstring._

**`get_settings_defaults()`**

_No docstring._

**`get_settings_version()`**

_No docstring._

**`on_settings_migrate(target, current)`**

_No docstring._

**`get_template_configs()`**

_No docstring._

**`is_template_autoescaped()`**

_No docstring._

**`get_template_vars()`**

_No docstring._

**`get_assets()`**

_No docstring._

**`get_update_information()`**

_No docstring._

**`bodysize_hook(current_max_body_sizes, *args, **kwargs)`**

_No docstring._

</details>

#### class `MyHandler`

A simple handler for logging events. It runs in the listener process and
dispatches events to loggers based on the name in the received record,
which then get dispatched, by the logging system, to the handlers
configured for those loggers.

<details>
<summary>Methods (3)</summary>

**`resetTechnicalLog()`**

_No docstring._

**`getTechnicalLog()`**

_No docstring._

**`handle(record)`**

_No docstring._

</details>

#### class `MyQueueHandler`

Bases: `logging.handlers.QueueHandler`

<details>
<summary>Methods (1)</summary>

**`enqueue(record)`**

Enqueue a record.

The base implementation uses put_nowait. You may want to override
this method if you want to use blocking, timeouts or custom queue
implementations.

</details>

### `octoprint_PrintJobHistoryExtended.api.PrintJobHistoryExtendedAPI`

#### class `PrintJobHistoryExtendedAPI`

Bases: `octoprint.plugin.BlueprintPlugin`

<details>
<summary>Methods (44)</summary>

**`is_blueprint_csrf_protected()`**

_No docstring._

**`get_blueprint()`**

Blueprint as built by OctoPrint, plus a leak detector.

It only WARNS, it never closes: the CSV export streams its response after the view
has returned, so closing here would cut the download off mid-file. Connections are
released in DatabaseManager._connectionScope; this just makes a future regression
show up as a log line instead of as HTTP 500s weeks later.

**`put_confirmMessageDialog()`**

Route: `PUT /confirmMessageDialog`

_No docstring._

**`put_confirmPrintJobDialog()`**

Route: `PUT /confirmPrintJobDialog`

_No docstring._

**`put_pluginDependencyCheck()`**

Route: `PUT /deactivatePluginCheck`

_No docstring._

**`get_statisticByQuery()`**

Route: `GET /loadStatisticByQuery`

_No docstring._

**`get_compareSlicerSettings()`**

Route: `GET /compareSlicerSettings/`

_No docstring._

**`get_printjobhistoryextendedByQuery()`**

Route: `GET /loadPrintJobHistoryByQuery`

_No docstring._

**`get_printCalendar()`**

Route: `GET /loadPrintCalendar`

_No docstring._

**`get_printJob(databaseId)`**

Route: `GET /loadPrintJob/<int:databaseId>`

_No docstring._

**`get_printjob_reprintable(databaseId)`**

Route: `GET /printJobReprintable/<int:databaseId>`

_No docstring._

**`put_select_printjob(databaseId)`**

Route: `PUT /selectPrintJobForPrint/<int:databaseId>`

_No docstring._

**`delete_printjob(databaseId)`**

Route: `DELETE /removePrintJob/<int:databaseId>`

_No docstring._

**`put_printjob(databaseId)`**

Route: `PUT /storePrintJob/<databaseId>`

_No docstring._

**`put_forceCloseEditDialog()`**

Route: `PUT /forceCloseEditDialog`

_No docstring._

**`get_snapshot(snapshotFilename)`**

Route: `GET /printJobSnapshot/<string:snapshotFilename>`

_No docstring._

**`put_snapshot(snapshotFilename)`**

Route: `PUT /takeSnapshot/<string:snapshotFilename>`

_No docstring._

**`post_snapshot(snapshotFilename)`**

Route: `POST /upload/snapshot/<string:snapshotFilename>`

_No docstring._

**`delete_snapshot(snapshotFilename)`**

Route: `DELETE /deleteSnapshotImage/<string:snapshotFilename>`

_No docstring._

**`get_download_database()`**

Route: `GET /downloadDatabase`

_No docstring._

**`delete_database()`**

Route: `DELETE /deleteDatabase`

_No docstring._

**`put_test_database_connection()`**

Route: `PUT /testDatabaseConnection`

_No docstring._

**`get_database_metadata()`**

Route: `GET /loadDatabaseMetaData`

_No docstring._

**`post_copy_database()`**

Route: `POST /copyDatabase`

_No docstring._

**`put_upgrade_database_scheme()`**

Route: `PUT /upgradeDatabaseScheme`

_No docstring._

**`put_create_database_backup()`**

Route: `PUT /createDatabaseBackup`

_No docstring._

**`get_download_database_backup(backupFileName)`**

Route: `GET /downloadDatabaseBackup/<string:backupFileName>`

_No docstring._

**`get_export_database_dump()`**

Route: `GET /exportDatabaseDump`

_No docstring._

**`get_known_instances()`**

Route: `GET /loadKnownInstances`

_No docstring._

**`get_exportPrintJobHistoryData(exportType)`**

Route: `GET /exportPrintJobHistory/<string:exportType>`

_No docstring._

**`get_sampleCSV()`**

Route: `GET /sampleCSV`

_No docstring._

**`post_csvUpload()`**

Route: `POST /importCSV`

_No docstring._

**`exportPrintHistoryData()`**

_No docstring._

**`get_createSinglePrintJobReport(databaseId)`**

Route: `GET /singlePrintJobReport/<databaseId>`

_No docstring._

**`get_createMultiPrintJobReport()`**

Route: `GET /multiPrintJobReport`

_No docstring._

**`post_uploadPrintJobReportTemplate(reportType)`**

Route: `POST /uploadPrintJobReport/<reportType>`

_No docstring._

**`get_download_printJobReportTemplate(reportType)`**

Route: `GET /downloadPrintJobReportTemplate/<reportType>`

**Parameters**

- `reportType`: single or multi


**Returns:**

**`put_resetPrintJobReportTemplate(reportType)`**

Route: `PUT /resetPrintJobReportTemplate/<reportType>`

_No docstring._

**`get_legacyMigrationStatus()`**

Route: `GET /legacyMigrationStatus`

_No docstring._

**`get_legacyDatabasePreview()`**

Route: `GET /legacyDatabasePreview`

_No docstring._

**`get_legacySettingsComparison()`**

Route: `GET /legacySettingsComparison`

_No docstring._

**`put_migrateFromLegacy()`**

Route: `PUT /migrateFromLegacy`

_No docstring._

**`put_applyLegacySettings()`**

Route: `PUT /applyLegacySettings`

_No docstring._

**`put_undoLegacyMigration(undoKind)`**

Route: `PUT /undoLegacyMigration/<undoKind>`

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`resolvedInside(path, folder)`**

Return path resolved to an absolute path if it lies inside folder, else None.

</details>

### `octoprint_PrintJobHistoryExtended.api.TransformPrintJob2JSON`

#### Functions

<details>
<summary>Functions (3)</summary>

**`transformPrintJobModel(job, fileManager, deleteDateTimeFromDict=True)`**

_No docstring._

**`transformAllPrintJobModels(allJobsModels, fileManager, deleteDateTimeFromDict=True)`**

_No docstring._

**`convertMM2M(value)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.api.TransformSlicerSettings2JSON`

#### Functions

<details>
<summary>Functions (1)</summary>

**`transformSlicerSettingsCompareResult(compareResult)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.common.CSVExportImporter`

#### class `CSVColumn`

<details>
<summary>Methods (2)</summary>

**`getCSV(printJobModel)`**

_No docstring._

**`parseAndAssignFieldValue(fieldValue, printJobModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### class `DefaultCSVFormattorParser`

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

_No docstring._

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### class `PrintStatusCSVFormattorParser`

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

_No docstring._

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### class `DateTimeCSVFormattorParser`

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

_No docstring._

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### class `DurationCSVFormattorParser`

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

_No docstring._

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### class `TemperaturCSVFormattorParser`

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

_No docstring._

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### class `FilamentCSVFormattorParser`

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

_No docstring._

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### class `CostsCSVFormattorParser`

<details>
<summary>Methods (2)</summary>

**`formatValue(printJob, fieldName)`**

_No docstring._

**`parseAndAssignFieldValue(fieldLabel, fieldName, fieldValue, printJobModel, errorCollection, lineNumber)`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (2)</summary>

**`transform2CSV(allJobsDict)`**

_No docstring._

**`parseCSV(csvFile4Import, updateParsingStatus, errorCollection, logger, deleteAfterParsing=True)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.common.CameraSettingsMigration`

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

#### Functions

<details>
<summary>Functions (1)</summary>

**`calcDurationInSeconds(endDateTime, startDateTime)`**

_No docstring._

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

<details>
<summary>Methods (3)</summary>

**`get()`**

The id of the job waiting for its dialog, or None.

**`set(databaseId)`**

_No docstring._

**`clear()`**

_No docstring._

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

_No docstring._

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

_No docstring._

**`daySummaries(jobs, weights)`**

Per day: prints by status, print time (seconds) and filament (grams).

jobs are the models of jobEntry, weights maps a databaseId to its grams.

**`totals(summaries)`**

The summaries of all days added up.

</details>

### `octoprint_PrintJobHistoryExtended.common.PrintJobUtils`

#### Functions

<details>
<summary>Functions (4)</summary>

**`isPlaceholderFilePath(filePath)`**

_No docstring._

**`fileOriginOrLocal(fileOrigin)`**

_No docstring._

**`isPrinterHosted(fileOrigin)`**

_No docstring._

**`isPrintJobReprintable(fileManager, fileOrigin, filePathName, fileName, logger=None)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.common.PrinterFileSlicerSettings`

#### Functions

<details>
<summary>Functions (3)</summary>

**`resolvePrinterFilePath(fileExists, path)`**

_No docstring._

**`selectPlateGcode(memberNames, plate)`**

_No docstring._

**`readSlicerSettingsFromStream(stream, plate, slicerSettingsExpressions, logger)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.common.ResetAbleLogFileHandler`

#### class `ResetAbleLogFileHandler`

Bases: `logging.FileHandler`

<details>
<summary>Methods (5)</summary>

**`emit(record)`**

_No docstring._

**`startLogging()`**

_No docstring._

**`stopLogging()`**

_No docstring._

**`resetLog()`**

_No docstring._

**`readLogContent()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.common.SettingsKeys`

#### class `SettingsKeys`

### `octoprint_PrintJobHistoryExtended.common.SlicerSettingsParser`

#### class `SlicerSettings`

<details>
<summary>Methods (3)</summary>

**`isKeyAlreadyExtracted(key)`**

_No docstring._

**`addKeyValueSetting(key, value)`**

_No docstring._

**`addKeyValueSettingsAsText(settingsText)`**

_No docstring._

</details>

#### class `SlicerSettingsParser`

<details>
<summary>Methods (3)</summary>

**`extractSlicerSettings(gcodeFilePath, slicerSettingsExpressions)`**

_No docstring._

**`extractSlicerSettingsFromHandle(fileHandle, slicerSettingsExpressions)`**

_No docstring._

**`nextReversedLine(fileHandle, lastTopFilePosition)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.common.StringUtils`

#### Functions

<details>
<summary>Functions (18)</summary>

**`multiple_replace(text, adict)`**

_No docstring._

**`secondsToText(secs)`**

_No docstring._

**`durationToSeconds(duration)`**

_No docstring._

**`formatTimeDelta(tdelta, fmt='{D:02}d {H:02}h {M:02}m {S:02}s', inputtype='timedelta')`**

_No docstring._

**`compactTimeDeltaFormatter(tdelta, inputtype='timedelta')`**

_No docstring._

**`transformToDateTimeOrNone(dateTimeString)`**

_No docstring._

**`formatFloatSave(pattern, value, defaultString)`**

_No docstring._

**`isEmpty(value)`**

_No docstring._

**`isNotEmpty(value)`**

_No docstring._

**`transformToFloatOrNone(floatValue)`**

_No docstring._

**`transformToFloatOrZero(floatValue)`**

_No docstring._

**`transformToIntOrNone(intValue)`**

_No docstring._

**`shortenInTheMiddle(text, maxBytes, noteTemplate='[... {omitted} bytes left out ...]\n')`**

_No docstring._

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

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.models.BaseModel`

#### class `BaseModel`

Bases: `Model`

#### Functions

<details>
<summary>Functions (1)</summary>

**`make_table_name(model_class)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.models.CostModel`

#### class `CostModel`

Bases: `BaseModel`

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

#### class `FilamentModel`

Bases: `BaseModel`

### `octoprint_PrintJobHistoryExtended.models.PluginMetaDataModel`

#### class `PluginMetaDataModel`

Bases: `BaseModel`

### `octoprint_PrintJobHistoryExtended.models.PrintJobModel`

#### class `PrintJobModel`

Bases: `BaseModel`

<details>
<summary>Methods (7)</summary>

**`getCosts()`**

_No docstring._

**`setCosts(costModel)`**

_No docstring._

**`addFilamentModel(filamentModel)`**

_No docstring._

**`getFilamentModels(withoutTotal=False)`**

_No docstring._

**`getFilamentModelByToolId(toolId)`**

_No docstring._

**`addTemperatureModel(temperatureModel)`**

_No docstring._

**`getTemperatureModels()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.models.PrintJobSpoolMapModel`

#### class `PrintJobSpoolMapModel`

Bases: `BaseModel`

### `octoprint_PrintJobHistoryExtended.models.TemperatureModel`

#### class `TemperatureModel`

Bases: `BaseModel`

### `octoprint_PrintJobHistoryExtended.services.PrintJobService`

#### class `PrintJobService`

<details>
<summary>Methods (3)</summary>

**`createWithDefaults()`**

_No docstring._

**`savePrintJob(printJobModel)`**

_No docstring._

**`loadPrintJob(databaseId)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.services.SlicerSettingsService`

#### class `SlicerSettingsService`

<details>
<summary>Methods (3)</summary>

**`compareSlicerSettings(slicerSettingsJobList, slicerSettingsExpressions)`**

_No docstring._

**`parseKeyValues(jobSettings, allKeys)`**

_No docstring._

**`markDiff(allKeys, slicerSettingsJobList)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.conftest`

A real plugin instance on a throw-away database, for tests of the API and the
plugin.

#### class `FakeSettings`

Dict-backed stand-in for OctoPrint's plugin settings, nested paths included.

<details>
<summary>Methods (9)</summary>

**`get(path, *args, **kwargs)`**

_No docstring._

**`set(path, value, *args, **kwargs)`**

_No docstring._

**`get_boolean(path, *args, **kwargs)`**

_No docstring._

**`get_int(path, *args, **kwargs)`**

_No docstring._

**`set_boolean(path, value, *args, **kwargs)`**

_No docstring._

**`remove(path, *args, **kwargs)`**

_No docstring._

**`save(*args, **kwargs)`**

_No docstring._

**`global_get(path, *args, **kwargs)`**

_No docstring._

**`getBaseFolder(name, *args, **kwargs)`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (6)</summary>

**`plugin(tmp_path)`**

_No docstring._

**`request_context()`**

Run route handlers inside a Flask request built from method, path, query and
json.

**`route(handler)`**

The handler without its permission decorators.

**`response_json(response)`**

_No docstring._

**`store_job(plugin)`**

Store a print job in the plugin's database; returns its id.

**`store_print_job(plugin, fileName='Benchy.gcode', start='12.03.2024 14:45', end='12.03.2024 16:15', status='success', tools=('tool0',), temperatures=(('bed', 60.0),))`**

Persist a print job with a total and per-tool filament entry; returns its id.

</details>

### `octoprint_PrintJobHistoryExtended.test.test_ApiDatabaseRoutes`

Database, export/import and report routes of the API, against a real plugin.

#### class `RecordingThread`

<details>
<summary>Methods (1)</summary>

**`start()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (31)</summary>

**`call(plugin, handler, *args)`**

_No docstring._

**`body(response)`**

_No docstring._

**`text(response)`**

_No docstring._

**`status(response)`**

_No docstring._

**`sent(plugin)`**

_No docstring._

**`allowed()`**

_No docstring._

**`test_routes_refuse_without_permission(plugin, request_context, allowed, handler, args)`**

_No docstring._

**`test_connection_test_reports_errors(plugin, request_context, allowed)`**

_No docstring._

**`test_connection_test_reports_the_metadata(plugin, request_context, allowed)`**

_No docstring._

**`test_local_metadata_and_scheme_upgrade(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_copy_to_external_database(plugin, request_context, allowed)`**

_No docstring._

**`test_backup_and_download_it(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_mysql_dump_export(plugin, request_context, allowed)`**

_No docstring._

**`test_known_instances(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_csv_export_variants(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_legacy_print_history_export(plugin, request_context, allowed)`**

_No docstring._

**`test_sample_csv(plugin, request_context, allowed)`**

_No docstring._

**`test_csv_upload_starts_the_import(plugin, request_context, allowed, tmp_path)`**

_No docstring._

**`export_csv(plugin, path)`**

_No docstring._

**`run_import(plugin, path, mode)`**

_No docstring._

**`test_csv_round_trip_import(plugin, store_job, tmp_path, mode, expected_jobs, wording)`**

_No docstring._

**`test_csv_import_without_rows(plugin, store_job, tmp_path)`**

_No docstring._

**`test_csv_import_stops_on_parse_errors(plugin, tmp_path)`**

_No docstring._

**`test_single_report(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_multi_report(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_custom_report_template(plugin, request_context, allowed, tmp_path, reportType, key)`**

_No docstring._

**`test_report_template_upload_failure(plugin, request_context, allowed, tmp_path)`**

_No docstring._

**`test_report_template_without_upload(plugin, request_context, allowed)`**

_No docstring._

**`test_missing_custom_template_falls_back_to_a_hint(plugin, request_context, allowed)`**

_No docstring._

**`test_statistic_without_jobs(plugin)`**

_No docstring._

**`test_statistic_counts_a_job_without_duration_as_zero(plugin, store_job)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_ApiPrintJobRoutes`

Print job routes of the API, run against a real plugin and database.

#### Functions

<details>
<summary>Functions (33)</summary>

**`call(plugin, handler, *args)`**

_No docstring._

**`body(response)`**

_No docstring._

**`status(response)`**

_No docstring._

**`sent(plugin)`**

_No docstring._

**`allowed()`**

_No docstring._

**`deny_everything(permissions)`**

_No docstring._

**`test_routes_refuse_without_permission(plugin, request_context, allowed, handler, args, method)`**

_No docstring._

**`test_viewers_with_only_a_write_permission_may_read(plugin, request_context, allowed)`**

_No docstring._

**`test_confirm_dialogs_and_dependency_check(plugin, request_context, allowed)`**

_No docstring._

**`test_query_returns_the_page_and_the_total(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_statistic_by_query(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_compare_slicer_settings(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_compare_without_selection_returns_nothing(plugin, request_context, allowed)`**

_No docstring._

**`test_print_calendar(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_print_calendar_rejects_bad_ranges(plugin, request_context, allowed, query)`**

_No docstring._

**`test_load_single_job(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_reprintable_answers(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_select_job_for_printing(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_select_job_failures(plugin, request_context, allowed, store_job, resolution, reason, code)`**

_No docstring._

**`test_select_job_when_the_printer_refuses(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_select_deleted_job(plugin, request_context, allowed)`**

_No docstring._

**`test_delete_one_and_several_jobs(plugin, request_context, allowed, store_job)`**

_No docstring._

**`edit(**values)`**

_No docstring._

**`test_store_new_job(plugin, request_context, allowed)`**

_No docstring._

**`test_update_job_renames_the_snapshot_with_the_start_time(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_update_job_reports_a_failed_snapshot_rename(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_force_close_edit_dialog(plugin, request_context, allowed)`**

_No docstring._

**`test_snapshot_routes(plugin, request_context, allowed, tmp_path)`**

_No docstring._

**`test_snapshot_upload_cannot_leave_the_snapshot_folder(plugin, request_context, allowed, tmp_path)`**

_No docstring._

**`test_snapshot_upload_ignores_paths_outside_the_temp_folder(plugin, request_context, allowed)`**

_No docstring._

**`test_download_and_recreate_the_database(plugin, request_context, allowed, store_job)`**

_No docstring._

**`test_no_download_from_an_external_database(plugin, request_context, allowed)`**

_No docstring._

**`test_unknown_routes_are_not_reached(plugin)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_CSVCostColumns`

Tests for the cost columns of the CSV export and import.

#### class `FakePrintJob`

<details>
<summary>Methods (2)</summary>

**`getCosts()`**

_No docstring._

**`setCosts(costs)`**

_No docstring._

</details>

#### class `CostColumnsTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`test_sparePartsColumnSitsBeforeOtherCost()`**

_No docstring._

**`test_sparePartsCostIsExportedAndImported()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_CSVTemperatureFormat`

Tests for reading the temperature column of a CSV import.

#### class `FakePrintJob`

<details>
<summary>Methods (1)</summary>

**`addTemperatureModel(model)`**

_No docstring._

</details>

#### class `TemperatureCSVFormatTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (9)</summary>

**`test_moduleCompilesWithoutSyntaxWarnings()`**

_No docstring._

**`test_bedAndToolTemperatureAreRead()`**

_No docstring._

**`read(value)`**

_No docstring._

**`test_bedOnlyAsExportedIsRead()`**

_No docstring._

**`test_everySensorInAnyOrderIsRead()`**

_No docstring._

**`test_unknownTemperatureIsKept()`**

_No docstring._

**`test_oneBrokenPairRejectsTheWholeValue()`**

_No docstring._

**`test_exportedTemperaturesReadBack()`**

_No docstring._

**`test_otherFormatIsReported()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_CameraSettingsMigration`

Tests for collapsing the old camera switches into the one image source setting.

The plugin class cannot be instantiated without a running OctoPrint, so the migration is
exercised on an instance created without __init__ that provides only what it touches.

#### class `FakeSettings`

Stored values plus the defaults of the current release, like OctoPrint's.

<details>
<summary>Methods (3)</summary>

**`get(path)`**

_No docstring._

**`set(path, value)`**

_No docstring._

**`remove(path)`**

_No docstring._

</details>

#### class `TranslateCameraSettingsTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (10)</summary>

**`test_settingsWithoutOldCameraKeysComeBackUntouched()`**

_No docstring._

**`test_untouchedSwitchesCountWithTheirOldDefaults()`**

_No docstring._

**`test_onlyTheThumbnailSwitchedOn()`**

_No docstring._

**`test_onlyTheCameraSwitchedOn()`**

_No docstring._

**`test_everythingSwitchedOff()`**

_No docstring._

**`test_hookUsersKeepTheirM118Switch()`**

_No docstring._

**`test_deprecatedGcodeTriggerBecomesTheCamera()`**

_No docstring._

**`test_handEditedStringsAreNotTruthy()`**

_No docstring._

**`test_anImageSourceAlreadyPresentWins()`**

_No docstring._

**`test_otherSettingsAndTheInputSurvive()`**

_No docstring._

</details>

#### class `SettingsMigrationTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_storedCameraSwitchesAreReplacedByTheImageSource()`**

_No docstring._

**`test_installWithoutOldCameraSwitchesKeepsTheDefault()`**

_No docstring._

**`test_storedM118SwitchIsKept()`**

_No docstring._

**`test_m118WithThePreferredThumbnailStaysWithTheThumbnail()`**

_No docstring._

**`test_alreadyMigratedSettingsAreLeftAlone()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`createPlugin(stored=None)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_DatabaseManager`

#### class `TestDatabase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (11)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`init_database()`**

_No docstring._

**`test_queryJobs()`**

_No docstring._

**`test_statistics()`**

_No docstring._

**`test_loadSelected()`**

_No docstring._

**`test_compareJobSettings()`**

_No docstring._

**`test_deletePrintJob()`**

_No docstring._

**`test_csvExportPrinjob()`**

_No docstring._

**`test_costsAreStoredWithTheJob()`**

_No docstring._

**`test_loadPrintJobWithAssociations()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_LegacyMigration`

Tests for adopting the data of a previous "PrintJobHistory" install.

The plugin class cannot be instantiated without a running OctoPrint, so the migration
methods are exercised on a stand-in that provides only what they touch: a data folder, a
settings namespace and a logger.

#### class `FakeSettings`

<details>
<summary>Methods (5)</summary>

**`getBaseFolder(name)`**

_No docstring._

**`global_get(path)`**

_No docstring._

**`get(path)`**

_No docstring._

**`set(path, value)`**

_No docstring._

**`save()`**

_No docstring._

</details>

#### class `FakeLogger`

<details>
<summary>Methods (4)</summary>

**`info(*a, **k)`**

_No docstring._

**`warning(*a, **k)`**

_No docstring._

**`error(*a, **k)`**

_No docstring._

**`exception(*a, **k)`**

_No docstring._

</details>

#### class `LegacyMigrationTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (32)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`legacyDatabase(jobCount=3)`**

_No docstring._

**`test_nothingToMigrateWhenNoLegacyFolder()`**

_No docstring._

**`test_availableWhenLegacyDatabaseExists()`**

_No docstring._

**`test_availableWhenOnlyLegacySettingsExist()`**

_No docstring._

**`test_migrationCopiesDatabaseUnderNewName()`**

_No docstring._

**`test_migrationCopiesSnapshotFolder()`**

_No docstring._

**`test_fileNamesRestrictsWhatIsCopied()`**

_No docstring._

**`test_refusesToReplaceDatabaseThatHoldsJobs()`**

_No docstring._

**`test_emptyOwnDatabaseIsNotAConflict()`**

The plugin creates an empty database on first start - that must not warn.

**`test_overwriteExistingProceedsAndKeepsReplacedFile()`**

_No docstring._

**`test_settingsAreMigratedButPathKeysAreNot()`**

_No docstring._

**`test_applyLegacySettingsOnlyWritesSelectedKeys()`**

_No docstring._

**`test_oldCameraSwitchesArriveAsImageSource()`**

_No docstring._

**`test_comparisonOffersTheImageSourceInsteadOfTheOldCameraSwitches()`**

_No docstring._

**`test_applyingTheTranslatedImageSource()`**

_No docstring._

**`test_settingsVersionOfThePreviousInstallIsNotCopied()`**

_No docstring._

**`test_undoRestoresReplacedDatabase()`**

_No docstring._

**`test_undoRemovesSettingsThatHadNoValueBefore()`**

_No docstring._

**`test_undoWithoutRecordFails()`**

_No docstring._

**`test_bannerRetiresAfterMigrationAndReturnsAfterUndo()`**

_No docstring._

**`test_secondMigrationIsRefusedAfterTheFirstOne()`**

Without this the second run copies over the already migrated database. The
conflict guard below cannot catch it: the plugin holds its database open until it
restarts, so the freshly copied jobs are not visible to it yet.

**`test_undoLiftsTheAlreadyMigratedBlock()`**

After an undo the "already migrated" block is gone. What may still stand in the
way is the ordinary conflict guard - if the undo left a database holding jobs
behind, replacing it stays the user's decision.

**`test_undoingOnlyTheDataUnblocksMigrationEvenWithMigratedSettings()`**

Undoing the data while keeping the migrated settings is a legitimate state. The
remaining settings record must not keep the migration barred.

**`test_migrationIsPossibleAgainAfterUndoIntoEmptyInstall()`**

The undo put the previous (empty) database back, so a rerun just works.

**`test_migrationAsksForRestartAndStartupClearsIt()`**

_No docstring._

**`test_settingsOnlyMigrationDoesNotAskForRestart()`**

Settings are read live - only a swapped database file needs the restart.

**`test_undoAsksForRestartToo()`**

_No docstring._

**`test_previewReportsJobCountAndSchemeWithoutTouchingTheFile()`**

_No docstring._

**`test_previewOfUnreadableFileIsNotAnError()`**

_No docstring._

**`test_databaseAndSnapshotsArePreselectedBackupsAreNot()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`createDatabase(path, jobCount)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_MaintenanceReport`

Tests for keeping MaintenanceManagerProPlus's maintenance report with the print job.

The plugin class cannot be instantiated without a running OctoPrint, so the methods are
exercised on an instance created without __init__ that provides only what they touch.

#### class `MaintenanceReportTestCase`

Bases: `DatabaseTestCase`

<details>
<summary>Methods (4)</summary>

**`test_reportIsStoredWithTheWaitingJob()`**

_No docstring._

**`test_reportForAnotherFileIsIgnored()`**

_No docstring._

**`test_reportWithoutWaitingJobIsIgnored()`**

_No docstring._

**`test_unsupportedOrMissingReportIsIgnored()`**

_No docstring._

</details>

#### class `SparePartsCostTestCase`

Bases: `DatabaseTestCase`

<details>
<summary>Methods (5)</summary>

**`reportWithCost(partsCost)`**

_No docstring._

**`test_partsCostBecomesTheSparePartsCostAndCountsInTheTotal()`**

_No docstring._

**`test_aJobWithoutCostsGetsThem()`**

_No docstring._

**`test_aReportWithoutPartsCostLeavesTheCosts()`**

_No docstring._

**`test_aRecalculationKeepsSparePartsAndOtherCostInTheTotal()`**

_No docstring._

</details>

#### class `UpgradeFrom11To12TestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`columnNames()`**

_No docstring._

**`test_addsTheColumnAndTheVersion()`**

_No docstring._

**`test_aSecondRunChangesNothing()`**

_No docstring._

</details>

#### class `UpgradeFrom10To11TestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`columnNames()`**

_No docstring._

**`test_addsTheColumnAndTheVersion()`**

_No docstring._

**`test_aSecondRunChangesNothing()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`maintenanceReport(path='cover.gcode', apiVersion=1)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_NoteSanitizer`

Tests for cleaning the note HTML of a print job: only the editor's formatting is stored
and sent to the browser - never a script, an event handler or a javascript: link.

#### class `TestSanitizeNoteHtml`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_the_editor_formatting_is_kept()`**

_No docstring._

**`test_scripts_handlers_and_other_tags_go()`**

_No docstring._

**`test_unsafe_links_become_text()`**

_No docstring._

**`test_links_get_a_scheme()`**

_No docstring._

**`test_empty_values()`**

_No docstring._

</details>

#### class `TestNoteHtmlOnTheWay`

Bases: `unittest.TestCase`

<details>
<summary>Methods (1)</summary>

**`test_saving_cleans_the_note()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_PendingPrintJobDialog`

Tests for the print job whose edit dialog is still to be shown after a print.

Its id used to live in config.yaml, written after every print and cleared again through
the settings API when the dialog was closed. Each write changed OctoPrint's config hash,
so open browsers asked for a page reload on their next reconnect (OllisGit #200).

#### class `FakeSettings`

Just enough of OctoPrint's PluginSettings: a flat dict with get/remove.

<details>
<summary>Methods (2)</summary>

**`get(path)`**

_No docstring._

**`remove(path)`**

_No docstring._

</details>

#### class `TempFolderTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

</details>

#### class `StoreTestCase`

Bases: `TempFolderTestCase`

<details>
<summary>Methods (4)</summary>

**`test_emptyStoreHasNoJob()`**

_No docstring._

**`test_setGetClear()`**

_No docstring._

**`test_clearWithoutFileIsFine()`**

_No docstring._

**`test_brokenFileReadsAsNoJob()`**

_No docstring._

</details>

#### class `LegacySettingTestCase`

Bases: `TempFolderTestCase`

<details>
<summary>Methods (2)</summary>

**`test_idFromConfigYamlIsMovedToTheStore()`**

_No docstring._

**`test_emptyLegacyValueLeavesTheStoreAlone()`**

_No docstring._

</details>

#### class `DialogModeTestCase`

Bases: `TempFolderTestCase`

<details>
<summary>Methods (3)</summary>

**`itemFor(mode, status)`**

_No docstring._

**`test_modes()`**

_No docstring._

**`test_deletedJobIsNotShown()`**

_No docstring._

</details>

#### class `SettingsDefaultsTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (1)</summary>

**`test_pendingIdIsNoLongerASetting()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`createPlugin(dataFolder, settingsValues=None)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_Permissions`

Tests for the plugin's access permissions.

The plugin used to declare only EDIT_JOB and DELETE_JOB, so an admin had no way to grant
read-only access to the history (OllisGit #220) while, the other way round, every read
route was reachable by any logged-in account regardless of group. A VIEW permission plus
an explicit check on every route closes both halves, and these tests pin the parts of that
which are easy to undo by accident.

#### class `TestPermissionDeclarations`

Bases: `unittest.TestCase`

<details>
<summary>Methods (7)</summary>

**`setUp()`**

_No docstring._

**`test_declares_view_edit_and_delete()`**

_No docstring._

**`test_view_is_granted_to_admins_and_users_by_default()`**

_No docstring._

**`test_view_declares_exactly_one_role()`**

Do not add a second role to VIEW.

OctoPrint satisfies a permission only for an identity carrying *every* need it
declares, so two roles are ANDed, not ORed - verified against the running
instance, where a VIEW of [view_job, print_operator] was allowed for neither a
view_job holder nor a print_operator holder. The same reason rules out expressing
"EDIT_JOB implies VIEW" through roles or through a "permissions" key, which only
widens EDIT_JOB's own need set. Read access for a write-permission holder is
handled in the API instead, by _canViewHistory.

**`test_write_permissions_do_not_try_to_imply_view()`**

_No docstring._

**`test_view_is_not_dangerous()`**

Do not mark VIEW dangerous.

OctoPrint filters dangerous permissions out when they are added to the guests
group, so the flag would make read-only sharing ungrantable - the very thing the
permission was added for (OllisGit #220).

**`test_every_permission_has_a_name_and_description()`**

_No docstring._

</details>

#### class `TestRouteGuards`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`setUp()`**

_No docstring._

**`test_no_route_is_unguarded()`**

_No docstring._

**`test_every_route_is_guarded_as_expected()`**

_No docstring._

**`test_read_routes_accept_view_or_a_write_permission()`**

A holder of EDIT_JOB or DELETE_JOB must keep read access.

There is no implication between OctoPrint permissions, so an admin who grants only
a write permission - or takes VIEW off a group that has EDIT_JOB - would otherwise
lock that user out of the very table they are allowed to edit.

**`test_the_read_routes_that_were_open_are_closed()`**

_No docstring._

</details>

#### class `TestFrontendGating`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_tab_config_carries_no_data_bind()`**

The tab config must not gate the tab.

OctoPrint merges a tab config's data_bind into the same data-bind attribute as
allowBindings on the tab's outer div, and that pair governs whether knockout
descends into the subtree. A "visible" binding there left the dialogs - which sit
in that subtree - entirely unbound: every permission binding and every click
handler inside them stopped working, with no error, so a read-only user saw a Save
button and could not close the dialog. The gating lives in the tab template
instead.

**`test_tab_div_gates_itself_on_a_read_permission()`**

_No docstring._

**`test_tab_template_gates_its_read_only_controls()`**

_No docstring._

**`test_templates_never_reach_into_webcam_settings_directly()`**

Go through the dialog's accessors, not through webCamSettings itself.

OctoPrint withholds the webcam settings from a user without SETTINGS, so the
object is null for them and a binding like webCamSettings.streamUrl throws while
knockout is walking the dialog. Knockout then silently abandons the rest of that
subtree: the modal footer stopped being bound altogether, so a read-only user saw
a Save button that should have been hidden and a Close button that did nothing.

**`test_select_for_printing_is_gated_on_edit()`**

The button 403ed for a user without EDIT_JOB because nothing hid it.

</details>

#### Functions

<details>
<summary>Functions (3)</summary>

**`collectRoutePermissions()`**

Route rule -&gt; the permissions its view function checks.

Read off the syntax tree rather than by importing: the API class cannot be
instantiated without a running OctoPrint. The flip side is that this proves a check is
*written* in the view, not that it runs before the side effect - read the diff for
that.

**`createPlugin()`**

_No docstring._

**`readTemplate(fileName)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_PluginDependencyVersions`

Tests for the third-party plugin version floors in SettingsKeys.

The SpoolManagerExtended floor is the interesting one: the job-usage API this plugin
relies on only exists from SpoolManagerExtended 2.0.0 onwards, and that line has been
shipping as alpha and dev builds throughout. The floor therefore has to let every
2.0.0 prerelease through while still keeping the 1.x series out - a bare "2.0.0" would
reject them all, because a prerelease sorts BELOW its own final release.

The plugin class cannot be instantiated without a running OctoPrint, so the version
comparison is exercised on an instance created without __init__.

#### class `TestPluginDependencyVersions`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`setUp()`**

_No docstring._

**`test_spoolmanager_floor_accepts_every_2_0_0_build()`**

_No docstring._

**`test_spoolmanager_floor_rejects_the_1_x_series()`**

_No docstring._

**`test_spoolmanager_is_advertised_as_a_plain_release()`**

_No docstring._

**`test_every_declared_floor_is_comparable()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_PrintCalendar`

The print calendar: day aggregation, the database query and the two routes.

#### class `TestPrintCalendarFunctions`

Bases: `unittest.TestCase`

<details>
<summary>Methods (7)</summary>

**`test_a_day_is_read_from_yyyy_mm_dd_only()`**

_No docstring._

**`test_the_range_runs_from_midnight_to_the_midnight_after_the_last_day()`**

_No docstring._

**`test_the_span_is_checked()`**

_No docstring._

**`test_unknown_states_count_as_failed_like_in_the_table()`**

_No docstring._

**`test_a_job_entry_carries_only_what_the_calendar_shows()`**

_No docstring._

**`test_days_add_up_their_prints_and_the_totals_add_up_the_days()`**

_No docstring._

**`test_no_prints_make_empty_totals()`**

_No docstring._

</details>

#### class `TestPrintCalendarDatabase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (8)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`insert(start, instanceName='K9', status='success', weights=None)`**

_No docstring._

**`load(startDay, endDay, instanceName='all')`**

_No docstring._

**`test_both_midnights_belong_to_their_own_day()`**

_No docstring._

**`test_the_instance_filter_applies_and_all_shows_every_instance()`**

_No docstring._

**`test_the_filament_of_a_job_is_counted_once()`**

_No docstring._

**`test_the_job_table_date_filter_includes_midnight_too()`**

_No docstring._

</details>

#### class `FakeDatabaseManager`

<details>
<summary>Methods (2)</summary>

**`loadCalendarJobs(startDay, endDay, instanceName)`**

_No docstring._

**`loadSelectedPrintJobs(databaseIds)`**

_No docstring._

</details>

#### class `TestPrintCalendarRoutes`

Bases: `unittest.TestCase`

<details>
<summary>Methods (7)</summary>

**`setUp()`**

_No docstring._

**`calendar(query)`**

_No docstring._

**`test_the_month_view_gets_jobs_days_and_totals()`**

_No docstring._

**`test_the_year_view_gets_the_days_without_jobs()`**

_No docstring._

**`test_bad_requests_are_refused()`**

_No docstring._

**`test_reading_needs_the_view_permission()`**

_No docstring._

**`test_a_missing_job_is_not_found()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`job(databaseId, start, status='success', duration=600, instanceName='K9')`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_PrintJobEnd`

Tests for the end of a print job when the end event is incomplete, and for saving a job
the capture could not complete.

K9 (Marlin), 2026-10-03: an emergency stop during a pause made OctoPrint 2.0.0rc5 fire
PrintFailed with the payload of the Disconnected event ({"connector": "serial"}). The
capture failed on payload["path"], stored the job without any filament row, and the job
could then not be saved in the dialog either.

#### class `EndPayloadTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_disconnectPayloadIsCompletedFromTheStart()`**

_No docstring._

**`test_completePayloadIsLeftAsItIs()`**

_No docstring._

**`test_endIsCapturedWithTheCompletedPayloadAndClosesTheJob()`**

_No docstring._

**`test_jobIsClosedEvenWhenTheCaptureFails()`**

_No docstring._

**`test_endWithoutRunningJobCapturesNothing()`**

_No docstring._

</details>

#### class `PauseTestCase`

Bases: `unittest.TestCase`

A paused print: the duration and the printer cost leave the pause out.

<details>
<summary>Methods (19)</summary>

**`setUp()`**

_No docstring._

**`changeState(stateId, secondsLater=0)`**

_No docstring._

**`captureAfter(seconds)`**

Ends the print this many seconds after its start.

**`test_withoutAPauseTheDurationIsStartToEnd()`**

_No docstring._

**`test_everyPauseIsLeftOut()`**

_No docstring._

**`test_theTimeToCancelIsLeftOut()`**

_No docstring._

**`test_aCancelDuringAPauseLeavesBothOut()`**

_No docstring._

**`test_aCancelThatFailsCountsOn()`**

_No docstring._

**`test_aJobEndingWhilePausedLeavesTheOpenPauseOut()`**

_No docstring._

**`test_costsUseThePrintTimeAndTheWholeWindow()`**

_No docstring._

**`test_jobWithoutDurationFallsBackToStartAndEnd()`**

_No docstring._

**`test_aStartWhilePausedIsTheResumeOfTheJob()`**

_No docstring._

**`test_everyEventTwiceKeepsTheJob()`**

_No docstring._

**`test_aPrintStartedAtThePrinterTakesItsFileWhenItGoesOn()`**

_No docstring._

**`test_everyOtherStartIsANewJob()`**

_No docstring._

**`test_aCancelDuringAPauseThatNoEventReportsEndsTheJob()`**

_No docstring._

**`test_aReportedCancelDuringAPauseIsCapturedOnce()`**

_No docstring._

**`test_anIdlePrinterWithoutAPauseEndsNothing()`**

_No docstring._

**`test_aPauseWithoutRunningJobIsIgnored()`**

_No docstring._

</details>

#### class `LayerInfoTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`test_layerReportWithoutRunningJobIsIgnored()`**

_No docstring._

**`test_layerReportOfTheRunningJobIsKept()`**

_No docstring._

</details>

#### class `SaveEditedPrintJobTestCase`

Bases: `unittest.TestCase`

The dialog's save, against a real (SQLite) DatabaseManager.

<details>
<summary>Methods (15)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`storeJobWithoutFilament()`**

_No docstring._

**`dialogJson(**values)`**

_No docstring._

**`save(databaseId, jsonData)`**

_No docstring._

**`test_jobWithoutFilamentCanBeSaved()`**

_No docstring._

**`test_editedTemperaturesAreStored()`**

_No docstring._

**`test_temperatureMissingFromTheRequestKeepsTheStoredOne()`**

_No docstring._

**`storeCapturedJob()`**

_No docstring._

**`roundedDialogJson(**values)`**

_No docstring._

**`test_untouchedValuesKeepTheirPrecision()`**

_No docstring._

**`test_changedValuesAreTakenOver()`**

_No docstring._

**`test_sparePartsCountInTheTotal()`**

_No docstring._

**`test_untouchedStartTimeIsNoChange()`**

_No docstring._

**`test_otherUpdatesLeaveTheTemperaturesAlone()`**

_No docstring._

</details>

#### class `SdCardFileTestCase`

Bases: `unittest.TestCase`

K9 run 3: a file on the Marlin printer's SD card has metadata, but its
"analysis" is None.

<details>
<summary>Methods (3)</summary>

**`test_analysisWithoutValueIsNoAnalysis()`**

_No docstring._

**`test_sdCardPrintKeepsTheSpool()`**

_No docstring._

**`test_toolWithoutLengthIsSkipped()`**

_No docstring._

</details>

#### class `ConnectorPrintJobTestCase`

Bases: `unittest.TestCase`

Total test on all three printers, 2026-10-06: printer-hosted jobs on U1
(Moonraker) and A1 mini (Bambu).

<details>
<summary>Methods (20)</summary>

**`test_odometerToolTheJobDoesNotUseGetsNoRow()`**

_No docstring._

**`test_spoolOnAToolTheJobDoesNotUseGetsNoRow()`**

_No docstring._

**`test_everyToolTheJobUsesKeepsItsRow()`**

_No docstring._

**`test_allSpoolsCountWithoutACalculation()`**

_No docstring._

**`test_allSpoolsCountWhenTheCalculationMatchesNoneOfThem()`**

_No docstring._

**`test_extrusionOutsideTheCalculatedToolsKeepsItsSpool()`**

_No docstring._

**`test_reportedToolWithoutUsageGetsNoRow()`**

_No docstring._

**`test_odometerToolThatExtrudedKeepsItsRow()`**

_No docstring._

**`test_calculatedFilamentFromTheStartWhenThePrinterIsGone()`**

_No docstring._

**`test_calculatedFilamentOfTheEndWins()`**

_No docstring._

**`test_fileDataIsRememberedAtTheStart()`**

_No docstring._

**`test_startFallsBackToTheFileAnalysis()`**

_No docstring._

**`test_failingStartReadIsNoError()`**

_No docstring._

**`test_jobOverBeforeTheDelayReadsNothing()`**

_No docstring._

**`test_startReadOnlyForPrinterHostedFilesWithAName()`**

_No docstring._

**`createAdoptedJob()`**

_No docstring._

**`test_fileOfAnAdoptedJobIsTakenFromTheEnd()`**

_No docstring._

**`test_adoptedJobWithoutNameInTheEndUsesThePath()`**

_No docstring._

**`test_endThatDoesNotKnowTheFileEitherChangesNothing()`**

_No docstring._

**`test_knownFileIsNotReplacedByTheEnd()`**

_No docstring._

</details>

#### class `SlicerSettingsTestCase`

Bases: `unittest.TestCase`

Slicer settings of printer-hosted files (Bambu, Moonraker), read at the start.

<details>
<summary>Methods (9)</summary>

**`test_printerFileIsDownloadedAndParsed()`**

_No docstring._

**`test_reportedPathIsMappedToTheFileOnStorage()`**

_No docstring._

**`test_nothingIsDownloadedWithoutExpressions()`**

_No docstring._

**`test_nothingIsDownloadedFromAStorageThatCannotReadFiles()`**

_No docstring._

**`test_startRemembersTheSlicerSettings()`**

_No docstring._

**`test_failingSlicerReadKeepsTheOtherFileData()`**

_No docstring._

**`test_captureTakesTheSettingsFromTheStart()`**

_No docstring._

**`test_captureOfALocalFileParsesTheFile()`**

_No docstring._

**`test_captureWithoutExpressionsStoresNone()`**

_No docstring._

</details>

#### class `TasmotaSetupTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`createPlugin(plugIp)`**

_No docstring._

**`test_plugNoLongerConfiguredInTasmotaIsReported()`**

_No docstring._

**`test_configuredPlugWithPollingIsQuiet()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (5)</summary>

**`createPlugin()`**

_No docstring._

**`createStartedPrintJob()`**

_No docstring._

**`createSpoolManager(jobFilamentUsage=None, extrusionAmount=None, selectedSpools=None)`**

_No docstring._

**`createPluginWithSpoolManager(spoolManager, metadata=None)`**

_No docstring._

**`createPluginForSlicerSettings(expressions=EXPRESSIONS, canReadFiles=True)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_PrintJobImage`

Tests for the image of a finished print job: which source is asked, the fallback between
webcam and file preview, the M118 trigger, and how CameraManager stores the images.

The plugin class cannot be instantiated without a running OctoPrint, so the methods are
exercised on an instance created without __init__ that provides only what they touch. The
background thread's target is called directly.

#### class `FakeSettings`

<details>
<summary>Methods (2)</summary>

**`get(path)`**

_No docstring._

**`get_boolean(path)`**

_No docstring._

</details>

#### class `FakeHandle`

<details>
<summary>Methods (2)</summary>

**`read()`**

_No docstring._

**`close()`**

_No docstring._

</details>

#### class `FakeFileManager`

<details>
<summary>Methods (4)</summary>

**`capabilities(origin)`**

_No docstring._

**`has_thumbnail(origin, path)`**

_No docstring._

**`read_thumbnail(origin, path)`**

_No docstring._

**`get_metadata(origin, path)`**

_No docstring._

</details>

#### class `ImageSourceTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`test_webcamFirstWhenItIsTheSource()`**

_No docstring._

**`test_previewStandsInWhenTheWebcamHasNoImage()`**

_No docstring._

**`test_previewFirstWhenItIsTheSource()`**

_No docstring._

**`test_webcamStandsInWhenTheFileHasNoPreview()`**

_No docstring._

**`test_noImageAtAllIsNoError()`**

_No docstring._

**`test_failingSourceDoesNotEscapeTheThread()`**

_No docstring._

</details>

#### class `GrabImageTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`grab(plugin)`**

_No docstring._

**`test_noImageWanted()`**

_No docstring._

**`test_runsInItsOwnThread()`**

_No docstring._

**`test_previewReadAtTheStartGoesAlong()`**

_No docstring._

**`test_snapshotTheGcodeAskedForIsKept()`**

_No docstring._

**`test_m118SnapshotDoesNotReplaceThePreview()`**

_No docstring._

</details>

#### class `PreviewImageTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (10)</summary>

**`test_storageWithoutThumbnailsIsNotAsked()`**

_No docstring._

**`test_connectorAnswersHasThumbnailWithAList()`**

_No docstring._

**`test_fileWithoutPreview()`**

_No docstring._

**`test_storageDeliversNothing()`**

_No docstring._

**`test_failingDownloadIsNoError()`**

_No docstring._

**`test_thumbnailPluginAsSecondChoice()`**

_No docstring._

**`test_noPreviewAnywhere()`**

_No docstring._

**`test_previewReadAtTheStartNeedsNoPrinter()`**

_No docstring._

**`test_unreadablePreviewFromTheStartFallsBackToTheFile()`**

_No docstring._

**`test_readPreviewImageReturnsTheBytes()`**

_No docstring._

</details>

#### class `M118ActionTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`test_ignoredWhenTheFilePreviewIsTheSource()`**

_No docstring._

**`test_ignoredWhenSwitchedOff()`**

_No docstring._

**`test_otherActionsAreNotOurs()`**

_No docstring._

**`test_successfulSnapshotIsRemembered()`**

_No docstring._

**`test_failedSnapshotLeavesItToThePrintEnd()`**

_No docstring._

**`test_lateSnapshotDoesNotCountForTheNextPrint()`**

_No docstring._

</details>

#### class `CameraManagerTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (13)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`webcam(snapshot, canSnapshot=True, flipH=False, flipV=False, rotate90=False)`**

_No docstring._

**`takeSnapshot(webcam, **kwargs)`**

_No docstring._

**`test_snapshotIsStoredAsDelivered()`**

_No docstring._

**`test_snapshotIsTurnedLikeTheWebcamIsConfigured()`**

_No docstring._

**`test_withoutWebcamNothingIsStored()`**

_No docstring._

**`test_webcamThatCannotTakeSnapshots()`**

_No docstring._

**`test_failingWebcamIsNoError()`**

_No docstring._

**`test_errorPageInsteadOfAnImageIsNotStored()`**

_No docstring._

**`test_previewIsStoredAsPng()`**

_No docstring._

**`test_pluginThumbnailFromItsDataFolder()`**

_No docstring._

**`test_missingPluginThumbnail()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (4)</summary>

**`createPlugin(settings=None, fileManager=None)`**

_No docstring._

**`imageBytes(format, size=(40, 20))`**

_No docstring._

**`isRed(pixel)`**

_No docstring._

**`isBlue(pixel)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_PrintJobModel`

#### class `PrintJobModelTestCase`

Bases: `unittest.TestCase`

A print job that is still being captured must not touch the database.

The capture used to read the (empty) backrefs of the unsaved job outside any
connection scope; with a dead MySQL connection that failed with "server has gone
away" and the print job was never stored.

<details>
<summary>Methods (4)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_unsavedJobDoesNotQueryTheDatabase()`**

_No docstring._

**`test_savedJobStillLoadsItsChildren()`**

_No docstring._

</details>

#### class `ReleaseThreadConnectionTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_closesAConnectionHeldOutsideAScope()`**

_No docstring._

**`test_keepsTheConnectionInsideAScope()`**

_No docstring._

**`test_keepsTheConnectionDuringATransaction()`**

_No docstring._

**`test_withoutDatabaseIsANoOp()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_PrintJobReport`

Tests for the default print job report templates.

2026-10-06: the multi-job report returned HTTP 500 on every instance, because it always
loads all jobs and K9 job 146 had been stored without any filament row ("'dict object' has
no attribute 'total'"). The single report failed the same way for that job, and for every
job that did not print on tool0 (U1 jobs on T2/T3 have no tool0 row).

#### class `SinglePrintJobReportTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`test_jobOnAnotherHeadShowsItsSpool()`**

_No docstring._

**`test_everyToolOfAMultiToolJobIsNamed()`**

_No docstring._

**`test_noteTextIsEscaped()`**

_No docstring._

**`test_jobWithoutFilamentRows()`**

_No docstring._

</details>

#### class `MultiPrintJobReportTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (2)</summary>

**`test_noteTextIsEscaped()`**

_No docstring._

**`test_jobWithoutFilamentRowsDoesNotBreakTheReport()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (4)</summary>

**`renderReport(reportType, printJobModelAsJson)`**

_No docstring._

**`createToolFilament(toolId, spoolName, material)`**

_No docstring._

**`createTotalFilament()`**

_No docstring._

**`createJob(fileName, filamentModels)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_PrintJobService`

#### class `PrintJobServiceTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`init_database()`**

_No docstring._

**`test_createPrintJob()`**

_No docstring._

**`test_readFilamentModels()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_PrintJobUtils`

Tests for deciding whether a stored print job can be selected for printing again.

The job in the database holds a path, but two different forms of it are needed: the
storage-relative one, which is the only thing OctoPrint's file manager accepts, and the
absolute one on disk, which is what a person reads in a tooltip or an error message.
Mixing the two is what broke "Select for printing" on OctoPrint 2.0: 1.x still resolved an
absolute path back to its relative form, 2.0 joins it onto the storage root instead and
ends up with a doubled path that exists nowhere.

#### class `FakeStorageError`

Bases: `Exception`

#### class `FakeFileManager`

The few file manager methods this code uses, with the same path arithmetic as
OctoPrint's LocalFileStorage, so the tests exercise the real resolution rules.

<details>
<summary>Methods (2)</summary>

**`path_on_disk(origin, path)`**

_No docstring._

**`path_in_storage(origin, path)`**

_No docstring._

</details>

#### class `PrintJobUtilsTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (16)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_localFileIsReprintable()`**

_No docstring._

**`test_localFileMissing()`**

_No docstring._

**`test_absolutePathInDatabaseIsNormalized()`**

_No docstring._

**`test_leadingSlashIsStripped()`**

_No docstring._

**`test_fileNameIsUsedWhenPathIsEmpty()`**

_No docstring._

**`test_originNoneIsTreatedAsLocal()`**

_No docstring._

**`test_printerHostedJobKeepsThePlainPath()`**

_No docstring._

**`test_printerHostedJobWithFolder()`**

_No docstring._

**`test_placeholderPathIsNotReprintable()`**

_No docstring._

**`test_emptyPathAndNameIsNotReprintable()`**

_No docstring._

**`test_isPlaceholderFilePath()`**

_No docstring._

**`test_pathOnDiskRaisingIsNotAnError()`**

_No docstring._

**`test_pathInStorageRaisingFallsBackToTheStoredPath()`**

_No docstring._

**`test_localPathCandidatesHoldsOnlyTheRecordedPath()`**

_No docstring._

</details>

#### class `SdFlagTest`

Bases: `unittest.TestCase`

The destination the selection goes to. 'sd' is only a way of saying "not the local
storage"; since OctoPrint 2.0 FileDestinations.SDCARD and .PRINTER are the same value,
so every printer-hosted job - sd-card, Bambu, Klipper - takes the same branch.

<details>
<summary>Methods (3)</summary>

**`test_localJobsDoNotGoToThePrinterStorage()`**

_No docstring._

**`test_jobsWithoutOriginAreTreatedAsLocal()`**

_No docstring._

**`test_printerHostedJobsGoToThePrinterStorage()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_PrinterFileSlicerSettings`

#### class `UnseekableStream`

Bases: `io.RawIOBase`

A download stream like the Moonraker connector's, without seek().

<details>
<summary>Methods (3)</summary>

**`readable()`**

_No docstring._

**`readinto(target)`**

_No docstring._

**`seekable()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (12)</summary>

**`bambuGcode(layerHeight)`**

_No docstring._

**`orcaGcode()`**

_No docstring._

**`build3mf(members)`**

_No docstring._

**`test_resolvePrinterFilePath()`**

_No docstring._

**`test_selectPlateGcode()`**

_No docstring._

**`test_bambu3mfReadsThePrintedPlate()`**

_No docstring._

**`test_3mfWithoutGcodeHasNoSettings()`**

_No docstring._

**`test_plainGcodeFromAnUnseekableStream()`**

_No docstring._

**`test_gcodeWithoutSettings()`**

_No docstring._

**`test_noTempFilesAreLeftBehind()`**

_No docstring._

**`test_parserReadsFromAHandle()`**

_No docstring._

**`test_parserSurvivesInvalidUtf8()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_ResetAbleLogFileHandler`

Tests for the per-print technical log handler.

The handler is driven once per print job, in this order (see __init__.py):
resetLog() and startLogging() when the print starts, stopLogging() and
readLogContent() when it ends. resetLog() is the very first statement of
_printJobStarted() and that call is not guarded, so anything it raises aborts
the print-start handling and the job is never captured - which is why both
file-touching methods have to tolerate a missing log file.

#### class `ResetAbleLogFileHandlerTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (8)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_everyPrintJobOfASessionIsLogged()`**

_No docstring._

**`test_onlyTheCapturedLoggerIsWrittenAndOnlyWhileLoggingIsStarted()`**

_No docstring._

**`test_resetLogSurvivesAMissingLogFile()`**

_No docstring._

**`test_resetLogSurvivesASecondPrintStartedForTheSamePrint()`**

_No docstring._

**`test_readLogContentReturnsEmptyWhenThereIsNoLogFile()`**

_No docstring._

**`test_loggingContinuesAfterTheLogWasRead()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_SelectionErrorDisclosure`

Tests that a failed "select for printing" does not hand the exception text to the client.

Code-scanning alert #4 (py/stack-trace-exposure) flagged the selection route: it was the
only one of the eleven that is reachable without SETTINGS rights - EDIT_JOB is enough - so
an operator who is not an admin could read whatever the exception carried. In practice
that is a filesystem path or a storage-backend internal, not a formatted traceback, but
neither belongs in a popup. The detail stays in the log, where self._logger.exception
already put it.

The handler cannot be called without a running OctoPrint, so the two failure paths are
checked on the source: the client message must not interpolate the exception, and the
logging call that keeps the detail must still be there.

#### class `TestSelectionErrorDisclosure`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`setUp()`**

_No docstring._

**`test_no_selection_failure_sends_the_exception_to_the_client()`**

_No docstring._

**`test_the_detail_is_still_logged()`**

_No docstring._

**`test_the_reason_codes_the_frontend_branches_on_are_unchanged()`**

_No docstring._

**`test_the_client_is_pointed_at_the_log()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (2)</summary>

**`readApiSource()`**

_No docstring._

**`selectionHandlerSource(source)`**

put_select_printjob plus the helpers it fails through, up to the next route.

The slice deliberately runs past the handler body to the DELETE JOB route, so that
_selectionFailed and _buildNotSelectableMessage - which sit between the two and carry
the actual message building - are covered as well.

</details>

### `octoprint_PrintJobHistoryExtended.test.test_SlicerSettingsParser`

#### Functions

<details>
<summary>Functions (2)</summary>

**`test_parseSettings()`**

_No docstring._

**`test_slicerexpresions()`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_SnapshotRoutes`

Tests that the frontend only requests snapshot routes the plugin actually serves.

"Take picture" used to point the video stream's img at /plugin/.../mysnapshot to freeze
the picture during the shutter animation, but the UrlProxyHandler serving that route had
never been enabled. Every click produced a 404 and no freeze, while the snapshot itself
was taken correctly by the call right after - so nothing looked broken except the log.

#### class `TestSnapshotRoutes`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_no_javascript_requests_the_mysnapshot_route()`**

_No docstring._

**`test_the_snapshot_route_the_dialog_uses_is_actually_served()`**

_No docstring._

**`test_the_dead_proxy_handler_is_not_reintroduced()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (2)</summary>

**`readJs(fileName)`**

_No docstring._

**`servedBlueprintRoutes()`**

The route rules the plugin's API blueprint declares.

</details>

### `octoprint_PrintJobHistoryExtended.test.test_SpoolManagerUsage`

Tests for taking the filament usage and the tool mapping over from SpoolManagerExtended.

The plugin class cannot be instantiated without a running OctoPrint, so the methods are
exercised on an instance created without __init__ that provides only what they touch.

#### class `FakeSettings`

<details>
<summary>Methods (1)</summary>

**`get(path)`**

_No docstring._

</details>

#### class `FakeDatabaseManager`

<details>
<summary>Methods (2)</summary>

**`loadPrintJob(databaseId)`**

_No docstring._

**`updatePrintJob(printJobModel)`**

_No docstring._

</details>

#### class `DatabaseTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`createStoredPrintJob()`**

_No docstring._

**`waitFor(plugin, printJob)`**

_No docstring._

</details>

#### class `PrintJobUsageReportTestCase`

Bases: `DatabaseTestCase`

<details>
<summary>Methods (13)</summary>

**`test_reportFillsTheWaitingJob()`**

_No docstring._

**`test_reportForAnotherFileIsIgnored()`**

_No docstring._

**`test_reportForAnotherPrintOfTheSameFileIsIgnored()`**

_No docstring._

**`test_reportWithoutAKnownFileIsTaken()`**

_No docstring._

**`test_reportWithAStartWithinThePrintIsTaken()`**

_No docstring._

**`test_emptyReportChangesNothing()`**

_No docstring._

**`test_reportWithoutWaitingJobIsIgnored()`**

_No docstring._

**`test_perToolEventAndReportConverge()`**

_No docstring._

**`test_reportFillsAJobStoredWithoutFilament()`**

_No docstring._

**`test_spoolChangedDuringTheJobNamesAllSpools()`**

_No docstring._

**`test_singleSpoolKeepsTheCapturedSpool()`**

_No docstring._

**`test_perToolEventIsIgnoredWhenThePeerReportsWholeJobs()`**

_No docstring._

**`test_perToolEventStillFillsTheJobForAnOlderPeer()`**

_No docstring._

</details>

#### class `JobFilamentUsageTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`test_usesThePhysicalToolsFromSpoolManager()`**

_No docstring._

**`test_olderSpoolManagerFallsBack()`**

_No docstring._

**`test_unknownJobFallsBack()`**

_No docstring._

**`test_failingSpoolManagerFallsBack()`**

_No docstring._

**`test_withoutSpoolManager()`**

_No docstring._

</details>

#### class `TemperatureTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (12)</summary>

**`createJob(calculatedLengthByTool)`**

_No docstring._

**`storedTemperatures(printJob)`**

_No docstring._

**`printTemperatures(plugin, *samples)`**

_No docstring._

**`test_collectsEveryReportedTool()`**

_No docstring._

**`test_heaterTheConnectorHasNoNameForIsSkipped()`**

_No docstring._

**`test_purgeBeforeThePrintIsNotThePrintTemperature()`**

_No docstring._

**`test_firstLayerTemperatureDoesNotWin()`**

_No docstring._

**`test_onATieTheLaterTargetWins()`**

_No docstring._

**`test_actualOnlyCountsWithoutAnyTarget()`**

_No docstring._

**`test_usedToolThePrinterDoesNotReportIsUnknown()`**

_No docstring._

**`test_hottestUsedToolIsTheNozzleTemperature()`**

_No docstring._

**`test_withoutCalculatedDataTheDefaultToolIsUsed()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (2)</summary>

**`createPlugin(spoolManager=None)`**

_No docstring._

**`usageReport(tools, job=None, printStatus='success')`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_StatisticFilament`

Tests that the statistic counts the filament of recorded and of imported jobs.

Recorded jobs store one filament entry per tool plus a "total"; CSV-imported jobs store
only the "total". The statistic used to skip every "total", so imported jobs added
0 m / 0 g and no material or spool.

#### class `TestFilamentsForStatistic`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_recorded_jobs_count_their_tools_only()`**

_No docstring._

**`test_imported_jobs_count_their_total()`**

_No docstring._

**`test_a_job_without_filament_counts_nothing()`**

_No docstring._

</details>

#### class `TestStatisticWithImportedJobs`

Bases: `unittest.TestCase`

<details>
<summary>Methods (4)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`insertJob(fileName, start, filaments)`**

_No docstring._

**`test_imported_and_recorded_jobs_are_both_counted()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`filament(toolId, length=None, weight=None, material=None, spoolName=None)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_StringUtils`

Tests for shortening the technical log so it still fits into the database column.

#### class `ShortenInTheMiddleTest`

Bases: `unittest.TestCase`

<details>
<summary>Methods (6)</summary>

**`test_textThatFitsIsUnchanged()`**

_No docstring._

**`test_longLogFitsTheLimitAndKeepsBothEnds()`**

_No docstring._

**`test_onlyWholeLinesAreKept()`**

_No docstring._

**`test_noteCountsWhatWasLeftOut()`**

_No docstring._

**`test_limitCountsBytesNotCharacters()`**

_No docstring._

**`test_oneLongLineWithoutLineBreaks()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`logLines(count, text='Could not read the current temperature')`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_StringUtilsConversions`

Formatting and conversion helpers of StringUtils.

#### Functions

<details>
<summary>Functions (14)</summary>

**`test_multiple_replace()`**

_No docstring._

**`test_seconds_to_text(seconds, text)`**

_No docstring._

**`test_duration_to_seconds(text, seconds)`**

_No docstring._

**`test_duration_round_trip()`**

_No docstring._

**`test_format_time_delta()`**

_No docstring._

**`test_compact_time_delta(delta, text)`**

_No docstring._

**`test_compact_time_delta_needs_a_timedelta()`**

_No docstring._

**`test_date_and_datetime_parsing()`**

_No docstring._

**`test_number_conversions(value, as_float, as_float_or_zero, as_int)`**

_No docstring._

**`test_format_float_save()`**

_No docstring._

**`test_empty_checks()`**

_No docstring._

**`test_formatted_size(size, text)`**

_No docstring._

**`test_byte_and_text_conversions()`**

_No docstring._

**`test_print_methods_of_a_class(capsys)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_TemplateAutoescape`

Tests for declaring the plugin's templates as autoescaped.

OctoPrint 2.0 logs a warning on every start for a plugin that does not override
is_template_autoescaped(), and OctoPrint 2.1 enforces autoescaping for all plugins. The UI
templates must render exactly the same with autoescaping on, otherwise the flag would
change what the user sees.

#### class `TemplateAutoescapeTestCase`

Bases: `unittest.TestCase`

<details>
<summary>Methods (3)</summary>

**`test_pluginDeclaresItsTemplatesAutoescaped()`**

_No docstring._

**`test_uiTemplatesRenderTheSameWithAutoescape()`**

_No docstring._

**`test_uiTemplatesHaveNoMarkupBypass()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`renderUiTemplate(templateName, autoescape)`**

_No docstring._

</details>

### `octoprint_PrintJobHistoryExtended.test.test_UploadPaths`

Tests that the upload routes only move files OctoPrint stored and only into their folder.

The routes take the uploaded file's path from a form field and, for snapshots, the target
name from the URL. Both are checked: the source must lie in the system temp folder, where
OctoPrint keeps uploads, and the snapshot must stay in the snapshot folder.

#### class `TestResolvedInside`

Bases: `unittest.TestCase`

<details>
<summary>Methods (7)</summary>

**`setUp()`**

_No docstring._

**`tearDown()`**

_No docstring._

**`test_a_file_in_the_folder_is_accepted()`**

_No docstring._

**`test_parent_references_cannot_leave_the_folder()`**

_No docstring._

**`test_a_folder_sharing_the_name_prefix_is_outside()`**

_No docstring._

**`test_a_symlink_pointing_out_of_the_folder_is_rejected()`**

_No docstring._

**`test_the_folder_itself_is_not_a_file_inside_it()`**

_No docstring._

</details>

#### class `TestUploadedFileLocation`

Bases: `unittest.TestCase`

<details>
<summary>Methods (5)</summary>

**`setUp()`**

_No docstring._

**`location(form)`**

_No docstring._

**`test_a_file_in_the_temp_folder_is_returned()`**

_No docstring._

**`test_a_path_outside_the_temp_folder_is_ignored()`**

_No docstring._

**`test_a_request_without_upload_is_ignored()`**

_No docstring._

</details>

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
<summary>Members (33)</summary>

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
<summary>Members (16)</summary>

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
<summary>Members (10)</summary>

**`summaryItems(total, failedTogether)`**

The figures of the summary line: a bold value and the text after it.

**`load()`**

Loads what the current view shows; nothing while the sub-tab is not on screen.

**`shown()`**

The sub-tab came into view.

**`hidden()`**

The sub-tab left the view.

**`openMonth(month)`**

From the year view to one of its months.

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
<summary>Members (29)</summary>

**`canEdit()`**

Supplied by the owning view model, which is the side that knows the permission
names. Defaults to denying, so a caller that forgets it cannot leak a request.

**Returns (boolean):** Whether the user may edit print jobs.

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

**`savePrintJobItem()`**

Stores the job and closes the dialog.

**`deletePrintJobItem()`**

Deletes the job after asking.

**`reportPrintJobItem()`**

Opens the report of the job in a new tab.

**`selectForPrinting()`**

Selects the job's file for printing and closes the dialog.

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
<summary>Members (7)</summary>

**`init(currentPluginId)`**

Keeps the plugin id for the request URLs.

**Parameters**

- `currentPluginId` (string): Plugin identifier.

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
<summary>Members (6)</summary>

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

#### `PrintJobItem(data)`

One print job of the table, with observables for every field.

**Parameters**

- `data` (Object): Print job as sent by the server.

<details>
<summary>Members (1)</summary>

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
<summary>Members (44)</summary>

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

**`loadKnownInstances()`**

Loads the instance names for the instance filter.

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
<summary>Members (1)</summary>

**`assignResetSettingsFeature(PLUGIN_ID_string, mapSettingsToViewModel_function)`**

Shows the button on this plugin's settings page and binds it: after asking, it fills
the defaults into the dialog; nothing is stored until the user saves.

**Parameters**

- `PLUGIN_ID_string` (string): Plugin identifier.
- `mapSettingsToViewModel_function` (Function): Applies the loaded defaults to the view model.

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
<summary>Members (14)</summary>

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
