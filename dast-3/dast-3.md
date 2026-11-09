## Часть 3. Минимизация корпуса и сбор покрытия

В ходе выполнения данной части предлагается:
- минимизировать входной корпус из [части 2](../dast-2/dast-2.md) и уменьшить размер оставшихся его элементов;
- собрать покрытие кода, достигаемое выбранной нами стратегией фаззинга

Результат сдаётся по [общим правилам](../SUBMISSION.md). Дополнительно приложите:

- минимизированный корпус — `submission/artifacts/input-min/`;
- HTML-отчёт покрытия — `submission/artifacts/coverage/html/`;
- скриншоты минимизации и сводки покрытия — `minimization.png` и `coverage.png`
  в `submission/artifacts/screenshots/`.

### Минимизация корпуса
#### Удаление элементов корпуса, не открывающих новые пути
Чтобы [сделать входной корпус уникальным](https://github.com/AFLplusplus/AFLplusplus/blob/stable/docs/fuzzing_in_depth.md#b-making-the-input-corpus-unique) используется утилита `afl-cmin`

Проверим на уникальность корпус, подготовленный нами в ходе выполнения части 2:
```shell
afl-cmin -i input -o input-unique -- ./program [...program's cmdline...] @@
```

#### Минимизация элементов корпуса
Для [уменьшения размера элементов корпуса](https://github.com/AFLplusplus/AFLplusplus/blob/stable/docs/fuzzing_in_depth.md#c-minimizing-all-corpus-files) используется утилита `afl-tmin`, которую необходимо вызывать отдельно для каждого файла

Минимизируем размер одного из полученных на предыдущем шаге файлов (на примере cppcheck из части 2):
```shell
afl-tmin -i input-unique/1.cpp -o input/1.cpp.min -- ./bin/cppcheck @@
```

Самостоятельно проверьте на уникальность подготовленный вами в части 2 корпус из 3 элементов, а затем уменьшите размер оставшихся файлов.
Сделайте скриншот `miniminzation.png` с результатами минимизации.

### Сбор покрытия

Для сбора покрытия воспользуемся средствами сбора покрытия, входящими в проект llvm: https://clang.llvm.org/docs/SourceBasedCodeCoverage.html
В качестве примера используется проект cppcheck

Пересоберем исследуемый в части 2 проект с инструментацией для сбора покрытия:
```shell
CFLAGS="-fprofile-instr-generate -fcoverage-mapping" CXXFLAGS="-fprofile-instr-generate -fcoverage-mapping" CC=clang CXX=clang++ cmake .
CFLAGS="-fprofile-instr-generate -fcoverage-mapping" CXXFLAGS="-fprofile-instr-generate -fcoverage-mapping" CC=clang CXX=clang++ make
```

Определим место хранения файлов, использующихся для сбора покрытия:
```shell
mkdir -p cov
export LLVM_PROFILE_FILE="$(pwd)/cov/run-%p%c.profraw"
```

Затем запустим исследумый проект подавая на вход все наработанные в ходе 5-минутного фаззинг-тестирования файлы:
```shell
./bin/cppcheck $(find "output/default/queue" -type f) 2>&1 > /dev/null
```

Объединим профиль и создадим HTML-отчёт:

```shell
llvm-profdata merge -sparse cov/run-*.profraw -o cov/cppcheck.profdata
llvm-cov show ./bin/cppcheck \
  -instr-profile=cov/cppcheck.profdata \
  -format=html \
  -output-dir=cov/html
```

Сделайте скриншот `coverage.png` сводки покрытия в HTML-отчёте.

### Сдача задания

Добавьте разделы `minimization` и `coverage` с выполненными командами,
рабочими каталогами и путями к минимизированному корпусу и HTML-отчёту.
Пути к артефактам указывайте относительно корня репозитория.

### Итог 3 части
В ходе выполнения задач 3 части мы научились минимизировать входной корпус и собирать покрытие кода.
