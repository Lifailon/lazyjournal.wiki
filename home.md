# Report for 0.8.9 release

The test coverage report in `html` format using [go-coverage-report](https://github.com/marketplace/actions/go-coverage-report) is available [here](https://raw.githubusercontent.com/wiki/Lifailon/lazyjournal/coverage.html).

During testing, the interface operation is checked in the disabled `tcell` mode, as well as the reading and coloring time of all available logs in Linux, macOS and Windows systems.

To combine test results from different systems [gosovmerge](https://github.com/wadey/gocovmerge) is used.

# 📈 Coverage history

![](https://raw.githubusercontent.com/wiki/Lifailon/lazyjournal/coverage-chart.svg)

# 🧪 Unit test coverage
![](https://raw.githubusercontent.com/wiki/Lifailon/lazyjournal/coverage.svg)
- 🐧 **Linux**: 71.8%
- 🐳 **Docker**: 6.4%
- 🍏 **macOS**: 41.3%
- 💻 **Windows**: 52.6%

**Total**: 75.5%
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
|main.go|1460|runGoCui|87.1%|
|main.go|2249|main|0.0%|
|main.go|2254|layout|88.5%|
|main.go|2425|removeANSI|100.0%|
|main.go|2430|parseDateFromName|88.9%|
|main.go|2442|loadServices|70.5%|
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
|main.go|4629|loadDockerContainer|79.9%|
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

Tests: ✓ 445 passed | 6 skipped | 0 failed

<details>

<summary>Click for test summary</summary>

| Status  | Elapsed |                                              Test                                               |
|---------|---------|-------------------------------------------------------------------------------------------------|
| 🟢 PASS | 208.50  | TestMockInterface                                                                               |
| 🟢 PASS |  4.50   | TestFlags                                                                                       |
| 🟢 PASS |  3.00   | TestMainInterface                                                                               |
| 🟢 PASS |  1.69   | TestLinuxJournal                                                                                |
| 🟢 PASS |  1.40   | TestUnixFiles                                                                                   |
| 🟢 PASS |  0.91   | TestLinuxJournal/System_units                                                                   |
| 🟢 PASS |  0.74   | TestUnixFiles/Optional_package_logs                                                             |
| 🟢 PASS |  0.58   | TestUnixFiles/Process_descriptor_logs                                                           |
| 🟢 PASS |  0.55   | TestLinuxJournal/User_units                                                                     |
| 🟢 PASS |  0.22   | TestLinuxJournal/System_journals                                                                |
| 🟢 PASS |  0.11   | TestScheduleFilterDebounce                                                                      |
| 🟢 PASS |  0.08   | TestUnixFiles/System_var_logs                                                                   |
| 🟢 PASS |  0.05   | TestDockerContainer                                                                             |
| 🟢 PASS |  0.05   | TestDockerContainer/Docker                                                                      |
| 🟢 PASS |  0.02   | TestLinuxJournal/Kernel_boot                                                                    |
| 🟢 PASS |  0.02   | TestRenderStatus                                                                                |
| 🟢 PASS |  0.01   | TestProcessCommandLineOutputError                                                               |
| 🟢 PASS |  0.01   | TestTimestampFilterEditor                                                                       |
| 🟢 PASS |  0.01   | TestReadLastLines                                                                               |
| 🟢 PASS |  0.01   | TestSSHManagerNavigation                                                                        |
| 🟢 PASS |  0.00   | TestWordColor/CRIT_status                                                                       |
| 🟢 PASS |  0.00   | TestShellQuote/semicolon                                                                        |
| 🟢 PASS |  0.00   | TestCommandRegexFilter                                                                          |
| 🟢 PASS |  0.00   | TestCommandExactFilter                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/reconnect                                                                         |
| 🟢 PASS |  0.00   | TestFilter/Regex_filter_mode                                                                    |
| 🟢 PASS |  0.00   | TestShowInterfaceInfo                                                                           |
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
| 🟢 PASS |  0.00   | TestWordColor/retry                                                                             |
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
| 🟢 PASS |  0.00   | TestFilter/Fuzzy_filter_mode                                                                    |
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
| 🟢 PASS |  0.00   | TestTailBytes/negative                                                                          |
| 🟢 PASS |  0.00   | TestTailBytes/empty                                                                             |
| 🟢 PASS |  0.00   | TestTailBytes/less_than_limit                                                                   |
| 🟢 PASS |  0.00   | TestTailBytes/limit                                                                             |
| 🟢 PASS |  0.00   | TestTailBytes/no_trailing_newline                                                               |
| 🟢 PASS |  0.00   | TestTailBytes/exact_limit                                                                       |
| 🟢 PASS |  0.00   | TestFilter/Exact_filter_mode                                                                    |
| 🟢 PASS |  0.00   | TestReadFromOffset                                                                              |
| 🟢 PASS |  0.00   | TestCommandLineWorkers                                                                          |
| 🟢 PASS |  0.00   | TestCreateFilterEditor                                                                          |
| 🟢 PASS |  0.00   | TestFilter                                                                                      |
| 🟢 PASS |  0.00   | TestColor                                                                                       |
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
| 🟢 PASS |  0.00   | TestLinuxJournal/Audit                                                                          |
| 🟢 PASS |  0.00   | TestCommandLineFilters                                                                          |
| 🟢 PASS |  0.00   | TestWordColor                                                                                   |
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
| 🟢 PASS |  0.00   | TestCreatReport                                                                                 |
| 🟢 PASS |  0.00   | TestWordColor/ALERT_status                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/EMERGENCY_status                                                                  |
| 🟢 PASS |  0.00   | TestWordColor/EMERG_status                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/FAILURE_status                                                                    |
| 🟢 PASS |  0.00   | TestWordColor/FAIL_status                                                                       |
| 🟢 PASS |  0.00   | TestWordColor/FATAL_status                                                                      |
| 🟢 PASS |  0.00   | TestWordColor/user                                                                              |
| 🟢 PASS |  0.00   | TestWordColor/warning                                                                           |
| 🟢 PASS |  0.00   | TestWordColor/restart                                                                           |
| 🟢 PASS |  0.00   | TestCommandColor                                                                                |
| 🟢 PASS |  0.00   | TestCommandFuzzyFilter                                                                          |
| 🟢 PASS |  0.00   | TestWordColor/false                                                                             |
| 🟢 PASS |  0.00   | TestWordColor/unblock                                                                           |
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
| 🟢 PASS |  0.00   | TestWordColor/delimiter                                                                         |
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
| 🟢 PASS |  0.00   | TestFormatCommandLine/posix_simple                                                              |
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
| 🟢 PASS |  0.00   | TestAppCommandLogging                                                                           |
| 🟢 PASS |  0.00   | TestAppCommandLogging/success_with_output                                                       |
| 🟢 PASS |  0.00   | TestAppCommandLogging/failure_with_stderr                                                       |
| 🟢 PASS |  0.00   | TestAppCommandLogging/empty_output                                                              |
| 🟢 PASS |  0.00   | TestAppCommandLogging/ssh_mode                                                                  |
| 🟢 PASS |  0.00   | TestAppCommandLogging/logging_disabled                                                          |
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
| 🟢 PASS | 219.40s | github.com/Lifailon/lazyjournal                  | 71.9% | 445  |  0   |  6   |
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
- [0d570a1](https://github.com/Lifailon/lazyjournal/commit/0d570a1): add script for taking screenshots using termshot within tmux
- [6ad45ef](https://github.com/Lifailon/lazyjournal/commit/6ad45ef): update demo image
- [4aa6d92](https://github.com/Lifailon/lazyjournal/commit/4aa6d92): update 0.8.9
- [079c0b0](https://github.com/Lifailon/lazyjournal/commit/079c0b0): fix test main interface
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
| 63 | 148.373µs | 506.609µs | /var/log/auth.log |
| 565 | 273.445µs | 2.139421ms | /var/log/kern.log |
| 1 | 9.775576ms | 87.941µs | /var/log/wtmp |
| 619 | 269.189µs | 3.196021ms | /var/log/dmesg |
| 25 | 92.618µs | 165.623µs | /var/log/dpkg.log |
| 9977 | 8.42852ms | 21.107649ms | /var/log/apt/eipp.log.xz |
| 7 | 128.893µs | 45.165µs | /var/log/apt/history.log |
| 19 | 51.84µs | 186.551µs | /var/log/apt/term.log |
| 1 | 1.505757ms | 83.532µs | /var/run/utmp |
| 46 | 138.436µs | 535.073µs | /var/log/audit/audit.log |
| 1 | 1.049013ms | 87.244µs | /run/utmp |
| 1742 | 889.379µs | 9.639258ms | /var/log/syslog |
| 6 | 98.013µs | 88.87µs | /var/log/php8.3-fpm.log |
| 1058 | 472.977µs | 7.918161ms | /var/log/cloud-init.log |
| 85 | 123.925µs | 285.342µs | /var/log/cloud-init-output.log |
| 204 | 130.928µs | 1.805828ms | /var/log/waagent.log |
| 3 | 114.96µs | 49.419µs | /var/log/alternatives.log |
| 20 | 21.140929ms | 122.428µs | /root/.npm/_logs/2026-11-29T21_59_21_141Z-debug-0.log |
| 1 | 84.896834ms | 82.953µs | /root/.pulumi/logs/pulumi-20261129T214051-154244-version.log |
| 18 | 10.111262ms | 80.613µs | /root/.npm/_logs/2026-11-29T21_38_27_510Z-debug-0.log |
| 9325 | 59.29268ms | 25.997584ms | /root/.npm/_logs/2026-11-29T21_38_03_823Z-debug-0.log |
| 30 | 9.465347ms | 127.649µs | /root/.npm/_logs/2026-11-29T21_38_38_397Z-debug-0.log |
| 45 | 26.128846ms | 165.979µs | /root/.config/gcloud/logs/2026.11.29/21.31.54.152051.log |
| 25 | 16.493556ms | 162.611µs | /root/.azure/logs/telemetry.log |
| 3 | 5.843607ms | 46.886µs | /root/.azure/commands/2026-11-29.21-21-48.extension_add.21502.log |
| 3 | 39.525244ms | 37.924µs | /root/.azure/commands/2026-11-29.21-21-55.devops.21610.log |
| 5485 | 669.603µs | 12.160604ms | /home/runner/actions-runner/cached/2.338.2/_diag/Worker_20261215-085013-utc.log |
| 565 | 230.353µs | 2.012643ms | /var/log/kern.log |
| 63 | 150.147µs | 278.329µs | /var/log/auth.log |
| 15 | 116.945µs | 88.054µs | /var/lib/docker/containers/c1f38e4726257263938e58951af7532bafdd487db373d3f49e642f002edb3a94/c1f38e4726257263938e58951af7532bafdd487db373d3f49e642f002edb3a94-json.log |
| 218 | 117.651µs | 1.263609ms | /var/lib/docker/containers/5e29fbc0d3a9802b22e39b3d1fe11d881a809bbd9323ca91f47ec9326c840759/5e29fbc0d3a9802b22e39b3d1fe11d881a809bbd9323ca91f47ec9326c840759-json.log |
| 52 | 123.508µs | 350.375µs | /opt/hca/logs/hosted-compute-agent.log |
| 157 | 128.276µs | 399.226µs | /home/runner/actions-runner/cached/2.338.2/_diag/Runner_20261215-085011-utc.log |
| 470 | 144.84µs | 1.395488ms | /home/runner/actions-runner/cached/2.338.2/_diag/pages/4275a77a-cd4c-4278-af53-7fe9b2fcb107_a330b962-b8ec-5ba7-af11-d96683f8fb02_1.log |
| 46 | 93.031µs | 307.674µs | /var/log/audit/audit.log |
| 6 | 80.04µs | 69.386µs | /var/log/php8.3-fpm.log |
## System logs
| Lines | Read | Color | Journal Name |
|-------|------|-------|--------------|
| 3306 | 47.81887ms | 13.08064ms | _all |
| 6 | 2.888809ms | 81.449µs | [exited/enabled] apparmor.service |
| 2 | 2.63447ms | 19.102µs | [dead] apport-autoreport.service |
| 2 | 2.360998ms | 32.908µs | [dead/not-found] apport.service |
| 2 | 2.288008ms | 18.044µs | [dead] apt-daily.service |
| 34 | 2.601474ms | 149.756µs | [running/enabled] auditd.service |
| 7 | 2.288773ms | 83.925µs | [exited/enabled] blk-availability.service |
| 15 | 2.425317ms | 174.399µs | [running/enabled] chrony.service |
| 7 | 2.21703ms | 77.191µs | [exited/enabled] cloud-config.service |
| 14 | 2.319744ms | 103.926µs | [exited/enabled] cloud-final.service |
| 2 | 1.99468ms | 11.804µs | [dead] cloud-init-hotplugd.service |
| 47 | 3.184194ms | 189.692µs | [exited/enabled] cloud-init-local.service |
| 88 | 3.064218ms | 322.25µs | [exited/enabled] cloud-init.service |
| 2 | 2.327437ms | 25.283µs | [dead/not-found] connman.service |
| 2 | 2.023203ms | 13.459µs | [dead/not-found] console-screen.service |
| 3 | 2.060228ms | 36.864µs | [exited/enabled] console-setup.service |
| 101 | 3.567019ms | 586.579µs | [running/enabled] containerd.service |
| 9 | 2.214683ms | 77.264µs | [running/enabled] cron.service |
| 10 | 2.18391ms | 114.975µs | [running] dbus.service |
| 2 | 2.170104ms | 48.075µs | [dead/not-found] display-manager.service |
| 2 | 2.125719ms | 17.167µs | [dead] dm-event.service |
| 3 | 2.319986ms | 63.377µs | [dead/enabled] dmesg.service |
| 23 | 2.320819ms | 138.11µs | [running/enabled] docker.service |
| 4 | 2.140312ms | 35.044µs | [dead] dpkg-db-backup.service |
| 4 | 2.104932ms | 73.687µs | [dead] e2scrub_all.service |
| 4 | 2.179817ms | 34.798µs | [dead/enabled] e2scrub_reap.service |
| 2 | 2.015162ms | 15.223µs | [dead] emergency.service |
| 5 | 2.262809ms | 84.943µs | [dead/enabled] ephemeral-disk-warning.service |
| 2 | 2.086271ms | 16.031µs | [dead/not-found] fcoe.service |
| 10 | 2.164137ms | 78.915µs | [exited/enabled] finalrd.service |
| 2 | 2.025984ms | 15.484µs | [dead/not-found] firewalld.service |
| 2 | 2.004736ms | 17.13µs | [dead] fstrim.service |
| 2 | 2.015659ms | 28.688µs | [dead] getty-static.service |
| 6 | 2.066274ms | 63.889µs | [running] getty@tty1.service |
| 4 | 2.110679ms | 44.561µs | [dead/enabled] grub-common.service |
| 4 | 2.166068ms | 34.568µs | [dead/enabled] grub-initrd-fallback.service |
| 14 | 2.390569ms | 108.374µs | [running/enabled] haveged.service |
| 81 | 3.292055ms | 913.307µs | [running/enabled] hosted-compute-agent.service |
| 2 | 2.30042ms | 40.914µs | [dead/enabled] hv-fcopy-daemon.service |
| 8 | 2.326794ms | 83.088µs | [running/enabled] hv-kvp-daemon.service |
| 2 | 2.124606ms | 56.645µs | [dead/enabled] hv-vss-daemon.service |
| 2 | 2.089132ms | 10.468µs | [dead/not-found] hv_kvp_daemon.service |
| 2 | 1.980363ms | 15.438µs | [dead] initrd-cleanup.service |
| 2 | 2.064775ms | 17.722µs | [dead] initrd-parse-etc.service |
| 2 | 2.098892ms | 16.672µs | [dead] initrd-switch-root.service |
| 2 | 2.058646ms | 16.021µs | [dead] initrd-udevadm-cleanup-db.service |
| 2 | 2.068009ms | 16.192µs | [dead/not-found] iscsi-shutdown.service |
| 2 | 2.022892ms | 16.86µs | [dead/disabled] iscsid.service |
| 2 | 2.449693ms | 25.056µs | [dead/not-found] kbd.service |
| 2 | 2.086946ms | 22.076µs | [exited/enabled] keyboard-setup.service |
| 2 | 2.07653ms | 35.812µs | [exited] kmod-static-nodes.service |
| 2 | 2.107889ms | 49.027µs | [dead] ldconfig.service |
| 4 | 2.165031ms | 51.181µs | [dead] logrotate.service |
| 2 | 2.063739ms | 16.662µs | [dead/not-found] lvm2-activation-early.service |
| 2 | 2.056124ms | 13.698µs | [dead] lvm2-lvmpolld.service |
| 6 | 2.230229ms | 69.253µs | [exited/enabled] lvm2-monitor.service |
| 2 | 1.987381ms | 16.937µs | [dead] man-db.service |
| 11 | 2.247105ms | 85.574µs | [running/enabled] ModemManager.service |
| 3 | 2.068208ms | 52.507µs | [dead] modprobe@configfs.service |
| 3 | 2.099712ms | 52.695µs | [dead] modprobe@dm_mod.service |
| 3 | 2.016287ms | 51.851µs | [dead] modprobe@drm.service |
| 3 | 2.136491ms | 27.255µs | [dead] modprobe@efi_pstore.service |
| 3 | 2.0474ms | 29.109µs | [dead] modprobe@fuse.service |
| 3 | 2.072525ms | 27.635µs | [dead] modprobe@loop.service |
| 3 | 2.054236ms | 65.762µs | [dead] modprobe@nvme_fabrics.service |
| 2 | 2.124511ms | 22.937µs | [dead] motd-news.service |
| 10 | 2.164813ms | 96.356µs | [running/enabled] multipathd.service |
| 4 | 2.202218ms | 75.298µs | [dead] netplan-ovs-cleanup.service |
| 21 | 2.365565ms | 131.391µs | [running/enabled] networkd-dispatcher.service |
| 2 | 1.978826ms | 13.526µs | [dead/not-found] networking.service |
| 2 | 1.974414ms | 30.779µs | [dead/not-found] NetworkManager.service |
| 2 | 2.036101ms | 17.003µs | [dead/not-found] ntp.service |
| 2 | 2.095313ms | 28.926µs | [dead/not-found] ntpsec.service |
| 2 | 2.042807ms | 30.44µs | [dead/enabled] nvmefc-boot-connections.service |
| 4 | 2.080768ms | 73.511µs | [dead/enabled] nvmf-autoconnect.service |
| 2 | 2.203511ms | 39.173µs | [dead/enabled] open-iscsi.service |
| 2 | 2.061164ms | 32.445µs | [dead/enabled] open-vm-tools.service |
| 2 | 1.993599ms | 19.449µs | [dead/not-found] openntpd.service |
| 2 | 2.04746ms | 17.846µs | [dead/not-found] ovsdb-server.service |
| 4 | 2.150965ms | 70.614µs | [running] packagekit.service |
| 7 | 2.241259ms | 92.085µs | [running/enabled] php8.3-fpm.service |
| 4 | 2.13943ms | 42.999µs | [dead] phpsessionclean.service |
| 6 | 2.181868ms | 44.247µs | [exited] plymouth-quit-wait.service |
| 6 | 2.154599ms | 53.766µs | [exited] plymouth-quit.service |
| 3 | 2.209091ms | 64.441µs | [exited] plymouth-read-write.service |
| 2 | 2.098814ms | 45.508µs | [dead] plymouth-start.service |
| 2 | 2.050191ms | 17.313µs | [dead] plymouth-switch-root.service |
| 4 | 2.073472ms | 35.657µs | [dead/enabled] podman-auto-update.service |
| 4 | 2.086131ms | 48.474µs | [dead/enabled] podman-clean-transient.service |
| 16 | 2.297ms | 147.55µs | [exited/enabled] podman-restart.service |
| 11 | 2.28007ms | 83.825µs | [dead/enabled] podman.service |
| 12 | 2.236091ms | 97.369µs | [running] polkit.service |
| 2 | 2.121986ms | 43.913µs | [dead/enabled] pollinate.service |
| 73 | 2.865526ms | 326.469µs | [exited/enabled] primer.service |
| 2 | 2.033331ms | 18.001µs | [dead/not-found] rbdmap.service |
| 2 | 1.970603ms | 23.026µs | [dead] rc-local.service |
| 2 | 2.05464ms | 18.529µs | [dead] rescue.service |
| 12 | 2.276961ms | 108.396µs | [running/enabled] rsyslog.service |
| 1195 | 13.727098ms | 2.605113ms | [dead/enabled] secureboot-db.service |
| 6 | 2.272012ms | 47.368µs | [running] serial-getty@ttyS0.service |
| 3 | 2.039938ms | 43.944µs | [exited/enabled] setvtrgb.service |
| 4 | 2.01563ms | 66.391µs | [exited/enabled] snapd.apparmor.service |
| 2 | 2.11091ms | 32.121µs | [dead/enabled] snapd.autoimport.service |
| 2 | 2.053829ms | 23.708µs | [dead/enabled] snapd.core-fixup.service |
| 2 | 2.021034ms | 20.065µs | [dead] snapd.failure.service |
| 2 | 2.084332ms | 32.725µs | [dead/enabled] snapd.recovery-chooser-trigger.service |
| 6 | 2.101279ms | 85.153µs | [exited/enabled] snapd.seeded.service |
| 22 | 2.346875ms | 169.182µs | [dead/enabled] snapd.service |
| 2 | 2.030226ms | 9.283µs | [dead] snapd.snap-repair.service |
| 2 | 2.134768ms | 64.219µs | [dead/enabled] snapd.system-shutdown.service |
| 8 | 2.229045ms | 94.555µs | [exited] sphinxsearch.service |
| 5 | 2.066096ms | 50.027µs | [dead/disabled] ssh.service |
| 2 | 1.984869ms | 7.689µs | [dead/not-found] sshd-keygen.service |
| 2 | 2.012475ms | 15.142µs | [dead/not-found] sshd.service |
| 2 | 2.149914ms | 34.019µs | [dead/enabled] ssl-cert.service |
| 4 | 2.089158ms | 34.607µs | [dead] sysstat-collect.service |
| 2 | 2.076315ms | 17.179µs | [dead] sysstat-summary.service |
| 6 | 2.124275ms | 54.977µs | [exited/enabled] sysstat.service |
| 2 | 1.986995ms | 25.261µs | [dead] systemd-ask-password-console.service |
| 2 | 1.998287ms | 18.754µs | [dead] systemd-ask-password-plymouth.service |
| 2 | 2.012008ms | 23.253µs | [dead] systemd-ask-password-wall.service |
| 2 | 2.018218ms | 21.634µs | [dead] systemd-battery-check.service |
| 7 | 2.127043ms | 61.847µs | [exited] systemd-binfmt.service |
| 2 | 2.03277ms | 18.82µs | [dead] systemd-bsod.service |
| 2 | 2.062897ms | 42.925µs | [dead] systemd-firstboot.service |
| 6 | 2.119751ms | 76.789µs | [exited] systemd-fsck-root.service |
| 7 | 2.135368ms | 71.448µs | [exited] systemd-fsck@dev-disk-by\x2dlabel-BOOT.service |
| 8 | 2.095593ms | 65.979µs | [exited] systemd-fsck@dev-disk-by\x2duuid-6D14\x2d7413.service |
| 3 | 2.070117ms | 45.354µs | [dead] systemd-fsck@dev-disk-cloud-azure_resource\x2dpart1.service |
| 3 | 2.084586ms | 47.742µs | [dead] systemd-fsckd.service |
| 2 | 2.037864ms | 28.166µs | [dead] systemd-hibernate-resume.service |
| 2 | 2.030718ms | 26.887µs | [dead] systemd-hibernate.service |
| 2 | 2.084702ms | 28.252µs | [dead] systemd-hwdb-update.service |
| 2 | 2.091975ms | 13.028µs | [dead] systemd-hybrid-sleep.service |
| 2 | 2.111663ms | 11.616µs | [dead] systemd-initctl.service |
| 2 | 2.129347ms | 24.116µs | [dead] systemd-journal-catalog-update.service |
| 3 | 2.044999ms | 31.459µs | [exited] systemd-journal-flush.service |
| 14 | 2.231464ms | 71.574µs | [running] systemd-journald.service |
| 12 | 2.140036ms | 81.054µs | [running] systemd-logind.service |
| 2 | 2.011261ms | 28.734µs | [dead] systemd-machine-id-commit.service |
| 8 | 2.084667ms | 54.885µs | [exited] systemd-modules-load.service |
| 6 | 2.215878ms | 61.112µs | [exited/enabled] systemd-networkd-wait-online.service |
| 42 | 2.665752ms | 415.127µs | [running/enabled] systemd-networkd.service |
| 2 | 2.052576ms | 25.381µs | [dead/not-found] systemd-oomd.service |
| 2 | 1.974361ms | 25.718µs | [dead] systemd-pcrmachine.service |
| 2 | 1.969858ms | 40.12µs | [dead] systemd-pcrphase-initrd.service |
| 2 | 2.10015ms | 43.254µs | [dead] systemd-pcrphase-sysinit.service |
| 2 | 2.190538ms | 44.105µs | [dead] systemd-pcrphase.service |
| 2 | 2.030216ms | 42.674µs | [dead/enabled] systemd-pstore.service |
| 2 | 2.02523ms | 24.224µs | [dead] systemd-quotacheck.service |
| 7 | 2.099815ms | 72.795µs | [exited] systemd-random-seed.service |
| 6 | 2.077272ms | 49.16µs | [exited] systemd-remount-fs.service |
| 2 | 2.027516ms | 44.968µs | [dead] systemd-repart.service |
| 18 | 2.350038ms | 134.934µs | [running/enabled] systemd-resolved.service |
| 2 | 2.135547ms | 13.994µs | [dead] systemd-rfkill.service |
| 2 | 2.04353ms | 14.137µs | [dead] systemd-soft-reboot.service |
| 2 | 2.070972ms | 24.633µs | [dead] systemd-suspend-then-hibernate.service |
| 2 | 2.045491ms | 18.31µs | [dead] systemd-suspend.service |
| 6 | 2.156576ms | 54.566µs | [exited] systemd-sysctl.service |
| 2 | 1.977164ms | 12.686µs | [dead/disabled] systemd-sysext.service |
| 2 | 2.034431ms | 44.24µs | [dead] systemd-sysusers.service |
| 2 | 2.046979ms | 17.863µs | [dead] systemd-tmpfiles-clean.service |
| 6 | 2.087122ms | 86.662µs | [exited] systemd-tmpfiles-setup-dev-early.service |
| 6 | 2.124515ms | 59.067µs | [exited] systemd-tmpfiles-setup-dev.service |
| 15 | 2.260245ms | 90.548µs | [exited] systemd-tmpfiles-setup.service |
| 2 | 2.030678ms | 16.278µs | [dead] systemd-tpm2-setup-early.service |
| 2 | 2.030415ms | 25.258µs | [dead] systemd-tpm2-setup.service |
| 2 | 1.945722ms | 13.523µs | [dead] systemd-udev-settle.service |
| 2 | 1.959987ms | 19.913µs | [exited] systemd-udev-trigger.service |
| 21 | 2.202305ms | 162.453µs | [running] systemd-udevd.service |
| 2 | 2.045683ms | 21.563µs | [dead] systemd-update-done.service |
| 4 | 2.024052ms | 37.273µs | [dead] systemd-update-utmp-runlevel.service |
| 7 | 2.05371ms | 157.064µs | [exited] systemd-update-utmp.service |
| 7 | 2.197608ms | 83.928µs | [exited] systemd-user-sessions.service |
| 2 | 1.997013ms | 14.121µs | [dead/not-found] systemd-vconsole-setup.service |
| 2 | 1.986415ms | 15.117µs | [dead] tpm-udev.service |
| 2 | 1.967209ms | 13.461µs | [dead/not-found] ua-auto-attach.service |
| 2 | 1.934867ms | 28.138µs | [dead/enabled] ua-reboot-cmds.service |
| 2 | 1.947937ms | 29.942µs | [dead] ua-timer.service |
| 2 | 2.020876ms | 19.357µs | [dead/not-found] ubuntu-advantage-cloud-id-shim.service |
| 7 | 2.071233ms | 105.562µs | [dead/enabled] ubuntu-advantage.service |
| 10 | 2.21529ms | 53.197µs | [running/enabled] udisks2.service |
| 3 | 2.061111ms | 41.373µs | [exited/enabled] ufw.service |
| 2 | 2.007066ms | 22.796µs | [dead] update-notifier-download.service |
| 2 | 2.059714ms | 18.549µs | [dead] update-notifier-motd.service |
| 7 | 2.12913ms | 77.938µs | [exited] user-runtime-dir@1001.service |
| 50 | 2.818747ms | 334.326µs | [running] user@1001.service |
| 2 | 1.988284ms | 16.884µs | [dead] uuidd.service |
| 2 | 2.056024ms | 64.648µs | [dead/enabled] vgauth.service |
| 20 | 2.201451ms | 167.954µs | [exited/enabled] walinuxagent-network-setup.service |
| 169 | 3.826135ms | 995.589µs | [running/enabled] walinuxagent.service |
| 2 | 2.202773ms | 16.464µs | [dead/not-found] zfs-mount.service |
| 2 | 1.92083ms | 15.761µs | [dead/disabled] apache-htcacheclean.service |
| 2 | 2.103412ms | 24.247µs | [dead/disabled] apache-htcacheclean@.service |
| 2 | 2.001435ms | 27.496µs | [dead/disabled] apache2.service |
| 2 | 2.050377ms | 36.647µs | [dead/disabled] apache2@.service |
| 2 | 1.979412ms | 33.186µs | [dead/disabled] chrony-wait.service |
| 2 | 2.042244ms | 12.872µs | [dead/disabled] console-getty.service |
| 2 | 1.967959ms | 12.517µs | [dead/disabled] debug-shell.service |
| 2 | 1.956861ms | 16.912µs | [dead/enabled] getty@.service |
| 2 | 1.981763ms | 23.296µs | [dead/disabled] intel-sgx-load-module.service |
| 2 | 2.057241ms | 16.26µs | [dead/disabled] mysql.service |
| 2 | 2.023582ms | 15.74µs | [dead/disabled] nftables.service |
| 2 | 2.018232ms | 17.196µs | [dead/disabled] nginx.service |
| 2 | 1.961998ms | 18.714µs | [dead/disabled] pg_receivewal@.service |
| 2 | 1.997146ms | 10.965µs | [dead/disabled] podman-kube@.service |
| 2 | 1.904479ms | 16.68µs | [dead/disabled] postgresql.service |
| 2 | 1.940931ms | 16.757µs | [dead/disabled] rsync.service |
| 2 | 2.013832ms | 26.806µs | [dead/disabled] session-manager-plugin.service |
| 2 | 2.00606ms | 15.783µs | [dead/disabled] systemd-boot-check-no-failures.service |
| 2 | 1.988362ms | 16.473µs | [dead/disabled] systemd-confext.service |
| 2 | 2.021372ms | 16.95µs | [dead/disabled] systemd-network-generator.service |
| 2 | 2.024451ms | 9.986µs | [dead/disabled] systemd-networkd-wait-online@.service |
| 2 | 2.000936ms | 16.717µs | [dead/disabled] systemd-pcrlock-file-system.service |
| 2 | 1.910569ms | 11.231µs | [dead/disabled] systemd-pcrlock-firmware-code.service |
| 2 | 1.884755ms | 8.054µs | [dead/disabled] systemd-pcrlock-firmware-config.service |
| 2 | 1.93143ms | 20.029µs | [dead/disabled] systemd-pcrlock-machine-id.service |
| 2 | 2.013753ms | 20.704µs | [dead/disabled] systemd-pcrlock-make-policy.service |
| 2 | 2.070218ms | 15.429µs | [dead/disabled] systemd-pcrlock-secureboot-authority.service |
| 2 | 1.927629ms | 16.435µs | [dead/disabled] systemd-pcrlock-secureboot-policy.service |
| 2 | 2.028952ms | 16.041µs | [dead/disabled] systemd-time-wait-sync.service |
| 3162 | 33.368119ms | 11.268511ms | _all |
| 2 | 2.861203ms | 29.293µs | [dead/disabled] apache-htcacheclean.service |
| 2 | 2.557444ms | 33.57µs | [dead/disabled] apache-htcacheclean@.service |
| 2 | 2.335834ms | 27.023µs | [dead/disabled] apache2.service |
| 2 | 2.4214ms | 24.197µs | [dead/disabled] apache2@.service |
| 2 | 2.243332ms | 15.523µs | [dead/enabled] apparmor.service |
| 2 | 2.072224ms | 23.365µs | [dead/enabled] auditd.service |
| 2 | 2.076943ms | 13.483µs | [dead/enabled] blk-availability.service |
| 2 | 2.085278ms | 11.444µs | [dead/disabled] chrony-wait.service |
| 2 | 2.174939ms | 17.151µs | [dead/enabled] chrony.service |
| 2 | 2.062178ms | 33.906µs | [dead/enabled] cloud-config.service |
| 2 | 2.064295ms | 20.442µs | [dead/enabled] cloud-final.service |
| 2 | 2.054947ms | 16.771µs | [dead/enabled] cloud-init-local.service |
| 2 | 2.049566ms | 14.43µs | [dead/enabled] cloud-init.service |
| 2 | 2.095711ms | 29.865µs | [dead/disabled] console-getty.service |
| 2 | 2.120951ms | 26.318µs | [dead/enabled] console-setup.service |
| 2 | 2.016944ms | 17.347µs | [dead/enabled] containerd.service |
| 2 | 2.002552ms | 14.679µs | [dead/enabled] cron.service |
| 2 | 1.960458ms | 12.211µs | [dead/disabled] debug-shell.service |
| 2 | 1.966482ms | 20.227µs | [dead/enabled] dmesg.service |
| 2 | 2.02123ms | 21.353µs | [dead/enabled] docker.service |
| 2 | 2.060077ms | 11.126µs | [dead/enabled] e2scrub_reap.service |
| 2 | 1.923322ms | 8.477µs | [dead/enabled] ephemeral-disk-warning.service |
| 2 | 1.935197ms | 14.887µs | [dead/enabled] finalrd.service |
| 2 | 2.010199ms | 21.352µs | [dead/enabled] getty@.service |
| 2 | 1.982414ms | 16.809µs | [dead/enabled] grub-common.service |
| 2 | 2.05637ms | 17.253µs | [dead/enabled] grub-initrd-fallback.service |
| 2 | 2.050225ms | 22.593µs | [dead/enabled] haveged.service |
| 2 | 2.00747ms | 24.846µs | [dead/enabled] hosted-compute-agent.service |
| 2 | 2.007435ms | 16.708µs | [dead/enabled] hv-fcopy-daemon.service |
| 2 | 1.994815ms | 13.216µs | [dead/enabled] hv-kvp-daemon.service |
| 2 | 1.963727ms | 29.193µs | [dead/enabled] hv-vss-daemon.service |
| 2 | 2.032751ms | 22.781µs | [dead/disabled] intel-sgx-load-module.service |
| 2 | 2.016805ms | 12.683µs | [dead/disabled] iscsid.service |
| 2 | 1.96594ms | 13.822µs | [dead/enabled] keyboard-setup.service |
| 2 | 2.040007ms | 20.441µs | [dead/enabled] lvm2-monitor.service |
| 2 | 1.957336ms | 10.655µs | [dead/enabled] ModemManager.service |
| 2 | 1.923747ms | 11.108µs | [dead/enabled] multipathd.service |
| 2 | 1.909682ms | 14.061µs | [dead/disabled] mysql.service |
| 2 | 2.033834ms | 18.473µs | [dead/enabled] networkd-dispatcher.service |
| 2 | 2.030309ms | 17.07µs | [dead/disabled] nftables.service |
| 2 | 2.021929ms | 13.704µs | [dead/disabled] nginx.service |
| 2 | 1.98806ms | 13.622µs | [dead/enabled] nvmefc-boot-connections.service |
| 2 | 1.92563ms | 13.032µs | [dead/enabled] nvmf-autoconnect.service |
| 2 | 1.965817ms | 29.945µs | [dead/enabled] open-iscsi.service |
| 2 | 2.020638ms | 16.548µs | [dead/enabled] open-vm-tools.service |
| 2 | 1.930575ms | 20.259µs | [dead/disabled] pg_receivewal@.service |
| 2 | 1.933212ms | 18.932µs | [dead/enabled] php8.3-fpm.service |
| 2 | 2.04027ms | 20.928µs | [dead/enabled] podman-auto-update.service |
| 2 | 1.962807ms | 14.757µs | [dead/enabled] podman-clean-transient.service |
| 2 | 1.994879ms | 13.129µs | [dead/disabled] podman-kube@.service |
| 2 | 1.95007ms | 16.149µs | [dead/enabled] podman-restart.service |
| 2 | 1.962411ms | 15.045µs | [dead/enabled] podman.service |
| 2 | 1.919437ms | 29.353µs | [dead/enabled] pollinate.service |
| 2 | 2.03473ms | 18.899µs | [dead/disabled] postgresql.service |
| 2 | 2.054237ms | 55.144µs | [dead/enabled] primer.service |
| 2 | 1.969735ms | 20.767µs | [dead/disabled] rsync.service |
| 2 | 1.930801ms | 13.144µs | [dead/enabled] rsyslog.service |
| 2 | 1.974302ms | 13.899µs | [dead/enabled] secureboot-db.service |
| 2 | 1.995872ms | 25.63µs | [dead/disabled] session-manager-plugin.service |
| 2 | 1.999736ms | 24.403µs | [dead/enabled] setvtrgb.service |
| 2 | 1.989039ms | 29.351µs | [dead/enabled] snapd.apparmor.service |
| 2 | 2.009318ms | 16.877µs | [dead/enabled] snapd.autoimport.service |
| 2 | 1.923789ms | 27.734µs | [dead/enabled] snapd.core-fixup.service |
| 2 | 2.029682ms | 19.477µs | [dead/enabled] snapd.recovery-chooser-trigger.service |
| 2 | 1.981642ms | 14.876µs | [dead/enabled] snapd.seeded.service |
| 2 | 1.891271ms | 12.474µs | [dead/enabled] snapd.service |
| 2 | 1.865243ms | 12.251µs | [dead/enabled] snapd.system-shutdown.service |
| 2 | 1.88753ms | 17.112µs | [dead/disabled] ssh.service |
| 2 | 1.984191ms | 27.702µs | [dead/enabled] ssl-cert.service |
| 2 | 1.976715ms | 24.491µs | [dead/enabled] sysstat.service |
| 2 | 1.986965ms | 18.22µs | [dead/disabled] systemd-boot-check-no-failures.service |
| 2 | 1.942215ms | 24.316µs | [dead/disabled] systemd-confext.service |
| 2 | 1.965596ms | 14.082µs | [dead/disabled] systemd-network-generator.service |
| 2 | 2.641505ms | 12.861µs | [dead/enabled] systemd-networkd-wait-online.service |
| 2 | 1.888459ms | 10.819µs | [dead/disabled] systemd-networkd-wait-online@.service |
| 2 | 1.901272ms | 11.351µs | [dead/enabled] systemd-networkd.service |
| 2 | 1.897846ms | 18.175µs | [dead/disabled] systemd-pcrlock-file-system.service |
| 2 | 2.000208ms | 23.59µs | [dead/disabled] systemd-pcrlock-firmware-code.service |
| 2 | 1.967943ms | 23.936µs | [dead/disabled] systemd-pcrlock-firmware-config.service |
| 2 | 1.966478ms | 30.18µs | [dead/disabled] systemd-pcrlock-machine-id.service |
| 2 | 1.97396ms | 19.621µs | [dead/disabled] systemd-pcrlock-make-policy.service |
| 2 | 1.90938ms | 13.237µs | [dead/disabled] systemd-pcrlock-secureboot-authority.service |
| 2 | 1.881335ms | 9.313µs | [dead/disabled] systemd-pcrlock-secureboot-policy.service |
| 2 | 1.886699ms | 23.671µs | [dead/enabled] systemd-pstore.service |
| 2 | 2.012381ms | 13.824µs | [dead/enabled] systemd-resolved.service |
| 2 | 1.9428ms | 15.798µs | [dead/disabled] systemd-sysext.service |
| 2 | 1.970901ms | 15.444µs | [dead/disabled] systemd-time-wait-sync.service |
| 2 | 1.957592ms | 13.899µs | [dead/enabled] ua-reboot-cmds.service |
| 2 | 1.991596ms | 21.319µs | [dead/enabled] ubuntu-advantage.service |
| 2 | 1.921432ms | 13.01µs | [dead/enabled] udisks2.service |
| 2 | 1.959358ms | 11.303µs | [dead/enabled] ufw.service |
| 2 | 1.937358ms | 30.156µs | [dead/enabled] vgauth.service |
| 2 | 2.042194ms | 17.358µs | [dead/enabled] walinuxagent-network-setup.service |
| 2 | 1.931754ms | 31.003µs | [dead/enabled] walinuxagent.service |
| 2 | 2.009629ms | 29.775µs | (cron) |
| 2 | 2.099089ms | 63.909µs | (haveged) |
| 3 | 2.076659ms | 36.45µs | (sd-pam) |
| 2 | 2.060988ms | 39.838µs | (systemd) |
| 17 | 2.166989ms | 163.871µs | (udev-worker) |
| 3 | 2.111293ms | 32.219µs | KVP |
| 6 | 2.144947ms | 75.434µs | ModemManager |
| 2 | 2.0667ms | 23.629µs | PackageKit |
| 3306 | 48.513959ms | 11.721102ms | _all |
| 4 | 2.3208ms | 70.793µs | apparmor.systemd |
| 3 | 2.262776ms | 44.584µs | auditd |
| 30 | 2.303518ms | 104.729µs | augenrules |
| 2 | 2.084389ms | 17.495µs | blkdeactivate |
| 10 | 2.243445ms | 73.517µs | chronyd |
| 92 | 2.924207ms | 387.679µs | cloud-init |
| 95 | 3.037537ms | 792.337µs | containerd |
| 3 | 2.400149ms | 47.186µs | cron |
| 8 | 2.048276ms | 72.858µs | dbus-daemon |
| 41 | 2.34822ms | 208.044µs | dhcpcd |
| 18 | 2.095704ms | 125.068µs | dockerd |
| 3 | 2.131535ms | 25.047µs | finalrd |
| 9 | 2.124353ms | 77.885µs | haveged |
| 52 | 2.713273ms | 653.228µs | hosted-compute-agent |
| 568 | 7.054578ms | 1.42111ms | kernel |
| 3 | 2.05423ms | 50.544µs | mount |
| 2 | 2.19468ms | 43.539µs | multipath |
| 5 | 2.171845ms | 63.842µs | multipathd |
| 7 | 2.124731ms | 106.185µs | networkd-dispatcher |
| 2 | 2.028214ms | 21.065µs | passwd |
| 14 | 2.167502ms | 116.795µs | podman |
| 6 | 2.086683ms | 70.754µs | polkitd |
| 44 | 2.5147ms | 280.52µs | primer |
| 185 | 4.047783ms | 1.156157ms | python3 |
| 7 | 2.108438ms | 56.83µs | rsyslogd |
| 1192 | 12.647453ms | 2.709532ms | sbkeysync |
| 3 | 2.110975ms | 47.872µs | sh |
| 19 | 2.157818ms | 157.708µs | snapd |
| 2 | 2.116734ms | 43.628µs | snapd-apparmor |
| 2 | 2.06331ms | 31.454µs | sphinxsearch |
| 3 | 2.026813ms | 60.943µs | sshd |
| 58 | 2.606489ms | 593.791µs | sudo |
| 745 | 12.792339ms | 2.518548ms | systemd |
| 5 | 2.054393ms | 94.549µs | systemd-fsck |
| 11 | 2.16982ms | 84.214µs | systemd-fstab-generator |
| 14 | 2.193601ms | 94.623µs | systemd-journald |
| 7 | 2.040164ms | 67.205µs | systemd-logind |
| 4 | 2.105603ms | 36.929µs | systemd-modules-load |
| 37 | 2.45078ms | 184.39µs | systemd-networkd |
| 6 | 2.152681ms | 73.162µs | systemd-resolved |
| 3 | 1.989365ms | 27.39µs | systemd-shutdown |
| 2 | 1.982247ms | 19.106µs | systemd-tmpfiles |
| 2 | 1.97085ms | 21.624µs | systemd-udevd |
| 640 | 6.97536ms | 2.234341ms | 15.12.2026 08:49:50 - 15.12.2026 08:50:53 |
| 7 | 2.198503ms | 83.557µs | 29.11.2026 22:24:53 - 29.11.2026 22:24:56 |
## Audit rules
| Lines | Read | Color | Rules keys   |
|-------|------|-------|--------------|
| 5 | 962.046µs | 54.882µs | ssh |
| 8 | 849.605µs | 98.361µs | passwd |
## Container logs
| Lines | Read | Color | Container Name |
|-------|------|-------|----------------|
| 14 | 11.112737ms | 259.445µs | lazyjournal |
| 217 | 11.867218ms | 307.085µs | pinguem |
# 🍏 macOS
Log reading and coloring performance results when testing on macOS.
## Unix file logs
| Lines | Read | Color | Path |
|-------|------|-------|------|
| 10001 | 4.795958ms | 33.387625ms | /var/log/com.apple.xpc.launchd/launchd.log |
| 54 | 8.126375ms | 415.334µs | /var/log/DiagnosticMessages/2026.12.15.asl |
| 343 | 1.186458ms | 1.792166ms | /var/log/wifi.log |
| 1291 | 1.554875ms | 2.218709ms | /var/log/anka.log |
| 43 | 4.332541ms | 382.375µs | /var/log/asl/2026.12.15.G80.asl |
| 423 | 872.542µs | 1.980292ms | /var/log/system.log |
| 267 | 682.917µs | 1.031375ms | /var/log/fsck_apfs_error.log |
| 2005 | 1.579958ms | 5.279958ms | /var/log/fsck_apfs.log |
| 10001 | 8.421125ms | 54.230875ms | /var/log/install.log |
| 10 | 4.949ms | 149.416µs | /var/log/powermanagement/2026.12.15.asl |
| 32 | 6.127209ms | 295.959µs | /var/log/asl/BB.2027.12.31.G80.asl |
| 10001 | 6.900166ms | 36.652ms | /var/log/com.apple.xpc.launchd/launchd.log.1 |
| 326 | 11.13275ms | 1.821666ms | /var/log/DiagnosticMessages/2026.12.07.asl |
| 47 | 459.791µs | 332.375µs | /var/log/shutdown_monitor.log |
| 22 | 5.84225ms | 296.125µs | /var/log/powermanagement/2026.12.07.asl |
| 108 | 5.527625ms | 719.125µs | /var/log/asl/2026.12.07.G80.asl |
| 448 | 525.667µs | 907.625µs | /var/log/fsck_hfs.log |
| 241 | 636.209µs | 800.292µs | /var/log/asl/Logs/aslmanager.20261207T050412+00 |
| 4367 | 2.861417ms | 19.561209ms | /var/log/com.apple.xpc.launchd/launchd.log.2 |
| 240 | 551.5µs | 577.625µs | /var/log/asl/Logs/aslmanager.20261207T035317+00 |
| 133 | 8.755833ms | 1.322833ms | /var/log/DiagnosticMessages/2026.12.06.asl |
| 240 | 489.333µs | 827.834µs | /var/log/asl/Logs/aslmanager.20261207T034727+00 |
| 14 | 4.8965ms | 152.458µs | /var/log/powermanagement/2026.12.06.asl |
| 41 | 5.57575ms | 325.875µs | /var/log/asl/2026.12.06.G80.asl |
| 201 | 5.186458ms | 903.708µs | /var/log/asl/2026.12.01.G80.asl |
| 70 | 8.879708ms | 1.303ms | /var/log/powermanagement/2026.12.01.asl |
| 178 | 8.078208ms | 751.167µs | /var/log/DiagnosticMessages/2026.12.01.asl |
# 🪟 Windows
Log reading and coloring performance results when testing on Windows.
## Windows file logs
| Lines | Read | Color | Path |
|-------|------|-------|------|
## Windows Event Logs
| Lines | Read | Color | Event Name |
|-------|------|-------|------------|
| 239850 | 1.817126s | 351.0173ms | Security (20831) |
| 10000 | 1.5194296s | 64.3602ms | SystemDataArchiver Diagnostic (20364) |
| 7030 | 480.1845ms | 25.9906ms | User Profile Service Operational (4222) |
| 82470 | 1.831948s | 185.5703ms | Windows PowerShell (3949) |
| 11118 | 327.9194ms | 16.996ms | Kernel-IO Operational (2478) |
| 2312 | 306.5432ms | 23.6069ms | Diagnosis-PCW Operational (2312) |
| 1999 | 255.4324ms | 16.3635ms | ServerManager-MultiMachine Operational (1999) |
| 1998 | 250.6895ms | 12.3425ms | Shell-Core AppDefaults (1998) |
| 1972 | 335.8922ms | 0s | CloudStore Operational (1972) |
| 2691 | 297.5236ms | 19.0306ms | AppXDeploymentServer Operational (1819) |
| 1741 | 221.1144ms | 0s | Microsoft-WindowsAzure-Diagnostics Heartbeat (1739) |
| 1599 | 245.9993ms | 15.7043ms | WinRM Operational (1599) |
| 1496 | 206.3221ms | 8.7042ms | Microsoft-WindowsAzure-Diagnostics GuestAgent (1496) |
| 5531 | 163.6727ms | 11.1678ms | Hyper-V-VmSwitch-Operational (1411) |
| 107799 | 1.4116697s | 205.3484ms | PowerShell Operational (1022) |
| 1321 | 295.5512ms | 5.53ms | System (913) |
| 775 | 95.8866ms | 0s | Shell-Core Operational (775) |
| 698 | 145.126ms | 0s | VHDMP-Operational (698) |
| 760 | 107.7041ms | 0s | WMI-Activity Operational (526) |
| 106155 | 1.120256s | 171.9839ms | PowerShellCore Operational (487) |
| 7113 | 120.851ms | 0s | Windows Firewall With Advanced Security Firewall (461) |
| 455 | 65.5414ms | 3.3329ms | StateRepository Operational (455) |
| 1535 | 69.3414ms | 9.2081ms | Windows Defender Operational (455) |
| 509 | 71.0157ms | 0s | GroupPolicy Operational (419) |
| 385 | 77.3744ms | 6.2608ms | Hyper-V-VMMS-Operational (385) |
| 8185 | 118.5865ms | 16.3052ms | Ntfs Operational (317) |
| 304 | 30.4501ms | 10.5315ms | Winlogon Operational (304) |
| 8580 | 70.7608ms | 20.1903ms | NTLM Operational (295) |
| 273 | 40.632ms | 0s | AppReadiness Admin (273) |
| 2064 | 63.2078ms | 0s | VolumeSnapshot-Driver Operational (258) |
| 251 | 37.9766ms | 10.6939ms | AppModel-Runtime Admin (251) |
| 1203 | 70.6684ms | 7.5239ms | Storage-Storport Operational (226) |
| 399 | 47.662ms | 5.8573ms | LiveId Operational (218) |
| 1959 | 41.5889ms | 9.0896ms | Kernel-PnP Configuration (211) |
| 209 | 54.6687ms | 0s | ServerManager-DeploymentProvider Operational (209) |
| 2469 | 76.8347ms | 11.4866ms | Kernel-Cache Operational (205) |
| 202 | 29.3878ms | 0s | TerminalServices-RemoteConnectionManager Operational (202) |
| 4342 | 47.1739ms | 12.832ms | Time-Service Operational (195) |
| 171 | 25.7577ms | 1.2197ms | DeviceSetupManager Admin (171) |
| 1340 | 25.3367ms | 0s | Crypto-NCrypt Operational (161) |
| 890 | 31.7867ms | 0s | NetworkProfile Operational (158) |
| 337 | 91.044ms | 2.2004ms | Application (150) |
| 949 | 32.4759ms | 5.5914ms | SmbClient Connectivity (141) |
| 185 | 57.2673ms | 0s | Hyper-V-VMMS-Admin (140) |
| 121 | 22.4885ms | 0s | PushNotification-Platform Operational (121) |
| 309 | 28.3809ms | 0s | Wcmsvc Operational (117) |
| 112 | 12.1548ms | 8.1521ms | Diagnosis-PLA Operational (112) |
| 155 | 23.2738ms | 0s | TerminalServices-LocalSessionManager Operational (107) |
| 500 | 17.3077ms | 0s | Kernel-Boot Operational (100) |
| 100 | 20.26ms | 9.5299ms | ServerManager-MgmtProvider Operational (100) |
| 114 | 16.2741ms | 0s | ShellCommon-StartLayoutPopulation Operational (98) |
| 410 | 30.3936ms | 0s | Crypto-DPAPI Operational (89) |
| 88 | 15.8676ms | 0s | RemoteDesktopServices-RdpCoreTS Operational (88) |
| 88 | 25.1598ms | 765.7µs | UniversalTelemetryClient Operational (88) |
| 72 | 27.6597ms | 1.0627ms | CAPI2 Operational (72) |
| 631 | 10.2797ms | 0s | SMBServer Operational (70) |
| 156 | 13.6851ms | 0s | Host-Network-Service-Admin (69) |
| 98 | 7.0772ms | 0s | Microsoft-Client-Licensing-Platform Admin (66) |
| 62 | 24.8318ms | 0s | Known Folders API Service (62) |
| 89 | 35.5184ms | 0s | Kernel-WHEA Operational (61) |
| 53 | 11.1027ms | 0s | Privacy-Auditing Operational (53) |
| 52 | 19.1629ms | 86.8µs | AppxPackaging Operational (52) |
| 50 | 30.3669ms | 0s | Partition Diagnostic (50) |
| 42 | 18.6149ms | 0s | CodeIntegrity Operational (42) |
| 76 | 3.0672ms | 0s | Kernel-PnP Device Management (38) |
| 38 | 24.6964ms | 0s | TaskScheduler Maintenance (38) |
| 198 | 7.2523ms | 120.6µs | StorageSpaces-Driver Operational (33) |
| 33 | 7.0756ms | 520.6µs | WindowsUpdateClient Operational (33) |
| 28 | 4.4767ms | 0s | Hyper-V-Guest-Drivers Admin (28) |
| 80 | 47.2629ms | 3.0892ms | StorageManagement Operational (27) |
| 26 | 6.5999ms | 0s | WebAuthN Operational (26) |
| 25 | 9.1469ms | 0s | NCSI Operational (25) |
| 25 | 6.5446ms | 0s | Microsoft-WindowsAzure-Status Plugins (25) |
| 34 | 3.6179ms | 0s | AAD Operational (24) |
| 24 | 10.1177ms | 2.0233ms | MUI Operational (24) |
| 22 | 0s | 0s | AppReadiness Operational (22) |
| 60 | 0s | 8.2359ms | Hyper-V-Hypervisor-Admin (20) |
| 20 | 0s | 0s | Kernel-EventTracing Admin (20) |
| 49 | 10.0994ms | 0s | Bits-Client Operational (19) |
| 24 | 10.0888ms | 0s | HelloForBusiness Operational (18) |
| 18 | 3.0459ms | 0s | UserPnp DeviceInstall (18) |
| 17 | 7.0987ms | 0s | Resource-Exhaustion-Detector Operational (17) |
| 51 | 0s | 0s | Store Operational (17) |
| 16 | 10.125ms | 0s | AppXDeployment Operational (16) |
| 16 | 0s | 0s | KTL Debug (16) |
| 14 | 10.1199ms | 0s | Containers-BindFlt Operational (14) |
| 14 | 0s | 0s | Containers-Wcifs Operational (14) |
| 14 | 4.5232ms | 0s | Ntfs WHC (14) |
| 9 | 5.5687ms | 0s | Hyper-V-Compute-Admin (9) |
| 9 | 0s | 0s | Hyper-V-Compute-Operational (9) |
| 9 | 0s | 0s | ProjFS-Filter Operational (9) |
| 9 | 0s | 0s | WER-PayloadHealth Operational (9) |
| 7 | 0s | 10.1156ms | Security-Mitigations KernelMode (7) |
| 6 | 36.3689ms | 100.9µs | LanguagePackSetup Operational (6) |
| 5 | 1.6559ms | 0s | DeviceSetupManager Operational (5) |
| 25 | 2.5014ms | 0s | Kernel-ShimEngine Operational (5) |
| 5 | 1.1098ms | 0s | WinINet-Config ProxyConfigChanged (5) |
| 4 | 17.7805ms | 142.8µs | DataIntegrityScan Admin (4) |
| 4 | 1.6646ms | 0s | Security-SPP-UX-Notifications ActionCenter (4) |
| 3 | 26.7869ms | 0s | Microsoft-ServiceFabric Admin (3) |
| 3 | 23.0011ms | 107.6µs | FileShareShadowCopyProvider Operational (3) |
| 36 | 1.7701ms | 598.9µs | User Device Registration Admin (3) |
| 2 | 8.7538ms | 0s | CertificateServicesClient-Lifecycle-System Operational (2) |
| 2 | 3.0767ms | 0s | Diagnosis-DPS Operational (2) |
| 2 | 31.5674ms | 0s | Storsvc Diagnostic (2) |
| 2 | 2.2334ms | 0s | TZSync Operational (2) |
| 2 | 12.946ms | 0s | TZUtil Operational (2) |
| 12 | 0s | 0s | WFP Operational (2) |
| 3 | 20.4922ms | 0s | Biometrics Operational (1) |
| 1 | 21.3853ms | 0s | DeviceManagement-Enterprise-Diagnostics-Provider Admin (1) |
| 1 | 1.1122ms | 521µs | Dhcp-Client Admin (1) |
| 17 | 4.7482ms | 1.3394ms | SMBServer Security (1) |
| 1 | 13.8415ms | 63.3µs | TWinUI Operational (1) |
| 1 | 1.1385ms | 0s | Microsoft-WindowsAzure-Status GuestAgent (1) |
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
  date: 15.12.2026 08:57:35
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
      count: 250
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
time=2026-12-15T08:51:14.425Z level=INFO msg="Launching lazyjournal" version=0.8.9 os="" arch="" path=lazyjournal.log format=text
time=2026-12-15T08:51:14.425Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-15T08:51:14.427Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-15T08:51:14.429Z level=INFO msg=exec action="Loading system unit list from systemd" command="systemctl list-units --all --type=service --no-legend --no-pager --output=json" mode=local
time=2026-12-15T08:51:14.434Z level=INFO msg=exec action="Loading system unit list from systemd" command="systemctl list-unit-files --type=service --all --no-legend --no-pager --output=json --state=enabled,disabled" mode=local
time=2026-12-15T08:51:14.738Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-15T08:51:14.740Z level=INFO msg=exec action="Loading user unit list from systemd" command="systemctl --user list-units --all --type=service --no-legend --no-pager --output=json" mode=local
time=2026-12-15T08:51:14.742Z level=WARN msg="Command failed" action="Loading user unit list from systemd" command="systemctl --user list-units --all --type=service --no-legend --no-pager --output=json" exitCode=1 error="exit status 1" stderr="Failed to connect to bus: Operation not permitted\n"
time=2026-12-15T08:51:14.742Z level=INFO msg="Error: access denied in systemd via systemctl"
time=2026-12-15T08:51:14.743Z level=INFO msg=exec action="Loading user unit list from systemd" command="systemctl list-unit-files --type=service --all --no-legend --no-pager --output=json --state=enabled,disabled" mode=local
time=2026-12-15T08:51:15.046Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-15T08:51:15.049Z level=INFO msg=exec action="Loading system journal list" command="journalctl --no-pager --field=SYSLOG_IDENTIFIER" mode=local
time=2026-12-15T08:51:15.052Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-15T08:51:15.055Z level=INFO msg=exec action="Loading system boot list" command="journalctl --list-boots -o json" mode=local
time=2026-12-15T08:51:15.057Z level=INFO msg=exec action="Checking auditd installation" command="dpkg-query -W '-f='\\''${Version}'\\''' auditd" mode=local
time=2026-12-15T08:51:15.066Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-15T08:51:15.069Z level=INFO msg=exec action="Loading audit rules keys" command="auditctl -l" mode=local
time=2026-12-15T08:51:15.069Z level=INFO msg=exec action="Loading log file list" command="find /var/log/ -type f -name '*.log' -o -name '*log*' -o -name '*.[0-9]*' -o -name '*.[0-9].*' -o -name '*.pcap' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-15T08:51:15.071Z level=INFO msg=exec action="Loading log file list" command="find /root -type f -name '*.log' -o -name '*.log.*' -o -name '*.asl' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-15T08:51:15.120Z level=INFO msg=exec action="Loading log file list for process descriptor" command="lsof -F pcn" mode=local
time=2026-12-15T08:51:15.410Z level=INFO msg=exec action="Checking docker installation" command="docker --version" mode=local
time=2026-12-15T08:51:15.421Z level=INFO msg=exec action="Loading container list" command="docker ps -a" mode=local
time=2026-12-15T08:51:15.434Z level=INFO msg=exec action="Checking docker installation" command="docker --context '' version" mode=local
time=2026-12-15T08:51:15.449Z level=INFO msg=exec action="Loading docker container list" command="docker --context '' ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-15T08:51:15.459Z level=INFO msg=exec action="Loading docker context list" command="docker context ls -q" mode=local
time=2026-12-15T08:51:15.470Z level=INFO msg=exec action="Checking docker compose plugin installation" command="docker compose version" mode=local
time=2026-12-15T08:51:15.663Z level=INFO msg=exec action="Loading docker compose stack list" command="docker compose ls -a" mode=local
time=2026-12-15T08:51:15.724Z level=INFO msg=exec action="Checking docker compose installation" command="'' version" mode=local
time=2026-12-15T08:51:15.724Z level=WARN msg="Command failed" action="Checking docker compose installation" command="'' version" error="exec: no command"
time=2026-12-15T08:51:15.724Z level=INFO msg="Error: not installed (environment not found)"
time=2026-12-15T08:51:15.724Z level=INFO msg=exec action="Loading docker compose stack list" command="docker --context '' compose ls -a" mode=local
time=2026-12-15T08:51:15.776Z level=INFO msg=exec action="Checking podman installation" command="podman --version" mode=local
time=2026-12-15T08:51:15.790Z level=INFO msg=exec action="Loading container list" command="podman ps -a" mode=local
time=2026-12-15T08:51:15.806Z level=INFO msg=exec action="Checking podman installation" command="podman version" mode=local
time=2026-12-15T08:51:15.821Z level=INFO msg=exec action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-15T08:51:15.836Z level=DEBUG msg="Command completed without output" action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" exitCode=0
time=2026-12-15T08:51:15.836Z level=INFO msg=exec action="Checking kubectl installation" command="kubectl version" mode=local
time=2026-12-15T08:51:18.771Z level=WARN msg="Command failed" action="Checking kubectl installation" command="kubectl version" exitCode=1 error="exit status 1" stderr="The connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-15T08:51:18.771Z level=INFO msg=exec action="Loading kubernetes pod list" command="kubectl get pods --context '' --namespace= -o 'jsonpath={range .items[*]}{.metadata.uid} {.metadata.name} {.status.phase}{'\\''\\n'\\''}{end}'" mode=local
time=2026-12-15T08:51:18.828Z level=WARN msg="Command failed" action="Loading kubernetes pod list" command="kubectl get pods --context '' --namespace= -o 'jsonpath={range .items[*]}{.metadata.uid} {.metadata.name} {.status.phase}{'\\''\\n'\\''}{end}'" exitCode=1 error="exit status 1" stderr="E1215 08:51:18.823565    8500 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:18.823921    8500 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:18.825330    8500 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:18.825581    8500 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:18.826954    8500 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nThe connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-15T08:51:18.828Z level=INFO msg=exec action="Loading kubernetes context list" command="kubectl config get-contexts -o name --context ''" mode=local
time=2026-12-15T08:51:18.869Z level=DEBUG msg="Command completed without output" action="Loading kubernetes context list" command="kubectl config get-contexts -o name --context ''" exitCode=0
time=2026-12-15T08:51:18.869Z level=INFO msg=exec action="Loading kubernetes namespace list" command="kubectl get namespaces -o name --context ''" mode=local
time=2026-12-15T08:51:18.921Z level=WARN msg="Command failed" action="Loading kubernetes namespace list" command="kubectl get namespaces -o name --context ''" exitCode=1 error="exit status 1" stderr="E1215 08:51:18.917078    8512 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:18.917397    8512 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:18.918732    8512 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:18.918986    8512 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:18.920301    8512 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nThe connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-15T08:51:21.928Z level=INFO msg="Launching lazyjournal" version=0.8.9 os="" arch="" path=lazyjournal.log format=text
time=2026-12-15T08:51:21.928Z level=INFO msg=exec action="Checking journalctl installation" command="journalctl --version" mode=local
time=2026-12-15T08:51:21.931Z level=INFO msg=exec action="Loading log file list" command="find /var/log/ -type f -name '*.log' -o -name '*log*' -o -name '*.[0-9]*' -o -name '*.[0-9].*' -o -name '*.pcap' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-15T08:51:21.933Z level=INFO msg=exec action="Checking docker installation" command="docker --context '' version" mode=local
time=2026-12-15T08:51:21.949Z level=INFO msg=exec action="Loading docker container list" command="docker --context '' ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-15T08:51:24.962Z level=DEBUG msg="test help interface (F1)"
time=2026-12-15T08:51:24.963Z level=INFO msg=exec action="Loading docker context list" command="docker context ls -q" mode=local
time=2026-12-15T08:51:24.976Z level=INFO msg=exec action="Loading kubernetes context list" command="kubectl config get-contexts -o name" mode=local
time=2026-12-15T08:51:25.009Z level=DEBUG msg="Command completed without output" action="Loading kubernetes context list" command="kubectl config get-contexts -o name" exitCode=0
time=2026-12-15T08:51:25.009Z level=INFO msg=exec action="Loading kubernetes namespace list" command="kubectl get namespace -o name" mode=local
time=2026-12-15T08:51:25.050Z level=WARN msg="Command failed" action="Loading kubernetes namespace list" command="kubectl get namespace -o name" exitCode=1 error="exit status 1" stderr="E1215 08:51:25.044962    8607 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:25.045383    8607 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:25.046377    8607 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:25.047718    8607 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:51:25.047976    8607 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nThe connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-15T08:51:25.050Z level=DEBUG msg="test ssh and context manager interface (F2)"
time=2026-12-15T08:51:28.051Z level=DEBUG msg="test highlighting (coloring)"
time=2026-12-15T08:51:28.051Z level=DEBUG msg="update log (Ctrl+R)"
time=2026-12-15T08:51:30.052Z level=DEBUG msg="test filter lists"
time=2026-12-15T08:51:30.053Z level=DEBUG msg="clear filters before exit (Ctrl+C)"
time=2026-12-15T08:51:31.053Z level=DEBUG msg="test filter timestamp"
time=2026-12-15T08:51:31.053Z level=DEBUG msg="tab to journals"
time=2026-12-15T08:51:37.056Z level=DEBUG msg="List next (right)"
time=2026-12-15T08:51:40.057Z level=DEBUG msg="User units (UNIT)"
time=2026-12-15T08:51:43.058Z level=DEBUG msg="System journals (USER_UNIT)"
time=2026-12-15T08:51:46.058Z level=DEBUG msg="Kernel boot"
time=2026-12-15T08:51:49.059Z level=DEBUG msg="Audit rules keys (auditd)"
time=2026-12-15T08:51:52.059Z level=DEBUG msg="System units (services)"
time=2026-12-15T08:51:52.059Z level=DEBUG msg="List back (left)"
time=2026-12-15T08:51:55.060Z level=DEBUG msg="Audit rules keys (auditd)"
time=2026-12-15T08:51:58.060Z level=DEBUG msg="Kernel boot"
time=2026-12-15T08:52:01.061Z level=DEBUG msg="System journals (USER_UNIT)"
time=2026-12-15T08:52:04.062Z level=DEBUG msg="User units (UNIT)"
time=2026-12-15T08:52:07.063Z level=DEBUG msg="System units (services)"
time=2026-12-15T08:52:07.063Z level=DEBUG msg="test journals"
time=2026-12-15T08:52:07.063Z level=DEBUG msg="tab to filesystem"
time=2026-12-15T08:52:09.064Z level=INFO msg=/var/log/alternatives.log action="Reading log file via io_uring"
time=2026-12-15T08:52:13.066Z level=DEBUG msg="List next (right)"
time=2026-12-15T08:52:13.566Z level=INFO msg=exec action="Loading log file list" command="find '' -type f -name '*.log' -o -name '*.log.*' -o -name '*.asl' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-15T08:52:13.567Z level=WARN msg="Command failed" action="Loading log file list" command="find '' -type f -name '*.log' -o -name '*.log.*' -o -name '*.asl' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" exitCode=1 error="exit status 1" stderr="find: ‘’: No such file or directory\n"
time=2026-12-15T08:52:23.566Z level=DEBUG msg="Custom path"
time=2026-12-15T08:52:24.068Z level=INFO msg=exec action="Loading log file list for process descriptor" command="lsof -F pcn" mode=local
time=2026-12-15T08:52:34.068Z level=DEBUG msg="Process descriptor logs"
time=2026-12-15T08:52:34.569Z level=INFO msg=exec action="Loading log file list" command="find /var/log/ -type f -name '*.log' -o -name '*log*' -o -name '*.[0-9]*' -o -name '*.[0-9].*' -o -name '*.pcap' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-15T08:52:44.569Z level=DEBUG msg="System var logs"
time=2026-12-15T08:52:44.569Z level=DEBUG msg="List back (left)"
time=2026-12-15T08:52:45.070Z level=INFO msg=exec action="Loading log file list for process descriptor" command="lsof -F pcn" mode=local
time=2026-12-15T08:52:55.070Z level=DEBUG msg="Process descriptor logs"
time=2026-12-15T08:52:55.571Z level=INFO msg=exec action="Loading log file list" command="find '' -type f -name '*.log' -o -name '*.log.*' -o -name '*.asl' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-15T08:52:55.573Z level=WARN msg="Command failed" action="Loading log file list" command="find '' -type f -name '*.log' -o -name '*.log.*' -o -name '*.asl' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" exitCode=1 error="exit status 1" stderr="find: ‘’: No such file or directory\n"
time=2026-12-15T08:53:05.572Z level=DEBUG msg="Custom path"
time=2026-12-15T08:53:06.073Z level=INFO msg=exec action="Loading log file list" command="find /var/log/ -type f -name '*.log' -o -name '*log*' -o -name '*.[0-9]*' -o -name '*.[0-9].*' -o -name '*.pcap' -o -name '*.pcap' -o -name '*.pcap.gz' -o -name '*.pcapng' -o -name '*.pcapng.gz'" mode=local
time=2026-12-15T08:53:16.073Z level=DEBUG msg="System var logs"
time=2026-12-15T08:53:16.073Z level=DEBUG msg="test filesystem"
time=2026-12-15T08:53:16.073Z level=DEBUG msg="tab to containerization system"
time=2026-12-15T08:53:18.075Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:21.961Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:22.076Z level=DEBUG msg="List next (right)"
time=2026-12-15T08:53:22.076Z level=INFO msg=exec action="Checking docker compose installation" command="'' version" mode=local
time=2026-12-15T08:53:22.076Z level=WARN msg="Command failed" action="Checking docker compose installation" command="'' version" error="exec: no command"
time=2026-12-15T08:53:24.077Z level=DEBUG msg=Compose
time=2026-12-15T08:53:24.077Z level=INFO msg=exec action="Checking podman installation" command="podman version" mode=local
time=2026-12-15T08:53:24.094Z level=INFO msg=exec action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-15T08:53:24.111Z level=DEBUG msg="Command completed without output" action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" exitCode=0
time=2026-12-15T08:53:26.111Z level=DEBUG msg=Podman
time=2026-12-15T08:53:26.111Z level=INFO msg=exec action="Checking kubectl installation" command="kubectl version" mode=local
time=2026-12-15T08:53:26.167Z level=WARN msg="Command failed" action="Checking kubectl installation" command="kubectl version" exitCode=1 error="exit status 1" stderr="The connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-15T08:53:26.167Z level=INFO msg=exec action="Checking connection to kubernetes cluster" command="kubectl get nodes" mode=local
time=2026-12-15T08:53:26.203Z level=WARN msg="Command failed" action="Checking connection to kubernetes cluster" command="kubectl get nodes" exitCode=1 error="exit status 1" output="E1215 08:53:26.198137    8681 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:53:26.198483    8681 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:53:26.199920    8681 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:53:26.200148    8681 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:53:26.201603    8681 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nThe connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-15T08:53:26.962Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:28.205Z level=DEBUG msg=Kubernetes
time=2026-12-15T08:53:28.205Z level=INFO msg=exec action="Checking docker installation" command="docker --context '' version" mode=local
time=2026-12-15T08:53:28.223Z level=INFO msg=exec action="Loading docker container list" command="docker --context '' ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-15T08:53:30.235Z level=DEBUG msg=Docker
time=2026-12-15T08:53:30.235Z level=DEBUG msg="List back (left)"
time=2026-12-15T08:53:30.235Z level=INFO msg=exec action="Checking kubectl installation" command="kubectl version" mode=local
time=2026-12-15T08:53:30.269Z level=WARN msg="Command failed" action="Checking kubectl installation" command="kubectl version" exitCode=1 error="exit status 1" stderr="The connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-15T08:53:30.269Z level=INFO msg=exec action="Checking connection to kubernetes cluster" command="kubectl get nodes" mode=local
time=2026-12-15T08:53:30.305Z level=WARN msg="Command failed" action="Checking connection to kubernetes cluster" command="kubectl get nodes" exitCode=1 error="exit status 1" output="E1215 08:53:30.300154    8725 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:53:30.300561    8725 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:53:30.301894    8725 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:53:30.302195    8725 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nE1215 08:53:30.303533    8725 memcache.go:381] \"Couldn't get current server API group list\" err=\"Get \\\"http://localhost:8080/api?timeout=32s\\\": dial tcp [::1]:8080: connect: connection refused\"\nThe connection to the server localhost:8080 was refused - did you specify the right host or port?\n"
time=2026-12-15T08:53:31.962Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:32.306Z level=DEBUG msg=Kubernetes
time=2026-12-15T08:53:32.306Z level=INFO msg=exec action="Checking podman installation" command="podman version" mode=local
time=2026-12-15T08:53:32.324Z level=INFO msg=exec action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-15T08:53:32.341Z level=DEBUG msg="Command completed without output" action="Loading podman container list" command="podman ps -a --format '{{.ID}} {{.Names}} {{.State}}'" exitCode=0
time=2026-12-15T08:53:34.342Z level=DEBUG msg=Podman
time=2026-12-15T08:53:34.342Z level=INFO msg=exec action="Checking docker compose installation" command="'' version" mode=local
time=2026-12-15T08:53:34.342Z level=WARN msg="Command failed" action="Checking docker compose installation" command="'' version" error="exec: no command"
time=2026-12-15T08:53:36.342Z level=DEBUG msg=Compose
time=2026-12-15T08:53:36.342Z level=INFO msg=exec action="Checking docker installation" command="docker --context '' version" mode=local
time=2026-12-15T08:53:36.360Z level=INFO msg=exec action="Loading docker container list" command="docker --context '' ps -a --format '{{.ID}} {{.Names}} {{.State}}'" mode=local
time=2026-12-15T08:53:36.961Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:38.375Z level=DEBUG msg=Docker
time=2026-12-15T08:53:38.375Z level=DEBUG msg="test containers"
time=2026-12-15T08:53:38.375Z level=DEBUG msg="tab to filter logs"
time=2026-12-15T08:53:41.961Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:44.377Z level=DEBUG msg="test filter logs output"
time=2026-12-15T08:53:44.377Z level=DEBUG msg="Filter mode next (up)"
time=2026-12-15T08:53:45.379Z level=DEBUG msg="Filter fuzzy"
time=2026-12-15T08:53:46.380Z level=DEBUG msg="Filter regex"
time=2026-12-15T08:53:46.961Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:47.381Z level=DEBUG msg="Filter timestamp"
time=2026-12-15T08:53:48.382Z level=DEBUG msg="Filter exact (default)"
time=2026-12-15T08:53:48.382Z level=DEBUG msg="Filter mode back (down)"
time=2026-12-15T08:53:49.383Z level=DEBUG msg="Filter timestamp"
time=2026-12-15T08:53:50.384Z level=DEBUG msg="Filter regex"
time=2026-12-15T08:53:51.385Z level=DEBUG msg="Filter fuzzy"
time=2026-12-15T08:53:51.962Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:52.386Z level=DEBUG msg="Filter exact"
time=2026-12-15T08:53:52.386Z level=DEBUG msg="test filter modes"
time=2026-12-15T08:53:52.386Z level=DEBUG msg="Tab to logs output"
time=2026-12-15T08:53:53.387Z level=DEBUG msg="Up tail"
time=2026-12-15T08:53:53.387Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 20000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:54.387Z level=DEBUG msg="Tail 20K"
time=2026-12-15T08:53:54.388Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 30000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:55.388Z level=DEBUG msg="Tail 30K"
time=2026-12-15T08:53:55.388Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 40000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:56.388Z level=DEBUG msg="Tail 40K"
time=2026-12-15T08:53:56.389Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 50000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:56.962Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 50000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:57.388Z level=DEBUG msg="Tail 50K"
time=2026-12-15T08:53:57.389Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 100000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:58.389Z level=DEBUG msg="Tail 100K"
time=2026-12-15T08:53:58.390Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 150000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:53:59.390Z level=DEBUG msg="Tail 150K"
time=2026-12-15T08:53:59.391Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 200000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:00.391Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 200000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:01.391Z level=DEBUG msg="Tail 200K"
time=2026-12-15T08:54:01.391Z level=DEBUG msg="Down tail"
time=2026-12-15T08:54:01.391Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 150000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:01.962Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 150000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:02.391Z level=DEBUG msg="Tail 150K"
time=2026-12-15T08:54:02.392Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 100000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:03.392Z level=DEBUG msg="Tail 100K"
time=2026-12-15T08:54:03.393Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 50000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:04.392Z level=DEBUG msg="Tail 50K"
time=2026-12-15T08:54:04.394Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 40000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:05.393Z level=DEBUG msg="Tail 40K"
time=2026-12-15T08:54:05.394Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 30000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:06.394Z level=DEBUG msg="Tail 30K"
time=2026-12-15T08:54:06.395Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 20000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:06.962Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 20000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:07.395Z level=DEBUG msg="Tail 20K"
time=2026-12-15T08:54:07.396Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:08.396Z level=DEBUG msg="Tail 10K (default)"
time=2026-12-15T08:54:08.397Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 5000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:09.397Z level=DEBUG msg="Tail 5K"
time=2026-12-15T08:54:09.397Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 1000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:10.397Z level=DEBUG msg="Tail 1K"
time=2026-12-15T08:54:10.398Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 500 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:11.397Z level=DEBUG msg="Tail 500"
time=2026-12-15T08:54:11.398Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 200 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:11.961Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 200 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:12.398Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 200 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:13.399Z level=DEBUG msg="Tail 200"
time=2026-12-15T08:54:13.399Z level=DEBUG msg="Up tail (return)"
time=2026-12-15T08:54:13.399Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 500 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:14.399Z level=DEBUG msg="Tail 500"
time=2026-12-15T08:54:14.400Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 1000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:15.400Z level=DEBUG msg="Tail 1K"
time=2026-12-15T08:54:15.401Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 5000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:16.401Z level=DEBUG msg="Tail 5K"
time=2026-12-15T08:54:16.401Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:16.962Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:17.402Z level=DEBUG msg="Tail 10K"
time=2026-12-15T08:54:17.402Z level=DEBUG msg="Up logs output on 1"
time=2026-12-15T08:54:18.403Z level=DEBUG msg="Up logs output on 10 (Shift+Up)"
time=2026-12-15T08:54:19.404Z level=DEBUG msg="Up logs output on 500 (Alt+Up)"
time=2026-12-15T08:54:21.405Z level=DEBUG msg="Down logs output on 1"
time=2026-12-15T08:54:22.406Z level=DEBUG msg="Down logs output on 10 (Shift+Down)"
time=2026-12-15T08:54:23.407Z level=DEBUG msg="Down logs output on 500 (Alt+Down)"
time=2026-12-15T08:54:24.407Z level=DEBUG msg="Move log output to top (Ctrl+A/Home)"
time=2026-12-15T08:54:25.408Z level=DEBUG msg="Move log output to down (Ctrl+E/End)"
time=2026-12-15T08:54:26.409Z level=DEBUG msg="test log output"
time=2026-12-15T08:54:34.414Z level=DEBUG msg="test back tab (Shift+Tab)"
time=2026-12-15T08:54:40.418Z level=DEBUG msg="test mouse"
time=2026-12-15T08:54:41.961Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:46.962Z level=INFO msg=exec action="Reading pinguem container logs" command="docker --context '' logs --timestamps --tail 10000 5e29fbc0d3a9" mode=local
time=2026-12-15T08:54:50.426Z level=DEBUG msg="test clipboard"
```
