# Coverage report

The test coverage report in `html` format using [go-coverage-report](https://github.com/marketplace/actions/go-coverage-report) is available [here](https://raw.githubusercontent.com/wiki/Lifailon/lazyjournal/coverage.html).

During testing, the interface operation is checked in the disabled `tcell` mode, as well as the reading and coloring time of all available logs in Linux, macOS and Windows systems.

To combine test results from different systems [gosovmerge](https://github.com/wadey/gocovmerge) is used.

# Coverage history

![](https://raw.githubusercontent.com/wiki/Lifailon/lazyjournal/coverage-chart.svg)

- Total: 67.2%
## 📚 Test Report
|File|Line|Function|Coverage|
|-|-|-|-|
|main.go|233|showHelp|100.0%|
|main.go|259|showConfig|95.7%|
|main.go|321|showAudit|75.7%|
|main.go|562|getConfig|38.1%|
|main.go|629|remoteGetOS|0.0%|
|main.go|641|runGoCui|70.2%|
|main.go|1065|main|0.0%|
|main.go|1070|layout|90.4%|
|main.go|1187|removeANSI|100.0%|
|main.go|1193|parseDateFromName|100.0%|
|main.go|1202|loadServices|62.0%|
|main.go|1528|loadWinEvents|100.0%|
|main.go|1570|updateServicesList|88.9%|
|main.go|1590|nextService|75.0%|
|main.go|1627|prevService|75.0%|
|main.go|1656|selectServiceByIndex|81.8%|
|main.go|1678|selectService|71.4%|
|main.go|1708|loadJournalLogs|56.8%|
|main.go|1855|loadWinEventLog|100.0%|
|main.go|1918|Name|0.0%|
|main.go|1919|Size|0.0%|
|main.go|1920|ModTime|0.0%|
|main.go|1921|Mode|0.0%|
|main.go|1922|IsDir|0.0%|
|main.go|1923|Sys|0.0%|
|main.go|1926|statFile|10.0%|
|main.go|1966|statFiles|0.0%|
|main.go|2004|loadFiles|69.5%|
|main.go|2407|loadWinFiles|64.3%|
|main.go|2539|extractDate|100.0%|
|main.go|2544|updateLogsList|88.9%|
|main.go|2559|nextFileName|93.8%|
|main.go|2584|prevFileName|93.8%|
|main.go|2609|selectFileByIndex|81.8%|
|main.go|2627|selectFile|76.9%|
|main.go|2649|loadFileLogs|42.7%|
|main.go|3025|loadWinFileLog|64.6%|
|main.go|3110|loadDockerContainer|77.6%|
|main.go|3240|updateDockerContainerList|88.9%|
|main.go|3255|nextDockerContainer|68.8%|
|main.go|3280|prevDockerContainer|68.8%|
|main.go|3305|selectDockerByIndex|81.8%|
|main.go|3323|selectDocker|76.9%|
|main.go|3344|loadDockerLogs|62.8%|
|main.go|3742|parseTimestamp|100.0%|
|main.go|3752|removeTimestamp|75.0%|
|main.go|3766|createFilterEditor|7.7%|
|main.go|3802|timestampFilterEditor|3.8%|
|main.go|3859|timestampCheckFormat|0.0%|
|main.go|3880|applyFilterList|100.0%|
|main.go|3948|applyFilter|88.5%|
|main.go|4085|fuzzyFilter|100.0%|
|main.go|4132|regexFilter|100.0%|
|main.go|4146|commandLineFuzzy|65.2%|
|main.go|4181|commandLineRegex|65.2%|
|main.go|4218|commandLineColor|60.0%|
|main.go|4250|mainColor|100.0%|
|main.go|4285|lineColor|100.0%|
|main.go|4314|replaceWordLower|100.0%|
|main.go|4322|containsUser|100.0%|
|main.go|4332|containsPath|100.0%|
|main.go|4342|urlPathColor|100.0%|
|main.go|4370|wordColor|100.0%|
|main.go|5154|updateLogsView|97.6%|
|main.go|5240|viewScrollLogs|78.9%|
|main.go|5282|scrollDownLogs|27.8%|
|main.go|5317|scrollUpLogs|90.9%|
|main.go|5336|pageUpLogs|100.0%|
|main.go|5347|clearFilterEditor|83.3%|
|main.go|5361|clearFilterListEditor|0.0%|
|main.go|5372|updateLogOutput|56.5%|
|main.go|5419|updateLogBackground|66.7%|
|main.go|5475|updateWindowSize|90.0%|
|main.go|5521|updateDelimiter|53.8%|
|main.go|5621|getHotkey|71.4%|
|main.go|5652|setupKeybindings|30.7%|
|main.go|6795|showInterfaceHelp|98.3%|
|main.go|6860|closeHelp|50.0%|
|main.go|6867|showInterfaceInfo|0.0%|
|main.go|6892|closeInfo|0.0%|
|main.go|6900|setCountLogViewUp|94.4%|
|main.go|6936|setCountLogViewDown|94.4%|
|main.go|6971|setFilterModeRight|84.8%|
|main.go|7046|setFilterModeLeft|84.1%|
|main.go|7109|setUnitListRight|82.6%|
|main.go|7144|setUnitListLeft|82.6%|
|main.go|7178|setLogFilesListRight|57.4%|
|main.go|7261|setLogFilesListLeft|57.4%|
|main.go|7339|setContainersListRight|94.1%|
|main.go|7364|setContainersListLeft|94.1%|
|main.go|7390|nextView|85.0%|
|main.go|7568|backView|72.1%|
|main.go|7743|setSelectView|100.0%|
|main.go|7768|quit|100.0%|
# Linux
## Unix File Logs
| Path | Lines | Read | Color |
|------|-------|------|-------|
| /var/log/auth.log | 46 | 1.000003ms | 1.031338ms |
| /var/log/kern.log | 560 | 985.966µs | 4.104404ms |
| /var/log/dpkg.log | 14 | 887.24µs | 99.405µs |
| /var/log/syslog | 1576 | 1.769135ms | 9.232878ms |
| /var/log/apt/term.log | 10 | 967.94µs | 258.915µs |
| /var/log/apt/history.log | 7 | 927.055µs | 62.938µs |
| /var/log/apt/eipp.log.xz | 10061 | 26.937248ms | 14.75551ms |
| /var/log/alternatives.log | 3 | 1.21281ms | 46.417µs |
| /run/utmp | 1 | 17.539082ms | 35.206µs |
| /var/log/dmesg | 610 | 1.010453ms | 1.942624ms |
| /var/log/azure/Microsoft.CPlat.Core.RunCommandLinux/CommandExecution.log | 45 | 1.498296ms | 151.083µs |
| /var/log/azure/run-command/handler.log | 31 | 940.19µs | 247.772µs |
| /var/log/cloud-init-output.log | 84 | 1.332816ms | 284.486µs |
| /var/log/php8.3-fpm.log | 6 | 978.14µs | 37.57µs |
| /var/log/waagent.log | 210 | 914.602µs | 1.366265ms |
| /var/log/wtmp | 1 | 939.829µs | 41.277µs |
| /var/run/utmp | 1 | 896.898µs | 81.341µs |
| /var/log/cloud-init.log | 994 | 1.295946ms | 6.055926ms |
| /opt/hca/logs/hosted-compute-agent.log | 40 | 1.203552ms | 490.278µs |
| /opt/pipx/logs/cmd_2025-09-07_21.36.28.log | 35 | 10.031272ms | 182.826µs |
| /opt/pipx/logs/cmd_2025-09-07_21.36.21.log | 44 | 4.414509ms | 224.093µs |
| /opt/pipx/logs/cmd_2025-09-07_21.36.32.log | 30 | 14.043591ms | 179.034µs |
| /opt/pipx/logs/cmd_2025-09-07_21.33.54.log | 13 | 4.872038ms | 71.318µs |
| /opt/hostedtoolcache/CodeQL/2.23.0/x64/codeql/qlpacks/codeql/java-examples/0.0.0/.codeql/libraries/codeql/java-all/7.6.1/ext/org.scijava.log.model.yml | 19 | 11.217149ms | 109.137µs |
| /opt/hostedtoolcache/CodeQL/2.23.0/x64/codeql/qlpacks/codeql/java-all/7.6.1/ext/org.scijava.log.model.yml | 19 | 11.422537ms | 273.202µs |
| /opt/hostedtoolcache/CodeQL/2.23.0/x64/codeql/qlpacks/codeql/java-queries/1.7.0/.codeql/libraries/codeql/java-all/7.6.1/ext/org.scijava.log.model.yml | 19 | 4.663057ms | 93.607µs |
| /opt/hostedtoolcache/Ruby/3.3.9/x64/lib/ruby/gems/3.3.0/gems/debug-1.9.2/ext/debug/mkmf.log | 12 | 16.828987ms | 50.624µs |
| /opt/hostedtoolcache/Ruby/3.2.9/x64/lib/ruby/gems/3.2.0/gems/rbs-2.8.2/ext/rbs_extension/mkmf.log | 34 | 9.88344ms | 556.611µs |
| /opt/hostedtoolcache/Ruby/3.2.9/x64/lib/ruby/gems/3.2.0/gems/debug-1.7.1/ext/debug/mkmf.log | 11 | 13.727943ms | 57.662µs |
| /opt/hostedtoolcache/Ruby/3.3.9/x64/lib/ruby/gems/3.3.0/gems/rbs-3.4.0/ext/rbs_extension/mkmf.log | 34 | 12.16121ms | 276.875µs |
| /opt/hostedtoolcache/Ruby/3.4.5/x64/lib/ruby/gems/3.4.0/gems/rbs-3.8.0/ext/rbs_extension/mkmf.log | 34 | 7.927667ms | 158.665µs |
| /opt/hostedtoolcache/Ruby/3.4.5/x64/lib/ruby/gems/3.4.0/gems/debug-1.11.0/ext/debug/mkmf.log | 12 | 9.423707ms | 43.423µs |
| /opt/hostedtoolcache/Ruby/3.4.5/x64/lib/ruby/gems/3.4.0/gems/nkf-0.2.0/ext/nkf/mkmf.log | 8 | 4.572276ms | 40.882µs |
| /opt/hostedtoolcache/Ruby/3.4.5/x64/lib/ruby/gems/3.4.0/gems/syslog-0.2.0/ext/syslog/mkmf.log | 165 | 30.953473ms | 1.748888ms |
| /home/runner/actions-runner/cached/_diag/Worker_20250915-105439-utc.log | 4350 | 1.515895ms | 10.879136ms |
| /home/runner/work/lazyjournal/lazyjournal/test.pcapng | 2 | 28.463336ms | 73.529µs |
| /home/runner/work/lazyjournal/lazyjournal/test.pcapng | 2 | 3.339148ms | 53.902µs |
| /home/runner/actions-runner/cached/_diag/pages/a6fb525b-49cf-44fc-9943-75fb83c3876d_c6c223ba-d1f3-5868-a896-6da3c899d6d3_1.log | 451 | 1.050426ms | 1.919303ms |
| /home/runner/actions-runner/cached/_diag/Runner_20250915-105437-utc.log | 203 | 1.07437ms | 808.282µs |
| /home/runner/work/lazyjournal/lazyjournal/test.pcap.gz | 1 | 20.344805ms | 71.144µs |
| /home/runner/work/lazyjournal/lazyjournal/test.pcap.gz | 1 | 3.686769ms | 48.951µs |
| /home/runner/.cache | 1 | 977.852µs | 21.48µs |
| /home/runner/work/lazyjournal/lazyjournal/color.log | 130 | 994.55µs | 165.752µs |
| /home/runner/go/pkg/mod/github.com/!lifailon/lazyjournal@v0.0.0-20250912105952-5558a2ba7ff6/color.log | 130 | 980.455µs | 156.101µs |
| /home/runner/go/pkg/mod/github.com/googleapis/gax-go/v2@v2.15.0/internallog/testdata/envar-error.log | 2 | 920.815µs | 30.075µs |
| /home/runner/go/pkg/mod/github.com/googleapis/gax-go/v2@v2.15.0/internallog/testdata/httpResponse.log | 2 | 899.605µs | 29.925µs |
| /home/runner/go/pkg/mod/github.com/googleapis/gax-go/v2@v2.15.0/internallog/grpclog/testdata/request.log | 2 | 942.835µs | 33.645µs |
| /home/runner/go/pkg/mod/github.com/googleapis/gax-go/v2@v2.15.0/internallog/grpclog/testdata/response.log | 2 | 905.725µs | 60.492µs |
| /home/runner/go/pkg/mod/github.com/googleapis/gax-go/v2@v2.15.0/internallog/testdata/httpResponse.log | 2 | 971.668µs | 38.751µs |
| /home/runner/go/pkg/mod/cloud.google.com/go/compute/metadata@v0.7.0/testdata/httpRequest.log | 2 | 888.042µs | 41.618µs |
| /home/runner/go/pkg/mod/cloud.google.com/go/compute/metadata@v0.7.0/testdata/httpRequest.log | 2 | 923.238µs | 33.613µs |
| /home/runner/go/pkg/mod/github.com/googleapis/gax-go/v2@v2.15.0/internallog/testdata/httpRequest-form.log | 2 | 867.353µs | 30.498µs |
| /home/runner/go/pkg/mod/github.com/googleapis/gax-go/v2@v2.15.0/internallog/testdata/envar-debug.log | 5 | 895.536µs | 31.047µs |
| /home/runner/go/pkg/mod/github.com/googleapis/gax-go/v2@v2.15.0/internallog/testdata/httpRequest-array.log | 2 | 886.459µs | 33.458µs |
| /home/runner/go/pkg/mod/github.com/googleapis/gax-go/v2@v2.15.0/internallog/testdata/envar-info.log | 4 | 898.452µs | 30.865µs |
| /home/runner/go/pkg/mod/github.com/googleapis/gax-go/v2@v2.15.0/internallog/testdata/envar-warn.log | 3 | 889.605µs | 35.966µs |
| /home/runner/go/pkg/mod/golang.org/x/exp@v0.0.0-20240909161429-701f63a606c0/shootout/timing.log | 1255 | 956.46µs | 1.506782ms |
| /home/packer/.cache | 1 | 1.134222ms | 22.342µs |
| /root/.npm/_logs/2025-09-07T21_44_32_560Z-debug-0.log | 20 | 11.984189ms | 78.455µs |
| /home/linuxbrew/.linuxbrew/Homebrew/Library/Homebrew/test/support/fixtures/test.pcap | 1 | 2.356683ms | 33.241µs |
| /home/linuxbrew/.linuxbrew/Homebrew/Library | 1 | 927.867µs | 28.525µs |
| /root/.npm/_logs/2025-09-07T21_23_19_044Z-debug-0.log | 17 | 6.884885ms | 58.178µs |
| /root/.npm/_logs/2025-09-07T21_22_41_868Z-debug-0.log | 9268 | 446.947776ms | 28.409459ms |
| /root/.npm/_logs/2025-09-07T21_23_15_142Z-debug-0.log | 18 | 5.281798ms | 92.749µs |
| /root/.npm/_logs/2025-09-07T21_23_21_198Z-debug-0.log | 29 | 4.509259ms | 73.393µs |
| /root/.npm/_logs/2025-09-07T21_23_19_459Z-debug-0.log | 17 | 4.322056ms | 66.768µs |
| /root/.config/gcloud/logs/2025.09.07/21.15.19.007040.log | 39 | 5.048568ms | 100.583µs |
| /root/.azure/logs/telemetry.log | 25 | 4.666666ms | 105.006µs |
| /root/.azure/commands/2025-09-07.21-08-27.devops.13478.log | 3 | 13.533908ms | 47.844µs |
| /root/.azure/commands/2025-09-07.21-08-19.extension_add.13369.log | 3 | 4.907003ms | 52.593µs |
| /home/linuxbrew/.linuxbrew/Homebrew/Library/Homebrew/vendor/portable-ruby/3.4.5/lib/ruby/gems/3.4.0/gems/msgpack-1.8.0/ext/msgpack/mkmf.log | 245 | 20.830214ms | 3.496549ms |
| /home/linuxbrew/.linuxbrew/Homebrew/Library/Homebrew/vendor/portable-ruby/3.4.5/lib/ruby/gems/3.4.0/gems/msgpack-1.8.0/ext/msgpack/mkmf.log | 245 | 1.09542ms | 2.311952ms |
| /var/log/kern.log | 563 | 1.533317ms | 3.101323ms |
| /home/runner/actions-runner/cached/_diag/Worker_20250915-105439-utc.log | 4353 | 1.547207ms | 11.040623ms |
| /var/log/auth.log | 46 | 1.156104ms | 195.119µs |
| /var/lib/docker/containers/b537018b409e0b0bd7189fc24b089ffe17f769ee5084b1a4a9da5b1f937e0eb2/b537018b409e0b0bd7189fc24b089ffe17f769ee5084b1a4a9da5b1f937e0eb2-json.log | 14 | 925.279µs | 79.97µs |
| /var/lib/docker/containers/db75d917ab97d87c7626a83b463baadc1f8b60a71f56f7146d01f394f95f6c24/db75d917ab97d87c7626a83b463baadc1f8b60a71f56f7146d01f394f95f6c24-json.log | 218 | 1.077727ms | 1.054116ms |
| /opt/hca/logs/hosted-compute-agent.log | 40 | 1.085231ms | 499.961µs |
| /home/runner/actions-runner/cached/_diag/Runner_20250915-105437-utc.log | 203 | 1.238187ms | 451.547µs |
| /home/runner/actions-runner/cached/_diag/pages/a6fb525b-49cf-44fc-9943-75fb83c3876d_c6c223ba-d1f3-5868-a896-6da3c899d6d3_1.log | 451 | 1.244469ms | 1.649988ms |
| /var/log/php8.3-fpm.log | 6 | 999.731µs | 56.563µs |
## Linux journals
| Journal Name | Lines | Read | Color |
|--------------|-------|------|-------|
| boot.automount (inactive/dead) | 2 | 3.523524ms | 36.597µs |
| proc-sys-fs-binfmt_misc.automount (active/running) | 5 | 3.391399ms | 61.325µs |
| dev-disk-azure-resource.device (active/plugged) | 2 | 3.29489ms | 32.678µs |
| dev-disk-azure-resource\x2dpart1.device (active/plugged) | 2 | 3.180642ms | 31.357µs |
| dev-disk-azure-root.device (active/plugged) | 2 | 3.158781ms | 40.117µs |
| dev-disk-azure-root\x2dpart1.device (active/plugged) | 2 | 3.361761ms | 38.329µs |
| dev-disk-azure-root\x2dpart14.device (active/plugged) | 2 | 3.198546ms | 18.265µs |
| dev-disk-azure-root\x2dpart15.device (active/plugged) | 2 | 3.162329ms | 36.714µs |
| dev-disk-azure-root\x2dpart16.device (active/plugged) | 2 | 3.279628ms | 22.362µs |
| dev-disk-by\x2ddiskseq-10.device (active/plugged) | 2 | 3.186641ms | 27.69µs |
| dev-disk-by\x2ddiskseq-10\x2dpart1.device (active/plugged) | 2 | 3.20515ms | 25.666µs |
| dev-disk-by\x2ddiskseq-10\x2dpart14.device (active/plugged) | 2 | 3.168552ms | 28.794µs |
| dev-disk-by\x2ddiskseq-10\x2dpart15.device (active/plugged) | 2 | 3.272655ms | 26.97µs |
| dev-disk-by\x2ddiskseq-10\x2dpart16.device (active/plugged) | 2 | 3.137911ms | 18.535µs |
| dev-disk-by\x2ddiskseq-9.device (active/plugged) | 2 | 3.178659ms | 27.884µs |
| dev-disk-by\x2ddiskseq-9\x2dpart1.device (active/plugged) | 2 | 3.1894ms | 27.519µs |
| dev-disk-by\x2did-scsi\x2d14d534654202020201f0da3e28c696a4eaa6c89d2a36a8d3e.device (active/plugged) | 2 | 3.304056ms | 29.083µs |
| dev-disk-by\x2did-scsi\x2d14d534654202020201f0da3e28c696a4eaa6c89d2a36a8d3e\x2dpart1.device (active/plugged) | 2 | 3.238563ms | 32.752µs |
| dev-disk-by\x2did-scsi\x2d14d534654202020201f0da3e28c696a4eaa6c89d2a36a8d3e\x2dpart14.device (active/plugged) | 2 | 3.204946ms | 38.815µs |
| dev-disk-by\x2did-scsi\x2d14d534654202020201f0da3e28c696a4eaa6c89d2a36a8d3e\x2dpart15.device (active/plugged) | 2 | 3.206662ms | 32.29µs |
| dev-disk-by\x2did-scsi\x2d14d534654202020201f0da3e28c696a4eaa6c89d2a36a8d3e\x2dpart16.device (active/plugged) | 2 | 3.267565ms | 26.349µs |
| dev-disk-by\x2did-scsi\x2d14d53465420202020ce98ebb9f8a8cf4181b3ad24aa1688ae.device (active/plugged) | 2 | 3.309644ms | 26.758µs |
| dev-disk-by\x2did-scsi\x2d14d53465420202020ce98ebb9f8a8cf4181b3ad24aa1688ae\x2dpart1.device (active/plugged) | 2 | 3.248301ms | 29.626µs |
| dev-disk-by\x2did-scsi\x2d3600224801f0da3e28c6989d2a36a8d3e.device (active/plugged) | 2 | 3.271032ms | 54.515µs |
| dev-disk-by\x2did-scsi\x2d3600224801f0da3e28c6989d2a36a8d3e\x2dpart1.device (active/plugged) | 2 | 3.238027ms | 30.336µs |
| dev-disk-by\x2did-scsi\x2d3600224801f0da3e28c6989d2a36a8d3e\x2dpart14.device (active/plugged) | 2 | 3.222123ms | 27.701µs |
| dev-disk-by\x2did-scsi\x2d3600224801f0da3e28c6989d2a36a8d3e\x2dpart15.device (active/plugged) | 2 | 3.261003ms | 36.445µs |
| dev-disk-by\x2did-scsi\x2d3600224801f0da3e28c6989d2a36a8d3e\x2dpart16.device (active/plugged) | 2 | 3.259173ms | 27.438µs |
| dev-disk-by\x2did-scsi\x2d360022480ce98ebb9f8a8ad24aa1688ae.device (active/plugged) | 2 | 3.279547ms | 38.474µs |
| dev-disk-by\x2did-scsi\x2d360022480ce98ebb9f8a8ad24aa1688ae\x2dpart1.device (active/plugged) | 2 | 3.165097ms | 43.107µs |
| dev-disk-by\x2did-wwn\x2d0x600224801f0da3e28c6989d2a36a8d3e.device (active/plugged) | 2 | 3.331084ms | 42.859µs |
| dev-disk-by\x2did-wwn\x2d0x600224801f0da3e28c6989d2a36a8d3e\x2dpart1.device (active/plugged) | 2 | 3.227771ms | 39.008µs |
| dev-disk-by\x2did-wwn\x2d0x600224801f0da3e28c6989d2a36a8d3e\x2dpart14.device (active/plugged) | 2 | 3.275548ms | 129.081µs |
| dev-disk-by\x2did-wwn\x2d0x600224801f0da3e28c6989d2a36a8d3e\x2dpart15.device (active/plugged) | 2 | 3.179971ms | 38.635µs |
| dev-disk-by\x2did-wwn\x2d0x600224801f0da3e28c6989d2a36a8d3e\x2dpart16.device (active/plugged) | 2 | 3.245184ms | 32.007µs |
| dev-disk-by\x2did-wwn\x2d0x60022480ce98ebb9f8a8ad24aa1688ae.device (active/plugged) | 2 | 3.251395ms | 28.337µs |
| dev-disk-by\x2did-wwn\x2d0x60022480ce98ebb9f8a8ad24aa1688ae\x2dpart1.device (active/plugged) | 2 | 3.174231ms | 26.667µs |
| dev-disk-by\x2dlabel-BOOT.device (active/plugged) | 2 | 3.25947ms | 42.269µs |
| dev-disk-by\x2dlabel-cloudimg\x2drootfs.device (active/plugged) | 2 | 3.307919ms | 33.663µs |
| dev-disk-by\x2dlabel-UEFI.device (active/plugged) | 2 | 3.225742ms | 31.395µs |
| dev-disk-by\x2dpartuuid-64581ae8\x2d735c\x2d41bf\x2d8532\x2ddaf393a23636.device (active/plugged) | 2 | 3.217251ms | 27.475µs |
| dev-disk-by\x2dpartuuid-68d2dbe1\x2df487\x2d4b74\x2d97ee\x2d0b9c4ef0d212.device (active/plugged) | 2 | 3.177276ms | 27.928µs |
| dev-disk-by\x2dpartuuid-92675679\x2dfbc2\x2d4e93\x2dbc37\x2d3604088c3831.device (active/plugged) | 2 | 3.208357ms | 29.343µs |
| dev-disk-by\x2dpartuuid-bc746333\x2d01.device (active/plugged) | 2 | 3.203796ms | 27.233µs |
| dev-disk-by\x2dpartuuid-d3dc9ba1\x2dd9d3\x2d453f\x2d87cf\x2dfa434402e039.device (active/plugged) | 2 | 3.149985ms | 27.199µs |
| dev-disk-by\x2dpath-acpi\x2dVMBUS:01\x2dvmbus\x2d00000000000088990000000000000000\x2dlun\x2d0.device (active/plugged) | 2 | 3.225707ms | 35.999µs |
| dev-disk-by\x2dpath-acpi\x2dVMBUS:01\x2dvmbus\x2d00000000000088990000000000000000\x2dlun\x2d0\x2dpart1.device (active/plugged) | 2 | 3.21109ms | 27.821µs |
| dev-disk-by\x2dpath-acpi\x2dVMBUS:01\x2dvmbus\x2d00000000000088990000000000000000\x2dlun\x2d0\x2dpart14.device (active/plugged) | 2 | 3.511694ms | 28.031µs |
| dev-disk-by\x2dpath-acpi\x2dVMBUS:01\x2dvmbus\x2d00000000000088990000000000000000\x2dlun\x2d0\x2dpart15.device (active/plugged) | 2 | 3.202215ms | 30.1µs |
| dev-disk-by\x2dpath-acpi\x2dVMBUS:01\x2dvmbus\x2d00000000000088990000000000000000\x2dlun\x2d0\x2dpart16.device (active/plugged) | 2 | 3.188407ms | 26.925µs |
| dev-disk-by\x2dpath-acpi\x2dVMBUS:01\x2dvmbus\x2d00000000000188990000000000000000\x2dlun\x2d0.device (active/plugged) | 2 | 3.166396ms | 48.495µs |
| dev-disk-by\x2dpath-acpi\x2dVMBUS:01\x2dvmbus\x2d00000000000188990000000000000000\x2dlun\x2d0\x2dpart1.device (active/plugged) | 2 | 3.236635ms | 30.758µs |
| dev-disk-by\x2duuid-112F\x2d1C35.device (active/plugged) | 2 | 3.339819ms | 39.695µs |
| dev-disk-by\x2duuid-81807f0e\x2dbaaf\x2d4da1\x2d96a3\x2d3447a4851403.device (active/plugged) | 2 | 3.160114ms | 46µs |
| dev-disk-by\x2duuid-c1193602\x2dd08f\x2d44fd\x2db457\x2d42b2aaab2d53.device (active/plugged) | 2 | 3.210055ms | 36.631µs |
| dev-disk-by\x2duuid-e9ea2893\x2d12b4\x2d4a6f\x2da1cf\x2decc3dd72b413.device (active/plugged) | 2 | 3.571531ms | 30.37µs |
| dev-disk-cloud-azure_resource.device (active/plugged) | 2 | 3.19667ms | 28.296µs |
| dev-disk-cloud-azure_resource\x2dpart1.device (active/plugged) | 2 | 3.202962ms | 217.415µs |
| dev-disk-cloud-azure_root.device (active/plugged) | 2 | 3.312525ms | 48.005µs |
| dev-disk-cloud-azure_root\x2dpart1.device (active/plugged) | 2 | 3.223133ms | 15.609µs |
| dev-disk-cloud-azure_root\x2dpart14.device (active/plugged) | 2 | 3.268329ms | 34.625µs |
| dev-disk-cloud-azure_root\x2dpart15.device (active/plugged) | 2 | 3.142354ms | 36.294µs |
| dev-disk-cloud-azure_root\x2dpart16.device (active/plugged) | 2 | 3.160964ms | 33.495µs |
| dev-ptp0.device (active/plugged) | 2 | 3.291298ms | 39.306µs |
| dev-ptp_hyperv.device (active/plugged) | 2 | 3.262336ms | 30.537µs |
| dev-rfkill.device (active/plugged) | 2 | 3.207733ms | 37.688µs |
| dev-sda.device (active/plugged) | 2 | 3.216371ms | 35.735µs |
| dev-sda1.device (active/plugged) | 2 | 3.271382ms | 26.762µs |
| dev-sdb.device (active/plugged) | 2 | 3.159143ms | 17.112µs |
| dev-sdb1.device (active/plugged) | 2 | 3.254832ms | 26.898µs |
| dev-sdb14.device (active/plugged) | 2 | 3.280561ms | 18.224µs |
| dev-sdb15.device (active/plugged) | 2 | 3.204776ms | 40.187µs |
| dev-sdb16.device (active/plugged) | 2 | 3.230695ms | 40.831µs |
| dev-ttyprintk.device (active/plugged) | 2 | 3.214442ms | 27.766µs |
| dev-ttyS0.device (active/plugged) | 2 | 3.291561ms | 37.921µs |
| dev-ttyS1.device (active/plugged) | 2 | 3.244158ms | 33.637µs |
| dev-ttyS10.device (active/plugged) | 2 | 3.167254ms | 32.755µs |
| dev-ttyS11.device (active/plugged) | 2 | 3.108745ms | 29.629µs |
| dev-ttyS12.device (active/plugged) | 2 | 3.203115ms | 34.25µs |
| dev-ttyS13.device (active/plugged) | 2 | 3.208184ms | 26.133µs |
| dev-ttyS14.device (active/plugged) | 2 | 3.255383ms | 19.306µs |
| dev-ttyS15.device (active/plugged) | 2 | 3.12746ms | 17.523µs |
| dev-ttyS16.device (active/plugged) | 2 | 3.146258ms | 26.793µs |
| dev-ttyS17.device (active/plugged) | 2 | 3.165451ms | 25.962µs |
| dev-ttyS18.device (active/plugged) | 2 | 3.220534ms | 37.523µs |
| dev-ttyS19.device (active/plugged) | 2 | 3.17579ms | 26.423µs |
| dev-ttyS2.device (active/plugged) | 2 | 3.16315ms | 35.744µs |
| dev-ttyS20.device (active/plugged) | 2 | 3.171353ms | 26.661µs |
| dev-ttyS21.device (active/plugged) | 2 | 3.182386ms | 31.883µs |
| dev-ttyS22.device (active/plugged) | 2 | 3.222878ms | 26.374µs |
| dev-ttyS23.device (active/plugged) | 2 | 3.151465ms | 26.032µs |
| dev-ttyS24.device (active/plugged) | 2 | 3.208394ms | 26.595µs |
| dev-ttyS25.device (active/plugged) | 2 | 3.251728ms | 32.178µs |
| dev-ttyS26.device (active/plugged) | 2 | 3.318472ms | 39.584µs |
| dev-ttyS27.device (active/plugged) | 2 | 3.266732ms | 20.028µs |
| dev-ttyS28.device (active/plugged) | 2 | 3.220147ms | 38.104µs |
| dev-ttyS29.device (active/plugged) | 2 | 3.289064ms | 35.201µs |
| dev-ttyS3.device (active/plugged) | 2 | 3.214132ms | 27.555µs |
| dev-ttyS30.device (active/plugged) | 2 | 3.184059ms | 36.064µs |
| dev-ttyS31.device (active/plugged) | 2 | 3.153532ms | 26.578µs |
| dev-ttyS4.device (active/plugged) | 2 | 3.219077ms | 32.128µs |
| dev-ttyS5.device (active/plugged) | 2 | 3.16239ms | 36.736µs |
| dev-ttyS6.device (active/plugged) | 2 | 3.291881ms | 39.306µs |
| dev-ttyS7.device (active/plugged) | 2 | 3.200419ms | 27.073µs |
| dev-ttyS8.device (active/plugged) | 2 | 3.148723ms | 37.607µs |
| dev-ttyS9.device (active/plugged) | 2 | 3.115334ms | 26.927µs |
| dev-vmbus-hv_kvp.device (active/plugged) | 2 | 3.207844ms | 26.793µs |
| sys-devices-LNXSYSTM:00-LNXSYBUS:00-PNP0A03:00-device:07-VMBUS:01-00000000\x2d0000\x2d8899\x2d0000\x2d000000000000-host0-target0:0:0-0:0:0:0-block-sdb-sdb1.device (active/plugged) | 2 | 3.161277ms | 28.39µs |
| sys-devices-LNXSYSTM:00-LNXSYBUS:00-PNP0A03:00-device:07-VMBUS:01-00000000\x2d0000\x2d8899\x2d0000\x2d000000000000-host0-target0:0:0-0:0:0:0-block-sdb-sdb14.device (active/plugged) | 2 | 3.159076ms | 32.708µs |
| sys-devices-LNXSYSTM:00-LNXSYBUS:00-PNP0A03:00-device:07-VMBUS:01-00000000\x2d0000\x2d8899\x2d0000\x2d000000000000-host0-target0:0:0-0:0:0:0-block-sdb-sdb15.device (active/plugged) | 2 | 3.232413ms | 28.664µs |
| sys-devices-LNXSYSTM:00-LNXSYBUS:00-PNP0A03:00-device:07-VMBUS:01-00000000\x2d0000\x2d8899\x2d0000\x2d000000000000-host0-target0:0:0-0:0:0:0-block-sdb-sdb16.device (active/plugged) | 2 | 3.178766ms | 26.573µs |
| sys-devices-LNXSYSTM:00-LNXSYBUS:00-PNP0A03:00-device:07-VMBUS:01-00000000\x2d0000\x2d8899\x2d0000\x2d000000000000-host0-target0:0:0-0:0:0:0-block-sdb.device (active/plugged) | 2 | 3.179016ms | 26.658µs |
| sys-devices-LNXSYSTM:00-LNXSYBUS:00-PNP0A03:00-device:07-VMBUS:01-00000000\x2d0001\x2d8899\x2d0000\x2d000000000000-host1-target1:0:1-1:0:1:0-block-sda-sda1.device (active/plugged) | 2 | 3.275683ms | 28.962µs |
| sys-devices-LNXSYSTM:00-LNXSYBUS:00-PNP0A03:00-device:07-VMBUS:01-00000000\x2d0001\x2d8899\x2d0000\x2d000000000000-host1-target1:0:1-1:0:1:0-block-sda.device (active/plugged) | 2 | 3.329716ms | 35.033µs |
| sys-devices-LNXSYSTM:00-LNXSYBUS:00-PNP0A03:00-device:07-VMBUS:01-7c1e5225\x2d50d0\x2d7c1e\x2d5225\x2d50d07c1e5225-net-eth0.device (active/plugged) | 2 | 3.216661ms | 28.757µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.10-tty-ttyS10.device (active/plugged) | 2 | 3.244469ms | 27.084µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.11-tty-ttyS11.device (active/plugged) | 2 | 3.277311ms | 29.087µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.12-tty-ttyS12.device (active/plugged) | 2 | 3.226315ms | 48.154µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.13-tty-ttyS13.device (active/plugged) | 2 | 3.219645ms | 27.147µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.14-tty-ttyS14.device (active/plugged) | 2 | 3.427027ms | 24.803µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.15-tty-ttyS15.device (active/plugged) | 2 | 3.185545ms | 18.174µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.16-tty-ttyS16.device (active/plugged) | 2 | 3.243877ms | 27.174µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.17-tty-ttyS17.device (active/plugged) | 2 | 3.270371ms | 26.996µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.18-tty-ttyS18.device (active/plugged) | 2 | 3.263298ms | 32.102µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.19-tty-ttyS19.device (active/plugged) | 2 | 3.312179ms | 27.319µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.2-tty-ttyS2.device (active/plugged) | 2 | 3.271403ms | 31.494µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.20-tty-ttyS20.device (active/plugged) | 2 | 3.297468ms | 39.778µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.21-tty-ttyS21.device (active/plugged) | 2 | 3.270878ms | 31.593µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.22-tty-ttyS22.device (active/plugged) | 2 | 3.326893ms | 34.514µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.23-tty-ttyS23.device (active/plugged) | 2 | 3.20068ms | 37.468µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.24-tty-ttyS24.device (active/plugged) | 2 | 3.265421ms | 33.638µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.25-tty-ttyS25.device (active/plugged) | 2 | 3.173987ms | 29.415µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.26-tty-ttyS26.device (active/plugged) | 2 | 3.278967ms | 26.579µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.27-tty-ttyS27.device (active/plugged) | 2 | 3.243013ms | 48.787µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.28-tty-ttyS28.device (active/plugged) | 2 | 3.236197ms | 19.307µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.29-tty-ttyS29.device (active/plugged) | 2 | 3.232071ms | 27.52µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.3-tty-ttyS3.device (active/plugged) | 2 | 3.287715ms | 42.107µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.30-tty-ttyS30.device (active/plugged) | 2 | 3.212144ms | 27.912µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.31-tty-ttyS31.device (active/plugged) | 2 | 3.18954ms | 32.651µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.4-tty-ttyS4.device (active/plugged) | 2 | 3.259523ms | 28.884µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.5-tty-ttyS5.device (active/plugged) | 2 | 3.155576ms | 26.466µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.6-tty-ttyS6.device (active/plugged) | 2 | 3.186326ms | 31.846µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.7-tty-ttyS7.device (active/plugged) | 2 | 3.183847ms | 26.872µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.8-tty-ttyS8.device (active/plugged) | 2 | 3.205012ms | 20.709µs |
| sys-devices-platform-serial8250-serial8250:0-serial8250:0.9-tty-ttyS9.device (active/plugged) | 2 | 3.164973ms | 28.601µs |
| sys-devices-pnp0-00:03-00:03:0-00:03:0.0-tty-ttyS0.device (active/plugged) | 2 | 3.168373ms | 18.845µs |
| sys-devices-pnp0-00:04-00:04:0-00:04:0.0-tty-ttyS1.device (active/plugged) | 2 | 3.285774ms | 29.4µs |
| sys-devices-virtual-misc-rfkill.device (active/plugged) | 2 | 3.167629ms | 26.917µs |
| sys-devices-virtual-misc-vmbus\x21hv_fcopy.device (inactive/dead) | 2 | 3.177236ms | 28.065µs |
| sys-devices-virtual-misc-vmbus\x21hv_kvp.device (active/plugged) | 2 | 3.297421ms | 38.783µs |
| sys-devices-virtual-misc-vmbus\x21hv_vss.device (inactive/dead) | 2 | 3.22342ms | 31.623µs |
| sys-devices-virtual-net-br\x2d64944087f0a3.device (active/plugged) | 2 | 3.209547ms | 28.068µs |
| sys-devices-virtual-net-docker0.device (active/plugged) | 2 | 3.22176ms | 26.731µs |
| sys-devices-virtual-net-veth773e30b.device (active/plugged) | 2 | 3.200644ms | 27.539µs |
| sys-devices-virtual-net-vethef00491.device (active/plugged) | 2 | 3.237508ms | 37.602µs |
| sys-devices-virtual-ptp-ptp0.device (active/plugged) | 2 | 3.159316ms | 26.717µs |
| sys-devices-virtual-tty-ttyprintk.device (active/plugged) | 2 | 3.192134ms | 27.33µs |
| sys-module-configfs.device (active/plugged) | 2 | 3.201742ms | 28.505µs |
| sys-module-fuse.device (active/plugged) | 2 | 3.19508ms | 27.159µs |
| sys-subsystem-net-devices-br\x2d64944087f0a3.device (active/plugged) | 2 | 3.295898ms | 19.837µs |
| sys-subsystem-net-devices-docker0.device (active/plugged) | 2 | 3.232509ms | 19.076µs |
| sys-subsystem-net-devices-eth0.device (active/plugged) | 2 | 3.184782ms | 18.134µs |
| sys-subsystem-net-devices-veth773e30b.device (active/plugged) | 2 | 3.254238ms | 38.644µs |
| sys-subsystem-net-devices-vethef00491.device (active/plugged) | 2 | 3.314944ms | 29.325µs |
| -.mount (active/mounted) | 2 | 3.216658ms | 36.24µs |
| boot-efi.mount (active/mounted) | 7 | 3.459088ms | 65.439µs |
| boot.mount (active/mounted) | 7 | 3.499759ms | 65.825µs |
| dev-hugepages.mount (active/mounted) | 2 | 3.319246ms | 34.034µs |
| dev-mqueue.mount (active/mounted) | 2 | 3.280409ms | 39.764µs |
| home.mount (inactive/dead) | 2 | 3.241344ms | 33.772µs |
| mnt.mount (active/mounted) | 16 | 3.575923ms | 84.47µs |
| proc-sys-fs-binfmt_misc.mount (active/mounted) | 5 | 3.351022ms | 63.568µs |
| run-credentials-systemd\x2dresolved.service.mount (inactive/dead) | 2 | 3.15378ms | 26.024µs |
| run-credentials-systemd\x2dsysctl.service.mount (inactive/dead) | 2 | 3.24832ms | 28.188µs |
| run-credentials-systemd\x2dsysusers.service.mount (inactive/dead) | 2 | 3.170935ms | 29.31µs |
| run-credentials-systemd\x2dtmpfiles\x2dclean.service.mount (inactive/dead) | 2 | 3.225647ms | 32.126µs |
| run-credentials-systemd\x2dtmpfiles\x2dsetup.service.mount (inactive/dead) | 2 | 3.201602ms | 32.024µs |
| run-credentials-systemd\x2dtmpfiles\x2dsetup\x2ddev.service.mount (inactive/dead) | 2 | 3.238261ms | 37.307µs |
| run-credentials-systemd\x2dtmpfiles\x2dsetup\x2ddev\x2dearly.service.mount (inactive/dead) | 2 | 3.207597ms | 28.59µs |
| run-docker-netns-3d1d3ad384e5.mount (active/mounted) | 2 | 3.282113ms | 26.923µs |
| run-docker-netns-7155b74bedba.mount (active/mounted) | 2 | 3.35202ms | 39.704µs |
| run-user-1001.mount (active/mounted) | 3 | 3.350451ms | 73.177µs |
| sys-fs-fuse-connections.mount (active/mounted) | 3 | 3.409369ms | 58.591µs |
| sys-kernel-config.mount (active/mounted) | 3 | 3.321717ms | 59.602µs |
| sys-kernel-debug.mount (active/mounted) | 2 | 3.301638ms | 27.834µs |
| sys-kernel-tracing.mount (active/mounted) | 2 | 3.305376ms | 32.741µs |
| tmp.mount (inactive/dead) | 2 | 3.158181ms | 44.467µs |
| var-lib-docker-overlay2-108a0195444e756bdd2146a1ef97e12e194f0c922dc1f1f941c57eda233d0fa7-merged.mount (active/mounted) | 2 | 3.268426ms | 28.119µs |
| var-lib-docker-overlay2-d9d39b9a4c5a3a13465497bfb3527e7e83291714c9573a8e3480baedcae7a5f8-merged.mount (active/mounted) | 2 | 3.202694ms | 31.857µs |
| apport-autoreport.path (inactive/dead) | 2 | 3.268548ms | 52.999µs |
| systemd-ask-password-console.path (active/waiting) | 5 | 3.448356ms | 74.227µs |
| systemd-ask-password-plymouth.path (inactive/dead) | 2 | 3.302691ms | 52.969µs |
| systemd-ask-password-wall.path (active/waiting) | 3 | 3.400977ms | 45.449µs |
| tpm-udev.path (inactive/dead) | 2 | 3.329588ms | 51.967µs |
| whoopsie.path (inactive/dead) | 2 | 3.168173ms | 27.578µs |
| docker-b537018b409e0b0bd7189fc24b089ffe17f769ee5084b1a4a9da5b1f937e0eb2.scope (active/running) | 2 | 3.315565ms | 36.669µs |
| docker-db75d917ab97d87c7626a83b463baadc1f8b60a71f56f7146d01f394f95f6c24.scope (active/running) | 2 | 3.248119ms | 30.236µs |
| init.scope (active/running) | 628 | 16.780145ms | 3.772995ms |
| apparmor.service (active/exited) | 7 | 3.593142ms | 89.167µs |
| apport-autoreport.service (inactive/dead) | 2 | 3.308382ms | 34.776µs |
| apport.service (inactive/dead) | 2 | 3.271453ms | 48.023µs |
| apt-daily.service (inactive/dead) | 2 | 3.306638ms | 34.389µs |
| auditd.service (inactive/dead) | 2 | 3.393467ms | 45.124µs |
| blk-availability.service (active/exited) | 7 | 3.426603ms | 111.875µs |
| chrony.service (active/running) | 15 | 3.636326ms | 79.07µs |
| cloud-config.service (active/exited) | 7 | 3.442496ms | 228.297µs |
| cloud-final.service (active/exited) | 13 | 3.64113ms | 98.154µs |
| cloud-init-hotplugd.service (inactive/dead) | 2 | 3.208655ms | 27.333µs |
| cloud-init-local.service (active/exited) | 20 | 3.738547ms | 80.359µs |
| cloud-init.service (active/exited) | 87 | 4.982465ms | 658.585µs |
| connman.service (inactive/dead) | 2 | 3.400083ms | 28.617µs |
| console-screen.service (inactive/dead) | 2 | 3.185389ms | 35.74µs |
| console-setup.service (active/exited) | 3 | 3.312038ms | 39.329µs |
| containerd.service (active/running) | 72 | 4.767222ms | 698.589µs |
| cron.service (active/running) | 12 | 3.568417ms | 115.408µs |
| dbus.service (active/running) | 10 | 3.430962ms | 82.895µs |
| display-manager.service (inactive/dead) | 2 | 3.217482ms | 29.384µs |
| dm-event.service (inactive/dead) | 2 | 3.201061ms | 28.527µs |
| dmesg.service (inactive/dead) | 3 | 3.267732ms | 58.597µs |
| docker.service (active/running) | 24 | 3.715776ms | 298.088µs |
| dpkg-db-backup.service (inactive/dead) | 4 | 3.483508ms | 72.067µs |
| e2scrub_all.service (inactive/dead) | 4 | 3.314217ms | 67.262µs |
| e2scrub_reap.service (inactive/dead) | 4 | 3.292205ms | 71.551µs |
| emergency.service (inactive/dead) | 2 | 3.222511ms | 33.646µs |
| ephemeral-disk-warning.service (active/exited) | 6 | 3.402518ms | 69.786µs |
| fcoe.service (inactive/dead) | 2 | 3.219507ms | 30.365µs |
| finalrd.service (active/exited) | 10 | 3.585831ms | 69.952µs |
| firewalld.service (inactive/dead) | 2 | 3.190815ms | 33.76µs |
| fstrim.service (inactive/dead) | 2 | 3.281902ms | 26.119µs |
| getty-static.service (inactive/dead) | 2 | 3.25547ms | 58.369µs |
| getty@tty1.service (active/running) | 6 | 3.400536ms | 66.614µs |
| grub-common.service (inactive/dead) | 4 | 3.394927ms | 64.316µs |
| grub-initrd-fallback.service (inactive/dead) | 4 | 3.494712ms | 111.697µs |
| haveged.service (active/running) | 15 | 3.694525ms | 86.958µs |
| hosted-compute-agent.service (active/running) | 58 | 4.353645ms | 472.384µs |
| hv-fcopy-daemon.service (inactive/dead) | 2 | 3.48881ms | 62.035µs |
| hv-kvp-daemon.service (active/running) | 8 | 3.575581ms | 81.257µs |
| hv-vss-daemon.service (inactive/dead) | 2 | 3.398077ms | 48.18µs |
| hv_kvp_daemon.service (inactive/dead) | 2 | 3.245945ms | 29.456µs |
| initrd-cleanup.service (inactive/dead) | 2 | 3.25373ms | 28.393µs |
| initrd-parse-etc.service (inactive/dead) | 2 | 3.248713ms | 35.291µs |
| initrd-switch-root.service (inactive/dead) | 2 | 3.230929ms | 46.096µs |
| initrd-udevadm-cleanup-db.service (inactive/dead) | 2 | 3.20087ms | 28.684µs |
| iscsi-shutdown.service (inactive/dead) | 2 | 3.276315ms | 41.999µs |
| iscsid.service (inactive/dead) | 2 | 3.166306ms | 42.029µs |
| kbd.service (inactive/dead) | 2 | 3.257975ms | 49.693µs |
| keyboard-setup.service (active/exited) | 2 | 3.329382ms | 40.496µs |
| kmod-static-nodes.service (active/exited) | 2 | 3.392199ms | 62.287µs |
| ldconfig.service (inactive/dead) | 2 | 3.329591ms | 38.202µs |
| logrotate.service (inactive/dead) | 4 | 3.401035ms | 74.139µs |
| lvm2-activation-early.service (inactive/dead) | 2 | 3.277704ms | 37.729µs |
| lvm2-lvmpolld.service (inactive/dead) | 2 | 3.234183ms | 32.876µs |
| lvm2-monitor.service (active/exited) | 6 | 3.415763ms | 66.171µs |
| man-db.service (inactive/dead) | 2 | 3.146059ms | 28.637µs |
| ModemManager.service (active/running) | 10 | 3.558406ms | 67.906µs |
| modprobe@configfs.service (inactive/dead) | 3 | 3.281663ms | 51.599µs |
| modprobe@dm_mod.service (inactive/dead) | 3 | 3.272441ms | 44.542µs |
| modprobe@drm.service (inactive/dead) | 3 | 3.281412ms | 38.444µs |
| modprobe@efi_pstore.service (inactive/dead) | 3 | 3.380595ms | 40.036µs |
| modprobe@fuse.service (inactive/dead) | 3 | 3.327868ms | 39.575µs |
| modprobe@loop.service (inactive/dead) | 3 | 3.274158ms | 42.919µs |
| modprobe@nvme_fabrics.service (inactive/dead) | 3 | 3.324954ms | 46.997µs |
| motd-news.service (inactive/dead) | 2 | 3.117724ms | 27.867µs |
| multipathd.service (active/running) | 10 | 3.453773ms | 70.948µs |
| netplan-ovs-cleanup.service (inactive/dead) | 4 | 3.433401ms | 74.546µs |
| networkd-dispatcher.service (active/running) | 22 | 3.779918ms | 322.771µs |
| networking.service (inactive/dead) | 2 | 3.416843ms | 35.408µs |
| NetworkManager.service (inactive/dead) | 2 | 3.262659ms | 35.952µs |
| ntp.service (inactive/dead) | 2 | 3.182256ms | 33.384µs |
| ntpsec.service (inactive/dead) | 2 | 3.230674ms | 36.411µs |
| nvmefc-boot-connections.service (inactive/dead) | 2 | 3.2705ms | 48.641µs |
| nvmf-autoconnect.service (inactive/dead) | 4 | 3.377854ms | 73.4µs |
| open-iscsi.service (inactive/dead) | 2 | 3.334016ms | 40.976µs |
| open-vm-tools.service (inactive/dead) | 2 | 3.259994ms | 33.694µs |
| openntpd.service (inactive/dead) | 2 | 3.173509ms | 19.777µs |
| ovsdb-server.service (inactive/dead) | 2 | 3.268655ms | 28.537µs |
| packagekit.service (active/running) | 4 | 3.437434ms | 52.062µs |
| php8.3-fpm.service (active/running) | 7 | 3.542621ms | 72.116µs |
| phpsessionclean.service (inactive/dead) | 4 | 3.301699ms | 41.661µs |
| plymouth-quit-wait.service (active/exited) | 6 | 3.331435ms | 66.992µs |
| plymouth-quit.service (active/exited) | 6 | 3.391227ms | 90.198µs |
| plymouth-read-write.service (active/exited) | 3 | 3.31286ms | 175.702µs |
| plymouth-start.service (inactive/dead) | 2 | 3.498017ms | 58.089µs |
| plymouth-switch-root.service (inactive/dead) | 2 | 3.178155ms | 32.715µs |
| podman-auto-update.service (inactive/dead) | 4 | 3.322335ms | 78.014µs |
| podman-clean-transient.service (inactive/dead) | 5 | 3.440007ms | 50.626µs |
| podman-restart.service (active/exited) | 15 | 3.601931ms | 138.137µs |
| podman.service (inactive/dead) | 11 | 3.499011ms | 86.094µs |
| polkit.service (active/running) | 12 | 3.532849ms | 77.453µs |
| pollinate.service (inactive/dead) | 2 | 3.331505ms | 45.655µs |
| rbdmap.service (inactive/dead) | 2 | 3.238461ms | 30.858µs |
| rc-local.service (inactive/dead) | 2 | 3.202376ms | 27.49µs |
| rescue.service (inactive/dead) | 2 | 3.208136ms | 28.842µs |
| rsyslog.service (active/running) | 12 | 3.523947ms | 326.501µs |
| secureboot-db.service (inactive/dead) | 2 | 3.629664ms | 74.8µs |
| serial-getty@ttyS0.service (active/running) | 6 | 3.385414ms | 65.708µs |
| setvtrgb.service (active/exited) | 3 | 3.358109ms | 62.742µs |
| snapd.apparmor.service (active/exited) | 4 | 3.461954ms | 67.297µs |
| snapd.autoimport.service (inactive/dead) | 2 | 3.326476ms | 59.532µs |
| snapd.core-fixup.service (inactive/dead) | 2 | 3.293033ms | 52.629µs |
| snapd.failure.service (inactive/dead) | 2 | 3.20073ms | 37.59µs |
| snapd.recovery-chooser-trigger.service (inactive/dead) | 2 | 3.273645ms | 54.422µs |
| snapd.seeded.service (active/exited) | 6 | 3.38678ms | 59.946µs |
| snapd.service (inactive/dead) | 13 | 3.451487ms | 80.208µs |
| snapd.snap-repair.service (inactive/dead) | 2 | 3.234814ms | 28.265µs |
| snapd.system-shutdown.service (inactive/dead) | 2 | 3.242927ms | 50.625µs |
| sphinxsearch.service (active/exited) | 8 | 3.466819ms | 78.391µs |
| ssh.service (inactive/dead) | 5 | 3.340197ms | 59.666µs |
| sshd-keygen.service (inactive/dead) | 2 | 3.172515ms | 32.995µs |
| sshd.service (inactive/dead) | 2 | 3.267726ms | 32.749µs |
| ssl-cert.service (inactive/dead) | 2 | 3.227761ms | 46.126µs |
| sysstat-collect.service (inactive/dead) | 4 | 3.471978ms | 67.056µs |
| sysstat-summary.service (inactive/dead) | 2 | 3.195681ms | 28.11µs |
| sysstat.service (active/exited) | 6 | 3.41903ms | 49.001µs |
| systemd-ask-password-console.service (inactive/dead) | 2 | 3.195283ms | 32.664µs |
| systemd-ask-password-plymouth.service (inactive/dead) | 2 | 3.363491ms | 23.374µs |
| systemd-ask-password-wall.service (inactive/dead) | 2 | 3.565222ms | 40.959µs |
| systemd-battery-check.service (inactive/dead) | 2 | 3.178259ms | 40.332µs |
| systemd-binfmt.service (active/exited) | 7 | 3.408058ms | 76.744µs |
| systemd-bsod.service (inactive/dead) | 2 | 3.192073ms | 26.782µs |
| systemd-firstboot.service (inactive/dead) | 2 | 3.284447ms | 45.886µs |
| systemd-fsck-root.service (active/exited) | 6 | 3.460625ms | 64.242µs |
| systemd-fsck@dev-disk-by\x2dlabel-BOOT.service (active/exited) | 7 | 3.394864ms | 73.788µs |
| systemd-fsck@dev-disk-by\x2duuid-112F\x2d1C35.service (active/exited) | 8 | 3.396136ms | 76.083µs |
| systemd-fsck@dev-disk-cloud-azure_resource\x2dpart1.service (active/exited) | 7 | 3.397148ms | 90.933µs |
| systemd-fsckd.service (inactive/dead) | 3 | 3.281338ms | 48.935µs |
| systemd-hibernate-resume.service (inactive/dead) | 2 | 3.159079ms | 28.935µs |
| systemd-hibernate.service (inactive/dead) | 2 | 3.199548ms | 35.695µs |
| systemd-hwdb-update.service (inactive/dead) | 2 | 3.258731ms | 32.571µs |
| systemd-hybrid-sleep.service (inactive/dead) | 2 | 3.173487ms | 32.592µs |
| systemd-initctl.service (inactive/dead) | 2 | 3.199649ms | 28.092µs |
| systemd-journal-catalog-update.service (inactive/dead) | 2 | 3.247918ms | 47.008µs |
| systemd-journal-flush.service (active/exited) | 3 | 3.400674ms | 44.03µs |
| systemd-journald.service (active/running) | 13 | 3.497658ms | 92.616µs |
| systemd-logind.service (active/running) | 14 | 3.504626ms | 191.406µs |
| systemd-machine-id-commit.service (inactive/dead) | 2 | 3.405373ms | 62.852µs |
| systemd-modules-load.service (active/exited) | 7 | 3.411695ms | 89.373µs |
| systemd-networkd-wait-online.service (active/exited) | 6 | 3.566475ms | 70.312µs |
| systemd-networkd.service (active/running) | 35 | 4.036536ms | 121.748µs |
| systemd-oomd.service (inactive/dead) | 2 | 3.184841ms | 33.426µs |
| systemd-pcrmachine.service (inactive/dead) | 2 | 3.224912ms | 29.759µs |
| systemd-pcrphase-initrd.service (inactive/dead) | 2 | 3.156094ms | 35.961µs |
| systemd-pcrphase-sysinit.service (inactive/dead) | 2 | 3.352662ms | 44.704µs |
| systemd-pcrphase.service (inactive/dead) | 2 | 3.266888ms | 39.323µs |
| systemd-pstore.service (inactive/dead) | 2 | 3.188624ms | 38.401µs |
| systemd-quotacheck.service (inactive/dead) | 2 | 3.211621ms | 26.413µs |
| systemd-random-seed.service (active/exited) | 7 | 3.407414ms | 73.097µs |
| systemd-remount-fs.service (active/exited) | 6 | 3.378573ms | 66.004µs |
| systemd-repart.service (inactive/dead) | 2 | 3.248763ms | 54.201µs |
| systemd-resolved.service (active/running) | 21 | 3.785124ms | 125.653µs |
| systemd-rfkill.service (inactive/dead) | 2 | 3.328099ms | 47.018µs |
| systemd-soft-reboot.service (inactive/dead) | 2 | 3.224363ms | 32.961µs |
| systemd-suspend-then-hibernate.service (inactive/dead) | 2 | 3.209697ms | 38.995µs |
| systemd-suspend.service (inactive/dead) | 2 | 3.159974ms | 33.631µs |
| systemd-sysctl.service (active/exited) | 6 | 3.381855ms | 66.982µs |
| systemd-sysext.service (inactive/dead) | 2 | 3.195158ms | 31.391µs |
| systemd-sysusers.service (inactive/dead) | 2 | 3.29632ms | 45.605µs |
| systemd-tmpfiles-clean.service (inactive/dead) | 2 | 3.282584ms | 31.326µs |
| systemd-tmpfiles-setup-dev-early.service (active/exited) | 6 | 3.420963ms | 91.812µs |
| systemd-tmpfiles-setup-dev.service (active/exited) | 6 | 3.414761ms | 53.442µs |
| systemd-tmpfiles-setup.service (active/exited) | 14 | 3.531954ms | 82.359µs |
| systemd-tpm2-setup-early.service (inactive/dead) | 2 | 3.242378ms | 27.853µs |
| systemd-tpm2-setup.service (inactive/dead) | 2 | 3.267348ms | 43.241µs |
| systemd-udev-settle.service (inactive/dead) | 2 | 3.160282ms | 28.296µs |
| systemd-udev-trigger.service (active/exited) | 2 | 3.282644ms | 48.351µs |
| systemd-udevd.service (active/running) | 5 | 3.307977ms | 53.759µs |
| systemd-update-done.service (inactive/dead) | 2 | 3.271904ms | 37.109µs |
| systemd-update-utmp-runlevel.service (inactive/dead) | 4 | 3.283507ms | 63.358µs |
| systemd-update-utmp.service (active/exited) | 7 | 3.332647ms | 66.112µs |
| systemd-user-sessions.service (active/exited) | 7 | 3.438467ms | 77.178µs |
| systemd-vconsole-setup.service (inactive/dead) | 2 | 3.2397ms | 30.598µs |
| tpm-udev.service (inactive/dead) | 2 | 3.158772ms | 27.335µs |
| ua-auto-attach.service (inactive/dead) | 2 | 3.209386ms | 28.79µs |
| ua-reboot-cmds.service (inactive/dead) | 2 | 3.446239ms | 142.597µs |
| ua-timer.service (inactive/dead) | 2 | 3.308602ms | 37.541µs |
| ubuntu-advantage-cloud-id-shim.service (inactive/dead) | 2 | 3.182725ms | 38.317µs |
| ubuntu-advantage.service (inactive/dead) | 7 | 3.376109ms | 79.264µs |
| udisks2.service (active/running) | 10 | 3.518497ms | 80.26µs |
| ufw.service (active/exited) | 3 | 3.353687ms | 48.99µs |
| update-notifier-download.service (inactive/dead) | 2 | 3.234664ms | 34.527µs |
| update-notifier-motd.service (inactive/dead) | 2 | 3.180612ms | 28.873µs |
| user-runtime-dir@1001.service (active/exited) | 7 | 3.464063ms | 64.506µs |
| user@1001.service (active/running) | 50 | 4.565014ms | 180.143µs |
| uuidd.service (inactive/dead) | 2 | 3.162999ms | 30.378µs |
| vgauth.service (inactive/dead) | 2 | 3.279952ms | 51.486µs |
| walinuxagent-network-setup.service (active/exited) | 6 | 3.359928ms | 65.048µs |
| walinuxagent.service (active/running) | 203 | 7.196458ms | 2.290828ms |
| zfs-mount.service (inactive/dead) | 2 | 3.363488ms | 31.474µs |
| -.slice (active/active) | 628 | 16.860926ms | 3.408163ms |
| azure-vmextensions-Microsoft.CPlat.Core.RunCommandLinux.slice (active/active) | 11 | 4.46163ms | 121.484µs |
| azure-vmextensions.slice (active/active) | 2 | 3.465539ms | 38.642µs |
| azure.slice (active/active) | 198 | 7.722009ms | 2.108777ms |
| system-getty.slice (active/active) | 4 | 3.598068ms | 49.339µs |
| system-modprobe.slice (active/active) | 2 | 3.263739ms | 43.354µs |
| system-serial\x2dgetty.slice (active/active) | 2 | 3.320952ms | 35.987µs |
| system-systemd\x2dfsck.slice (active/active) | 7 | 3.415443ms | 57.761µs |
| system.slice (active/active) | 396 | 11.1349ms | 2.498533ms |
| user-1001.slice (active/active) | 47 | 4.663328ms | 172.807µs |
| user.slice (active/active) | 3 | 3.389168ms | 57.51µs |
| apport-forward.socket (inactive/dead) | 2 | 3.444937ms | 68.08µs |
| cloud-init-hotplugd.socket (active/listening) | 5 | 3.471266ms | 65.619µs |
| dbus.socket (active/running) | 2 | 3.423888ms | 32.15µs |
| dm-event.socket (active/listening) | 2 | 3.209166ms | 40.304µs |
| docker.socket (active/running) | 6 | 3.385278ms | 60.211µs |
| iscsid.socket (active/listening) | 5 | 3.296902ms | 53.398µs |
| lvm2-lvmpolld.socket (active/listening) | 3 | 3.260622ms | 39.095µs |
| lxd-installer.socket (active/listening) | 6 | 3.309734ms | 57.135µs |
| multipathd.socket (active/running) | 2 | 3.175403ms | 26.662µs |
| podman.socket (active/listening) | 5 | 3.29672ms | 43.22µs |
| snapd.socket (active/listening) | 6 | 3.450019ms | 68.428µs |
| ssh.socket (active/listening) | 5 | 3.324913ms | 42.724µs |
| syslog.socket (active/running) | 3 | 3.23945ms | 33.281µs |
| systemd-coredump.socket (active/listening) | 3 | 3.283455ms | 41.51µs |
| systemd-fsckd.socket (active/listening) | 2 | 3.127053ms | 28.652µs |
| systemd-initctl.socket (active/listening) | 2 | 3.200009ms | 28.586µs |
| systemd-journald-audit.socket (inactive/dead) | 2 | 3.121391ms | 26.658µs |
| systemd-journald-dev-log.socket (active/running) | 2 | 3.204418ms | 37.027µs |
| systemd-journald.socket (active/running) | 2 | 3.193478ms | 27.188µs |
| systemd-networkd.socket (active/running) | 3 | 3.474855ms | 52.007µs |
| systemd-pcrextend.socket (inactive/dead) | 2 | 3.31264ms | 37.689µs |
| systemd-rfkill.socket (active/listening) | 5 | 3.306558ms | 54.694µs |
| systemd-sysext.socket (active/listening) | 2 | 3.237182ms | 43.608µs |
| systemd-udevd-control.socket (active/running) | 2 | 3.267112ms | 30.208µs |
| systemd-udevd-kernel.socket (active/running) | 2 | 3.124456ms | 17.593µs |
| uuidd.socket (active/listening) | 5 | 3.310716ms | 52.439µs |
| mnt-swapfile.swap (active/active) | 14 | 3.521621ms | 69.999µs |
| basic.target (active/active) | 4 | 3.389984ms | 35.061µs |
| blockdev@dev-disk-by\x2dlabel-BOOT.target (inactive/dead) | 2 | 3.212493ms | 28.11µs |
| blockdev@dev-disk-by\x2duuid-112F\x2d1C35.target (inactive/dead) | 2 | 3.174023ms | 27.008µs |
| blockdev@dev-disk-by\x2duuid-c1193602\x2dd08f\x2d44fd\x2db457\x2d42b2aaab2d53.target (inactive/dead) | 2 | 3.219376ms | 40.298µs |
| blockdev@dev-disk-cloud-azure_resource\x2dpart1.target (inactive/dead) | 2 | 3.23424ms | 27.35µs |
| blockdev@dev-sda1.target (inactive/dead) | 2 | 3.18894ms | 28.096µs |
| blockdev@dev-sdb15.target (inactive/dead) | 2 | 3.180413ms | 27.547µs |
| blockdev@dev-sdb16.target (inactive/dead) | 2 | 3.249183ms | 33.272µs |
| boot-complete.target (active/active) | 4 | 3.291861ms | 61.453µs |
| cloud-config.target (active/active) | 4 | 3.380759ms | 64.244µs |
| cloud-init.target (active/active) | 4 | 3.436749ms | 62.27µs |
| cryptsetup-pre.target (inactive/dead) | 2 | 3.204554ms | 28.935µs |
| cryptsetup.target (active/active) | 4 | 3.702197ms | 52.113µs |
| emergency.target (inactive/dead) | 2 | 3.249388ms | 30.481µs |
| final.target (inactive/dead) | 2 | 3.234103ms | 33.532µs |
| first-boot-complete.target (inactive/dead) | 2 | 3.279858ms | 40.435µs |
| getty-pre.target (active/active) | 4 | 3.287703ms | 41.778µs |
| getty.target (active/active) | 4 | 3.297849ms | 43.405µs |
| graphical.target (active/active) | 4 | 3.274815ms | 52.338µs |
| hibernate.target (inactive/dead) | 2 | 3.176916ms | 28.282µs |
| hybrid-sleep.target (inactive/dead) | 2 | 3.215188ms | 26.692µs |
| initrd-fs.target (inactive/dead) | 2 | 3.151196ms | 26.772µs |
| initrd-root-device.target (inactive/dead) | 2 | 3.199466ms | 29.347µs |
| initrd-root-fs.target (inactive/dead) | 2 | 3.143303ms | 25.826µs |
| initrd-switch-root.target (inactive/dead) | 2 | 3.266224ms | 26.1µs |
| initrd-usr-fs.target (inactive/dead) | 2 | 3.156939ms | 38.43µs |
| initrd.target (inactive/dead) | 2 | 3.176094ms | 27.824µs |
| integritysetup.target (active/active) | 2 | 3.267766ms | 40.876µs |
| local-fs-pre.target (active/active) | 4 | 3.345629ms | 59.627µs |
| local-fs.target (active/active) | 14 | 3.519784ms | 256.759µs |
| multi-user.target (active/active) | 4 | 3.534766ms | 61.581µs |
| network-online.target (active/active) | 14 | 3.576022ms | 119.059µs |
| network-pre.target (active/active) | 4 | 3.311806ms | 38.642µs |
| network.target (active/active) | 14 | 3.478823ms | 101.568µs |
| nss-lookup.target (active/active) | 4 | 3.283555ms | 50.675µs |
| nss-user-lookup.target (inactive/dead) | 2 | 3.21547ms | 31.518µs |
| paths.target (active/active) | 4 | 3.479091ms | 55.418µs |
| remote-cryptsetup.target (inactive/dead) | 2 | 3.160471ms | 29.238µs |
| remote-fs-pre.target (active/active) | 4 | 3.310786ms | 62.733µs |
| remote-fs.target (active/active) | 4 | 3.293276ms | 39.885µs |
| remote-veritysetup.target (inactive/dead) | 2 | 3.133212ms | 35.518µs |
| rescue.target (inactive/dead) | 2 | 3.240092ms | 33.294µs |
| shutdown.target (inactive/dead) | 2 | 3.24332ms | 30.528µs |
| sleep.target (inactive/dead) | 2 | 3.248079ms | 26.448µs |
| slices.target (active/active) | 2 | 3.214276ms | 41.548µs |
| snapd.mounts-pre.target (active/active) | 2 | 3.28616ms | 47.679µs |
| snapd.mounts.target (active/active) | 2 | 3.288426ms | 33.583µs |
| sockets.target (active/active) | 4 | 3.531538ms | 47.941µs |
| soft-reboot.target (inactive/dead) | 2 | 3.263528ms | 29.563µs |
| suspend-then-hibernate.target (inactive/dead) | 2 | 3.239944ms | 32.603µs |
| suspend.target (inactive/dead) | 2 | 3.23283ms | 27.6µs |
| swap.target (active/active) | 12 | 5.076542ms | 93.436µs |
| sysinit.target (active/active) | 4 | 3.539624ms | 54.953µs |
| time-set.target (active/active) | 2 | 3.335993ms | 48.131µs |
| time-sync.target (active/active) | 4 | 3.333709ms | 54.582µs |
| timers.target (active/active) | 4 | 3.355283ms | 49.088µs |
| umount.target (inactive/dead) | 2 | 3.4499ms | 28.633µs |
| veritysetup-pre.target (inactive/dead) | 2 | 3.216618ms | 27.742µs |
| veritysetup.target (active/active) | 2 | 3.287752ms | 54.452µs |
| apport-autoreport.timer (inactive/dead) | 2 | 3.29153ms | 60.253µs |
| dpkg-db-backup.timer (active/waiting) | 5 | 3.382982ms | 54.374µs |
| e2scrub_all.timer (active/waiting) | 5 | 3.382149ms | 56.265µs |
| fstrim.timer (active/waiting) | 5 | 3.315579ms | 63.356µs |
| fwupd-refresh.timer (inactive/dead) | 2 | 3.242619ms | 29.425µs |
| logrotate.timer (active/waiting) | 5 | 3.47169ms | 63.606µs |
| man-db.timer (active/waiting) | 5 | 3.384988ms | 64.007µs |
| motd-news.timer (active/waiting) | 5 | 3.37679ms | 50.517µs |
| phpsessionclean.timer (active/waiting) | 5 | 3.358305ms | 63.865µs |
| podman-auto-update.timer (active/waiting) | 5 | 3.373183ms | 73.457µs |
| snapd.snap-repair.timer (inactive/dead) | 2 | 3.240557ms | 44.895µs |
| sysstat-collect.timer (active/waiting) | 5 | 3.583747ms | 54.903µs |
| sysstat-summary.timer (active/waiting) | 5 | 3.526009ms | 56.87µs |
| systemd-tmpfiles-clean.timer (active/waiting) | 5 | 3.33601ms | 68.88µs |
| ua-timer.timer (inactive/dead) | 2 | 3.256403ms | 36.959µs |
| update-notifier-download.timer (active/waiting) | 5 | 3.416555ms | 82.052µs |
| update-notifier-motd.timer (active/waiting) | 5 | 3.46245ms | 63.925µs |
| ModemManager.service | 10 | 3.700816ms | 70.764µs |
| apparmor.service | 7 | 3.386406ms | 69.332µs |
| apport-autoreport.path | 2 | 3.223806ms | 34.482µs |
| apport-autoreport.timer | 2 | 3.266613ms | 61.044µs |
| apport-forward.socket | 2 | 3.28173ms | 51.176µs |
| azure-vmextensions-Microsoft.CPlat.Core.RunCommandLinux.slice | 11 | 3.429839ms | 80.302µs |
| azure-vmextensions.slice | 2 | 3.277848ms | 36.609µs |
| azure-walinuxagent-logcollector.slice | 2 | 3.325303ms | 35.804µs |
| azure-walinuxagent.slice | 2 | 3.223962ms | 28.874µs |
| basic.target | 4 | 3.339621ms | 48.175µs |
| blk-availability.service | 7 | 3.405139ms | 53.56µs |
| boot-complete.target | 4 | 3.326736ms | 262.825µs |
| boot-efi.mount | 7 | 3.582274ms | 71.09µs |
| boot.mount | 7 | 3.564852ms | 53.989µs |
| chrony.service | 15 | 3.587154ms | 81.102µs |
| cloud-config.service | 7 | 3.435411ms | 68.386µs |
| cloud-config.target | 4 | 3.352975ms | 43.803µs |
| cloud-final.service | 13 | 3.584108ms | 84.467µs |
| cloud-init-hotplugd.socket | 5 | 3.406063ms | 50.965µs |
| cloud-init-local.service | 20 | 3.641808ms | 85.418µs |
| cloud-init.service | 87 | 4.938244ms | 783.717µs |
| cloud-init.target | 4 | 3.374784ms | 69.051µs |
| console-setup.service | 3 | 3.360619ms | 80.952µs |
| containerd.service | 72 | 4.859043ms | 725.47µs |
| cron.service | 12 | 3.539996ms | 150.652µs |
| cryptsetup.target | 4 | 3.282474ms | 76.626µs |
| dbus.service | 10 | 3.46769ms | 91.118µs |
| dbus.socket | 2 | 3.251859ms | 124.62µs |
| dev-disk-by\x2dlabel-BOOT.device | 2 | 3.534136ms | 38.382µs |
| dev-disk-by\x2duuid-112F\x2d1C35.device | 2 | 3.303466ms | 38.011µs |
| dev-disk-cloud-azure_resource\x2dpart1.device | 2 | 3.225246ms | 37.009µs |
| dev-hugepages.mount | 2 | 3.221636ms | 33.182µs |
| dev-mqueue.mount | 2 | 3.242ms | 36.695µs |
| dev-ttyS0.device | 2 | 3.29139ms | 56.569µs |
| dmesg.service | 3 | 3.465576ms | 36.796µs |
| docker-b537018b409e0b0bd7189fc24b089ffe17f769ee5084b1a4a9da5b1f937e0eb2.scope | 2 | 3.235776ms | 48.16µs |
| docker-db75d917ab97d87c7626a83b463baadc1f8b60a71f56f7146d01f394f95f6c24.scope | 2 | 3.304845ms | 29.415µs |
| docker.service | 24 | 3.688513ms | 118.762µs |
| docker.socket | 6 | 3.373723ms | 63.881µs |
| dpkg-db-backup.service | 4 | 3.417299ms | 48.658µs |
| dpkg-db-backup.timer | 5 | 3.366962ms | 67.086µs |
| e2scrub_all.service | 4 | 3.254599ms | 47.671µs |
| e2scrub_all.timer | 5 | 3.347696ms | 53.801µs |
| e2scrub_reap.service | 4 | 3.244059ms | 54.151µs |
| enable_2ed71d3e-6cab-4482-b141-5fb2d9e8f1f7.scope | 12 | 3.403771ms | 75.446µs |
| ephemeral-disk-warning.service | 6 | 3.341444ms | 56.002µs |
| final.target | 2 | 3.335453ms | 33.964µs |
| finalrd.service | 10 | 3.40197ms | 74.096µs |
| first-boot-complete.target | 2 | 3.247077ms | 37.019µs |
| fstrim.timer | 5 | 3.294554ms | 54.392µs |
| getty-pre.target | 4 | 3.295778ms | 40.197µs |
| getty-static.service | 2 | 3.247185ms | 42.91µs |
| getty.target | 4 | 3.269379ms | 38.203µs |
| getty@tty1.service | 6 | 3.550163ms | 75.817µs |
| graphical.target | 4 | 3.273106ms | 38.051µs |
| grub-common.service | 4 | 3.338916ms | 57.598µs |
| grub-initrd-fallback.service | 4 | 3.266181ms | 45.387µs |
| haveged.service | 15 | 3.560342ms | 89.469µs |
| hosted-compute-agent.service | 58 | 4.403231ms | 413.316µs |
| hv-fcopy-daemon.service | 2 | 3.465486ms | 42.409µs |
| hv-kvp-daemon.service | 8 | 3.432814ms | 69.116µs |
| hv-vss-daemon.service | 2 | 3.263085ms | 44.935µs |
| install_a4118e21-8b39-43c3-9d07-6c63ad82b906.scope | 3 | 3.234586ms | 40.055µs |
| integritysetup.target | 2 | 3.229203ms | 35.466µs |
| iscsid.socket | 5 | 3.337619ms | 60.27µs |
| keyboard-setup.service | 2 | 3.235123ms | 33.943µs |
| kmod-static-nodes.service | 2 | 3.191944ms | 35.136µs |
| ldconfig.service | 2 | 3.319505ms | 49.102µs |
| local-fs-pre.target | 4 | 3.330682ms | 43.033µs |
| local-fs.target | 14 | 3.483971ms | 77.665µs |
| logrotate.service | 4 | 3.348217ms | 41.367µs |
| logrotate.timer | 5 | 3.358346ms | 60.724µs |
| lvm2-lvmpolld.socket | 3 | 3.660118ms | 66.198µs |
| lvm2-monitor.service | 6 | 3.500852ms | 82.901µs |
| lxd-installer.socket | 6 | 3.330184ms | 63.317µs |
| man-db.timer | 5 | 3.407829ms | 46.326µs |
| mnt-swapfile.swap | 14 | 3.475546ms | 99.481µs |
| mnt.mount | 16 | 3.632777ms | 85.274µs |
| modprobe@configfs.service | 3 | 3.375536ms | 30.688µs |
| modprobe@dm_mod.service | 3 | 3.256861ms | 39.424µs |
| modprobe@drm.service | 3 | 3.262703ms | 46.219µs |
| modprobe@efi_pstore.service | 3 | 3.264056ms | 44.237µs |
| modprobe@fuse.service | 3 | 3.283293ms | 36.696µs |
| modprobe@loop.service | 3 | 3.28107ms | 38.771µs |
| modprobe@nvme_fabrics.service | 3 | 3.24834ms | 49.601µs |
| motd-news.timer | 5 | 3.413953ms | 61.041µs |
| multi-user.target | 4 | 3.328886ms | 73.79µs |
| multipathd.service | 10 | 3.513093ms | 64.914µs |
| netplan-ovs-cleanup.service | 4 | 3.268275ms | 75.628µs |
| network-online.target | 14 | 3.542356ms | 83.698µs |
| network-pre.target | 4 | 3.30246ms | 41.005µs |
| network.target | 14 | 3.632649ms | 73.921µs |
| networkd-dispatcher.service | 22 | 3.746129ms | 103.689µs |
| nss-lookup.target | 4 | 3.261665ms | 50.242µs |
| nvmefc-boot-connections.service | 2 | 3.366169ms | 48.282µs |
| nvmf-autoconnect.service | 4 | 3.360187ms | 71.146µs |
| open-iscsi.service | 2 | 3.285204ms | 64.21µs |
| open-vm-tools.service | 2 | 3.240253ms | 56.415µs |
| packagekit.service | 4 | 3.28693ms | 58.64µs |
| paths.target | 4 | 3.324811ms | 40.927µs |
| php8.3-fpm.service | 7 | 3.448423ms | 69.598µs |
| phpsessionclean.service | 4 | 3.295366ms | 78.792µs |
| phpsessionclean.timer | 5 | 3.28304ms | 62.22µs |
| plymouth-poweroff.service | 2 | 3.209742ms | 56.115µs |
| plymouth-quit-wait.service | 6 | 3.339742ms | 61.843µs |
| plymouth-quit.service | 6 | 3.334269ms | 60.106µs |
| plymouth-read-write.service | 3 | 3.235063ms | 47.486µs |
| plymouth-start.service | 2 | 3.233824ms | 41.287µs |
| plymouth-switch-root-initramfs.service | 3 | 3.192703ms | 57.302µs |
| podman-auto-update.service | 4 | 3.319082ms | 60.122µs |
| podman-auto-update.timer | 5 | 3.396429ms | 159.613µs |
| podman-clean-transient.service | 5 | 3.600628ms | 66.616µs |
| podman-restart.service | 15 | 3.52016ms | 85.991µs |
| podman.service | 11 | 3.475279ms | 72.394µs |
| podman.socket | 5 | 3.352785ms | 58.189µs |
| polkit.service | 12 | 3.537191ms | 83.953µs |
| pollinate.service | 2 | 3.237596ms | 45.555µs |
| poweroff.target | 2 | 3.207542ms | 40.959µs |
| proc-sys-fs-binfmt_misc.automount | 5 | 3.355742ms | 45.801µs |
| proc-sys-fs-binfmt_misc.mount | 5 | 3.422726ms | 43.822µs |
| remote-fs-pre.target | 4 | 3.393089ms | 56.96µs |
| remote-fs.target | 4 | 3.303638ms | 36.729µs |
| rsyslog.service | 12 | 3.548162ms | 231.149µs |
| run-user-1000.mount | 13 | 3.547498ms | 82.224µs |
| run-user-1001.mount | 3 | 3.278503ms | 41.743µs |
| secureboot-db.service | 2 | 3.241685ms | 39.313µs |
| serial-getty@ttyS0.service | 6 | 3.343423ms | 61.814µs |
| session-1.scope | 10 | 3.380738ms | 75.121µs |
| setvtrgb.service | 3 | 3.245222ms | 38.917µs |
| shutdown.target | 2 | 3.190617ms | 45.085µs |
| slices.target | 2 | 3.290036ms | 19.757µs |
| snapd.apparmor.service | 4 | 3.352804ms | 63.247µs |
| snapd.autoimport.service | 2 | 3.272174ms | 51.797µs |
| snapd.core-fixup.service | 2 | 3.218192ms | 40.606µs |
| snapd.mounts-pre.target | 2 | 3.315561ms | 29.715µs |
| snapd.mounts.target | 2 | 3.248549ms | 45.695µs |
| snapd.recovery-chooser-trigger.service | 2 | 3.330156ms | 77.209µs |
| snapd.seeded.service | 6 | 3.409129ms | 203.481µs |
| snapd.service | 13 | 3.705679ms | 79.185µs |
| snapd.snap-repair.timer | 2 | 3.254941ms | 51.316µs |
| snapd.socket | 6 | 3.345323ms | 62.522µs |
| snapd.system-shutdown.service | 2 | 3.215657ms | 43.732µs |
| sockets.target | 4 | 3.308771ms | 47.103µs |
| sphinxsearch.service | 8 | 3.392007ms | 73.623µs |
| ssh.service | 5 | 3.304304ms | 42.299µs |
| ssh.socket | 5 | 3.325605ms | 42.841µs |
| ssl-cert.service | 2 | 3.248449ms | 39.784µs |
| swap.target | 12 | 3.385114ms | 70.449µs |
| sys-devices-virtual-misc-vmbus\x21hv_kvp.device | 2 | 3.209065ms | 40.195µs |
| sys-fs-fuse-connections.mount | 3 | 3.247687ms | 53.038µs |
| sys-kernel-config.mount | 3 | 3.274422ms | 42.626µs |
| sys-kernel-debug.mount | 2 | 3.284325ms | 31.7µs |
| sys-kernel-tracing.mount | 2 | 3.224514ms | 28.363µs |
| sysinit.target | 4 | 3.400062ms | 41.408µs |
| syslog.socket | 3 | 3.295186ms | 34.633µs |
| sysstat-collect.service | 4 | 3.755048ms | 49.451µs |
| sysstat-collect.timer | 5 | 3.477972ms | 58.69µs |
| sysstat-summary.timer | 5 | 3.348693ms | 50.593µs |
| sysstat.service | 6 | 3.383643ms | 66.344µs |
| system-getty.slice | 4 | 3.341262ms | 36.839µs |
| system-modprobe.slice | 2 | 3.254974ms | 35.847µs |
| system-serial\x2dgetty.slice | 2 | 3.371599ms | 57.723µs |
| system-systemd\x2dfsck.slice | 7 | 3.418066ms | 70.812µs |
| systemd-ask-password-console.path | 5 | 3.517447ms | 109.251µs |
| systemd-ask-password-plymouth.path | 2 | 3.216509ms | 56.486µs |
| systemd-ask-password-wall.path | 3 | 3.261757ms | 51.191µs |
| systemd-binfmt.service | 7 | 3.40849ms | 70.019µs |
| systemd-coredump.socket | 3 | 3.264089ms | 46.44µs |
| systemd-firstboot.service | 2 | 3.279697ms | 40.636µs |
| systemd-fsck-root.service | 6 | 3.343406ms | 69.577µs |
| systemd-fsck@dev-disk-by\x2dlabel-BOOT.service | 7 | 3.337493ms | 83.578µs |
| systemd-fsck@dev-disk-by\x2duuid-112F\x2d1C35.service | 8 | 3.454624ms | 70.219µs |
| systemd-fsck@dev-disk-cloud-azure_resource\x2dpart1.service | 7 | 3.395693ms | 64.011µs |
| systemd-fsckd.service | 3 | 3.327546ms | 61.554µs |
| systemd-hwdb-update.service | 2 | 3.261412ms | 48.891µs |
| systemd-journal-catalog-update.service | 2 | 3.247226ms | 47.349µs |
| systemd-journal-flush.service | 3 | 3.268177ms | 57.966µs |
| systemd-logind.service | 14 | 3.489835ms | 70.879µs |
| systemd-machine-id-commit.service | 2 | 3.295225ms | 54.512µs |
| systemd-modules-load.service | 7 | 3.407728ms | 58.279µs |
| systemd-networkd-wait-online.service | 6 | 3.337765ms | 73.118µs |
| systemd-networkd.service | 35 | 3.955622ms | 105.938µs |
| systemd-networkd.socket | 3 | 3.269235ms | 45.249µs |
| systemd-pcrphase-sysinit.service | 2 | 3.280278ms | 40.936µs |
| systemd-pcrphase.service | 2 | 3.393316ms | 75.905µs |
| systemd-poweroff.service | 3 | 3.268993ms | 53.398µs |
| systemd-pstore.service | 2 | 3.255737ms | 53.119µs |
| systemd-random-seed.service | 7 | 3.401882ms | 80.579µs |
| systemd-remount-fs.service | 6 | 3.325673ms | 71.796µs |
| systemd-repart.service | 2 | 3.281159ms | 38.472µs |
| systemd-resolved.service | 21 | 3.765335ms | 115.195µs |
| systemd-rfkill.socket | 5 | 3.364966ms | 52.338µs |
| systemd-sysctl.service | 6 | 3.353975ms | 62.587µs |
| systemd-sysext.socket | 2 | 3.34536ms | 37.039µs |
| systemd-sysusers.service | 2 | 3.306856ms | 50.667µs |
| systemd-timedated.service | 4 | 3.269719ms | 56.644µs |
| systemd-tmpfiles-clean.timer | 5 | 3.306128ms | 41.736µs |
| systemd-tmpfiles-setup-dev-early.service | 6 | 3.364066ms | 69.319µs |
| systemd-tmpfiles-setup-dev.service | 6 | 3.326855ms | 67.68µs |
| systemd-tmpfiles-setup.service | 14 | 3.559457ms | 73.266µs |
| systemd-tpm2-setup.service | 2 | 3.282665ms | 55.434µs |
| systemd-udev-trigger.service | 2 | 3.211387ms | 37.54µs |
| systemd-udevd.service | 5 | 3.374556ms | 63.232µs |
| systemd-update-done.service | 2 | 3.215083ms | 55.474µs |
| systemd-update-utmp-runlevel.service | 4 | 3.317828ms | 57.649µs |
| systemd-update-utmp.service | 7 | 3.352872ms | 393.637µs |
| systemd-user-sessions.service | 7 | 3.534779ms | 68.184µs |
| time-set.target | 2 | 3.279675ms | 34.134µs |
| time-sync.target | 4 | 3.33968ms | 53.233µs |
| timers.target | 4 | 3.305565ms | 39.554µs |
| tpm-udev.path | 2 | 3.262224ms | 33.002µs |
| ua-reboot-cmds.service | 2 | 3.282679ms | 48.581µs |
| ua-timer.timer | 2 | 3.257113ms | 68.829µs |
| ubuntu-advantage.service | 7 | 3.421664ms | 69.781µs |
| udisks2.service | 10 | 3.451782ms | 71.321µs |
| ufw.service | 3 | 3.284995ms | 37.302µs |
| umount.target | 2 | 3.282014ms | 41.117µs |
| update-notifier-download.timer | 5 | 3.522591ms | 56.47µs |
| update-notifier-motd.timer | 5 | 3.335894ms | 60.096µs |
| user-1000.slice | 30 | 3.806339ms | 122.513µs |
| user-1001.slice | 47 | 4.332476ms | 187.548µs |
| user-runtime-dir@1000.service | 4 | 3.433267ms | 61.452µs |
| user-runtime-dir@1001.service | 7 | 3.367701ms | 65.883µs |
| user.slice | 3 | 3.372941ms | 45.548µs |
| user@1000.service | 26 | 3.733754ms | 105.806µs |
| user@1001.service | 50 | 4.47872ms | 150.884µs |
| uuidd.socket | 5 | 3.404624ms | 45.159µs |
| var-lib-containers-storage-overlay-opaque\x2dbug\x2dcheck341144365-merged.mount | 2 | 3.284917ms | 36.759µs |
| var-lib-containers-storage-overlay.mount | 5 | 3.36053ms | 43.31µs |
| var-lib-docker-overlay2-108a0195444e756bdd2146a1ef97e12e194f0c922dc1f1f941c57eda233d0fa7\x2dinit-merged.mount | 2 | 3.341925ms | 31.388µs |
| var-lib-docker-overlay2-5eabe9eedfaaad49b17336c2ae3dd374520dd777978267ff5995bcf21a707b1d-merged.mount | 2 | 3.282622ms | 37.4µs |
| var-lib-docker-overlay2-5f660ec75f4539f0cac5508298d006800198451ee5698747eb92fb86943af1dd-merged.mount | 2 | 3.243467ms | 36.974µs |
| var-lib-docker-overlay2-5fc39c5d0dbcf70edd73e51ccabc0dabc32a6187235a3595e9d90cc285843336-merged.mount | 2 | 3.419475ms | 35.787µs |
| var-lib-docker-overlay2-6b6efba66c0fbe30f270b607c122cdcd0e110974eb143a838206ce8d8858c3ae-merged.mount | 2 | 3.258987ms | 42.83µs |
| var-lib-docker-overlay2-878aa82e66cfd8a59dee11ff523d997eda361fdd6fe3926d9ac23a3ac3934df3-merged.mount | 2 | 3.237618ms | 34.455µs |
| var-lib-docker-overlay2-b51540693ec8ddd09013d2b47dd06fad0f1d2dc11e19a97dbb572078234431a7-merged.mount | 2 | 3.218335ms | 32.581µs |
| var-lib-docker-overlay2-b9d769d5698d32e72683ab679c50ab0428e343935ac6a2c1ec907a7bb05e0967-merged.mount | 2 | 3.284242ms | 44.313µs |
| var-lib-docker-overlay2-e57aff0561c8632fde00b2c8513ff621d83073057ce0c14bfbd4807ab8e11ab3-merged.mount | 2 | 3.322236ms | 38.743µs |
| var-lib-docker-overlay2-eaa7506e92b1718eefe61bdec4a4764f06dc10e8b4f7931059343c4997f9c6e3-merged.mount | 2 | 3.197754ms | 40.318µs |
| var-lib-docker-overlay2-opaque\x2dbug\x2dcheck3226749766-merged.mount | 2 | 3.30501ms | 32.35µs |
| veritysetup.target | 2 | 3.425764ms | 66.049µs |
| vgauth.service | 2 | 3.191291ms | 153.097µs |
| walinuxagent-network-setup.service | 6 | 3.52129ms | 80.039µs |
| walinuxagent.service | 203 | 7.063957ms | 1.717173ms |
| app.slice | 2 | 3.340599ms | 32.622µs |
| basic.target | 4 | 3.29327ms | 59.226µs |
| dbus.socket | 2 | 3.234418ms | 37.219µs |
| default.target | 2 | 3.08463ms | 45.505µs |
| dirmngr.socket | 2 | 3.14249ms | 47.985µs |
| exit.target | 2 | 3.353986ms | 31.476µs |
| gpg-agent-browser.socket | 2 | 3.149186ms | 16.11µs |
| gpg-agent-extra.socket | 2 | 3.29915ms | 34.908µs |
| gpg-agent-ssh.socket | 2 | 3.226067ms | 30.537µs |
| gpg-agent.socket | 2 | 3.146037ms | 26.046µs |
| keyboxd.socket | 2 | 3.152742ms | 30.855µs |
| launchpadlib-cache-clean.timer | 2 | 3.127866ms | 31.605µs |
| paths.target | 4 | 3.356212ms | 54.782µs |
| pk-debconf-helper.socket | 2 | 3.179683ms | 30.233µs |
| shutdown.target | 2 | 3.266235ms | 30.858µs |
| snapd.session-agent.socket | 2 | 3.186993ms | 18.725µs |
| sockets.target | 4 | 3.252876ms | 43.809µs |
| systemd-exit.service | 2 | 3.201821ms | 27.161µs |
| timers.target | 4 | 3.342925ms | 51.7µs |
| 15.09.2025 10:52:15 - 15.09.2025 10:56:36 | 628 | 11.81116ms | 3.809966ms |
| 07.09.2025 22:09:53 - 07.09.2025 22:10:26 | 7 | 3.89721ms | 75.944µs |
## Containers
| Container Name | Lines | Read | Color |
|----------------|-------|------|-------|
| lazyjournal (running) | 13 | 12.887687ms | 65.848µs |
| pinguem (running) | 217 | 14.33303ms | 250.729µs |
# macOS
## Unix File Logs
| Path | Lines | Read | Color |
|------|-------|------|-------|
| /var/log/DiagnosticMessages/2025.09.15.asl | 46 | 4.697ms | 202.458µs |
| /var/log/wifi.log | 330 | 3.885584ms | 1.490875ms |
| /var/log/com.apple.xpc.launchd/launchd.log | 50001 | 110.483542ms | 100.111917ms |
| /var/log/anka.log | 986 | 10.019833ms | 1.379167ms |
| /var/log/asl/Logs/aslmanager.20250915T105118+00 | 244 | 5.805125ms | 523.709µs |
| /var/log/install.log | 5916 | 34.235959ms | 23.539625ms |
| /var/log/powermanagement/2025.09.15.asl | 10 | 4.924375ms | 251.5µs |
| /var/log/asl/BB.2026.09.30.G80.asl | 23 | 4.551292ms | 263.5µs |
| /var/log/fsck_apfs_error.log | 75 | 3.908ms | 339.292µs |
| /var/log/fsck_apfs.log | 1887 | 5.549292ms | 4.40875ms |
| /var/log/asl/2025.09.15.G80.asl | 43 | 6.299041ms | 387.792µs |
| /var/log/system.log | 320 | 3.823958ms | 1.202ms |
| /var/log/com.apple.xpc.launchd/launchd.log.1 | 8713 | 18.037542ms | 16.742458ms |
| /var/log/com.apple.xpc.launchd/launchd.log.2 | 50001 | 104.631958ms | 90.295417ms |
| /var/log/shutdown_monitor.log | 18 | 6.067875ms | 266.833µs |
| /var/log/DiagnosticMessages/2025.09.11.asl | 836 | 12.606916ms | 1.758958ms |
| /var/log/powermanagement/2025.09.11.asl | 36 | 5.585541ms | 296.625µs |
| /var/log/fsck_hfs.log | 256 | 2.471167ms | 348.792µs |
| /var/log/asl/2025.09.11.G80.asl | 133 | 3.586417ms | 387.666µs |
| /var/log/DiagnosticMessages/2025.09.07.asl | 114 | 4.533166ms | 286.084µs |
| /var/log/powermanagement/2025.09.07.asl | 44 | 5.029417ms | 271.959µs |
# Windows
## Windows File Logs
| Path | Lines | Read | Color |
|------|-------|------|-------|
| C:\Users\runneradmin\AppData\Roaming\test\test.log | 2 | 0s | 0s |
## Windows Event Logs
| Event Name | Lines | Read | Color |
|------------|-------|------|-------|
| Security (22715) | 445246 | 8.3212411s | 475.4073ms |
| SystemDataArchiver: Diagnostic (14255) | 13591 | 5.4793674s | 10.5119ms |
| User Profile Service: Operational (4267) | 0 | 148.5828ms | 0s |
| Windows PowerShell (3894) | 0 | 142.0099ms | 4.218ms |
| Diagnosis-PCW: Operational (2244) | 2244 | 1.1140183s | 40.4712ms |
| Kernel-IO: Operational (2242) | 7199 | 954.5252ms | 15.4722ms |
| ServerManager-MultiMachine: Operational (2091) | 2091 | 983.0286ms | 12.4849ms |
| Shell-Core: AppDefaults (2013) | 1878 | 868.1236ms | 8.4454ms |
| CloudStore: Operational (1999) | 1999 | 1.0152211s | 11.9002ms |
| AppXDeploymentServer: Operational (1859) | 1879 | 711.6757ms | 11.7319ms |
| Microsoft-WindowsAzure-Diagnostics: Heartbeat (1624) | 1643 | 810.9366ms | 3.9722ms |
| WinRM: Operational (1582) | 1570 | 706.7653ms | 18.5164ms |
| Microsoft-WindowsAzure-Diagnostics: GuestAgent (1462) | 1480 | 700.2042ms | 3.7357ms |
| Hyper-V-VmSwitch-Operational (1428) | 4240 | 515.4259ms | 9.1143ms |
| PowerShell: Operational (1031) | 93020 | 993.9404ms | 105.8703ms |
| System (837) | 1121 | 624.0584ms | 2.5959ms |
| Shell-Core: Operational (732) | 401 | 306.9577ms | 11.1933ms |
| WMI-Activity: Operational (507) | 568 | 321.3332ms | 12.7119ms |
| StateRepository: Operational (441) | 339 | 292.1023ms | 3.0335ms |
| VHDMP-Operational (437) | 437 | 362.0558ms | 5.8294ms |
| PowerShellCore: Operational (432) | 89564 | 894.6392ms | 108.187ms |
| GroupPolicy: Operational (410) | 339 | 291.5504ms | 1.239ms |
| Hyper-V-VMMS-Operational (381) | 381 | 319.5155ms | 521.1µs |
| Windows Firewall With Advanced Security: Firewall (369) | 0 | 142.3385ms | 1.9033ms |
| Windows Defender: Operational (312) | 0 | 148.9915ms | 0s |
| LiveId: Operational (276) | 244 | 206.4902ms | 2.4168ms |
| Winlogon: Operational (260) | 170 | 211.6467ms | 522.2µs |
| Ntfs: Operational (254) | 5007 | 317.3752ms | 10.5815ms |
| AppReadiness: Admin (229) | 96 | 204.6254ms | 792.7µs |
| AppModel-Runtime: Admin (221) | 156 | 222.2266ms | 2.8934ms |
| ServerManager-DeploymentProvider: Operational (216) | 199 | 218.9265ms | 1.8145ms |
| Kernel-PnP: Configuration (214) | 759 | 199.5423ms | 1.944ms |
| TerminalServices-RemoteConnectionManager: Operational (187) | 138 | 206.367ms | 1.3419ms |
| DeviceSetupManager: Admin (177) | 84 | 192.9005ms | 2.1371ms |
| Time-Service: Operational (172) | 2953 | 231.0607ms | 8.3841ms |
| Kernel-Cache: Operational (163) | 1808 | 256.0397ms | 7.2546ms |
| Crypto-NCrypt: Operational (157) | 1069 | 229.5053ms | 2.6556ms |
| VolumeSnapshot-Driver: Operational (154) | 700 | 212.9465ms | 12.5842ms |
| Hyper-V-VMMS-Admin (139) | 184 | 236.6532ms | 1.74ms |
| NetworkProfile: Operational (136) | 691 | 211.3405ms | 1.3319ms |
| Application (131) | 307 | 277.643ms | 5.1726ms |
| SmbClient: Connectivity (125) | 540 | 209.5367ms | 8.0346ms |
| PushNotification-Platform: Operational (123) | 51 | 176.2835ms | 1.7437ms |
| Microsoft-WindowsAzure-Status: Plugins (111) | 111 | 198.5762ms | 0s |
| Wcmsvc: Operational (110) | 166 | 181.4674ms | 530.5µs |
| Diagnosis-PLA: Operational (109) | 109 | 193.918ms | 0s |
| TerminalServices-LocalSessionManager: Operational (106) | 71 | 184.2223ms | 1.2471ms |
| ShellCommon-StartLayoutPopulation: Operational (100) | 56 | 167.9586ms | 805.7µs |
| ServerManager-MgmtProvider: Operational (98) | 54 | 178.365ms | 1.8104ms |
| Crypto-DPAPI: Operational (89) | 248 | 174.9206ms | 1.311ms |
| RemoteDesktopServices-RdpCoreTS: Operational (82) | 60 | 178.4877ms | 0s |
| CAPI2: Operational (72) | 72 | 192.7644ms | 521.4µs |
| UniversalTelemetryClient: Operational (70) | 56 | 168.8559ms | 644.1µs |
| SMBServer: Operational (63) | 316 | 172.923ms | 3.557ms |
| Kernel-WHEA: Operational (63) | 70 | 229.7066ms | 0s |
| Microsoft-Client-Licensing-Platform: Admin (62) | 74 | 169.861ms | 520.8µs |
| AppxPackaging: Operational (62) | 30 | 173.7967ms | 666.8µs |
| Host-Network-Service-Admin (62) | 140 | 182.6551ms | 635.2µs |
| Kernel-Boot: Operational (61) | 49 | 174.3794ms | 5.9648ms |
| Privacy-Auditing: Operational (53) | 18 | 155.8584ms | 0s |
| Known Folders API Service (50) | 0 | 139.3007ms | 4.556ms |
| Hyper-V-Guest-Drivers: Admin (49) | 40 | 164.5973ms | 713.9µs |
| Storage-Storport: Operational (41) | 332 | 183.997ms | 2.6038ms |
| CodeIntegrity: Operational (39) | 36 | 158.9732ms | 5.3467ms |
| WindowsUpdateClient: Operational (39) | 39 | 164.5704ms | 0s |
| Partition: Diagnostic (39) | 36 | 216.8321ms | 127.1µs |
| TaskScheduler: Maintenance (32) | 24 | 170.5872ms | 0s |
| StorageSpaces-Driver: Operational (28) | 150 | 158.0987ms | 542.4µs |
| Kernel-PnP: Device Management (28) | 0 | 152.4812ms | 0s |
| User Device Registration: Admin (27) | 0 | 151.4385ms | 0s |
| WebAuthN: Operational (24) | 19 | 169.9291ms | 0s |
| MUI: Operational (24) | 12 | 165.9566ms | 0s |
| DeviceSetupManager: Operational (23) | 19 | 168.0797ms | 0s |
| AAD: Operational (23) | 20 | 170.2385ms | 0s |
| Microsoft-WindowsAzure-Status: GuestAgent (19) | 19 | 169.9142ms | 0s |
| NCSI: Operational (19) | 19 | 164.3957ms | 577.8µs |
| StorageManagement: Operational (19) | 61 | 212.2345ms | 0s |
| Hyper-V-Hypervisor-Admin (18) | 36 | 154.4929ms | 0s |
| UserPnp: DeviceInstall (18) | 12 | 162.446ms | 524.1µs |
| AppReadiness: Operational (18) | 8 | 150.604ms | 0s |
| Store: Operational (17) | 45 | 168.4347ms | 0s |
| HelloForBusiness: Operational (17) | 7 | 163.7016ms | 104.5µs |
| AppXDeployment: Operational (16) | 8 | 163.2185ms | 552.7µs |
| Resource-Exhaustion-Detector: Operational (15) | 13 | 160.4991ms | 0s |
| Kernel-EventTracing: Admin (14) | 14 | 157.6012ms | 1.2352ms |
| KTL: Debug (14) | 14 | 160.4746ms | 596.3µs |
| Containers-BindFlt: Operational (13) | 10 | 153.1896ms | 0s |
| Bits-Client: Operational (13) | 18 | 160.0323ms | 0s |
| Containers-Wcifs: Operational (13) | 10 | 154.2804ms | 0s |
| Ntfs: WHC (13) | 10 | 155.5598ms | 0s |
| Hyper-V-Compute-Operational (9) | 9 | 153.3237ms | 0s |
| Hyper-V-Compute-Admin (9) | 9 | 154.4082ms | 105.2µs |
| ProjFS-Filter: Operational (8) | 8 | 151.7308ms | 122.5µs |
| LanguagePackSetup: Operational (6) | 4 | 175.0881ms | 0s |
| WinINet-Config: ProxyConfigChanged (5) | 4 | 152.4957ms | 0s |
| Security-Mitigations: KernelMode (4) | 0 | 144.8686ms | 0s |
| Kernel-ShimEngine: Operational (4) | 9 | 152.8361ms | 0s |
| Security-SPP-UX-Notifications: ActionCenter (4) | 2 | 151.0779ms | 55.1µs |
| DataIntegrityScan: Admin (4) | 4 | 171.8586ms | 115.9µs |
| WER-PayloadHealth: Operational (4) | 4 | 145.527ms | 135.1µs |
| FileShareShadowCopyProvider: Operational (3) | 3 | 172.1212ms | 0s |
| Visual Studio (3) | 0 | 141.5266ms | 5.4049ms |
| Biometrics: Operational (2) | 2 | 158.4468ms | 0s |
| TZSync: Operational (2) | 2 | 158.301ms | 0s |
| Storsvc: Diagnostic (2) | 2 | 150.9598ms | 0s |
| Diagnosis-DPS: Operational (2) | 2 | 157.3281ms | 0s |
| CertificateServicesClient-Lifecycle-System: Operational (2) | 2 | 156.1829ms | 66.3µs |
| BitLocker: BitLocker Management (2) | 0 | 143.324ms | 0s |
| DeviceManagement-Enterprise-Diagnostics-Provider: Admin (1) | 0 | 144.3334ms | 0s |
| Dhcp-Client: Admin (1) | 0 | 146.8343ms | 113.9µs |
| WFP: Operational (1) | 6 | 152.3268ms | 0s |
| SMBServer: Security (1) | 0 | 147.4601ms | 0s |
| TWinUI: Operational (1) | 0 | 150.3463ms | 5.0874ms |
