# Report for 0.8.9 release

The test coverage report in `html` format using [go-coverage-report](https://github.com/marketplace/actions/go-coverage-report) is available [here](https://raw.githubusercontent.com/wiki/Lifailon/lazyjournal/coverage.html).

During testing, the interface operation is checked in the disabled `tcell` mode, as well as the reading and coloring time of all available logs in Linux, macOS and Windows systems.

To combine test results from different systems [gosovmerge](https://github.com/wadey/gocovmerge) is used.

# 📈 Coverage history

![](https://raw.githubusercontent.com/wiki/Lifailon/lazyjournal/coverage-chart.svg)

# 🧪 Unit test coverage
![](https://raw.githubusercontent.com/wiki/Lifailon/lazyjournal/coverage.svg)
- 🐧 **Linux**: 59.8%
- 🐳 **Docker**: 6.4%
- 🍏 **macOS**: 20.4%
- 💻 **Windows**: 39.4%

**Total**: 63.0%
# 📚 Functions coverage
A summary table showing test coverage for functions

|File|Line|Function|Coverage|
|-|-|-|-|
|iouring_linux.go|10|platformIOUringMmap|100.0%|
|iouring_linux.go|20|platformIOUringSetup|75.0%|
|iouring_linux.go|33|platformIOUringEnter|75.0%|
|iouring_linux.go|49|platformIOUringMunmap|100.0%|
|iouring_linux.go|53|platformIOUringClose|100.0%|
|reader.go|76|ioUringSyscalls|50.0%|
|reader.go|90|mmapUring|66.7%|
|reader.go|97|uint32At|100.0%|
|reader.go|101|newIOUringReader|72.5%|
|reader.go|172|readAtOffset|86.7%|
|reader.go|227|Read|0.0%|
|reader.go|231|ReadAt|81.8%|
|reader.go|249|Close|85.7%|
|readers.go|20|NewStdinReader|0.0%|
|readers.go|25|Read|0.0%|
|readers.go|37|Close|0.0%|
|readers.go|49|NewFileReaderAt|100.0%|
|readers.go|54|ReadAt|57.1%|
|readers.go|66|Close|66.7%|
|wevtapi_other.go|7|ListChannels|0.0%|
|wevtapi_other.go|11|ReadChannel|0.0%|
|main.go|84|UnmarshalYAML|92.9%|
|main.go|105|String|100.0%|
|main.go|409|showHelp|100.0%|
|main.go|450|showConfig|98.2%|
|main.go|555|homeDir|42.9%|
|main.go|571|showAudit|75.2%|
|main.go|979|getConfig|39.3%|
|main.go|1018|parseConfig|100.0%|
|main.go|1026|setupLogging|100.0%|
|main.go|1122|parseColorStyle|100.0%|
|main.go|1144|applyInterfaceColors|98.0%|
|main.go|1204|journalCheck|0.0%|
|main.go|1237|remoteGetOS|100.0%|
|main.go|1255|shellQuote|100.0%|
|main.go|1260|sshExec|92.9%|
|main.go|1284|sshExec|100.0%|
|main.go|1300|command|100.0%|
|main.go|1306|localCommand|100.0%|
|main.go|1311|sshCommand|100.0%|
|main.go|1317|wrapCommand|100.0%|
|main.go|1323|logExec|100.0%|
|main.go|1341|formatCommandLine|100.0%|
|main.go|1352|quoteCommandArg|100.0%|
|main.go|1373|Output|100.0%|
|main.go|1381|CombinedOutput|100.0%|
|main.go|1389|Run|0.0%|
|main.go|1397|Start|80.0%|
|main.go|1407|Wait|80.0%|
|main.go|1419|logResult|100.0%|
|main.go|1447|trimCommandOutput|100.0%|
|main.go|1460|runGoCui|0.0%|
|main.go|2249|main|0.0%|
|main.go|2254|layout|88.5%|
|main.go|2425|removeANSI|100.0%|
|main.go|2430|parseDateFromName|88.9%|
|main.go|2442|loadServices|66.4%|
|main.go|2852|loadWinEvents|90.6%|
|main.go|2892|updateServicesList|92.3%|
|main.go|2909|nextService|87.0%|
|main.go|2946|prevService|83.3%|
|main.go|2975|selectServiceByIndex|84.6%|
|main.go|2997|selectService|94.7%|
|main.go|3021|loadLogAsync|100.0%|
|main.go|3030|tryLoadLogAsync|80.0%|
|main.go|3042|loadJournalLogs|70.3%|
|main.go|3220|buildJournaldArgs|100.0%|
|main.go|3255|winEventDateFilter|75.0%|
|main.go|3264|loadWinEventLog|71.4%|
|main.go|3295|formatWinEventNative|91.7%|
|main.go|3314|formatWinEventTime|66.7%|
|main.go|3322|winEventLevelRange|100.0%|
|main.go|3338|winEventLevelName|0.0%|
|main.go|3356|priorityLabel|100.0%|
|main.go|3380|nextJournalPriority|94.4%|
|main.go|3429|Name|100.0%|
|main.go|3430|Size|100.0%|
|main.go|3431|ModTime|100.0%|
|main.go|3432|Mode|100.0%|
|main.go|3433|IsDir|100.0%|
|main.go|3434|Sys|100.0%|
|main.go|3437|statFile|90.0%|
|main.go|3478|statFiles|92.3%|
|main.go|3522|loadFiles|80.0%|
|main.go|3829|loadWinFiles|71.4%|
|main.go|3987|extractDate|100.0%|
|main.go|3991|updateLogsList|85.7%|
|main.go|4003|nextFileName|93.8%|
|main.go|4028|prevFileName|93.8%|
|main.go|4053|selectFileByIndex|81.8%|
|main.go|4071|selectFile|90.9%|
|main.go|4089|loadFileLogs|38.1%|
|main.go|4538|loadWinFileLog|0.0%|
|main.go|4629|loadDockerContainer|79.3%|
|main.go|4942|updateDockerContainerList|85.7%|
|main.go|4954|nextDockerContainer|68.8%|
|main.go|4979|prevDockerContainer|68.8%|
|main.go|5004|selectDockerByIndex|81.8%|
|main.go|5022|selectDocker|90.9%|
|main.go|5039|loadDockerLogs|41.0%|
|main.go|5662|getContainersFromCompose|100.0%|
|main.go|5693|parseTimestamp|100.0%|
|main.go|5703|removeTimestamp|100.0%|
|main.go|5731|createFilterEditor|100.0%|
|main.go|5795|scheduleFilterDebounce|100.0%|
|main.go|5811|timestampFilterEditor|100.0%|
|main.go|5883|switchDate|100.0%|
|main.go|5894|dateFilterFrameColor|100.0%|
|main.go|5905|updateStatus|100.0%|
|main.go|5914|renderStatus|100.0%|
|main.go|5973|statusBool|100.0%|
|main.go|5981|statusInt|100.0%|
|main.go|5989|statusString|100.0%|
|main.go|6012|setStatusDateFilter|100.0%|
|main.go|6025|setStatusBootFilter|100.0%|
|main.go|6037|normalizeJournalPriority|100.0%|
|main.go|6061|resolveJournalPriority|100.0%|
|main.go|6077|resolveJournalBoot|100.0%|
|main.go|6088|nextJournalBoot|100.0%|
|main.go|6105|updateStatusFilterByDate|100.0%|
|main.go|6114|applyFilterList|100.0%|
|main.go|6181|filterLine|100.0%|
|main.go|6192|filterLines|100.0%|
|main.go|6234|updateDebugLoadTime|100.0%|
|main.go|6239|applyFilter|100.0%|
|main.go|6246|applyFilterLocked|100.0%|
|main.go|6350|exactFilter|100.0%|
|main.go|6390|fuzzyFilter|100.0%|
|main.go|6453|compileFilterRegex|100.0%|
|main.go|6462|regexFilter|100.0%|
|main.go|6483|tailBytes|100.0%|
|main.go|6506|readLastLines|90.2%|
|main.go|6555|readFromOffset|90.9%|
|main.go|6596|commandLineWorkers|75.0%|
|main.go|6604|readCommandLineBatches|100.0%|
|main.go|6682|processCommandLine|93.8%|
|main.go|6797|commandLineExact|100.0%|
|main.go|6804|commandLineFuzzy|100.0%|
|main.go|6811|commandLineRegex|100.0%|
|main.go|6820|commandLineColor|100.0%|
|main.go|6834|mainColor|100.0%|
|main.go|6868|lineColor|100.0%|
|main.go|6939|replaceWordLower|100.0%|
|main.go|6958|containsUser|100.0%|
|main.go|6967|urlPathColor|100.0%|
|main.go|6994|intColor|100.0%|
|main.go|7036|parseStringToInt|100.0%|
|main.go|7053|wordColor|100.0%|
|main.go|7791|ensureLogColored|86.4%|
|main.go|7826|updateLogsView|100.0%|
|main.go|7833|updateLogsViewLocked|94.4%|
|main.go|7931|viewScrollLogs|100.0%|
|main.go|7973|scrollDownLogs|91.3%|
|main.go|8006|scrollUpLogs|100.0%|
|main.go|8023|pageUpLogs|100.0%|
|main.go|8035|clearFilterEditor|87.5%|
|main.go|8053|clearFilterListEditor|83.3%|
|main.go|8064|forceWinEventReload|50.0%|
|main.go|8071|updateLogOutput|81.2%|
|main.go|8105|updateLogBackground|92.3%|
|main.go|8153|updateWindowSize|90.3%|
|main.go|8200|updateDelimiter|51.9%|
|main.go|8301|getHotkey|100.0%|
|main.go|8338|setupKeybindings|28.5%|
|main.go|9601|hotkeyColor|100.0%|
|main.go|9606|hotkeyValue|75.0%|
|main.go|9622|fetchLatestVersion|89.5%|
|main.go|9662|versionStatus|68.8%|
|main.go|9695|showInterfaceHelp|98.8%|
|main.go|9826|closeHelp|50.0%|
|main.go|9833|showInterfaceInfo|94.7%|
|main.go|9859|closeInfo|50.0%|
|main.go|9866|showInterfaceManager|94.2%|
|main.go|9962|closeManager|60.0%|
|main.go|9981|restoreMainFocus|81.8%|
|main.go|9999|moveCursorUp|62.5%|
|main.go|10014|moveCursorDown|60.0%|
|main.go|10032|getSelectedLine|52.9%|
|main.go|10140|nextViewManager|95.0%|
|main.go|10170|getDockerContext|100.0%|
|main.go|10183|getKubernetesContext|100.0%|
|main.go|10200|getKubernetesNamespace|100.0%|
|main.go|10222|setCountLogViewUp|100.0%|
|main.go|10256|setCountLogViewDown|100.0%|
|main.go|10289|setFilterModeUp|91.4%|
|main.go|10372|setFilterModeDown|86.5%|
|main.go|10447|setUnitListRight|40.7%|
|main.go|10482|setUnitListLeft|30.4%|
|main.go|10516|setLogFilesListRight|62.3%|
|main.go|10591|setLogFilesListLeft|58.3%|
|main.go|10661|setContainersListRight|95.0%|
|main.go|10690|setContainersListLeft|95.0%|
|main.go|10720|nextView|84.9%|
|main.go|10923|backView|70.6%|
|main.go|11121|setSelectView|90.0%|
|main.go|11175|syscallClipboard|75.0%|
|main.go|11184|getVisibleLogs|68.4%|
|main.go|11214|copyToClipboard|100.0%|
|main.go|11222|clearANSI|100.0%|
|main.go|11254|quit|100.0%|
# 📰 Test report
A list of tests and their execution results, generated using [tparse](https://github.com/mfridman/tparse) on Linux.

## 📦 Package **`github.com/Lifailon/lazyjournal`**

Tests: ✓ 444 passed | 7 skipped | 0 failed

<details>

<summary>Click for test summary</summary>

| Status  | Elapsed |                                              Test                                               |
|---------|---------|-------------------------------------------------------------------------------------------------|
| 🟢 PASS | 208.60  | TestMockInterface                                                                               |
| 🟢 PASS |  5.52   | TestFlags                                                                                       |
| 🟢 PASS |  3.35   | TestLinuxJournal                                                                                |
| 🟢 PASS |  1.79   | TestLinuxJournal/System_units                                                                   |
| 🟢 PASS |  1.28   | TestUnixFiles                                                                                   |
| 🟢 PASS |  1.13   | TestLinuxJournal/User_units                                                                     |
| 🟢 PASS |  0.56   | TestUnixFiles/Process_descriptor_logs                                                           |
| 🟢 PASS |  0.54   | TestUnixFiles/Optional_package_logs                                                             |
| 🟢 PASS |  0.40   | TestLinuxJournal/System_journals                                                                |
| 🟢 PASS |  0.17   | TestUnixFiles/System_var_logs                                                                   |
| 🟢 PASS |  0.11   | TestScheduleFilterDebounce                                                                      |
| 🟢 PASS |  0.07   | TestDockerContainer                                                                             |
| 🟢 PASS |  0.07   | TestDockerContainer/Docker                                                                      |
| 🟢 PASS |  0.03   | TestLinuxJournal/Kernel_boot                                                                    |
| 🟢 PASS |  0.02   | TestProcessCommandLineOutputError                                                               |
| 🟢 PASS |  0.02   | TestReadLastLines                                                                               |
| 🟢 PASS |  0.02   | TestRenderStatus                                                                                |
| 🟢 PASS |  0.01   | TestAppCommandLogging                                                                           |
| 🟢 PASS |  0.01   | TestLinuxJournal/Audit                                                                          |
| 🟢 PASS |  0.01   | TestWordColor                                                                                   |
| 🟢 PASS |  0.01   | TestFilter                                                                                      |
| 🟢 PASS |  0.01   | TestTimestampFilterEditor                                                                       |
| 🟢 PASS |  0.01   | TestColor                                                                                       |
| 🟢 PASS |  0.01   | TestSSHManagerNavigation                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/ALERT_status                                                                      |
| 🟢 PASS |  0.00   | TestAppCommandLogging/logging_disabled                                                          |
| 🟢 PASS |  0.00   | TestCloseInfo                                                                                   |
| 🟢 PASS |  0.00   | TestMoveCursorUp                                                                                |
| 🟢 PASS |  0.00   | TestMoveCursorDown                                                                              |
| 🟢 PASS |  0.00   | TestNextViewManager                                                                             |
| 🟢 PASS |  0.00   | TestCloseManager                                                                                |
| 🟢 PASS |  0.00   | TestRestoreMainFocusAfterManager                                                                |
| 🟢 PASS |  0.00   | TestCloseHelp                                                                                   |
| 🟢 PASS |  0.00   | TestShellQuote                                                                                  |
| 🟢 PASS |  0.00   | TestShellQuote/empty                                                                            |
| 🟢 PASS |  0.00   | TestShellQuote/simple                                                                           |
| 🟢 PASS |  0.00   | TestShellQuote/spaces                                                                           |
| 🟢 PASS |  0.00   | TestShellQuote/single_quote                                                                     |
| 🟢 PASS |  0.00   | TestShellQuote/glob                                                                             |
| 🟢 PASS |  0.00   | TestShellQuote/dollar                                                                           |
| 🟢 PASS |  0.00   | TestShellQuote/semicolon                                                                        |
| 🟢 PASS |  0.00   | TestShellQuote/double_quotes                                                                    |
| 🟢 PASS |  0.00   | TestShellQuote/stat_format                                                                      |
| 🟢 PASS |  0.00   | TestShellQuote/docker_format                                                                    |
| 🟢 PASS |  0.00   | TestShellQuote/jsonpath                                                                         |
| 🟢 PASS |  0.00   | TestSSHExec                                                                                     |
| 🟢 PASS |  0.00   | TestSSHExec/local_nil_ctx                                                                       |
| 🟢 PASS |  0.00   | TestSSHExec/local_with_ctx                                                                      |
| 🟢 PASS |  0.00   | TestSSHExec/ssh_nil_ctx                                                                         |
| 🟢 PASS |  0.00   | TestSSHExec/ssh_with_ctx                                                                        |
| 🟢 PASS |  0.00   | TestSSHExec/ssh_quoting_spaces_and_glob                                                         |
| 🟢 PASS |  0.00   | TestSSHExec/ssh_single_quote_escaping                                                           |
| 🟢 PASS |  0.00   | TestSSHExec/ssh_does_not_mutate_options                                                         |
| 🟢 PASS |  0.00   | TestAppSSHExec                                                                                  |
| 🟢 PASS |  0.00   | TestAppSSHExec/local                                                                            |
| 🟢 PASS |  0.00   | TestAppSSHExec/ssh                                                                              |
| 🟢 PASS |  0.00   | TestRemoteGetOS                                                                                 |
| 🟢 PASS |  0.00   | TestRemoteGetOS/linux                                                                           |
| 🟢 PASS |  0.00   | TestRemoteGetOS/error                                                                           |
| 🟢 PASS |  0.00   | TestStatFile                                                                                    |
| 🟢 PASS |  0.00   | TestStatFile/local                                                                              |
| 🟢 PASS |  0.00   | TestStatFile/ssh_valid                                                                          |
| 🟢 PASS |  0.00   | TestStatFile/ssh_invalid_fields                                                                 |
| 🟢 PASS |  0.00   | TestStatFile/ssh_bad_size                                                                       |
| 🟢 PASS |  0.00   | TestStatFiles                                                                                   |
| 🟢 PASS |  0.00   | TestStatFiles/empty                                                                             |
| 🟢 PASS |  0.00   | TestStatFiles/ssh_valid                                                                         |
| 🟢 PASS |  0.00   | TestStatFiles/ssh_invalid                                                                       |
| 🟢 PASS |  0.00   | TestGetContainersFromCompose                                                                    |
| 🟢 PASS |  0.00   | TestGetContainersFromCompose/docker_success                                                     |
| 🟢 PASS |  0.00   | TestGetContainersFromCompose/docker-compose_success                                             |
| 🟢 PASS |  0.00   | TestGetContainersFromCompose/error                                                              |
| 🟢 PASS |  0.00   | TestStatusBool                                                                                  |
| 🟢 PASS |  0.00   | TestStatusBool/on                                                                               |
| 🟢 PASS |  0.00   | TestStatusBool/off                                                                              |
| 🟢 PASS |  0.00   | TestStatusInt                                                                                   |
| 🟢 PASS |  0.00   | TestStatusInt/200                                                                               |
| 🟢 PASS |  0.00   | TestStatusInt/500                                                                               |
| 🟢 PASS |  0.00   | TestStatusInt/1000                                                                              |
| 🟢 PASS |  0.00   | TestStatusInt/5000                                                                              |
| 🟢 PASS |  0.00   | TestStatusInt/10000                                                                             |
| 🟢 PASS |  0.00   | TestStatusInt/150000                                                                            |
| 🟢 PASS |  0.00   | TestStatusInt/200000                                                                            |
| 🟢 PASS |  0.00   | TestStatusInt/0                                                                                 |
| 🟢 PASS |  0.00   | TestStatusInt/000                                                                               |
| 🟢 PASS |  0.00   | TestStatusInt/1234                                                                              |
| 🟢 PASS |  0.00   | TestStatusString                                                                                |
| 🟢 PASS |  0.00   | TestStatusString/#00                                                                            |
| 🟢 PASS |  0.00   | TestStatusString/true                                                                           |
| 🟢 PASS |  0.00   | TestStatusString/false                                                                          |
| 🟢 PASS |  0.00   | TestStatusString/on                                                                             |
| 🟢 PASS |  0.00   | TestStatusString/off                                                                            |
| 🟢 PASS |  0.00   | TestStatusString/stream                                                                         |
| 🟢 PASS |  0.00   | TestStatusString/json                                                                           |
| 🟢 PASS |  0.00   | TestStatusString/all                                                                            |
| 🟢 PASS |  0.00   | TestStatusString/default                                                                        |
| 🟢 PASS |  0.00   | TestStatusString/debug                                                                          |
| 🟢 PASS |  0.00   | TestStatusString/warn                                                                           |
| 🟢 PASS |  0.00   | TestStatusString/info                                                                           |
| 🟢 PASS |  0.00   | TestStatusString/notice                                                                         |
| 🟢 PASS |  0.00   | TestStatusString/err                                                                            |
| 🟢 PASS |  0.00   | TestStatusString/crit                                                                           |
| 🟢 PASS |  0.00   | TestStatusString/alert                                                                          |
| 🟢 PASS |  0.00   | TestStatusString/emerg                                                                          |
| 🟢 PASS |  0.00   | TestStatusString/Verbose                                                                        |
| 🟢 PASS |  0.00   | TestStatusString/Information                                                                    |
| 🟢 PASS |  0.00   | TestStatusString/Warning                                                                        |
| 🟢 PASS |  0.00   | TestStatusString/Error                                                                          |
| 🟢 PASS |  0.00   | TestStatusString/Critical                                                                       |
| 🟢 PASS |  0.00   | TestStatusString/since                                                                          |
| 🟢 PASS |  0.00   | TestStatusString/until                                                                          |
| 🟢 PASS |  0.00   | TestStatusString/since_&_until                                                                  |
| 🟢 PASS |  0.00   | TestStatusString/current                                                                        |
| 🟢 PASS |  0.00   | TestStatusString/previous                                                                       |
| 🟢 PASS |  0.00   | TestSetStatusDateFilter                                                                         |
| 🟢 PASS |  0.00   | TestSetStatusDateFilter/linux_since                                                             |
| 🟢 PASS |  0.00   | TestSetStatusDateFilter/linux_until                                                             |
| 🟢 PASS |  0.00   | TestSetStatusDateFilter/linux_since_&_until                                                     |
| 🟢 PASS |  0.00   | TestSetStatusDateFilter/linux_disabled                                                          |
| 🟢 PASS |  0.00   | TestSetStatusDateFilter/windows_since                                                           |
| 🟢 PASS |  0.00   | TestSetStatusDateFilter/windows_until                                                           |
| 🟢 PASS |  0.00   | TestSetStatusDateFilter/windows_since_&_until                                                   |
| 🟢 PASS |  0.00   | TestSetStatusDateFilter/windows_disabled                                                        |
| 🟢 PASS |  0.00   | TestSetStatusBootFilter                                                                         |
| 🟢 PASS |  0.00   | TestSetStatusBootFilter/all                                                                     |
| 🟢 PASS |  0.00   | TestSetStatusBootFilter/current                                                                 |
| 🟢 PASS |  0.00   | TestSetStatusBootFilter/previous                                                                |
| 🟢 PASS |  0.00   | TestResolveJournalBoot                                                                          |
| 🟢 PASS |  0.00   | TestResolveJournalBoot/flag_over_config                                                         |
| 🟢 PASS |  0.00   | TestResolveJournalBoot/config_fallback                                                          |
| 🟢 PASS |  0.00   | TestResolveJournalBoot/default                                                                  |
| 🟢 PASS |  0.00   | TestNextJournalBoot                                                                             |
| 🟢 PASS |  0.00   | TestNextJournalBoot/all                                                                         |
| 🟢 PASS |  0.00   | TestNextJournalBoot/current                                                                     |
| 🟢 PASS |  0.00   | TestNextJournalBoot/previous                                                                    |
| 🟢 PASS |  0.00   | TestNextJournalBoot/previous_to_flag_value                                                      |
| 🟢 PASS |  0.00   | TestNextJournalBoot/flag_value_to_all                                                           |
| 🟢 PASS |  0.00   | TestNextJournalBoot/unknown_value                                                               |
| 🟢 PASS |  0.00   | TestBuildJournaldArgs                                                                           |
| 🟢 PASS |  0.00   | TestCommandRegexFilter                                                                          |
| 🟢 PASS |  0.00   | TestUpdateStatus                                                                                |
| 🟢 PASS |  0.00   | TestRenderStatusNoHelp                                                                          |
| 🟢 PASS |  0.00   | TestRenderStatusNarrowAndFallback                                                               |
| 🟢 PASS |  0.00   | TestStatusStringUnknown                                                                         |
| 🟢 PASS |  0.00   | TestUpdateStatusFilterByDate                                                                    |
| 🟢 PASS |  0.00   | TestCompileFilterRegex                                                                          |
| 🟢 PASS |  0.00   | TestExactFilter                                                                                 |
| 🟢 PASS |  0.00   | TestFuzzyFilter                                                                                 |
| 🟢 PASS |  0.00   | TestRegexFilter                                                                                 |
| 🟢 PASS |  0.00   | TestFilterLine                                                                                  |
| 🟢 PASS |  0.00   | TestFilterLines                                                                                 |
| 🟢 PASS |  0.00   | TestTailBytes                                                                                   |
| 🟢 PASS |  0.00   | TestTailBytes/zero                                                                              |
| 🟢 PASS |  0.00   | TestWordColor/unblock                                                                           |
| 🟢 PASS |  0.00   | TestTailBytes/empty                                                                             |
| 🟢 PASS |  0.00   | TestTailBytes/less_than_limit                                                                   |
| 🟢 PASS |  0.00   | TestTailBytes/limit                                                                             |
| 🟢 PASS |  0.00   | TestTailBytes/no_trailing_newline                                                               |
| 🟢 PASS |  0.00   | TestTailBytes/exact_limit                                                                       |
| 🟢 PASS |  0.00   | TestCommandFuzzyFilter                                                                          |
| 🟢 PASS |  0.00   | TestReadFromOffset                                                                              |
| 🟢 PASS |  0.00   | TestCommandLineWorkers                                                                          |
| 🟢 PASS |  0.00   | TestCreateFilterEditor                                                                          |
| 🟢 PASS |  0.00   | TestCommandExactFilter                                                                          |
| 🟢 PASS |  0.00   | TestCommandColor                                                                                |
| 🟢 PASS |  0.00   | TestSwitchDate                                                                                  |
| 🟢 PASS |  0.00   | TestDateFilterFrameColor                                                                        |
| 🟢 PASS |  0.00   | TestApplyFilterList                                                                             |
| 🟢 PASS |  0.00   | TestApplyFilter                                                                                 |
| 🟢 PASS |  0.00   | TestApplyFilterLockedGUI                                                                        |
| 🟢 PASS |  0.00   | TestUpdateDebugLoadTime                                                                         |
| 🟢 PASS |  0.00   | TestReadCommandLineBatches                                                                      |
| 🟢 PASS |  0.00   | TestReadCommandLineBatches/lf                                                                   |
| 🟢 PASS |  0.00   | TestReadCommandLineBatches/crlf                                                                 |
| 🟢 PASS |  0.00   | TestReadCommandLineBatches/no_final_newline                                                     |
| 🟢 PASS |  0.00   | TestReadCommandLineBatches/trailing_cr                                                          |
| 🟢 PASS |  0.00   | TestReadCommandLineBatches/empty                                                                |
| 🟢 PASS |  0.00   | TestProcessCommandLine                                                                          |
| 🟢 PASS |  0.00   | TestProcessCommandLineInputErrors                                                               |
| 🟢 PASS |  0.00   | TestFilter/Regex_filter_mode                                                                    |
| 🟢 PASS |  0.00   | TestCommandLineFilters                                                                          |
| 🟢 PASS |  0.00   | TestFilter/Fuzzy_filter_mode                                                                    |
| 🟢 PASS |  0.00   | TestWordColor/GET_len3                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/PUT_len3                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/INF_len3                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/WRN_len3                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/ERR_len3                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/status_200                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/status_304                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/status_404                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/status_500                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/status_other                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/http                                                                              |
| 🟢 PASS |  0.00   | TestWordColor/https                                                                             |
| 🟢 PASS |  0.00   | TestWordColor/path                                                                              |
| 🟢 PASS |  0.00   | TestWordColor/quoted_path                                                                       |
| 🟢 PASS |  0.00   | TestWordColor/home_path                                                                         |
| 🟢 PASS |  0.00   | TestWordColor/relative_path                                                                     |
| 🟢 PASS |  0.00   | TestWordColor/syslog_unit                                                                       |
| 🟢 PASS |  0.00   | TestWordColor/kernel                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/rsyslogd                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/sudo                                                                              |
| 🟢 PASS |  0.00   | TestWordColor/GET_method                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/POST_method                                                                       |
| 🟢 PASS |  0.00   | TestWordColor/PUT_method                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/PATCH_method                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/TRACE_method                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/OPTIONS_method                                                                    |
| 🟢 PASS |  0.00   | TestWordColor/CONNECT_method                                                                    |
| 🟢 PASS |  0.00   | TestWordColor/DELETE_method                                                                     |
| 🟢 PASS |  0.00   | TestWordColor/DONE_status                                                                       |
| 🟢 PASS |  0.00   | TestWordColor/WARNING_status                                                                    |
| 🟢 PASS |  0.00   | TestWordColor/WARN_status                                                                       |
| 🟢 PASS |  0.00   | TestWordColor/WRN_status                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/DEBUG_status                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/INFO_status                                                                       |
| 🟢 PASS |  0.00   | TestWordColor/INF_status                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/NOTICE_status                                                                     |
| 🟢 PASS |  0.00   | TestWordColor/ERROR_status                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/ERR_status                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/CRITICAL_status                                                                   |
| 🟢 PASS |  0.00   | TestWordColor/CRIT_status                                                                       |
| 🟢 PASS |  0.00   | TestFilter/Exact_filter_mode                                                                    |
| 🟢 PASS |  0.00   | TestWordColor/EMERGENCY_status                                                                  |
| 🟢 PASS |  0.00   | TestWordColor/EMERG_status                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/FAILURE_status                                                                    |
| 🟢 PASS |  0.00   | TestWordColor/FAIL_status                                                                       |
| 🟢 PASS |  0.00   | TestWordColor/FATAL_status                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/user                                                                              |
| 🟢 PASS |  0.00   | TestWordColor/warning                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/restart                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/reconnect                                                                         |
| 🟢 PASS |  0.00   | TestFormatCommandLine/posix_simple                                                              |
| 🟢 PASS |  0.00   | TestShowInterfaceInfo                                                                           |
| 🟢 PASS |  0.00   | TestTailBytes/negative                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/stderr                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/disconnected                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/crashed                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/deleted                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/removed                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/stopped                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/invalid                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/aborted                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/blocked                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/inactive                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/exited                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/critical                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/failed                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/fatal                                                                             |
| 🟢 PASS |  0.00   | TestWordColor/closed                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/dropped                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/panicked                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/emergency                                                                         |
| 🟢 PASS |  0.00   | TestWordColor/rejected                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/refused                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/unhealthy                                                                         |
| 🟢 PASS |  0.00   | TestWordColor/unstable                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/unavailable                                                                       |
| 🟢 PASS |  0.00   | TestWordColor/unknown                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/unsuccessful                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/unauthorized                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/forbidden                                                                         |
| 🟢 PASS |  0.00   | TestWordColor/conflict                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/false                                                                             |
| 🟢 PASS |  0.00   | TestWordColor/null                                                                              |
| 🟢 PASS |  0.00   | TestWordColor/nil                                                                               |
| 🟢 PASS |  0.00   | TestWordColor/none                                                                              |
| 🟢 PASS |  0.00   | TestWordColor/success                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/completed                                                                         |
| 🟢 PASS |  0.00   | TestWordColor/accepted                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/connected                                                                         |
| 🟢 PASS |  0.00   | TestWordColor/finished                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/started                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/enabled                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/allowed                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/passed                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/ready                                                                             |
| 🟢 PASS |  0.00   | TestWordColor/available                                                                         |
| 🟢 PASS |  0.00   | TestWordColor/running                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/installed                                                                         |
| 🟢 PASS |  0.00   | TestWordColor/true                                                                              |
| 🟢 PASS |  0.00   | TestWordColor/done                                                                              |
| 🟢 PASS |  0.00   | TestWordColor/hex                                                                               |
| 🟢 PASS |  0.00   | TestWordColor/datetime                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/integers                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/session                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/logged                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/registered                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/authenticating                                                                    |
| 🟢 PASS |  0.00   | TestWordColor/returned                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/listening                                                                         |
| 🟢 PASS |  0.00   | TestWordColor/opened                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/created                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/booting                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/loading                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/updated                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/synchronization                                                                   |
| 🟢 PASS |  0.00   | TestWordColor/launched                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/changed                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/cleared                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/skipped                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/missing                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/mounted                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/configured                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/reading                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/writing                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/saved                                                                             |
| 🟢 PASS |  0.00   | TestWordColor/paused                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/normal                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/alerting                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/notifications                                                                     |
| 🟢 PASS |  0.00   | TestWordColor/timeout                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/stdout                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/debug                                                                             |
| 🟢 PASS |  0.00   | TestWordColor/verbose                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/level                                                                             |
| 🟢 PASS |  0.00   | TestWordColor/status                                                                            |
| 🟢 PASS |  0.00   | TestWordColor/shutdown                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/information                                                                       |
| 🟢 PASS |  0.00   | TestWordColor/initial                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/installing                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/installation                                                                      |
| 🟢 PASS |  0.00   | TestWordColorHostAndUser                                                                        |
| 🟢 PASS |  0.00   | TestWordColorActionsDisable                                                                     |
| 🟢 PASS |  0.00   | TestLineColor                                                                                   |
| 🟢 PASS |  0.00   | TestMainColor                                                                                   |
| 🟢 PASS |  0.00   | TestReplaceWordLower                                                                            |
| 🟢 PASS |  0.00   | TestURLPathColor                                                                                |
| 🟢 PASS |  0.00   | TestIntColor                                                                                    |
| 🟢 PASS |  0.00   | TestParseStringToInt                                                                            |
| 🟢 PASS |  0.00   | TestCommandLineColor                                                                            |
| 🟢 PASS |  0.00   | TestFileInfo                                                                                    |
| 🟢 PASS |  0.00   | TestRemoveTimestamp                                                                             |
| 🟢 PASS |  0.00   | TestRemoveTimestamp/docker_with_space                                                           |
| 🟢 PASS |  0.00   | TestRemoveTimestamp/podman_with_space                                                           |
| 🟢 PASS |  0.00   | TestRemoveTimestamp/docker_no_space                                                             |
| 🟢 PASS |  0.00   | TestRemoveTimestamp/compose_three_fields                                                        |
| 🟢 PASS |  0.00   | TestRemoveTimestamp/compose_short                                                               |
| 🟢 PASS |  0.00   | TestRemoveTimestamp/kubectl_three_fields                                                        |
| 🟢 PASS |  0.00   | TestContainsUser                                                                                |
| 🟢 PASS |  0.00   | TestGetHotkey                                                                                   |
| 🟢 PASS |  0.00   | TestGetHotkey/single_letter                                                                     |
| 🟢 PASS |  0.00   | TestGetHotkey/f1                                                                                |
| 🟢 PASS |  0.00   | TestGetHotkey/ctrl+a                                                                            |
| 🟢 PASS |  0.00   | TestGetHotkey/alt+f1                                                                            |
| 🟢 PASS |  0.00   | TestGetHotkey/shift+a                                                                           |
| 🟢 PASS |  0.00   | TestGetHotkey/tab                                                                               |
| 🟢 PASS |  0.00   | TestGetHotkey/unknown_with_default_key                                                          |
| 🟢 PASS |  0.00   | TestGetHotkey/unknown_with_default_letter                                                       |
| 🟢 PASS |  0.00   | TestHomeDir                                                                                     |
| 🟢 PASS |  0.00   | TestParseConfig                                                                                 |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig                                                                    |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/scalar_color                                                       |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/flow_list_color_and_bold                                           |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/block_list_multiple_attributes                                     |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/all_awesome-gocui_style_attributes                                 |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/attribute_before_color_and_case-insensitive                        |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/style_only_keeps_default_color                                     |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/explicit_default_color_with_bold_and_default_foreground            |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/explicit_default_color_with_bold_inherits_non-default_foreground   |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/explicit_default_color_without_style_stays_ColorDefault            |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/empty_string_falls_back_to_default                                 |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/null_falls_back_to_default                                         |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/empty_list_falls_back_to_default                                   |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/unknown_attribute_ignored_while_valid_tokens_apply                 |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/multiple_colors_uses_last_valid_color_without_corrupting_bits      |
| 🟢 PASS |  0.00   | TestSelectedTitleColorConfig/mapping_returns_yaml_syntax_error                                  |
| 🟢 PASS |  0.00   | TestSelectedTitleColorApplyAndFocus                                                             |
| 🟢 PASS |  0.00   | TestSelectedTitleColorApplyAndFocus/default_with_bold_inherits_non-default_foregroundColor      |
| 🟢 PASS |  0.00   | TestSelectedTitleColorApplyAndFocus/default_without_style_keeps_ColorDefault_for_gocui_fallback |
| 🟢 PASS |  0.00   | TestSelectedTitleColorApplyAndFocus/explicit_color_and_multiple_styles_override_foregroundColor |
| 🟢 PASS |  0.00   | TestGetConfig                                                                                   |
| 🟢 PASS |  0.00   | TestSetupLogging                                                                                |
| 🟢 PASS |  0.00   | TestSetupLogging/text                                                                           |
| 🟢 PASS |  0.00   | TestSetupLogging/json                                                                           |
| 🟢 PASS |  0.00   | TestSetupLogging/error                                                                          |
| 🟢 PASS |  0.00   | TestFormatCommandLine                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/retry                                                                             |
| 🟢 PASS |  0.00   | TestFormatCommandLine/posix_separate_args                                                       |
| 🟢 PASS |  0.00   | TestFormatCommandLine/posix_arg_with_space                                                      |
| 🟢 PASS |  0.00   | TestFormatCommandLine/posix_glob                                                                |
| 🟢 PASS |  0.00   | TestFormatCommandLine/posix_single_quote                                                        |
| 🟢 PASS |  0.00   | TestFormatCommandLine/posix_empty_arg                                                           |
| 🟢 PASS |  0.00   | TestFormatCommandLine/posix_stat_format                                                         |
| 🟢 PASS |  0.00   | TestFormatCommandLine/windows_simple                                                            |
| 🟢 PASS |  0.00   | TestFormatCommandLine/windows_path_with_space                                                   |
| 🟢 PASS |  0.00   | TestFormatCommandLine/windows_quote_inside                                                      |
| 🟢 PASS |  0.00   | TestFormatCommandLine/windows_empty_arg                                                         |
| 🟢 PASS |  0.00   | TestFormatCommandLine/windows_ampersand                                                         |
| 🟢 PASS |  0.00   | TestTrimCommandOutput                                                                           |
| 🟢 PASS |  0.00   | TestCreatReport                                                                                 |
| 🟢 PASS |  0.00   | TestAppCommandLogging/success_with_output                                                       |
| 🟢 PASS |  0.00   | TestAppCommandLogging/failure_with_stderr                                                       |
| 🟢 PASS |  0.00   | TestAppCommandLogging/empty_output                                                              |
| 🟢 PASS |  0.00   | TestAppCommandLogging/ssh_mode                                                                  |
| 🟢 PASS |  0.00   | TestWordColor/delimiter                                                                         |
| 🟢 PASS |  0.00   | TestFormatWinEventNative                                                                        |
| 🟢 PASS |  0.00   | TestWinEventDateFilter                                                                          |
| 🟢 PASS |  0.00   | TestWinEventLevelRange                                                                          |
| 🟢 PASS |  0.00   | TestNormalizeJournalPriority                                                                    |
| 🟢 PASS |  0.00   | TestResolveJournalPriority                                                                      |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/default                                                              |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/config_syslog                                                        |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/config_warn_alias                                                    |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/flag_warn_alias                                                      |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/config_windows_alias                                                 |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/config_verbose                                                       |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/flag_overrides_config                                                |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/explicit_debug_overrides_config                                      |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/flag_syslog                                                          |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/flag_overrides_invalid_config                                        |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/invalid_flag                                                         |
| 🟢 PASS |  0.00   | TestResolveJournalPriority/invalid_config_fallback                                              |
| 🟢 PASS |  0.00   | TestNextJournalPriority                                                                         |
| 🟢 PASS |  0.00   | TestNextJournalPriority/linux_debug                                                             |
| 🟢 PASS |  0.00   | TestNextJournalPriority/linux_info                                                              |
| 🟢 PASS |  0.00   | TestNextJournalPriority/linux_notice                                                            |
| 🟢 PASS |  0.00   | TestNextJournalPriority/linux_warning                                                           |
| 🟢 PASS |  0.00   | TestNextJournalPriority/linux_err                                                               |
| 🟢 PASS |  0.00   | TestNextJournalPriority/linux_crit                                                              |
| 🟢 PASS |  0.00   | TestNextJournalPriority/linux_alert                                                             |
| 🟢 PASS |  0.00   | TestNextJournalPriority/linux_emerg                                                             |
| 🟢 PASS |  0.00   | TestNextJournalPriority/windows_debug                                                           |
| 🟢 PASS |  0.00   | TestNextJournalPriority/windows_info                                                            |
| 🟢 PASS |  0.00   | TestNextJournalPriority/windows_notice                                                          |
| 🟢 PASS |  0.00   | TestNextJournalPriority/windows_warning                                                         |
| 🟢 PASS |  0.00   | TestNextJournalPriority/windows_err                                                             |
| 🟢 PASS |  0.00   | TestNextJournalPriority/windows_crit                                                            |
| 🟢 PASS |  0.00   | TestNextJournalPriority/windows_alert                                                           |
| 🟢 PASS |  0.00   | TestNextJournalPriority/windows_emerg                                                           |
| 🟢 PASS |  0.00   | TestNextJournalPriority/windows_unknown                                                         |
| 🟢 PASS |  0.00   | TestPriorityLabel                                                                               |
| 🟢 PASS |  0.00   | TestPriorityLabel/windows_verbose                                                               |
| 🟢 PASS |  0.00   | TestPriorityLabel/windows_information                                                           |
| 🟢 PASS |  0.00   | TestPriorityLabel/windows_notice                                                                |
| 🟢 PASS |  0.00   | TestPriorityLabel/windows_warning                                                               |
| 🟢 PASS |  0.00   | TestPriorityLabel/windows_error                                                                 |
| 🟢 PASS |  0.00   | TestPriorityLabel/windows_critical                                                              |
| 🟢 PASS |  0.00   | TestPriorityLabel/windows_alert                                                                 |
| 🟢 PASS |  0.00   | TestPriorityLabel/windows_emergency                                                             |
| 🟢 PASS |  0.00   | TestPriorityLabel/windows_unknown                                                               |
| 🟢 PASS |  0.00   | TestPriorityLabel/linux_debug                                                                   |
| 🟢 PASS |  0.00   | TestPriorityLabel/linux_warning                                                                 |
| 🟢 PASS |  0.00   | TestPriorityLabel/linux_err                                                                     |
| 🟡 SKIP |  0.00   | TestWinFiles                                                                                    |
| 🟡 SKIP |  0.00   | TestWinEvents                                                                                   |
| 🟡 SKIP |  0.00   | TestDockerContainer/Compose                                                                     |
| 🟡 SKIP |  0.00   | TestMainInterface                                                                               |
| 🟡 SKIP |  0.00   | TestWevtapiReadChannel                                                                          |
| 🟡 SKIP |  0.00   | TestWevtapiReadChannelPriority                                                                  |
| 🟡 SKIP |  0.00   | TestWevtapiListChannels                                                                         |
</details>


## 📦 Package **`github.com/Lifailon/lazyjournal/internal/iouring`**

Tests: ✓ 3 passed | 0 skipped | 0 failed

<details>

<summary>Click for test summary</summary>

| Status  | Elapsed |           Test            |
|---------|---------|---------------------------|
| 🟢 PASS |  0.00   | TestFileReaderAtReadAt    |
| 🟢 PASS |  0.00   | TestFileReaderAtReadAtEOF |
| 🟢 PASS |  0.00   | TestFileReaderAtClose     |
</details>


| Status  | Elapsed |                     Package                      | Cover | Pass | Fail | Skip |
|---------|---------|--------------------------------------------------|-------|------|------|------|
| 🟢 PASS | 219.19s | github.com/Lifailon/lazyjournal                  | 59.6% | 444  |  0   |  7   |
| 🟢 PASS |  0.01s  | github.com/Lifailon/lazyjournal/internal/iouring | 71.8% |  3   |  0   |  0   |
# 🌿 CHANGELOG
- [e147313](https://github.com/Lifailon/lazyjournal/commit/e147313): fix get version and issue list for linters to wiki report
- [985cfad](https://github.com/Lifailon/lazyjournal/commit/985cfad): Support styling attributes list for selectedTitleColor
- [58d1fd4](https://github.com/Lifailon/lazyjournal/commit/58d1fd4): Resolve inherited foregroundColor when combining default title color with styles
- [b47f546](https://github.com/Lifailon/lazyjournal/commit/b47f546): Extract applyInterfaceColors and test selected-view TitleColor propagation
- [7c5d7e3](https://github.com/Lifailon/lazyjournal/commit/7c5d7e3): Bump golang.org/x/text
- [ec6cb0c](https://github.com/Lifailon/lazyjournal/commit/ec6cb0c): update 0.8.8
- [ebd9ba9](https://github.com/Lifailon/lazyjournal/commit/ebd9ba9): add tag for image and fix logging config to install
- [7b53dd1](https://github.com/Lifailon/lazyjournal/commit/7b53dd1): add json schema for validating all parameters and values to config
- [6c9db0b](https://github.com/Lifailon/lazyjournal/commit/6c9db0b): add a drop-down list of all available hotkeys and update description
- [4387d1a](https://github.com/Lifailon/lazyjournal/commit/4387d1a): modernize code with go fix
- [d4da25a](https://github.com/Lifailon/lazyjournal/commit/d4da25a): add parse win events in xml format
- [eb4ca73](https://github.com/Lifailon/lazyjournal/commit/eb4ca73): add wevtapi package for native reading of windows events
- [f8e489e](https://github.com/Lifailon/lazyjournal/commit/f8e489e): add get win event list from wevtapi
- [e651cd7](https://github.com/Lifailon/lazyjournal/commit/e651cd7): add filter for win events by level
- [17e0638](https://github.com/Lifailon/lazyjournal/commit/17e0638): update event level to priotity for ui
- [247ccbd](https://github.com/Lifailon/lazyjournal/commit/247ccbd): add backward compatibility for priorities and levels
- [6b5b615](https://github.com/Lifailon/lazyjournal/commit/6b5b615): add since filter by date for windows events
- [b7fe5be](https://github.com/Lifailon/lazyjournal/commit/b7fe5be): stabilize windows events filtering
- [0370d93](https://github.com/Lifailon/lazyjournal/commit/0370d93): add tests for wevtapi
- [b2ff75d](https://github.com/Lifailon/lazyjournal/commit/b2ff75d): update the hotkeys in Help with the current values, taking into account
- [60dea89](https://github.com/Lifailon/lazyjournal/commit/60dea89): replaced use of a configuration schema on github
- [40c005d](https://github.com/Lifailon/lazyjournal/commit/40c005d): up version on 0.8.9 and update logo to help
- [a7685e5](https://github.com/Lifailon/lazyjournal/commit/a7685e5): add checksum and build rpm package
- [d7a9c33](https://github.com/Lifailon/lazyjournal/commit/d7a9c33): update script for pre-configuring killercoda playground
- [4dadb0c](https://github.com/Lifailon/lazyjournal/commit/4dadb0c): fix foreground using external setup script
- [d34e501](https://github.com/Lifailon/lazyjournal/commit/d34e501): add check release from github to help
- [9558512](https://github.com/Lifailon/lazyjournal/commit/9558512): update separator in status
- [730a43e](https://github.com/Lifailon/lazyjournal/commit/730a43e): add wrapper for exec commands with logging
- [c34389d](https://github.com/Lifailon/lazyjournal/commit/c34389d): add tests and update comments
- [db44fad](https://github.com/Lifailon/lazyjournal/commit/db44fad): fix docker context and bool statuses
- [cbb5f70](https://github.com/Lifailon/lazyjournal/commit/cbb5f70): fix test main interface in headless ci
- [12d4f44](https://github.com/Lifailon/lazyjournal/commit/12d4f44): update linters list
- [e5c8080](https://github.com/Lifailon/lazyjournal/commit/e5c8080): fix linters
# 👮‍♂️ Linters check
## Configuration
**Golangci version**: 2.15.0

**Verify config**: success
## Issues
0 issues.
## Enabled linters
- [bodyclose](https://golangci-lint.run/docs/linters/configuration/#bodyclose) — Checks whether HTTP response body is closed successfully.
- [canonicalheader](https://golangci-lint.run/docs/linters/configuration/#canonicalheader) — Canonicalheader checks whether net/http.Header uses canonical header (**auto-fix**).
- [contextcheck](https://golangci-lint.run/docs/linters/configuration/#contextcheck) — Check whether the function uses a non-inherited context.
- [copyloopvar](https://golangci-lint.run/docs/linters/configuration/#copyloopvar) — A linter detects places where loop variables are copied (**fast, auto-fix**).
- [dupword](https://golangci-lint.run/docs/linters/configuration/#dupword) — Checks for duplicate words in the source code (**fast, auto-fix**).
- [durationcheck](https://golangci-lint.run/docs/linters/configuration/#durationcheck) — Check for two durations multiplied together.
- [err113](https://golangci-lint.run/docs/linters/configuration/#err113) — Check errors handling expressions (**auto-fix**).
- [errcheck](https://golangci-lint.run/docs/linters/configuration/#errcheck) — Errcheck is a program for checking for unchecked errors in Go code. These unchecked errors can be critical bugs in some cases.
- [errchkjson](https://golangci-lint.run/docs/linters/configuration/#errchkjson) — Checks types passed to the json encoding functions. Reports unsupported types and reports occurrences where the check for the returned error can be omitted.
- [errorlint](https://golangci-lint.run/docs/linters/configuration/#errorlint) — Find code that can cause problems with the error wrapping scheme introduced in Go 1.13 (**auto-fix**).
- [exhaustive](https://golangci-lint.run/docs/linters/configuration/#exhaustive) — Check that expression switches and type switches are exhaustive.
- [exptostd](https://golangci-lint.run/docs/linters/configuration/#exptostd) — Detects functions from golang.org/x/exp/ that can be replaced by std functions (**auto-fix**).
- [fatcontext](https://golangci-lint.run/docs/linters/configuration/#fatcontext) — Detects nested contexts in loops and function literals (**auto-fix**).
- [gocritic](https://golangci-lint.run/docs/linters/configuration/#gocritic) — Provides diagnostics that check for bugs, performance and style issues (**auto-fix**).
- [govet](https://golangci-lint.run/docs/linters/configuration/#govet) — Vet examines Go source code and reports suspicious constructs. It is roughly the same as 'go vet' and uses its passes (**auto-fix**).
- [iface](https://golangci-lint.run/docs/linters/configuration/#iface) — Detect the incorrect use of interfaces, helping developers avoid interface pollution (**auto-fix**).
- [ineffassign](https://golangci-lint.run/docs/linters/configuration/#ineffassign) — Detects when assignments to existing variables are not used (**fast**).
- [intrange](https://golangci-lint.run/docs/linters/configuration/#intrange) — Intrange is a linter to find places where for loops could make use of an integer range (**auto-fix**).
- [loggercheck](https://golangci-lint.run/docs/linters/configuration/#loggercheck) — Checks key value pairs for common logger libraries (kitlog,klog,logr,slog,zap).
- [mirror](https://golangci-lint.run/docs/linters/configuration/#mirror) — Reports wrong mirror patterns of bytes/strings usage (**auto-fix**).
- [misspell](https://golangci-lint.run/docs/linters/configuration/#misspell) — Finds commonly misspelled English words (**fast, auto-fix**).
- [modernize](https://golangci-lint.run/docs/linters/configuration/#modernize) — A suite of analyzers that suggest simplifications to Go code, using modern language and library features (**auto-fix**).
- [musttag](https://golangci-lint.run/docs/linters/configuration/#musttag) — Enforce field tags in (un)marshaled structs.
- [nakedret](https://golangci-lint.run/docs/linters/configuration/#nakedret) — Checks that functions with naked returns are not longer than a maximum size (can be zero) (**fast, auto-fix**).
- [nilnesserr](https://golangci-lint.run/docs/linters/configuration/#nilnesserr) — Reports constructs that checks for err != nil, but returns a different nil value error.
- [nilnil](https://golangci-lint.run/docs/linters/configuration/#nilnil) — Checks that there is no simultaneous return of `nil` error and an invalid value.
- [nolintlint](https://golangci-lint.run/docs/linters/configuration/#nolintlint) — Reports ill-formed or insufficient nolint directives (**fast, auto-fix**).
- [perfsprint](https://golangci-lint.run/docs/linters/configuration/#perfsprint) — Checks that fmt.Sprintf can be replaced with a faster alternative (**auto-fix**).
- [recvcheck](https://golangci-lint.run/docs/linters/configuration/#recvcheck) — Checks for receiver type consistency.
- [sloglint](https://golangci-lint.run/docs/linters/configuration/#sloglint) — Ensures consistent code style when using log/slog (**auto-fix**).
- [staticcheck](https://golangci-lint.run/docs/linters/configuration/#staticcheck) — It's the set of rules from staticcheck (**auto-fix**).
- [tagalign](https://golangci-lint.run/docs/linters/configuration/#tagalign) — Check that struct tags are well aligned (**fast, auto-fix**).
- [unused](https://golangci-lint.run/docs/linters/configuration/#unused) — Checks Go code for unused constants, variables, functions and types.
- [usestdlibvars](https://golangci-lint.run/docs/linters/configuration/#usestdlibvars) — A linter that detect the possibility to use variables/constants from the Go standard library (**fast, auto-fix**).
- [usetesting](https://golangci-lint.run/docs/linters/configuration/#usetesting) — Reports uses of functions with replacement inside the testing package (**auto-fix**).
- [wastedassign](https://golangci-lint.run/docs/linters/configuration/#wastedassign) — Finds wasted assignment statements.
- [whitespace](https://golangci-lint.run/docs/linters/configuration/#whitespace) — Whitespace is a linter that checks for unnecessary newlines at the start and end of functions, if, for, etc (**fast, auto-fix**).

## Disabled linters
- [arangolint](https://golangci-lint.run/docs/linters/configuration/#arangolint) — Opinionated best practices for arangodb client.
- [asasalint](https://golangci-lint.run/docs/linters/configuration/#asasalint) — Check for pass []any as any in variadic func(...any).
- [asciicheck](https://golangci-lint.run/docs/linters/configuration/#asciicheck) — Checks that all code identifiers does not have non-ASCII symbols in the name (**fast**).
- [bidichk](https://golangci-lint.run/docs/linters/configuration/#bidichk) — Checks for dangerous unicode character sequences (**fast**).
- [clickhouselint](https://golangci-lint.run/docs/linters/configuration/#clickhouselint) — Detects common mistakes with the ClickHouse native Go driver API.
- [containedctx](https://golangci-lint.run/docs/linters/configuration/#containedctx) — Containedctx is a linter that detects struct contained context.Context field.
- [cyclop](https://golangci-lint.run/docs/linters/configuration/#cyclop) — Checks function and package cyclomatic complexity (**fast**).
- [decorder](https://golangci-lint.run/docs/linters/configuration/#decorder) — Check declaration order and count of types, constants, variables and functions (**fast**).
- [depguard](https://golangci-lint.run/docs/linters/configuration/#depguard) — Go linter that checks if package imports are in a list of acceptable packages (**fast**).
- [dogsled](https://golangci-lint.run/docs/linters/configuration/#dogsled) — Checks assignments with too many blank identifiers (e.g. x, _, _, _, := f()) (**fast**).
- [dupl](https://golangci-lint.run/docs/linters/configuration/#dupl) — Detects duplicate fragments of code (**fast**).
- [embeddedstructfieldcheck](https://golangci-lint.run/docs/linters/configuration/#embeddedstructfieldcheck) — Embedded types should be at the top of the field list of a struct, and there must be an empty line separating embedded fields from regular fields (**fast**).
- [errname](https://golangci-lint.run/docs/linters/configuration/#errname) — Checks that sentinel errors are prefixed with the `Err` and error types are suffixed with the `Error`.
- [exhaustruct_v5](https://golangci-lint.run/docs/linters/configuration/#exhaustruct_v5) — Checks if all structure fields are initialized.
- [forbidigo](https://golangci-lint.run/docs/linters/configuration/#forbidigo) — Forbids identifiers.
- [forcetypeassert](https://golangci-lint.run/docs/linters/configuration/#forcetypeassert) — Find forced type assertions.
- [funcorder](https://golangci-lint.run/docs/linters/configuration/#funcorder) — Checks the order of functions, methods, and constructors (**fast**).
- [funlen](https://golangci-lint.run/docs/linters/configuration/#funlen) — Checks for long functions (**fast**).
- [ginkgolinter](https://golangci-lint.run/docs/linters/configuration/#ginkgolinter) — Enforces standards of using ginkgo and gomega (**auto-fix**).
- [gocheckcompilerdirectives](https://golangci-lint.run/docs/linters/configuration/#gocheckcompilerdirectives) — Checks that go compiler directive comments (//go:) are valid (**fast**).
- [gochecknoglobals](https://golangci-lint.run/docs/linters/configuration/#gochecknoglobals) — Check that no global variables exist.
- [gochecknoinits](https://golangci-lint.run/docs/linters/configuration/#gochecknoinits) — Checks that no init functions are present in Go code (**fast**).
- [gochecksumtype](https://golangci-lint.run/docs/linters/configuration/#gochecksumtype) — Check exhaustiveness of sum type switch statements.
- [gocognit](https://golangci-lint.run/docs/linters/configuration/#gocognit) — Computes and checks the cognitive complexity of functions (**fast**).
- [goconst](https://golangci-lint.run/docs/linters/configuration/#goconst) — Finds repeated strings that could be replaced by a constant.
- [gocyclo](https://golangci-lint.run/docs/linters/configuration/#gocyclo) — Computes and checks the cyclomatic complexity of functions (**fast**).
- [godoclint](https://golangci-lint.run/docs/linters/configuration/#godoclint) — Checks Golang's documentation practice (godoc) (**fast**).
- [godot](https://golangci-lint.run/docs/linters/configuration/#godot) — Check if comments end in a period (**fast, auto-fix**).
- [godox](https://golangci-lint.run/docs/linters/configuration/#godox) — Detects usage of FIXME, TODO and other keywords inside comments (**fast**).
- [goheader](https://golangci-lint.run/docs/linters/configuration/#goheader) — Check if file header matches to pattern (**fast, auto-fix**).
- [gomoddirectives](https://golangci-lint.run/docs/linters/configuration/#gomoddirectives) — Manage the use of 'replace', 'retract', and 'excludes' directives in go.mod (**fast**).
- [gomodguard_v2](https://golangci-lint.run/docs/linters/configuration/#gomodguard_v2) — Allow and blocklist linter for direct Go module dependencies. This is different from depguard where there are different block types for example version constraints and module recommendations (**fast**).
- [goprintffuncname](https://golangci-lint.run/docs/linters/configuration/#goprintffuncname) — Checks that printf-like functions are named with `f` at the end (**fast**).
- [gosec](https://golangci-lint.run/docs/linters/configuration/#gosec) — Inspects source code for security problems.
- [gosmopolitan](https://golangci-lint.run/docs/linters/configuration/#gosmopolitan) — Report certain i18n/l10n anti-patterns in your Go codebase.
- [grouper](https://golangci-lint.run/docs/linters/configuration/#grouper) — Analyze expression groups (**fast**).
- [importas](https://golangci-lint.run/docs/linters/configuration/#importas) — Enforces consistent import aliases (**auto-fix**).
- [inamedparam](https://golangci-lint.run/docs/linters/configuration/#inamedparam) — Reports interfaces with unnamed method parameters (**fast**).
- [interfacebloat](https://golangci-lint.run/docs/linters/configuration/#interfacebloat) — A linter that checks the number of methods inside an interface (**fast**).
- [iotamixing](https://golangci-lint.run/docs/linters/configuration/#iotamixing) — Checks if iotas are being used in const blocks with other non-iota declarations (**fast**).
- [ireturn](https://golangci-lint.run/docs/linters/configuration/#ireturn) — Accept Interfaces, Return Concrete Types.
- [lll](https://golangci-lint.run/docs/linters/configuration/#lll) — Reports long lines (**fast**).
- [maintidx](https://golangci-lint.run/docs/linters/configuration/#maintidx) — Maintidx measures the maintainability index of each function (**fast**).
- [makezero](https://golangci-lint.run/docs/linters/configuration/#makezero) — Find slice declarations with non-zero initial length.
- [mnd](https://golangci-lint.run/docs/linters/configuration/#mnd) — An analyzer to detect magic numbers (**fast**).
- [nestif](https://golangci-lint.run/docs/linters/configuration/#nestif) — Reports deeply nested if statements (**fast**).
- [nilerr](https://golangci-lint.run/docs/linters/configuration/#nilerr) — Find the code that returns nil even if it checks that the error is not nil.
- [nlreturn](https://golangci-lint.run/docs/linters/configuration/#nlreturn) — Checks for a new line before return and branch statements to increase code clarity (**fast, auto-fix**).
- [noctx](https://golangci-lint.run/docs/linters/configuration/#noctx) — Detects function and method with missing usage of context.Context.
- [noinlineerr](https://golangci-lint.run/docs/linters/configuration/#noinlineerr) — Disallows inline error handling (`if err := ...; err != nil {`) (**auto-fix**).
- [nonamedreturns](https://golangci-lint.run/docs/linters/configuration/#nonamedreturns) — Reports all named returns.
- [nosprintfhostport](https://golangci-lint.run/docs/linters/configuration/#nosprintfhostport) — Checks for misuse of Sprintf to construct a host with port in a URL (**fast**).
- [paralleltest](https://golangci-lint.run/docs/linters/configuration/#paralleltest) — Detects missing usage of t.Parallel() method in your Go test.
- [prealloc](https://golangci-lint.run/docs/linters/configuration/#prealloc) — Find slice declarations that could potentially be pre-allocated.
- [predeclared](https://golangci-lint.run/docs/linters/configuration/#predeclared) — Find declarations that shadow Go's predeclared identifiers.
- [promlinter](https://golangci-lint.run/docs/linters/configuration/#promlinter) — Check Prometheus metrics naming via promlint (**fast**).
- [protogetter](https://golangci-lint.run/docs/linters/configuration/#protogetter) — Reports direct reads from proto message fields when getters should be used (**auto-fix**).
- [reassign](https://golangci-lint.run/docs/linters/configuration/#reassign) — Checks that package variables are not reassigned.
- [revive](https://golangci-lint.run/docs/linters/configuration/#revive) — Fast, configurable, extensible, flexible, and beautiful linter for Go. Drop-in replacement of golint (**auto-fix**).
- [rowserrcheck](https://golangci-lint.run/docs/linters/configuration/#rowserrcheck) — Checks whether Rows.Err of rows is checked successfully.
- [spancheck](https://golangci-lint.run/docs/linters/configuration/#spancheck) — Checks for mistakes with OpenTelemetry/Census spans.
- [sqlclosecheck](https://golangci-lint.run/docs/linters/configuration/#sqlclosecheck) — Checks that sql.Rows, sql.Stmt, sqlx.NamedStmt, pgx.Query are closed.
- [tagliatelle](https://golangci-lint.run/docs/linters/configuration/#tagliatelle) — Checks the struct tags.
- [testableexamples](https://golangci-lint.run/docs/linters/configuration/#testableexamples) — Linter checks if examples are testable (have an expected output) (**fast**).
- [testifylint](https://golangci-lint.run/docs/linters/configuration/#testifylint) — Checks usage of github.com/stretchr/testify (**auto-fix**).
- [testpackage](https://golangci-lint.run/docs/linters/configuration/#testpackage) — Linter that makes you use a separate _test package (**fast**).
- [thelper](https://golangci-lint.run/docs/linters/configuration/#thelper) — Thelper detects tests helpers which do not start with the t.Helper() method.
- [tparallel](https://golangci-lint.run/docs/linters/configuration/#tparallel) — Tparallel detects inappropriate usage of t.Parallel() method in your Go test codes.
- [unconvert](https://golangci-lint.run/docs/linters/configuration/#unconvert) — Remove unnecessary type conversions.
- [unparam](https://golangci-lint.run/docs/linters/configuration/#unparam) — Reports unused function parameters.
- [unqueryvet](https://golangci-lint.run/docs/linters/configuration/#unqueryvet) — Detects SELECT * in SQL queries and SQL builders, preventing performance issues and encouraging explicit column selection (**fast**).
- [varnamelen](https://golangci-lint.run/docs/linters/configuration/#varnamelen) — Checks that the length of a variable's name matches its scope.
- [wrapcheck](https://golangci-lint.run/docs/linters/configuration/#wrapcheck) — Checks that errors returned from external packages are wrapped.
- [wsl_v5](https://golangci-lint.run/docs/linters/configuration/#wsl_v5) — Add or remove empty lines (**auto-fix**).
- [zerologlint](https://golangci-lint.run/docs/linters/configuration/#zerologlint) — Detects the wrong usage of `zerolog` that a user forgets to dispatch with `Send` or `Msg`.
- [exhaustruct](https://golangci-lint.run/docs/linters/configuration/#exhaustruct) — Checks if all structure fields are initialized.
- [gomodguard](https://golangci-lint.run/docs/linters/configuration/#gomodguard) — Allow and blocklist linter for direct Go module dependencies. This is different from depguard where there are different block types for example version constraints and module recommendations (**fast**).
- [wsl](https://golangci-lint.run/docs/linters/configuration/#wsl) — Add or remove empty lines (**fast, auto-fix**).
# 🐧 Linux
Log reading and coloring performance results when testing on Linux.
## Unix file logs
| Lines | Read | Color | Path |
|-------|------|-------|------|
| 71 | 255.707µs | 1.945198ms | /var/log/auth.log |
| 551 | 542.541µs | 5.155474ms | /var/log/kern.log |
| 46 | 152.635µs | 2.60096ms | /var/log/audit/audit.log |
| 1716 | 1.148452ms | 28.274962ms | /var/log/syslog |
| 25 | 151.412µs | 258.861µs | /var/log/dpkg.log |
| 9977 | 10.758641ms | 38.348502ms | /var/log/apt/eipp.log.xz |
| 7 | 119.533µs | 69.781µs | /var/log/apt/history.log |
| 19 | 101.199µs | 214.412µs | /var/log/apt/term.log |
| 1 | 16.412446ms | 132.507µs | /var/run/utmp |
| 1010 | 650.894µs | 31.834101ms | /var/log/cloud-init.log |
| 6 | 169.988µs | 235.258µs | /var/log/php8.3-fpm.log |
| 585 | 341.727µs | 15.74606ms | /var/log/dmesg |
| 1 | 2.123243ms | 57.367µs | /run/utmp |
| 1 | 2.866195ms | 51.135µs | /var/log/wtmp |
| 84 | 193.411µs | 408.258µs | /var/log/cloud-init-output.log |
| 204 | 195.494µs | 3.348205ms | /var/log/waagent.log |
| 3 | 165.239µs | 103.563µs | /var/log/alternatives.log |
| 20 | 36.118158ms | 160.342µs | /root/.npm/_logs/2026-11-29T21_59_21_141Z-debug-0.log |
| 1 | 5.295533ms | 77.614µs | /root/.pulumi/logs/pulumi-20261129T214051-154244-version.log |
| 18 | 7.59083ms | 149.529µs | /root/.npm/_logs/2026-11-29T21_38_27_510Z-debug-0.log |
| 9325 | 38.656925ms | 48.756137ms | /root/.npm/_logs/2026-11-29T21_38_03_823Z-debug-0.log |
| 30 | 5.739494ms | 214.064µs | /root/.npm/_logs/2026-11-29T21_38_38_397Z-debug-0.log |
| 45 | 5.937734ms | 201.049µs | /root/.config/gcloud/logs/2026.11.29/21.31.54.152051.log |
| 25 | 4.891292ms | 203.529µs | /root/.azure/logs/telemetry.log |
| 3 | 5.691614ms | 85.306µs | /root/.azure/commands/2026-11-29.21-21-48.extension_add.21502.log |
| 3 | 23.402335ms | 67.406µs | /root/.azure/commands/2026-11-29.21-21-55.devops.21610.log |
| 5510 | 862.98µs | 14.252987ms | /home/runner/actions-runner/cached/2.338.2/_diag/Worker_20261214-091056-utc.log |
| 71 | 117.198µs | 808.475µs | /var/log/auth.log |
| 551 | 208.94µs | 2.203942ms | /var/log/kern.log |
| 15 | 92.312µs | 141.061µs | /var/lib/docker/containers/7f76ff3a9fb27587e060925e76fb94bfedfe67e9940e67f89b4a4d7a45ef51a9/7f76ff3a9fb27587e060925e76fb94bfedfe67e9940e67f89b4a4d7a45ef51a9-json.log |
| 218 | 175.237µs | 1.53216ms | /var/lib/docker/containers/0e94f42da037b15199e167f4244e03e5df2c445d4f014b66f685cdc5d5d93598/0e94f42da037b15199e167f4244e03e5df2c445d4f014b66f685cdc5d5d93598-json.log |
| 52 | 131.926µs | 454.866µs | /opt/hca/logs/hosted-compute-agent.log |
| 158 | 370.102µs | 1.084114ms | /home/runner/actions-runner/cached/2.338.2/_diag/Runner_20261214-091054-utc.log |
| 472 | 157.985µs | 963.842µs | /home/runner/actions-runner/cached/2.338.2/_diag/pages/f208f01c-cf23-41f8-b92d-71d6ed15c37d_0d10addd-e2d2-53a4-b009-0a259a66aa95_1.log |
| 46 | 127.056µs | 790.838µs | /var/log/audit/audit.log |
| 6 | 95.367µs | 92.164µs | /var/log/php8.3-fpm.log |
## System logs
| Lines | Read | Color | Journal Name |
|-------|------|-------|--------------|
| 3289 | 97.818159ms | 17.942784ms | _all |
| 6 | 4.347969ms | 88.375µs | [exited/enabled] apparmor.service |
| 2 | 3.893741ms | 25.107µs | [dead] apport-autoreport.service |
| 2 | 3.772595ms | 26.44µs | [dead/not-found] apport.service |
| 2 | 3.767196ms | 24.726µs | [dead] apt-daily.service |
| 34 | 4.365212ms | 187.588µs | [running/enabled] auditd.service |
| 7 | 3.993518ms | 121.514µs | [exited/enabled] blk-availability.service |
| 15 | 4.074248ms | 103.243µs | [running/enabled] chrony.service |
| 7 | 3.919991ms | 85.032µs | [exited/enabled] cloud-config.service |
| 15 | 3.984491ms | 125.656µs | [exited/enabled] cloud-final.service |
| 2 | 3.609862ms | 26.239µs | [dead] cloud-init-hotplugd.service |
| 44 | 4.756691ms | 355.44µs | [exited/enabled] cloud-init-local.service |
| 87 | 5.918267ms | 389.124µs | [exited/enabled] cloud-init.service |
| 2 | 3.60204ms | 32.25µs | [dead/not-found] connman.service |
| 2 | 3.575118ms | 21.638µs | [dead/not-found] console-screen.service |
| 3 | 3.756786ms | 55.309µs | [exited/enabled] console-setup.service |
| 101 | 6.636216ms | 1.204784ms | [running/enabled] containerd.service |
| 9 | 4.045853ms | 106.844µs | [running/enabled] cron.service |
| 10 | 4.054041ms | 117.313µs | [running] dbus.service |
| 2 | 3.789908ms | 27.752µs | [dead/not-found] display-manager.service |
| 2 | 3.65147ms | 25.207µs | [dead] dm-event.service |
| 3 | 3.823533ms | 52.505µs | [dead/enabled] dmesg.service |
| 23 | 4.360031ms | 254.898µs | [running/enabled] docker.service |
| 4 | 3.845161ms | 44.864µs | [dead] dpkg-db-backup.service |
| 4 | 3.851854ms | 61.698µs | [dead] e2scrub_all.service |
| 4 | 3.766174ms | 91.307µs | [dead/enabled] e2scrub_reap.service |
| 2 | 3.646721ms | 26.86µs | [dead] emergency.service |
| 5 | 3.807131ms | 70.554µs | [dead/enabled] ephemeral-disk-warning.service |
| 2 | 3.616876ms | 28.142µs | [dead/not-found] fcoe.service |
| 10 | 3.972399ms | 111.475µs | [exited/enabled] finalrd.service |
| 2 | 3.5925ms | 25.067µs | [dead/not-found] firewalld.service |
| 2 | 3.630711ms | 25.708µs | [dead] fstrim.service |
| 2 | 3.681626ms | 43.731µs | [dead] getty-static.service |
| 6 | 3.899963ms | 114.604µs | [running] getty@tty1.service |
| 4 | 4.129642ms | 75.955µs | [dead/enabled] grub-common.service |
| 4 | 3.866054ms | 83.19µs | [dead/enabled] grub-initrd-fallback.service |
| 14 | 4.067175ms | 122.365µs | [running/enabled] haveged.service |
| 81 | 5.504829ms | 621.684µs | [running/enabled] hosted-compute-agent.service |
| 2 | 3.776072ms | 59.521µs | [dead/enabled] hv-fcopy-daemon.service |
| 8 | 3.83354ms | 79.218µs | [running/enabled] hv-kvp-daemon.service |
| 2 | 3.642583ms | 32.781µs | [dead/enabled] hv-vss-daemon.service |
| 2 | 3.606717ms | 21.105µs | [dead/not-found] hv_kvp_daemon.service |
| 2 | 3.56548ms | 30.737µs | [dead] initrd-cleanup.service |
| 2 | 3.534732ms | 19.727µs | [dead] initrd-parse-etc.service |
| 2 | 3.569758ms | 24.987µs | [dead] initrd-switch-root.service |
| 2 | 3.48517ms | 19.611µs | [dead] initrd-udevadm-cleanup-db.service |
| 2 | 3.601657ms | 30.647µs | [dead/not-found] iscsi-shutdown.service |
| 2 | 3.80682ms | 30.387µs | [dead/disabled] iscsid.service |
| 2 | 3.529763ms | 23.329µs | [dead/not-found] kbd.service |
| 2 | 3.582075ms | 43.582µs | [exited/enabled] keyboard-setup.service |
| 2 | 3.616116ms | 37.961µs | [exited] kmod-static-nodes.service |
| 2 | 3.611285ms | 87.494µs | [dead] ldconfig.service |
| 4 | 3.77511ms | 77.004µs | [dead] logrotate.service |
| 2 | 4.136924ms | 28.663µs | [dead/not-found] lvm2-activation-early.service |
| 2 | 3.492683ms | 25.187µs | [dead] lvm2-lvmpolld.service |
| 6 | 3.778416ms | 82.264µs | [exited/enabled] lvm2-monitor.service |
| 2 | 3.512822ms | 20.348µs | [dead] man-db.service |
| 11 | 3.866301ms | 161.33µs | [running/enabled] ModemManager.service |
| 3 | 3.600264ms | 46.467µs | [dead] modprobe@configfs.service |
| 3 | 3.60309ms | 43.501µs | [dead] modprobe@dm_mod.service |
| 3 | 3.603631ms | 42.91µs | [dead] modprobe@drm.service |
| 3 | 3.622485ms | 45.905µs | [dead] modprobe@efi_pstore.service |
| 3 | 3.66217ms | 41.879µs | [dead] modprobe@fuse.service |
| 3 | 3.693448ms | 102.152µs | [dead] modprobe@loop.service |
| 3 | 3.796307ms | 45.127µs | [dead] modprobe@nvme_fabrics.service |
| 2 | 3.524583ms | 20.758µs | [dead] motd-news.service |
| 10 | 3.813261ms | 95.972µs | [running/enabled] multipathd.service |
| 4 | 3.677743ms | 81.753µs | [dead] netplan-ovs-cleanup.service |
| 27 | 4.32675ms | 209.596µs | [running/enabled] networkd-dispatcher.service |
| 2 | 3.49598ms | 25.568µs | [dead/not-found] networking.service |
| 2 | 3.491562ms | 23.354µs | [dead/not-found] NetworkManager.service |
| 2 | 3.592951ms | 25.037µs | [dead/not-found] ntp.service |
| 2 | 3.55491ms | 19.504µs | [dead/not-found] ntpsec.service |
| 2 | 3.68871ms | 85.008µs | [dead/enabled] nvmefc-boot-connections.service |
| 4 | 3.672219ms | 61.505µs | [dead/enabled] nvmf-autoconnect.service |
| 2 | 3.718745ms | 48.591µs | [dead/enabled] open-iscsi.service |
| 2 | 3.61931ms | 39.835µs | [dead/enabled] open-vm-tools.service |
| 2 | 3.51242ms | 26.539µs | [dead/not-found] openntpd.service |
| 2 | 3.484929ms | 20.921µs | [dead/not-found] ovsdb-server.service |
| 4 | 3.719912ms | 60.553µs | [running] packagekit.service |
| 7 | 3.762637ms | 84.969µs | [running/enabled] php8.3-fpm.service |
| 4 | 3.688659ms | 53.004µs | [dead] phpsessionclean.service |
| 6 | 3.775581ms | 116.943µs | [exited] plymouth-quit-wait.service |
| 6 | 3.76926ms | 51.025µs | [exited] plymouth-quit.service |
| 3 | 3.718351ms | 61.169µs | [exited] plymouth-read-write.service |
| 2 | 3.912497ms | 60.283µs | [dead] plymouth-start.service |
| 2 | 3.5386ms | 29.786µs | [dead] plymouth-switch-root.service |
| 4 | 3.782625ms | 64.48µs | [dead/enabled] podman-auto-update.service |
| 4 | 3.679512ms | 66.327µs | [dead/enabled] podman-clean-transient.service |
| 15 | 4.033422ms | 188.188µs | [exited/enabled] podman-restart.service |
| 12 | 3.7749ms | 98.096µs | [dead/enabled] podman.service |
| 12 | 3.932193ms | 95.791µs | [running] polkit.service |
| 2 | 3.666958ms | 50.735µs | [dead/enabled] pollinate.service |
| 83 | 5.284936ms | 562.086µs | [exited/enabled] primer.service |
| 2 | 3.505107ms | 21.41µs | [dead/not-found] rbdmap.service |
| 2 | 3.56097ms | 23.944µs | [dead] rc-local.service |
| 2 | 3.602759ms | 25.878µs | [dead] rescue.service |
| 12 | 3.860901ms | 170.235µs | [running/enabled] rsyslog.service |
| 1180 | 27.748532ms | 3.612998ms | [dead/enabled] secureboot-db.service |
| 6 | 3.831808ms | 84.305µs | [running] serial-getty@ttyS0.service |
| 3 | 3.770492ms | 67.045µs | [exited/enabled] setvtrgb.service |
| 4 | 3.65141ms | 99.596µs | [exited/enabled] snapd.apparmor.service |
| 2 | 3.575517ms | 61.274µs | [dead/enabled] snapd.autoimport.service |
| 2 | 3.60324ms | 40.796µs | [dead/enabled] snapd.core-fixup.service |
| 2 | 3.510226ms | 24.817µs | [dead] snapd.failure.service |
| 2 | 3.659455ms | 40.706µs | [dead/enabled] snapd.recovery-chooser-trigger.service |
| 6 | 3.800808ms | 90.652µs | [exited/enabled] snapd.seeded.service |
| 22 | 4.145842ms | 173.311µs | [dead/enabled] snapd.service |
| 2 | 3.566051ms | 25.434µs | [dead] snapd.snap-repair.service |
| 2 | 3.571851ms | 54.13µs | [dead/enabled] snapd.system-shutdown.service |
| 8 | 3.789307ms | 83.927µs | [exited] sphinxsearch.service |
| 5 | 3.726961ms | 78.241µs | [dead/disabled] ssh.service |
| 2 | 3.570429ms | 30.086µs | [dead/not-found] sshd-keygen.service |
| 2 | 3.557815ms | 21.828µs | [dead/not-found] sshd.service |
| 2 | 3.685884ms | 76.463µs | [dead/enabled] ssl-cert.service |
| 2 | 3.492243ms | 24.927µs | [dead] sysstat-collect.service |
| 2 | 3.618699ms | 24.796µs | [dead] sysstat-summary.service |
| 6 | 3.728253ms | 81.132µs | [exited/enabled] sysstat.service |
| 2 | 3.491822ms | 24.807µs | [dead] systemd-ask-password-console.service |
| 2 | 3.467788ms | 19.225µs | [dead] systemd-ask-password-plymouth.service |
| 2 | 3.573164ms | 28.413µs | [dead] systemd-ask-password-wall.service |
| 2 | 3.610927ms | 29.951µs | [dead] systemd-battery-check.service |
| 7 | 4.590601ms | 110.351µs | [exited] systemd-binfmt.service |
| 2 | 3.653513ms | 28.594µs | [dead] systemd-bsod.service |
| 2 | 3.687256ms | 42.891µs | [dead] systemd-firstboot.service |
| 6 | 3.836034ms | 77.581µs | [exited] systemd-fsck-root.service |
| 7 | 3.774439ms | 144.421µs | [exited] systemd-fsck@dev-disk-by\x2dlabel-BOOT.service |
| 8 | 3.779489ms | 63.979µs | [exited] systemd-fsck@dev-disk-by\x2duuid-6D14\x2d7413.service |
| 3 | 3.658883ms | 61.314µs | [dead] systemd-fsckd.service |
| 2 | 3.529682ms | 22.352µs | [dead] systemd-hibernate-resume.service |
| 2 | 3.543739ms | 21.85µs | [dead] systemd-hibernate.service |
| 2 | 3.561792ms | 45.906µs | [dead] systemd-hwdb-update.service |
| 2 | 3.561442ms | 25.377µs | [dead] systemd-hybrid-sleep.service |
| 2 | 3.510026ms | 25.287µs | [dead] systemd-initctl.service |
| 2 | 3.600595ms | 54.742µs | [dead] systemd-journal-catalog-update.service |
| 3 | 3.632274ms | 50.023µs | [exited] systemd-journal-flush.service |
| 14 | 3.900064ms | 130.734µs | [running] systemd-journald.service |
| 12 | 3.866411ms | 184.022µs | [running] systemd-logind.service |
| 2 | 3.643275ms | 44.604µs | [dead] systemd-machine-id-commit.service |
| 8 | 3.776483ms | 79.276µs | [exited] systemd-modules-load.service |
| 6 | 3.697776ms | 69.394µs | [exited/enabled] systemd-networkd-wait-online.service |
| 39 | 4.647287ms | 197.45µs | [running/enabled] systemd-networkd.service |
| 2 | 3.500719ms | 27.502µs | [dead/not-found] systemd-oomd.service |
| 2 | 3.512621ms | 21.067µs | [dead] systemd-pcrmachine.service |
| 2 | 3.495499ms | 19.306µs | [dead] systemd-pcrphase-initrd.service |
| 2 | 3.618629ms | 58.619µs | [dead] systemd-pcrphase-sysinit.service |
| 2 | 3.614471ms | 48.401µs | [dead] systemd-pcrphase.service |
| 2 | 3.616875ms | 42.83µs | [dead/enabled] systemd-pstore.service |
| 2 | 3.560861ms | 25.958µs | [dead] systemd-quotacheck.service |
| 7 | 3.822809ms | 147.211µs | [exited] systemd-random-seed.service |
| 6 | 3.80705ms | 79.993µs | [exited] systemd-remount-fs.service |
| 2 | 3.62524ms | 58.659µs | [dead] systemd-repart.service |
| 18 | 4.103433ms | 195.297µs | [running/enabled] systemd-resolved.service |
| 2 | 3.504797ms | 61.759µs | [dead] systemd-rfkill.service |
| 2 | 3.508494ms | 29.324µs | [dead] systemd-soft-reboot.service |
| 2 | 3.574897ms | 20.681µs | [dead] systemd-suspend-then-hibernate.service |
| 2 | 3.543729ms | 31.037µs | [dead] systemd-suspend.service |
| 6 | 3.747129ms | 69.13µs | [exited] systemd-sysctl.service |
| 2 | 3.566201ms | 21.081µs | [dead/disabled] systemd-sysext.service |
| 2 | 3.697726ms | 50.484µs | [dead] systemd-sysusers.service |
| 2 | 3.566501ms | 24.154µs | [dead] systemd-tmpfiles-clean.service |
| 6 | 3.778527ms | 85.266µs | [exited] systemd-tmpfiles-setup-dev-early.service |
| 6 | 3.730267ms | 78.94µs | [exited] systemd-tmpfiles-setup-dev.service |
| 15 | 4.052778ms | 126.353µs | [exited] systemd-tmpfiles-setup.service |
| 2 | 3.599904ms | 28.493µs | [dead] systemd-tpm2-setup-early.service |
| 2 | 3.647071ms | 56.164µs | [dead] systemd-tpm2-setup.service |
| 2 | 3.598912ms | 28.523µs | [dead] systemd-udev-settle.service |
| 2 | 3.696093ms | 43.731µs | [exited] systemd-udev-trigger.service |
| 20 | 4.018044ms | 200.845µs | [running] systemd-udevd.service |
| 2 | 3.666449ms | 41.357µs | [dead] systemd-update-done.service |
| 4 | 3.640048ms | 71.954µs | [dead] systemd-update-utmp-runlevel.service |
| 7 | 3.845442ms | 95.689µs | [exited] systemd-update-utmp.service |
| 7 | 3.853527ms | 114.651µs | [exited] systemd-user-sessions.service |
| 2 | 3.535033ms | 24.536µs | [dead/not-found] systemd-vconsole-setup.service |
| 2 | 3.479349ms | 24.586µs | [dead] tpm-udev.service |
| 2 | 3.567222ms | 23.955µs | [dead/not-found] ua-auto-attach.service |
| 2 | 3.647686ms | 51.606µs | [dead/enabled] ua-reboot-cmds.service |
| 2 | 3.481733ms | 25.207µs | [dead] ua-timer.service |
| 2 | 3.515085ms | 19.541µs | [dead/not-found] ubuntu-advantage-cloud-id-shim.service |
| 7 | 3.844119ms | 294.549µs | [dead/enabled] ubuntu-advantage.service |
| 10 | 4.096705ms | 94.975µs | [running/enabled] udisks2.service |
| 3 | 3.652402ms | 50.794µs | [exited/enabled] ufw.service |
| 2 | 3.532799ms | 18.675µs | [dead] update-notifier-download.service |
| 2 | 3.574416ms | 20.145µs | [dead] update-notifier-motd.service |
| 7 | 3.757708ms | 87.954µs | [exited] user-runtime-dir@1001.service |
| 50 | 5.261392ms | 328.719µs | [running] user@1001.service |
| 2 | 3.503694ms | 25.718µs | [dead] uuidd.service |
| 2 | 3.620021ms | 39.133µs | [dead/enabled] vgauth.service |
| 20 | 3.969072ms | 220.448µs | [exited/enabled] walinuxagent-network-setup.service |
| 169 | 7.691343ms | 1.135585ms | [running/enabled] walinuxagent.service |
| 2 | 3.480611ms | 24.957µs | [dead/not-found] zfs-mount.service |
| 2 | 3.447359ms | 21.373µs | [dead/disabled] apache-htcacheclean.service |
| 2 | 3.524763ms | 24.715µs | [dead/disabled] apache-htcacheclean@.service |
| 2 | 3.519524ms | 20.57µs | [dead/disabled] apache2.service |
| 2 | 3.438232ms | 33.683µs | [dead/disabled] apache2@.service |
| 2 | 3.614731ms | 49.722µs | [dead/disabled] chrony-wait.service |
| 2 | 3.420109ms | 18.494µs | [dead/disabled] console-getty.service |
| 2 | 3.526266ms | 25.167µs | [dead/disabled] debug-shell.service |
| 2 | 3.48027ms | 24.056µs | [dead/enabled] getty@.service |
| 2 | 3.404569ms | 23.774µs | [dead/disabled] intel-sgx-load-module.service |
| 2 | 3.448481ms | 24.416µs | [dead/disabled] mysql.service |
| 2 | 3.38891ms | 23.825µs | [dead/disabled] nftables.service |
| 2 | 3.399149ms | 23.283µs | [dead/disabled] nginx.service |
| 2 | 3.482314ms | 24.145µs | [dead/disabled] pg_receivewal@.service |
| 2 | 3.480191ms | 19.939µs | [dead/disabled] podman-kube@.service |
| 2 | 3.602148ms | 38.812µs | [dead/disabled] postgresql.service |
| 2 | 3.533359ms | 21.608µs | [dead/disabled] rsync.service |
| 2 | 3.44738ms | 31.659µs | [dead/disabled] session-manager-plugin.service |
| 2 | 3.414969ms | 28.363µs | [dead/disabled] systemd-boot-check-no-failures.service |
| 2 | 3.416051ms | 24.296µs | [dead/disabled] systemd-confext.service |
| 2 | 3.407074ms | 36.889µs | [dead/disabled] systemd-network-generator.service |
| 2 | 3.389821ms | 17.011µs | [dead/disabled] systemd-networkd-wait-online@.service |
| 2 | 3.460553ms | 20.888µs | [dead/disabled] systemd-pcrlock-file-system.service |
| 2 | 3.572623ms | 27.862µs | [dead/disabled] systemd-pcrlock-firmware-code.service |
| 2 | 3.494707ms | 19.845µs | [dead/disabled] systemd-pcrlock-firmware-config.service |
| 2 | 3.39456ms | 29.805µs | [dead/disabled] systemd-pcrlock-machine-id.service |
| 2 | 3.425799ms | 22.672µs | [dead/disabled] systemd-pcrlock-make-policy.service |
| 2 | 3.379162ms | 24.415µs | [dead/disabled] systemd-pcrlock-secureboot-authority.service |
| 2 | 3.400722ms | 23.964µs | [dead/disabled] systemd-pcrlock-secureboot-policy.service |
| 2 | 3.424426ms | 25.156µs | [dead/disabled] systemd-time-wait-sync.service |
| 3145 | 62.155537ms | 15.167572ms | _all |
| 2 | 4.018093ms | 20.949µs | [dead/disabled] apache-htcacheclean.service |
| 2 | 3.602779ms | 25.277µs | [dead/disabled] apache-htcacheclean@.service |
| 2 | 3.466866ms | 24.726µs | [dead/disabled] apache2.service |
| 2 | 3.457338ms | 24.857µs | [dead/disabled] apache2@.service |
| 2 | 3.441368ms | 20.547µs | [dead/enabled] apparmor.service |
| 2 | 3.381306ms | 29.996µs | [dead/enabled] auditd.service |
| 2 | 3.459442ms | 23.764µs | [dead/enabled] blk-availability.service |
| 2 | 3.445225ms | 24.756µs | [dead/disabled] chrony-wait.service |
| 2 | 3.411042ms | 24.516µs | [dead/enabled] chrony.service |
| 2 | 3.37801ms | 22.264µs | [dead/enabled] cloud-config.service |
| 2 | 3.394801ms | 28.763µs | [dead/enabled] cloud-final.service |
| 2 | 3.435077ms | 25.277µs | [dead/enabled] cloud-init-local.service |
| 2 | 3.471253ms | 20.817µs | [dead/enabled] cloud-init.service |
| 2 | 3.410968ms | 51.276µs | [dead/disabled] console-getty.service |
| 2 | 3.411017ms | 25.627µs | [dead/enabled] console-setup.service |
| 2 | 3.422643ms | 24.776µs | [dead/enabled] containerd.service |
| 2 | 3.414357ms | 18.766µs | [dead/enabled] cron.service |
| 2 | 3.398358ms | 47.579µs | [dead/disabled] debug-shell.service |
| 2 | 3.418916ms | 23.704µs | [dead/enabled] dmesg.service |
| 2 | 3.424587ms | 20.092µs | [dead/enabled] docker.service |
| 2 | 3.413185ms | 32.02µs | [dead/enabled] e2scrub_reap.service |
| 2 | 3.365226ms | 25.07µs | [dead/enabled] ephemeral-disk-warning.service |
| 2 | 3.46955ms | 41.888µs | [dead/enabled] finalrd.service |
| 2 | 3.428855ms | 24.867µs | [dead/enabled] getty@.service |
| 2 | 3.419737ms | 20.797µs | [dead/enabled] grub-common.service |
| 2 | 3.33531ms | 30.738µs | [dead/enabled] grub-initrd-fallback.service |
| 2 | 3.347423ms | 23.995µs | [dead/enabled] haveged.service |
| 2 | 3.454072ms | 19.529µs | [dead/enabled] hosted-compute-agent.service |
| 2 | 3.451014ms | 49.292µs | [dead/enabled] hv-fcopy-daemon.service |
| 2 | 3.396073ms | 25.121µs | [dead/enabled] hv-kvp-daemon.service |
| 2 | 3.336873ms | 27.872µs | [dead/enabled] hv-vss-daemon.service |
| 2 | 3.387608ms | 24.556µs | [dead/disabled] intel-sgx-load-module.service |
| 2 | 3.419497ms | 32.54µs | [dead/disabled] iscsid.service |
| 2 | 3.412634ms | 23.654µs | [dead/enabled] keyboard-setup.service |
| 2 | 3.433503ms | 46.086µs | [dead/enabled] lvm2-monitor.service |
| 2 | 3.775571ms | 25.638µs | [dead/enabled] ModemManager.service |
| 2 | 3.383259ms | 24.456µs | [dead/enabled] multipathd.service |
| 2 | 3.317357ms | 24.953µs | [dead/disabled] mysql.service |
| 2 | 3.368442ms | 21.78µs | [dead/enabled] networkd-dispatcher.service |
| 2 | 3.328257ms | 17.423µs | [dead/disabled] nftables.service |
| 2 | 3.361278ms | 20.484µs | [dead/disabled] nginx.service |
| 2 | 3.471494ms | 37.59µs | [dead/enabled] nvmefc-boot-connections.service |
| 2 | 3.454342ms | 25.087µs | [dead/enabled] nvmf-autoconnect.service |
| 2 | 3.416902ms | 24.245µs | [dead/enabled] open-iscsi.service |
| 2 | 3.499486ms | 31.95µs | [dead/enabled] open-vm-tools.service |
| 2 | 3.417213ms | 19.815µs | [dead/disabled] pg_receivewal@.service |
| 2 | 3.371928ms | 38.743µs | [dead/enabled] php8.3-fpm.service |
| 2 | 3.32436ms | 23.784µs | [dead/enabled] podman-auto-update.service |
| 2 | 3.333337ms | 20.38µs | [dead/enabled] podman-clean-transient.service |
| 2 | 3.480471ms | 30.597µs | [dead/disabled] podman-kube@.service |
| 2 | 3.435146ms | 12.644µs | [dead/enabled] podman-restart.service |
| 2 | 3.37319ms | 24.215µs | [dead/enabled] podman.service |
| 2 | 3.387517ms | 24.512µs | [dead/enabled] pollinate.service |
| 2 | 3.425328ms | 21.408µs | [dead/disabled] postgresql.service |
| 2 | 3.282732ms | 26.018µs | [dead/enabled] primer.service |
| 2 | 3.366942ms | 26.607µs | [dead/disabled] rsync.service |
| 2 | 3.312117ms | 29.635µs | [dead/enabled] rsyslog.service |
| 2 | 3.347302ms | 19.609µs | [dead/enabled] secureboot-db.service |
| 2 | 3.377305ms | 23.894µs | [dead/disabled] session-manager-plugin.service |
| 2 | 3.330611ms | 24.596µs | [dead/enabled] setvtrgb.service |
| 2 | 3.31897ms | 24.739µs | [dead/enabled] snapd.apparmor.service |
| 2 | 3.302409ms | 26.88µs | [dead/enabled] snapd.autoimport.service |
| 2 | 3.330291ms | 19.525µs | [dead/enabled] snapd.core-fixup.service |
| 2 | 3.466905ms | 29.115µs | [dead/enabled] snapd.recovery-chooser-trigger.service |
| 2 | 3.407816ms | 23.725µs | [dead/enabled] snapd.seeded.service |
| 2 | 3.461375ms | 22.323µs | [dead/enabled] snapd.service |
| 2 | 3.379322ms | 24.025µs | [dead/enabled] snapd.system-shutdown.service |
| 2 | 3.39401ms | 20.731µs | [dead/disabled] ssh.service |
| 2 | 3.432121ms | 23.734µs | [dead/enabled] ssl-cert.service |
| 2 | 3.400301ms | 25.758µs | [dead/enabled] sysstat.service |
| 2 | 3.455855ms | 26.199µs | [dead/disabled] systemd-boot-check-no-failures.service |
| 2 | 3.433814ms | 24.546µs | [dead/disabled] systemd-confext.service |
| 2 | 3.43667ms | 20.426µs | [dead/disabled] systemd-network-generator.service |
| 2 | 3.42166ms | 27.311µs | [dead/enabled] systemd-networkd-wait-online.service |
| 2 | 3.445287ms | 22.011µs | [dead/disabled] systemd-networkd-wait-online@.service |
| 2 | 3.424096ms | 39.554µs | [dead/enabled] systemd-networkd.service |
| 2 | 3.427002ms | 28.102µs | [dead/disabled] systemd-pcrlock-file-system.service |
| 2 | 3.384823ms | 25.157µs | [dead/disabled] systemd-pcrlock-firmware-code.service |
| 2 | 3.37261ms | 24.997µs | [dead/disabled] systemd-pcrlock-firmware-config.service |
| 2 | 3.358754ms | 20.588µs | [dead/disabled] systemd-pcrlock-machine-id.service |
| 2 | 3.457007ms | 28.353µs | [dead/disabled] systemd-pcrlock-make-policy.service |
| 2 | 3.676807ms | 31.138µs | [dead/disabled] systemd-pcrlock-secureboot-authority.service |
| 2 | 3.51196ms | 20.127µs | [dead/disabled] systemd-pcrlock-secureboot-policy.service |
| 2 | 3.472406ms | 26.73µs | [dead/enabled] systemd-pstore.service |
| 2 | 3.395993ms | 21.398µs | [dead/enabled] systemd-resolved.service |
| 2 | 3.552766ms | 37.961µs | [dead/disabled] systemd-sysext.service |
| 2 | 3.449563ms | 27.351µs | [dead/disabled] systemd-time-wait-sync.service |
| 2 | 3.441778ms | 25.247µs | [dead/enabled] ua-reboot-cmds.service |
| 2 | 3.438903ms | 21.159µs | [dead/enabled] ubuntu-advantage.service |
| 2 | 3.41041ms | 24.746µs | [dead/enabled] udisks2.service |
| 2 | 3.487854ms | 25.096µs | [dead/enabled] ufw.service |
| 2 | 3.378701ms | 24.355µs | [dead/enabled] vgauth.service |
| 2 | 3.434174ms | 25.822µs | [dead/enabled] walinuxagent-network-setup.service |
| 2 | 3.402115ms | 26.409µs | [dead/enabled] walinuxagent.service |
| 2 | 3.732991ms | 57.828µs | (cron) |
| 2 | 3.622646ms | 44.854µs | (haveged) |
| 3 | 3.540422ms | 57.675µs | (sd-pam) |
| 2 | 3.616705ms | 47.048µs | (systemd) |
| 17 | 3.927694ms | 223.188µs | (udev-worker) |
| 3 | 3.570867ms | 60.185µs | KVP |
| 6 | 3.696113ms | 79.559µs | ModemManager |
| 2 | 3.461396ms | 31.228µs | PackageKit |
| 3289 | 93.315799ms | 16.655858ms | _all |
| 4 | 4.426616ms | 55.464µs | apparmor.systemd |
| 3 | 3.747479ms | 53.112µs | auditd |
| 30 | 4.278729ms | 205.516µs | augenrules |
| 2 | 3.794076ms | 40.245µs | blkdeactivate |
| 10 | 3.882571ms | 85.8µs | chronyd |
| 91 | 5.297589ms | 991.486µs | cloud-init |
| 95 | 5.541635ms | 626.617µs | containerd |
| 3 | 3.643615ms | 54.442µs | cron |
| 8 | 3.787283ms | 119.714µs | dbus-daemon |
| 38 | 4.298777ms | 238.625µs | dhcpcd |
| 18 | 3.911214ms | 183.218µs | dockerd |
| 3 | 3.544551ms | 40.012µs | finalrd |
| 9 | 3.747245ms | 95.578µs | haveged |
| 52 | 4.748065ms | 975.319µs | hosted-compute-agent |
| 554 | 15.0726ms | 3.114191ms | kernel |
| 3 | 3.621945ms | 53.71µs | mount |
| 5 | 3.548969ms | 67.502µs | multipathd |
| 2 | 3.626457ms | 33.202µs | networkctl |
| 9 | 4.05888ms | 179.385µs | networkd-dispatcher |
| 2 | 3.516768ms | 40.956µs | passwd |
| 14 | 3.808883ms | 146.008µs | podman |
| 6 | 3.608469ms | 77.811µs | polkitd |
| 45 | 4.497477ms | 364.524µs | primer |
| 185 | 7.875383ms | 1.729189ms | python3 |
| 7 | 3.808753ms | 117.129µs | rsyslogd |
| 1177 | 25.27137ms | 5.175447ms | sbkeysync |
| 3 | 3.972539ms | 61.054µs | sh |
| 19 | 4.154288ms | 216.431µs | snapd |
| 2 | 3.80219ms | 42.459µs | snapd-apparmor |
| 2 | 3.61453ms | 34.534µs | sphinxsearch |
| 3 | 3.604983ms | 45.175µs | sshd |
| 67 | 5.107546ms | 381.422µs | sudo |
| 750 | 27.058353ms | 4.447403ms | systemd |
| 5 | 3.694029ms | 89.29µs | systemd-fsck |
| 13 | 3.742146ms | 280.036µs | systemd-fstab-generator |
| 14 | 4.093892ms | 152.455µs | systemd-journald |
| 7 | 3.73189ms | 79.245µs | systemd-logind |
| 4 | 3.683189ms | 45.541µs | systemd-modules-load |
| 34 | 4.358428ms | 240.665µs | systemd-networkd |
| 6 | 3.684692ms | 105.31µs | systemd-resolved |
| 3 | 3.557532ms | 44.075µs | systemd-shutdown |
| 2 | 3.573875ms | 31.318µs | systemd-tmpfiles |
| 2 | 3.589364ms | 42.039µs | systemd-udevd |
| 628 | 14.562208ms | 3.913035ms | 14.12.2026 09:10:16 - 14.12.2026 09:11:56 |
| 7 | 3.751336ms | 125.822µs | 29.11.2026 22:24:53 - 29.11.2026 22:24:56 |
## Audit rules
| Lines | Read | Color | Rules keys   |
|-------|------|-------|--------------|
| 5 | 1.533782ms | 109.082µs | ssh |
| 8 | 1.540723ms | 119.593µs | passwd |
## Container logs
| Lines | Read | Color | Container Name |
|-------|------|-------|----------------|
| 14 | 15.717813ms | 79.007µs | lazyjournal |
| 217 | 18.168514ms | 526.855µs | pinguem |
# 🍏 macOS
Log reading and coloring performance results when testing on macOS.
## Unix file logs
| Lines | Read | Color | Path |
|-------|------|-------|------|
| 10001 | 5.061875ms | 39.052583ms | /var/log/com.apple.xpc.launchd/launchd.log |
| 343 | 1.042583ms | 2.514125ms | /var/log/wifi.log |
| 52 | 9.503875ms | 477.584µs | /var/log/DiagnosticMessages/2026.12.14.asl |
| 1290 | 1.664584ms | 3.204584ms | /var/log/anka.log |
| 423 | 1.055958ms | 707.208µs | /var/log/system.log |
| 10001 | 8.779083ms | 80.99625ms | /var/log/install.log |
| 10 | 10.422417ms | 329.916µs | /var/log/powermanagement/2026.12.14.asl |
| 43 | 6.930541ms | 406.417µs | /var/log/asl/2026.12.14.G80.asl |
| 2005 | 1.626042ms | 4.605333ms | /var/log/fsck_apfs.log |
| 32 | 7.730625ms | 369.833µs | /var/log/asl/BB.2027.12.31.G80.asl |
| 10001 | 9.069292ms | 38.321084ms | /var/log/com.apple.xpc.launchd/launchd.log.1 |
| 47 | 736.125µs | 369.917µs | /var/log/shutdown_monitor.log |
| 326 | 13.863125ms | 1.826667ms | /var/log/DiagnosticMessages/2026.12.07.asl |
| 22 | 9.999416ms | 293.125µs | /var/log/powermanagement/2026.12.07.asl |
| 108 | 7.459917ms | 707.917µs | /var/log/asl/2026.12.07.G80.asl |
| 448 | 2.29275ms | 953.208µs | /var/log/fsck_hfs.log |
| 241 | 574.5µs | 812.375µs | /var/log/asl/Logs/aslmanager.20261207T050412+00 |
| 4367 | 3.63575ms | 25.585666ms | /var/log/com.apple.xpc.launchd/launchd.log.2 |
| 240 | 526.375µs | 870.25µs | /var/log/asl/Logs/aslmanager.20261207T035317+00 |
| 133 | 11.428ms | 594.958µs | /var/log/DiagnosticMessages/2026.12.06.asl |
| 240 | 544.459µs | 544.292µs | /var/log/asl/Logs/aslmanager.20261207T034727+00 |
| 14 | 6.411375ms | 303.709µs | /var/log/powermanagement/2026.12.06.asl |
| 41 | 4.677083ms | 427.375µs | /var/log/asl/2026.12.06.G80.asl |
| 178 | 8.347209ms | 885.084µs | /var/log/DiagnosticMessages/2026.12.01.asl |
| 201 | 5.887875ms | 1.028542ms | /var/log/asl/2026.12.01.G80.asl |
| 70 | 8.466667ms | 568µs | /var/log/powermanagement/2026.12.01.asl |
# 🪟 Windows
Log reading and coloring performance results when testing on Windows.
## Windows file logs
| Lines | Read | Color | Path |
|-------|------|-------|------|
## Windows Event Logs
| Lines | Read | Color | Event Name |
|-------|------|-------|------------|
| 238786 | 1.2507147s | 244.7757ms | Security (20583) |
| 10000 | 1.1092015s | 41.2176ms | SystemDataArchiver Diagnostic (18055) |
| 7030 | 312.0095ms | 10.0428ms | User Profile Service Operational (4222) |
| 82470 | 1.6149366s | 98.9036ms | Windows PowerShell (3949) |
| 11146 | 210.3068ms | 17.7194ms | Kernel-IO Operational (2484) |
| 2312 | 208.1199ms | 22.2919ms | Diagnosis-PCW Operational (2312) |
| 1999 | 186.0772ms | 10.0865ms | ServerManager-MultiMachine Operational (1999) |
| 1998 | 211.8477ms | 10.093ms | Shell-Core AppDefaults (1998) |
| 1955 | 194.9034ms | 9.5229ms | CloudStore Operational (1955) |
| 2659 | 251.9996ms | 10.098ms | AppXDeploymentServer Operational (1775) |
| 1625 | 144.2086ms | 3.0292ms | Microsoft-WindowsAzure-Diagnostics Heartbeat (1624) |
| 1595 | 174.6841ms | 12.7158ms | WinRM Operational (1595) |
| 1467 | 133.2515ms | 10.0902ms | Microsoft-WindowsAzure-Diagnostics GuestAgent (1467) |
| 5531 | 125.1886ms | 6.0966ms | Hyper-V-VmSwitch-Operational (1411) |
| 107799 | 1.4470056s | 155.241ms | PowerShell Operational (1022) |
| 1315 | 294.189ms | 3.0416ms | System (887) |
| 735 | 60.6323ms | 7.5598ms | Shell-Core Operational (735) |
| 698 | 120.7396ms | 10.1759ms | VHDMP-Operational (698) |
| 752 | 80.9451ms | 2.0217ms | WMI-Activity Operational (518) |
| 110616 | 850.5863ms | 138.0255ms | PowerShellCore Operational (483) |
| 451 | 35.4102ms | 0s | StateRepository Operational (451) |
| 6722 | 82.5856ms | 13.5408ms | Windows Firewall With Advanced Security Firewall (435) |
| 1431 | 58.1297ms | 0s | Windows Defender Operational (426) |
| 509 | 70.829ms | 0s | GroupPolicy Operational (419) |
| 385 | 40.3754ms | 0s | Hyper-V-VMMS-Operational (385) |
| 7948 | 91.7991ms | 11.1194ms | Ntfs Operational (314) |
| 304 | 38.5211ms | 0s | Winlogon Operational (304) |
| 8643 | 70.6325ms | 5.5816ms | NTLM Operational (297) |
| 2080 | 24.7434ms | 10.0983ms | VolumeSnapshot-Driver Operational (260) |
| 2218 | 30.2626ms | 0s | Kernel-PnP Configuration (238) |
| 1188 | 61.1196ms | 8.5776ms | Storage-Storport Operational (230) |
| 227 | 30.3182ms | 0s | AppModel-Runtime Admin (227) |
| 225 | 24.6849ms | 5.6093ms | AppReadiness Admin (225) |
| 366 | 41.7302ms | 7.5976ms | LiveId Operational (209) |
| 209 | 42.8712ms | 882.2µs | ServerManager-DeploymentProvider Operational (209) |
| 201 | 29.8483ms | 0s | TerminalServices-RemoteConnectionManager Operational (201) |
| 2170 | 44.5455ms | 8.432ms | Kernel-Cache Operational (189) |
| 3972 | 39.7571ms | 7.5271ms | Time-Service Operational (183) |
| 179 | 28.3871ms | 732.5µs | DeviceSetupManager Admin (179) |
| 1340 | 21.0099ms | 2.933ms | Crypto-NCrypt Operational (161) |
| 899 | 28.6428ms | 10.6151ms | NetworkProfile Operational (159) |
| 336 | 89.3603ms | 2.9692ms | Application (148) |
| 963 | 34.3986ms | 3.5226ms | SmbClient Connectivity (143) |
| 185 | 58.946ms | 3.4626ms | Hyper-V-VMMS-Admin (140) |
| 326 | 37.8424ms | 1.438ms | Wcmsvc Operational (121) |
| 118 | 20.1987ms | 2.0194ms | PushNotification-Platform Operational (118) |
| 112 | 10.8255ms | 1.783ms | Diagnosis-PLA Operational (112) |
| 155 | 9.6671ms | 1.2682ms | TerminalServices-LocalSessionManager Operational (107) |
| 500 | 14.0931ms | 3.1743ms | Kernel-Boot Operational (100) |
| 100 | 15.6799ms | 7.0175ms | ServerManager-MgmtProvider Operational (100) |
| 114 | 15.6733ms | 0s | ShellCommon-StartLayoutPopulation Operational (98) |
| 410 | 17.6916ms | 0s | Crypto-DPAPI Operational (89) |
| 88 | 10.0728ms | 0s | RemoteDesktopServices-RdpCoreTS Operational (88) |
| 88 | 10.064ms | 0s | UniversalTelemetryClient Operational (88) |
| 72 | 20.2457ms | 0s | CAPI2 Operational (72) |
| 631 | 10.0991ms | 0s | SMBServer Operational (70) |
| 156 | 11.1023ms | 0s | Host-Network-Service-Admin (69) |
| 63 | 9.0941ms | 0s | Known Folders API Service (63) |
| 93 | 10.0833ms | 0s | Microsoft-Client-Licensing-Platform Admin (61) |
| 89 | 48.313ms | 558.8µs | Kernel-WHEA Operational (61) |
| 53 | 5.6948ms | 0s | Privacy-Auditing Operational (53) |
| 52 | 5.5866ms | 0s | AppxPackaging Operational (52) |
| 52 | 30.2663ms | 0s | Partition Diagnostic (52) |
| 148 | 22.5416ms | 1.2126ms | StorageManagement Operational (48) |
| 42 | 7.1164ms | 616.5µs | CodeIntegrity Operational (42) |
| 76 | 4.5933ms | 1.0735ms | Kernel-PnP Device Management (38) |
| 38 | 23.2105ms | 621.4µs | TaskScheduler Maintenance (38) |
| 198 | 5.1325ms | 759.3µs | StorageSpaces-Driver Operational (33) |
| 33 | 5.1347ms | 0s | WindowsUpdateClient Operational (33) |
| 28 | 4.2005ms | 0s | Hyper-V-Guest-Drivers Admin (28) |
| 26 | 8.8743ms | 0s | NCSI Operational (26) |
| 26 | 8.1519ms | 0s | WebAuthN Operational (26) |
| 25 | 3.3482ms | 551.4µs | Microsoft-WindowsAzure-Status Plugins (25) |
| 34 | 7.1829ms | 1.0968ms | AAD Operational (24) |
| 24 | 2.9664ms | 550.7µs | MUI Operational (24) |
| 60 | 2.7287ms | 0s | Hyper-V-Hypervisor-Admin (20) |
| 49 | 10.127ms | 0s | Bits-Client Operational (19) |
| 19 | 3.592ms | 1.1702ms | Kernel-EventTracing Admin (19) |
| 18 | 2.3183ms | 0s | AppReadiness Operational (18) |
| 24 | 6.7007ms | 0s | HelloForBusiness Operational (18) |
| 17 | 3.0595ms | 0s | Resource-Exhaustion-Detector Operational (17) |
| 51 | 0s | 0s | Store Operational (17) |
| 16 | 5.567ms | 0s | AppXDeployment Operational (16) |
| 16 | 10.1335ms | 0s | KTL Debug (16) |
| 16 | 0s | 0s | UserPnp DeviceInstall (16) |
| 14 | 0s | 0s | Containers-BindFlt Operational (14) |
| 14 | 0s | 0s | Containers-Wcifs Operational (14) |
| 14 | 10.0552ms | 0s | Ntfs WHC (14) |
| 9 | 5.5188ms | 0s | Hyper-V-Compute-Admin (9) |
| 9 | 0s | 0s | Hyper-V-Compute-Operational (9) |
| 9 | 4.5707ms | 0s | ProjFS-Filter Operational (9) |
| 9 | 0s | 0s | WER-PayloadHealth Operational (9) |
| 7 | 0s | 0s | DeviceSetupManager Operational (7) |
| 7 | 0s | 0s | Security-Mitigations KernelMode (7) |
| 6 | 41.5879ms | 0s | LanguagePackSetup Operational (6) |
| 25 | 1.1528ms | 516.1µs | Kernel-ShimEngine Operational (5) |
| 5 | 1.1779ms | 0s | WinINet-Config ProxyConfigChanged (5) |
| 4 | 18.3878ms | 0s | DataIntegrityScan Admin (4) |
| 4 | 1.8112ms | 0s | Security-SPP-UX-Notifications ActionCenter (4) |
| 3 | 29.7931ms | 0s | Microsoft-ServiceFabric Admin (3) |
| 3 | 26.0316ms | 0s | FileShareShadowCopyProvider Operational (3) |
| 36 | 1.1502ms | 0s | User Device Registration Admin (3) |
| 2 | 11.1707ms | 0s | CertificateServicesClient-Lifecycle-System Operational (2) |
| 2 | 1.1476ms | 0s | Diagnosis-DPS Operational (2) |
| 19 | 1.6947ms | 0s | StorageManagement-PartUtil Operational (2) |
| 2 | 23.1286ms | 0s | Storsvc Diagnostic (2) |
| 2 | 1.6671ms | 0s | TZSync Operational (2) |
| 2 | 16.8546ms | 0s | TZUtil Operational (2) |
| 3 | 21.6064ms | 0s | Biometrics Operational (1) |
| 1 | 44.3484ms | 0s | DeviceManagement-Enterprise-Diagnostics-Provider Admin (1) |
| 1 | 1.6559ms | 42µs | Dhcp-Client Admin (1) |
| 17 | 6.4649ms | 0s | SMBServer Security (1) |
| 1 | 1.1459ms | 0s | Storage-Storport Health (1) |
| 1 | 14.3972ms | 0s | TWinUI Operational (1) |
| 6 | 2.8319ms | 0s | WFP Operational (1) |
| 1 | 1.2022ms | 0s | Microsoft-WindowsAzure-Status GuestAgent (1) |
# 🚩 Flags
## Help
Supported command-line flags: `lazyjournal -h`
```
lazyjournal - TUI for searching and viewing logs from journald, auditd, the file system, Docker and Podman containers,
Compose stacks, and Kubernetes pods. It supports log highlighting and several filtering modes.

If you have problems with the application, please open issue: https://github.com/Lifailon/lazyjournal/issues

  Flags:
    --help, -h                 Show help
    --version, -v              Show version
    --config, -g               Show configuration of hotkeys and settings (check values)
    --audit, -a                Show audit information
    --logging, -l              Enable logging of executed commands for debugging
    --tail-mode-disable, -d    Disable streaming of new events (log is loaded once without update)
    --tail-lines, -t           Change the number of log lines to output (range: 200-200000, default: 10K)
    --update-interval, -u      Change the update interval of the log output (range: 2-10, default: 5)
    --ignore-case-filter, -i   Ignore case when filtering
    --min-symbols-filter, -F   Minimum number of symbols for filtering output (range: 1-10, default: 3)
    --delay-filter, -y         Debounce delay before filtering during text input (range: 100–2000, default value: 500)
    --timezone-filter, -T      UTC offset when filtering by date (default: +00:00)
    --mouse-disable, -m        Disable mouse control support
    --wrap-disable, -w         Disable wrap mode in log content
    --color-disable, -C        Disable log highlighting (ANSI coloring)
    --unit-types, -U           Filter the list of user and system units by type, e.g. "service,timer,scope,socket,mount" (default: service)
    --journal-field, -j        Filter the list of system journals by field, e.g. _UID/_PID/_COMM/_EXE/_CMDLINE (default: SYSLOG_IDENTIFIER)
    --journal-priority, -J     Filter the journald logs by priority and Windows Events by level.
    --journal-boot, -b         Filter the journald logs by system boot period, e.g. 0 current or -1 previous (default: all)
    --custom-path, -p          Custom the file system path for searching logs (the current user's home directory is used by default)
    --docker-stream-only, -o   Force reading of Docker container logs in stream mode (by default from the file system)
    --docker-context, -D       Use the specified Docker context (default: default)
    --podman-context, -P       Use the specified Podman context (not used by default)
    --kubernetes-context, -K   Use the specified Kubernetes context (default: default)
    --kubernetes-namespace, -n Use the specified Kubernetes namespace (default: all)
    --command-color, -c        Log highlighting (ANSI coloring) in command-line mode
    --command-exact, -e        Filtering using exact match in command-line mode
    --command-fuzzy, -f        Filtering using fuzzy search in command-line mode
    --command-regex, -r        Filtering using regular expression (regexp) in command-line mode
    --ssh, -s                  Connect to a remote host using standard ssh options (e.g. lazyjournal --ssh "root@192.168.3.100 -p 22")

```
## Configuration
Supported configuration parameters (default values): `lazyjournal -g`
```yaml
configPath: /home/runner/work/lazyjournal/lazyjournal/config.yml
---
settings:
  loggingEnable:            false
  loggingPath:              lazyjournal.log
  loggingType:              text
  tailModeDisable:          false
  tailModeLines:            10000
  updateInterval:           5
  ignoreCaseFilter:         false
  minSymbolFilter:          3
  delayFilter:              500
  timezoneFilter:           +00:00
  mouseDisable:             false
  wrapModeDisable:          false
  colorModeDisable:         false
  colorActionsDisable:      false
  unitType:                 service
  journalField:             SYSLOG_IDENTIFIER
  journalPriority:          debug
  journalBootPeriod:        all
  customPath:               
  dockerStreamOnly:         false
  dockerContext:            default
  podmanContext:            
  kubernetesContext:        default
  kubernetesNamespace:      all
interface:
  SystemLogList:            systemUnits
  FileLogList:              varlog
  ContainerLogList:         docker
  sinceDateFilterMode:      false
  untilDateFilterMode:      false
  foregroundColor:          default
  backgroundColor:          default
  selectedForegroundColor:  black
  selectedBackgroundColor:  green
  frameColor:               default
  titleColor:               default
  selectedFrameColor:       green
  selectedTitleColor:       green
  errorColor:               red
hotkeys:
  showHelp:                 f1
  showManager:              f2
  switchWindow:             tab
  backSwitchWindows:        shift+tab
  up:                       k
  quickUp:                  shift+k
  veryQuickUp:              ctrl+k
  switchFilterMode:         ctrl+k
  down:                     j
  quickDown:                shift+j
  veryQuickDown:            ctrl+j
  backSwitchFilterMode:     ctrl+j
  left:                     h
  right:                    l
  disableFilterByDate:      delete
  loadJournal:              enter
  goToFilter:               /
  goToEnd:                  ctrl+e
  goToTop:                  ctrl+a
  tailModeMore:             ]
  tailModeLess:             [
  updateIntervalMore:       }
  updateIntervalLess:       {
  autoUpdateJournal:        ctrl+u
  updateJournal:            ctrl+r
  updateLists:              ctrl+q
  switchIgnoreCaseFilter:   ctrl+i
  switchColorMode:          ctrl+w
  switchPriority:           ctrl+p
  switchSystemBootPeriod:   ctrl+b
  switchDockerMode:         ctrl+d
  switchStreamMode:         ctrl+s
  switchKubePreviousPods:   ctrl+o
  timestampShow:            ctrl+t
  copyToClipboard:          shift+c
  exit:                     ctrl+c
```
## Audit
Show audit information for Linux runner in GitHub Actions: `lazyjournal -a`
```yaml
system:
  date: 14.12.2026 09:16:54
  go: 1.27.0
  os: linux Ubuntu 26.04.1 LTS (Resolute Raccoon)
  arch: amd64
  username: runner
  privilege: user
  execType: source code
  execPath: /home/runner/.cache/go-build/c5/c592361cf8344cc6273650bc7879dd7b83b8af862d7b1e99fd1bd1c7b86eff44-d/main
journald:
  - installed: true
    journals:
    - name: System units
      count: 251
    - name: User units
      count: 109
    - name: System journals
      count: 46
    - name: Kernel boot
      count: 2
auditd:
  - installed: false
fileSystem:
  - name: System var logs
    path: /var/log/
    count: 10
  - name: Custom path
    path: /home/runner
    count: 5
  - name: Process descriptor logs
    path: descriptor
    count: 4
containerizationSystem: 
  - name: docker
    installed: true
    version: 29.4.2
    containers: 0
    context: 
      current: default
      count: 1
  - name: compose
    installed: true
    version: 5.1.3
    stacks: 0
  - name: podman
    installed: true
    version: 5.7.0
    containers: 0
  - name: kubernetes
    installed: true
    version: 1.37.3
    pods: 0
    context: 
      current: default
      count: 1
    namespace: 
      current: all
      count: 0
```
# 📄 Logs
Log of executed commands during interface testing on Linux.
```bash
time=2026-12-14T09:12:18.925Z level=INFO msg="Launching lazyjournal" version=0.8.9 os="" arch="" path=lazyjournal.log format=text
time=2026-12-14T09:12:18.926Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-14T09:12:18.930Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-14T09:12:18.934Z level=INFO msg=exec action="Loading system unit list from systemd" command="systemctl list-units --all --type=service --no-legend --no-pager --output=json" mode=local
time=2026-12-14T09:12:18.941Z level=INFO msg=exec action="Loading system unit list from systemd" command="systemctl list-unit-files --type=service --all --no-legend --no-pager --output=json --state=enabled,disabled" mode=local
time=2026-12-14T09:12:19.674Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-14T09:12:19.677Z level=INFO msg=exec action="Loading user unit list from systemd" command="systemctl --user list-units --all --type=service --no-legend --no-pager --output=json" mode=local
time=2026-12-14T09:12:19.680Z level=WARN msg="Command failed" action="Loading user unit list from systemd" command="systemctl --user list-units --all --type=service --no-legend --no-pager --output=json" exitCode=1 error="exit status 1" stderr="Failed to connect to bus: Operation not permitted\n"
time=2026-12-14T09:12:19.680Z level=INFO msg="Error: access denied in systemd via systemctl"
time=2026-12-14T09:12:19.680Z level=INFO msg=exec action="Loading user unit list from systemd" command="systemctl list-unit-files --type=service --all --no-legend --no-pager --output=json --state=enabled,disabled" mode=local
time=2026-12-14T09:12:20.420Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-14T09:12:20.423Z level=INFO msg=exec action="Loading system journal list" command="journalctl --no-pager --field=SYSLOG_IDENTIFIER" mode=local
time=2026-12-14T09:12:20.428Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-14T09:12:20.431Z level=INFO msg=exec action="Loading system boot list" command="journalctl --list-boots -o json" mode=local
time=2026-12-14T09:12:20.435Z level=INFO msg=exec action="Checking auditd installation" command="dpkg-query -W '-f='\\''${Version}'\\''' auditd" mode=local
time=2026-12-14T09:12:20.446Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-14T09:12:20.449Z level=INFO msg=exec action="Loading audit rules keys" command="auditctl -l" mode=local
time=2026-12-14T09:12:20.451Z level=INFO msg=exec action="Loading log file list" command="find /var/log/ -type f -name '*.log' -o -name '*log*' -o -name '*.[0-9]*' -o -name '*.[0-9].*' -o -name '*.pcap' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-14T09:12:20.453Z level=INFO msg=exec action="Loading log file list" command="find /root -type f -name '*.log' -o -name '*.log.*' -o -name '*.asl' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-14T09:12:20.540Z level=INFO msg=exec action="Loading log file list for process descriptor" command="lsof -F pcn" mode=local
time=2026-12-14T09:12:20.974Z level=INFO msg=exec action="Checking docker installation" command="docker --version" mode=local
time=2026-12-14T09:12:20.991Z level=INFO msg=exec action="Loading container list" command="docker ps -a" mode=local
time=2026-12-14T09:12:21.006Z level=INFO msg=exec action="Checking docker installation" command="docker --context '' version" mode=local
time=2026-12-14T09:12:21.027Z level=INFO msg=exec action="Loading docker container list" command="docker --context '' ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-14T09:12:21.042Z level=INFO msg=exec action="Loading docker context list" command="docker context ls -q" mode=local
time=2026-12-14T09:12:21.056Z level=INFO msg=exec action="Checking docker compose plugin installation" command="docker compose version" mode=local
time=2026-12-14T09:12:21.338Z level=INFO msg=exec action="Loading docker compose stack list" command="docker compose ls -a" mode=local
time=2026-12-14T09:12:21.418Z level=INFO msg=exec action="Checking docker compose installation" command="'' version" mode=local
time=2026-12-14T09:12:21.418Z level=WARN msg="Command failed" action="Checking docker compose installation" command="'' version" error="exec: no command"
time=2026-12-14T09:12:21.418Z level=INFO msg="Error: not installed (environment not found)"
time=2026-12-14T09:12:21.418Z level=INFO msg=exec action="Loading docker compose stack list" command="docker --context '' compose ls -a" mode=local
time=2026-12-14T09:12:21.486Z level=INFO msg=exec action="Checking podman installation" command="podman --version" mode=local
time=2026-12-14T09:12:21.504Z level=INFO msg=exec action="Loading container list" command="podman ps -a" mode=local
time=2026-12-14T09:12:21.528Z level=INFO msg=exec action="Checking podman installation" command="podman version" mode=local
time=2026-12-14T09:12:21.549Z level=INFO msg=exec action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-14T09:12:21.572Z level=DEBUG msg="Command completed without output" action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" exitCode=0
time=2026-12-14T09:12:21.572Z level=INFO msg=exec action="Checking kubectl installation" command="kubectl version" mode=local
time=2026-12-14T09:12:24.254Z level=WARN msg="Command failed" action="Checking kubectl installation" command="kubectl version" exitCode=1 error="exit status 1" stderr="The connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-14T09:12:24.254Z level=INFO msg=exec action="Loading kubernetes pod list" command="kubectl get pods --context '' --namespace= -o 'jsonpath={range .items[*]}{.metadata.uid} {.metadata.name} {.status.phase}{'\\''\\n'\\''}{end}'" mode=local
time=2026-12-14T09:12:24.336Z level=WARN msg="Command failed" action="Loading kubernetes pod list" command="kubectl get pods --context '' --namespace= -o 'jsonpath={range .items[*]}{.metadata.uid} {.metadata.name} {.status.phase}{'\\''\\n'\\''}{end}'" exitCode=1 error="exit status 1" stderr="E1214 09:12:24.330446    8876 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:24.331030    8876 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:24.332521    8876 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:24.332937    8876 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:24.334416    8876 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nThe connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-14T09:12:24.336Z level=INFO msg=exec action="Loading kubernetes context list" command="kubectl config get-contexts -o name --context ''" mode=local
time=2026-12-14T09:12:24.384Z level=DEBUG msg="Command completed without output" action="Loading kubernetes context list" command="kubectl config get-contexts -o name --context ''" exitCode=0
time=2026-12-14T09:12:24.384Z level=INFO msg=exec action="Loading kubernetes namespace list" command="kubectl get namespaces -o name --context ''" mode=local
time=2026-12-14T09:12:24.443Z level=WARN msg="Command failed" action="Loading kubernetes namespace list" command="kubectl get namespaces -o name --context ''" exitCode=1 error="exit status 1" stderr="E1214 09:12:24.437276    8888 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:24.437799    8888 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:24.439319    8888 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:24.439797    8888 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:24.440826    8888 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nThe connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-14T09:12:24.452Z level=INFO msg="Launching lazyjournal" version=0.8.9 os="" arch="" path=lazyjournal.log format=text
time=2026-12-14T09:12:24.453Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-14T09:12:24.457Z level=INFO msg=exec action="Loading log file list" command="find /var/log/ -type f -name '*.log' -o -name '*log*' -o -name '*.[0-9]*' -o -name '*.[0-9].*' -o -name '*.pcap' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-14T09:12:24.459Z level=INFO msg=exec action="Checking docker installation" command="docker --context '' version" mode=local
time=2026-12-14T09:12:24.479Z level=INFO msg=exec action="Loading docker container list" command="docker --context '' ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-14T09:12:27.496Z level=DEBUG msg="test help interface (F1)"
time=2026-12-14T09:12:27.497Z level=INFO msg=exec action="Loading docker context list" command="docker context ls -q" mode=local
time=2026-12-14T09:12:27.512Z level=INFO msg=exec action="Loading kubernetes context list" command="kubectl config get-contexts -o name" mode=local
time=2026-12-14T09:12:27.561Z level=DEBUG msg="Command completed without output" action="Loading kubernetes context list" command="kubectl config get-contexts -o name" exitCode=0
time=2026-12-14T09:12:27.561Z level=INFO msg=exec action="Loading kubernetes namespace list" command="kubectl get namespace -o name" mode=local
time=2026-12-14T09:12:27.608Z level=WARN msg="Command failed" action="Loading kubernetes namespace list" command="kubectl get namespace -o name" exitCode=1 error="exit status 1" stderr="E1214 09:12:27.601592    8934 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:27.602067    8934 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:27.603572    8934 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:27.604001    8934 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:12:27.605512    8934 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nThe connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-14T09:12:27.608Z level=DEBUG msg="test ssh and context manager interface (F2)"
time=2026-12-14T09:12:30.609Z level=DEBUG msg="test highlighting (coloring)"
time=2026-12-14T09:12:30.609Z level=DEBUG msg="update log (Ctrl+R)"
time=2026-12-14T09:12:32.611Z level=DEBUG msg="test filter lists"
time=2026-12-14T09:12:32.612Z level=DEBUG msg="clear filters before exit (Ctrl+C)"
time=2026-12-14T09:12:33.613Z level=DEBUG msg="test filter timestamp"
time=2026-12-14T09:12:33.613Z level=DEBUG msg="tab to journals"
time=2026-12-14T09:12:39.614Z level=DEBUG msg="List next (right)"
time=2026-12-14T09:12:42.615Z level=DEBUG msg="User units (UNIT)"
time=2026-12-14T09:12:45.615Z level=DEBUG msg="System journals (USER_UNIT)"
time=2026-12-14T09:12:48.616Z level=DEBUG msg="Kernel boot"
time=2026-12-14T09:12:51.617Z level=DEBUG msg="Audit rules keys (auditd)"
time=2026-12-14T09:12:54.617Z level=DEBUG msg="System units (services)"
time=2026-12-14T09:12:54.617Z level=DEBUG msg="List back (left)"
time=2026-12-14T09:12:57.618Z level=DEBUG msg="Audit rules keys (auditd)"
time=2026-12-14T09:13:00.619Z level=DEBUG msg="Kernel boot"
time=2026-12-14T09:13:03.619Z level=DEBUG msg="System journals (USER_UNIT)"
time=2026-12-14T09:13:06.619Z level=DEBUG msg="User units (UNIT)"
time=2026-12-14T09:13:09.620Z level=DEBUG msg="System units (services)"
time=2026-12-14T09:13:09.620Z level=DEBUG msg="test journals"
time=2026-12-14T09:13:09.620Z level=DEBUG msg="tab to filesystem"
time=2026-12-14T09:13:11.621Z level=INFO msg=/var/log/alternatives.log action="Reading log file via io_uring"
time=2026-12-14T09:13:15.622Z level=DEBUG msg="List next (right)"
time=2026-12-14T09:13:16.123Z level=INFO msg=exec action="Loading log file list" command="find '' -type f -name '*.log' -o -name '*.log.*' -o -name '*.asl' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-14T09:13:16.125Z level=WARN msg="Command failed" action="Loading log file list" command="find '' -type f -name '*.log' -o -name '*.log.*' -o -name '*.asl' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" exitCode=1 error="exit status 1" stderr="find: ‘’: No such file or directory\n"
time=2026-12-14T09:13:26.124Z level=DEBUG msg="Custom path"
time=2026-12-14T09:13:26.624Z level=INFO msg=exec action="Loading log file list for process descriptor" command="lsof -F pcn" mode=local
time=2026-12-14T09:13:36.625Z level=DEBUG msg="Process descriptor logs"
time=2026-12-14T09:13:37.126Z level=INFO msg=exec action="Loading log file list" command="find /var/log/ -type f -name '*.log' -o -name '*log*' -o -name '*.[0-9]*' -o -name '*.[0-9].*' -o -name '*.pcap' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-14T09:13:47.126Z level=DEBUG msg="System var logs"
time=2026-12-14T09:13:47.126Z level=DEBUG msg="List back (left)"
time=2026-12-14T09:13:47.626Z level=INFO msg=exec action="Loading log file list for process descriptor" command="lsof -F pcn" mode=local
time=2026-12-14T09:13:57.626Z level=DEBUG msg="Process descriptor logs"
time=2026-12-14T09:13:58.127Z level=INFO msg=exec action="Loading log file list" command="find '' -type f -name '*.log' -o -name '*.log.*' -o -name '*.asl' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-14T09:13:58.129Z level=WARN msg="Command failed" action="Loading log file list" command="find '' -type f -name '*.log' -o -name '*.log.*' -o -name '*.asl' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" exitCode=1 error="exit status 1" stderr="find: ‘’: No such file or directory\n"
time=2026-12-14T09:14:08.128Z level=DEBUG msg="Custom path"
time=2026-12-14T09:14:08.628Z level=INFO msg=exec action="Loading log file list" command="find /var/log/ -type f -name '*.log' -o -name '*log*' -o -name '*.[0-9]*' -o -name '*.[0-9].*' -o -name '*.pcap' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-14T09:14:18.629Z level=DEBUG msg="System var logs"
time=2026-12-14T09:14:18.629Z level=DEBUG msg="test filesystem"
time=2026-12-14T09:14:18.629Z level=DEBUG msg="tab to containerization system"
time=2026-12-14T09:14:20.630Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:14:24.496Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:14:24.631Z level=DEBUG msg="List next (right)"
time=2026-12-14T09:14:24.631Z level=INFO msg=exec action="Checking docker compose installation" command="'' version" mode=local
time=2026-12-14T09:14:24.631Z level=WARN msg="Command failed" action="Checking docker compose installation" command="'' version" error="exec: no command"
time=2026-12-14T09:14:26.632Z level=DEBUG msg=Compose
time=2026-12-14T09:14:26.632Z level=INFO msg=exec action="Checking podman installation" command="podman version" mode=local
time=2026-12-14T09:14:26.656Z level=INFO msg=exec action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-14T09:14:26.679Z level=DEBUG msg="Command completed without output" action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" exitCode=0
time=2026-12-14T09:14:28.679Z level=DEBUG msg=Podman
time=2026-12-14T09:14:28.679Z level=INFO msg=exec action="Checking kubectl installation" command="kubectl version" mode=local
time=2026-12-14T09:14:28.724Z level=WARN msg="Command failed" action="Checking kubectl installation" command="kubectl version" exitCode=1 error="exit status 1" stderr="The connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-14T09:14:28.724Z level=INFO msg=exec action="Checking connection to kubernetes cluster" command="kubectl get nodes" mode=local
time=2026-12-14T09:14:28.769Z level=WARN msg="Command failed" action="Checking connection to kubernetes cluster" command="kubectl get nodes" exitCode=1 error="exit status 1" output="E1214 09:14:28.763088    9009 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:14:28.763535    9009 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:14:28.764983    9009 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:14:28.765361    9009 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:14:28.766914    9009 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nThe connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-14T09:14:29.496Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:14:30.770Z level=DEBUG msg=Kubernetes
time=2026-12-14T09:14:30.771Z level=INFO msg=exec action="Checking docker installation" command="docker --context '' version" mode=local
time=2026-12-14T09:14:30.792Z level=INFO msg=exec action="Loading docker container list" command="docker --context '' ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-14T09:14:32.808Z level=DEBUG msg=Docker
time=2026-12-14T09:14:32.808Z level=DEBUG msg="List back (left)"
time=2026-12-14T09:14:32.808Z level=INFO msg=exec action="Checking kubectl installation" command="kubectl version" mode=local
time=2026-12-14T09:14:32.851Z level=WARN msg="Command failed" action="Checking kubectl installation" command="kubectl version" exitCode=1 error="exit status 1" stderr="The connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-14T09:14:32.851Z level=INFO msg=exec action="Checking connection to kubernetes cluster" command="kubectl get nodes" mode=local
time=2026-12-14T09:14:32.898Z level=WARN msg="Command failed" action="Checking connection to kubernetes cluster" command="kubectl get nodes" exitCode=1 error="exit status 1" output="E1214 09:14:32.892210    9053 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:14:32.892690    9053 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:14:32.893857    9053 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:14:32.894230    9053 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1214 09:14:32.895733    9053 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nThe connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-14T09:14:34.496Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:14:34.899Z level=DEBUG msg=Kubernetes
time=2026-12-14T09:14:34.899Z level=INFO msg=exec action="Checking podman installation" command="podman version" mode=local
time=2026-12-14T09:14:34.925Z level=INFO msg=exec action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-14T09:14:34.950Z level=DEBUG msg="Command completed without output" action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" exitCode=0
time=2026-12-14T09:14:36.951Z level=DEBUG msg=Podman
time=2026-12-14T09:14:36.951Z level=INFO msg=exec action="Checking docker compose installation" command="'' version" mode=local
time=2026-12-14T09:14:36.951Z level=WARN msg="Command failed" action="Checking docker compose installation" command="'' version" error="exec: no command"
time=2026-12-14T09:14:38.951Z level=DEBUG msg=Compose
time=2026-12-14T09:14:38.951Z level=INFO msg=exec action="Checking docker installation" command="docker --context '' version" mode=local
time=2026-12-14T09:14:38.973Z level=INFO msg=exec action="Loading docker container list" command="docker --context '' ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-14T09:14:39.496Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:14:40.990Z level=DEBUG msg=Docker
time=2026-12-14T09:14:40.990Z level=DEBUG msg="test containers"
time=2026-12-14T09:14:40.990Z level=DEBUG msg="tab to filter logs"
time=2026-12-14T09:14:44.496Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:14:46.993Z level=DEBUG msg="test filter logs output"
time=2026-12-14T09:14:46.993Z level=DEBUG msg="Filter mode next (up)"
time=2026-12-14T09:14:47.995Z level=DEBUG msg="Filter fuzzy"
time=2026-12-14T09:14:48.996Z level=DEBUG msg="Filter regex"
time=2026-12-14T09:14:49.496Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:14:49.997Z level=DEBUG msg="Filter timestamp"
time=2026-12-14T09:14:50.999Z level=DEBUG msg="Filter exact (default)"
time=2026-12-14T09:14:50.999Z level=DEBUG msg="Filter mode back (down)"
time=2026-12-14T09:14:52.000Z level=DEBUG msg="Filter timestamp"
time=2026-12-14T09:14:53.002Z level=DEBUG msg="Filter regex"
time=2026-12-14T09:14:54.003Z level=DEBUG msg="Filter fuzzy"
time=2026-12-14T09:14:54.495Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:14:55.004Z level=DEBUG msg="Filter exact"
time=2026-12-14T09:14:55.004Z level=DEBUG msg="test filter modes"
time=2026-12-14T09:14:55.004Z level=DEBUG msg="Tab to logs output"
time=2026-12-14T09:14:56.004Z level=DEBUG msg="Up tail"
time=2026-12-14T09:14:56.005Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 20000 0e94f42da037" mode=local
time=2026-12-14T09:14:57.005Z level=DEBUG msg="Tail 20K"
time=2026-12-14T09:14:57.006Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 30000 0e94f42da037" mode=local
time=2026-12-14T09:14:58.006Z level=DEBUG msg="Tail 30K"
time=2026-12-14T09:14:58.006Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 40000 0e94f42da037" mode=local
time=2026-12-14T09:14:59.007Z level=DEBUG msg="Tail 40K"
time=2026-12-14T09:14:59.007Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 50000 0e94f42da037" mode=local
time=2026-12-14T09:14:59.496Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 50000 0e94f42da037" mode=local
time=2026-12-14T09:15:00.008Z level=DEBUG msg="Tail 50K"
time=2026-12-14T09:15:00.008Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 100000 0e94f42da037" mode=local
time=2026-12-14T09:15:01.009Z level=DEBUG msg="Tail 100K"
time=2026-12-14T09:15:01.009Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 150000 0e94f42da037" mode=local
time=2026-12-14T09:15:02.010Z level=DEBUG msg="Tail 150K"
time=2026-12-14T09:15:02.010Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 200000 0e94f42da037" mode=local
time=2026-12-14T09:15:03.011Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 200000 0e94f42da037" mode=local
time=2026-12-14T09:15:04.012Z level=DEBUG msg="Tail 200K"
time=2026-12-14T09:15:04.012Z level=DEBUG msg="Down tail"
time=2026-12-14T09:15:04.012Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 150000 0e94f42da037" mode=local
time=2026-12-14T09:15:04.496Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 150000 0e94f42da037" mode=local
time=2026-12-14T09:15:05.013Z level=DEBUG msg="Tail 150K"
time=2026-12-14T09:15:05.013Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 100000 0e94f42da037" mode=local
time=2026-12-14T09:15:06.013Z level=DEBUG msg="Tail 100K"
time=2026-12-14T09:15:06.014Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 50000 0e94f42da037" mode=local
time=2026-12-14T09:15:07.014Z level=DEBUG msg="Tail 50K"
time=2026-12-14T09:15:07.015Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 40000 0e94f42da037" mode=local
time=2026-12-14T09:15:08.015Z level=DEBUG msg="Tail 40K"
time=2026-12-14T09:15:08.016Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 30000 0e94f42da037" mode=local
time=2026-12-14T09:15:09.016Z level=DEBUG msg="Tail 30K"
time=2026-12-14T09:15:09.016Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 20000 0e94f42da037" mode=local
time=2026-12-14T09:15:09.496Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 20000 0e94f42da037" mode=local
time=2026-12-14T09:15:10.017Z level=DEBUG msg="Tail 20K"
time=2026-12-14T09:15:10.018Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:15:11.018Z level=DEBUG msg="Tail 10K (default)"
time=2026-12-14T09:15:11.018Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 5000 0e94f42da037" mode=local
time=2026-12-14T09:15:12.019Z level=DEBUG msg="Tail 5K"
time=2026-12-14T09:15:12.019Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 1000 0e94f42da037" mode=local
time=2026-12-14T09:15:13.020Z level=DEBUG msg="Tail 1K"
time=2026-12-14T09:15:13.020Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 500 0e94f42da037" mode=local
time=2026-12-14T09:15:14.021Z level=DEBUG msg="Tail 500"
time=2026-12-14T09:15:14.021Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 200 0e94f42da037" mode=local
time=2026-12-14T09:15:14.496Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 200 0e94f42da037" mode=local
time=2026-12-14T09:15:15.022Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 200 0e94f42da037" mode=local
time=2026-12-14T09:15:16.023Z level=DEBUG msg="Tail 200"
time=2026-12-14T09:15:16.023Z level=DEBUG msg="Up tail (return)"
time=2026-12-14T09:15:16.023Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 500 0e94f42da037" mode=local
time=2026-12-14T09:15:17.024Z level=DEBUG msg="Tail 500"
time=2026-12-14T09:15:17.025Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 1000 0e94f42da037" mode=local
time=2026-12-14T09:15:18.025Z level=DEBUG msg="Tail 1K"
time=2026-12-14T09:15:18.026Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 5000 0e94f42da037" mode=local
time=2026-12-14T09:15:19.027Z level=DEBUG msg="Tail 5K"
time=2026-12-14T09:15:19.027Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:15:19.496Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:15:20.028Z level=DEBUG msg="Tail 10K"
time=2026-12-14T09:15:20.028Z level=DEBUG msg="Up logs output on 1"
time=2026-12-14T09:15:21.028Z level=DEBUG msg="Up logs output on 10 (Shift+Up)"
time=2026-12-14T09:15:22.030Z level=DEBUG msg="Up logs output on 500 (Alt+Up)"
time=2026-12-14T09:15:24.032Z level=DEBUG msg="Down logs output on 1"
time=2026-12-14T09:15:25.033Z level=DEBUG msg="Down logs output on 10 (Shift+Down)"
time=2026-12-14T09:15:26.034Z level=DEBUG msg="Down logs output on 500 (Alt+Down)"
time=2026-12-14T09:15:27.036Z level=DEBUG msg="Move log output to top (Ctrl+A/Home)"
time=2026-12-14T09:15:28.036Z level=DEBUG msg="Move log output to down (Ctrl+E/End)"
time=2026-12-14T09:15:29.038Z level=DEBUG msg="test log output"
time=2026-12-14T09:15:37.043Z level=DEBUG msg="test back tab (Shift+Tab)"
time=2026-12-14T09:15:43.047Z level=DEBUG msg="test mouse"
time=2026-12-14T09:15:44.495Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:15:49.495Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 0e94f42da037" mode=local
time=2026-12-14T09:15:53.055Z level=DEBUG msg="test clipboard"
```
