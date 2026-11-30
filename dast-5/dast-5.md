## Часть 5. Обертки, persistent mode, libfuzzer и санитайзеры
Помимо фаззинга приложения через "толстый вход" как единого целого (whole application fuzzing), часто используется фаззинг конкретных функций, для чего разрабатываются фаззинг-обертки.
Для увеличения скорости фаззинг-тестирования также используются различные дополнительные инструменты, в том числе [persistent mode AFL++](https://github.com/AFLplusplus/AFLplusplus/blob/stable/instrumentation/README.persistent_mode.md) ([типовой пример использования всех функций persistent mode](https://github.com/AFLplusplus/AFLplusplus/blob/stable/utils/persistent_mode/persistent_demo_new.c))

В ходе выполнения данной части предлагается:
- разработать фаззинг-обертку для выделенной функции, запустить и зафиксировать скорость фаззинга;
- добавить shared memory fuzzing, запустить и зафиксировать скорость фаззинга;
- добавить deferred init, запустить и зафиксировать скорость фаззинга;
- добавить persistent mode, запустить и зафиксировать скорость фаззинга;
- переписать обертку под использование libfuzzer, запустить и зафиксировать скорость фаззинга;
- пересобрать libfuzzer-обертку с использованием AFL++, запустить и зафиксировать скорость фаззинга;
- собрать обертку для AFL++ с ASAN, MSAN, UBSAN и запустить многопоточный фаззинг;
- собрать обертку для libfuzzer с ASAN и UBSAN и запустить фаззинг в несколько потоков.

Важно отметить, что скорость фаззинга не является абсолютным показателем и, очевидно, зависит от множества вещей, в том числе производительности конкретной системы. В данном задании мы используем скорость не как абсолютный показатель качества, а как относительный показатель, сравнивая значения которого между собой можно получить некую информацию об эффективности применяемых методов

Варианты:
1. [nlohmann-json](https://github.com/nlohmann/json), функция parse;
2. [tinyxml2](https://github.com/leethomason/tinyxml2), функция Parse.

Результат сдаётся по [общим правилам](../SUBMISSION.md). В PR должны находиться:

- `submission/submission.json` с вариантом, версией проекта, окружением, командами и скоростью фаззинга на каждой итерации;
- `submission/artifacts/wrappers/` с кодом оберток на каждой итерации;
- отдельный каталог `submission/artifacts/<run>/` для каждого запуска: начальный `input/`, результаты `out/`, журналы `logs/build.txt` и `logs/fuzz.txt`, скриншоты `screenshots/build.png` и `screenshots/fuzzing.png`.

Используйте имена запусков `afl-stdin`, `afl-shmem`, `afl-deferred`, `afl-persistent`,
`libfuzzer`, `afl-libfuzzer`, `afl-parallel` и `libfuzzer-parallel`.
Для AFL++ сохраните полный каталог результатов, включая результаты всех экземпляров
многопоточного запуска. Для libfuzzer сохраните итоговый корпус. На скриншотах должны быть видны
успешная сборка и работа соответствующего фаззера; для многопоточных запусков —
все запущенные экземпляры.

### Обертки
Для фаззинга конкретной функции разрабатывается файл wrapper.cpp, который принимает на вход (через cin) данные от фаззера. Чтобы определить их размер можем воспользоваться `vector`, что не очень оптимально, но подходит для демонстрации.

Здесь и далее в качестве примера используется фаззинг функции `load_buffer()` из проекта [pugixml](https://github.com/zeux/pugixml). Запишем полученные из `cin` данные в `buffer`, который затем передадим на вход функции `load_buffer()`:
```cpp
#include "src/pugixml.hpp"
#include <iostream>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <vector>


int main() {
    std::vector<char> buffer(std::istreambuf_iterator<char>(std::cin), {});
	pugi::xml_document doc;
	doc.load_buffer(buffer.data(), buffer.size());
	return 0;
}
```
Для сборки этой цели необходимо использовать компилятор из состава AFL++:
```shell
afl-clang-lto++ wrapper.cpp src/pugixml.cpp -o wrapper
```

### Shared memory fuzzing
Ускорим фаззинг путем загрузки входных данных из разделяемой памяти, без необходимости чтения cin. Для этого воспользуемся shared memory возможностями AFL++.

Добавим инициализацию разделяемой памяти (`__AFL_FUZZ_INIT()` перед `main()`) и присвоим уже использованным переменным новые значения (`__AFL_FUZZ_TESTCASE_BUF` и `__AFL_FUZZ_TESTCASE_LEN`):
```cpp
[...]

__AFL_FUZZ_INIT();

int main() {
    unsigned char *data = __AFL_FUZZ_TESTCASE_BUF;
    ssize_t size = __AFL_FUZZ_TESTCASE_LEN;
    [...]
    doc.load_buffer(data, size);
    [...]
}
```

### Deferred init
Для ускорения фаззинга можно также отложить момент форка нового процесса. В нашем случае это будет не так полезно, поскольку никакой сложной инициализации перед вызовом функции `load_buffer()` не требуется, но тем не менее добавим указание на момент, до которого можно отложить форк (`__AFL_INIT()`):
```cpp
[...]
int main() {

    __AFL_INIT();

    unsigned char *data = __AFL_FUZZ_TESTCASE_BUF;
    [...]
}
```

### Persistent mode
Наконец, можно разрешить повторять вызов функции большее количество раз без необходимости каждый раз создавать форк процесса. Для этого добавим цикл, вызывающий функцию без форка процесса (`while (__AFL_LOOP(UINT8_MAX))`):
```cpp
[...]

int main() {

    __AFL_INIT();

    unsigned char *data = __AFL_FUZZ_TESTCASE_BUF;

    while (__AFL_LOOP(UINT8_MAX)) {
        ssize_t size = __AFL_FUZZ_TESTCASE_LEN;
        [...]
    }

    return 0;
}
```

### Libfuzzer
Для написания [libfuzzer](https://llvm.org/docs/LibFuzzer.html)-обертки функция `main` заменяется на `extern "C" int LLVMFuzzerTestOneInput(const uint8_t *Data, size_t Size) {...}`:
```cpp
#include "src/pugixml.hpp"
#include <iostream>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

extern "C" int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size){
    pugi::xml_document doc;
    doc.load_buffer(data, size);
    return 0;
}
```

Поскольку libfuzzer является частью проекта LLVM, для сборки такой обертки используется обычный компилятор `clang++` с ключом `-fsanitize=fuzzer`, а фаззинг запускается путем простого исполнения получившегося бинарного файла

### AFL++ & Libfuzzer
Формат оберток libfuzzer по сути является стандартом для фаззинг-оберток, и AFL++ также [умеет с ним работать](https://github.com/AFLplusplus/AFLplusplus/blob/stable/docs/fuzzing_in_depth.md#g-libfuzzer-fuzzer-harnesses-with-llvmfuzzertestoneinput).

Убедитесь в этом, пересобрав libfuzzer-обертку компилятором afl-clang-lto++ с использованием того же ключа `-fsanitize=fuzzer`, а затем запустив фаззинг, как и в предыдущих примерах, с помощью `afl-fuzz`.

### Санитайзеры
[Санитайзеры](https://github.com/google/sanitizers) - инструменты комилятора, помогающие работать с программой (в том числе находить ошибки) с помощью допонительной инструментации. Мы уже использовали санитайзер сбора покрытия в части 3.

В рамках выполнения этого задания нам потребуются следующие санитайзеры:
- [AddressSanitizer (ASAN)](https://github.com/google/sanitizers/wiki/AddressSanitizer) (Для AFL++ - `AFL_USE_ASAN=1`, для libfuzzer - `-fsanitize=address`)
- [LeakSanitizer (LSAN)](https://github.com/google/sanitizers/wiki/AddressSanitizerLeakSanitizer) (Включается вместе с ASAN)
- [MemorySanitizer (MSAN)](https://github.com/google/sanitizers/wiki/MemorySanitizer) (Для AFL++ - `AFL_USE_MSAN=1`, для libfuzzer - `-fsanitize=memory`)
- [UndefinedBehaviorSanitizer (UBSAN)](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) Для AFL++ - `AFL_USE_UBSAN=1`, для libfuzzer - `-fsanitize=undefined`

AFL++ имеет собственные переменные окружения для облегчения использования санитайзеров (см. [selecting sanitizers](https://github.com/AFLplusplus/AFLplusplus/blob/stable/docs/fuzzing_in_depth.md#c-selecting-sanitizers)). Для фаззинга с их помощью соберем отдельные исполняемые файлы под каждый вид санитайзеров (на примере обертки под AFL++ для pugixml из предыдущих разделов):
```shell
afl-clang-lto++ wrapper.cpp src/pugixml.cpp -o wrapper-clear
AFL_USE_ASAN=1 afl-clang-lto++ wrapper.cpp src/pugixml.cpp -o wrapper-asan
AFL_USE_MSAN=1 afl-clang-lto++ wrapper.cpp src/pugixml.cpp -o wrapper-msan
AFL_USE_UBSAN=1 afl-clang-lto++ wrapper.cpp src/pugixml.cpp -o wrapper-ubsan
```

Для фаззинга с помощью libfuzzer соберем исполняемый файл с ASAN и UBSAN (на примере обертки под libfuzzer для pugixml из предыдущих разделов):
```shell
clang++ -fsanitize=fuzzer,address,undefined wrapper.cpp src/pugixml.cpp -o wrapper-libfuzzer
```

### Многопоточный фаззинг
#### Многопоточный фаззинг в AFL++
Для масштабирования фаззинг-тестирования приходится запускать процессы фаззинга используя [все доступные ядра](https://github.com/AFLplusplus/AFLplusplus/blob/stable/docs/fuzzing_in_depth.md#c-using-multiple-cores)

Первый процесс будет основным - master-процессом, для его запуска добавляем к вызову `afl-fuzz` ключ `-M master`. Остальные процессы как правило называют slave-процессами и для них запуска используется ключ `-S <name>`. Главным для того, чтобы фаззеры работали параллельно и могли обмениваться корпусом является общая директория output, указываемая с флагом `-o`.

Запустите многопоточный фаззинг используя собранные с санитайзерами исполняемые файлы, полученные на предыдущем шаге. В результате должны быть запущены:
- master
- slave-clear (второй экземпляр, запущенный на "чистой" обертке)
- slave-asan (экземпляр, запущенный на обертке с ASAN)
- slave-msan (экземпляр, запущенный на обертке с MSAN)
- slave-ubsan (экземпляр, запущенный на обертке с UBSAN)

Если количество ядер не позволяет запустить сразу все указанные процессы, следует запустить мастер-процесс, а затем по очереди каждый из slave-процессов. Проверить свободные ядра можно, например, с помощью утилиты `afl-gotcpu`.

#### Многопоточный фаззинг в libfuzzer
Для запуска многопоточного фаззинга с помощью libfuzzer воспользуемся экспирементальным ключом `-fork=N`, где N-количество потоков, добавив этот ключ к вызову исполняемого файла.

### Сдача задания

Заполните `submission/submission.json` по общему формату.

Вместо общих разделов `build` и `fuzzing` добавьте массив `runs` с записью для
каждого из восьми запусков. В каждой записи укажите `name`, путь к исходнику
`wrapper`, разделы `build` и `fuzzing` с полями из общего формата, включая команды,
рабочие каталоги, пути к артефактам.

Для первых шести запусков добавьте `execs_per_sec` — измеренную скорость фаззинга.
Сравнивайте скорость на одной машине, с одинаковым начальным корпусом и временем
запуска. Пути к артефактам указывайте относительно корня репозитория.

Дополнительно:
- Попробуйте запустить один экземпляр clear-обертки используя [SAND](https://github.com/AFLplusplus/AFLplusplus/blob/stable/docs/SAND.md) с MSAN, UBSAN и ASAN. Оцените скорость работы при таком запуске.

### Итог 5 части
В ходе выполнения заданий 5 части мы научились разрабатывать фаззинг-обертки для тестирования конкретных функций программы, изучили способы ускорения фаззинг-тестирования и рассмотрели сборку с санитайзерами и запуск фаззинга в несколько потоков.

Также мы познакомились с новым фаззером - Libfuzzer, разработали обертку для его запуска и проверили её совместимость с уже известным нам AFL++.
