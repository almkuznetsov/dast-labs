## Часть 6. Воспроизведение CVE-2016-5180 в c-ares
В этой части мы отойдём от синтетических примеров и воспроизведём реальную уязвимость CVE-2016-5180 (Heap Buffer Overflow) в библиотеке c-ares с помощью libFuzzer и AddressSanitizer.

Воспользуемся оберткой из [google/fuzzer-test-suite](https://github.com/google/fuzzer-test-suite/tree/master/c-ares-CVE-2016-5180)
Нужно изучить предложенные там материалы, самостоятельно собрать уязвимую цель, добиться сработки фаззера и проанализировать её.

### Сдача задания

Сдайте работу одним PR по [общим правилам](../SUBMISSION.md). В PR должны быть следующие материалы.

- `submission/submission.json` с `assignment` равным `dast-6`, версией c-ares, URL и полным SHA исходного коммита, окружением, командами и рабочими каталогами сборки и запуска. Поля `variant` и `environment.aflplusplus_version` опустите. В `environment.compiler_version` укажите версию Clang, с которым поставляется libFuzzer.
- `submission/artifacts/input/` с начальным корпусом и `submission/artifacts/out/` с итоговым корпусом в `corpus/` и артефактами libFuzzer, если они появились.
- `submission/artifacts/logs/build.txt` с журналом сборки и `submission/artifacts/logs/fuzz.txt` с журналом запуска. В полях `fuzzing.log` и `fuzzing.stats` укажите путь к `fuzz.txt`, а в `fuzzing.duration_seconds` запишите фактическую длительность запуска.
- `submission/artifacts/screenshots/build.png` с результатом сборки и `submission/artifacts/screenshots/fuzzing.png` с выводом libFuzzer.

Пути к артефактам указывайте относительно корня репозитория.
