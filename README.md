# -unordered_map-unordered_set---
**Цель урока:** Понять, как устроены и работают контейнеры `unordered_map` и `unordered_set`, научиться использовать их с пользовательскими типами данных, правильно определяя для них хеш-функции и операции сравнения.
**Цель урока:** Понять, как устроены и работают контейнеры `unordered_map` и `unordered_set`, научиться использовать их с пользовательскими типами данных, правильно определяя для них хеш-функции и операции сравнения.

---
#### 1. Ключевые термины и определения
*   **`unordered_set`:** Ассоциативный контейнер, хранящий уникальные объекты без определенного порядка. Использует хеш-таблицу для быстрого доступа.
*   **`unordered_map`:** Ассоциативный контейнер, хранящий пары ключ-значение без определенного порядка. Использует хеш-таблицу для быстрого доступа по ключу.
*   **Хешер (Hash Functor):** Класс или структура, переопределяющая оператор `operator()`, который вычисляет хеш (значение типа `size_t`) для объекта. Должен быть указан как шаблонный параметр для `unordered_set`/`unordered_map` при использовании пользовательских типов.
*   **Компаратор (Comparator):** Класс или структура, переопределяющая оператор `operator()`, который определяет порядок или равенство элементов. По умолчанию в `set`/`map` используется `std::less<>` (сравнение через `<`), а в `unordered_set`/`unordered_map` — `std::equal_to<>` (сравнение через `==`).
*   **Корзина (Bucket):** Ячейка в внутреннем массиве хеш-таблицы, в которой хранятся элементы, имеющие одинаковый хеш (или хеши, приведшие к одному индексу).

---
#### 2. Основные концепции и теория
*   **Принцип работы:** `unordered_set` и `unordered_map` хранят элементы в массиве (векторе) "корзин". Хеш-функция преобразует ключ в индекс корзины. В идеале (мало коллизий) доступ к элементу имеет сложность O(1).
*   **Коллизии и их разрешение:** Когда разные ключи попадают в одну корзину (коллизия), контейнер использует специальные алгоритмы (например, метод цепочек) для хранения нескольких элементов в одной корзине. Это может деградировать до O(N) в худшем случае.
*   **Требования к пользовательскому типу для `unordered_set`/`unordered_map`:**
    1.  **Хеш-функция:** Должна быть определена. Либо через специализацию `std::hash<YourType>`, либо через указание собственного класса-хешера в шаблонных параметрах контейнера.
    2.  **Операция сравнения на равенство (`operator==`):** Должна быть определена для типа ключа. Нужна для разрешения коллизий (проверки, тот ли это элемент).
*   **Требования к пользовательскому типу для `set`/`map`:**
    1.  **Операция сравнения (`operator<` или пользовательский компаратор):** Должна быть определена, чтобы контейнер мог построить сбалансированное дерево.
*   **Порядок элементов:** В `unordered_set` и `unordered_map` порядок обхода элементов **произвольный** и может меняться при вставке новых элементов. Он не гарантируется и не зависит от содержимого.
*   **Стандартные хешеры:** В стандартной библиотеке уже есть специализации `std::hash` для встроенных типов (`int`, `size_t`), указателей и стандартных типов (`std::string`, `std::optional`).

---
#### 3. Синтаксис и код

**Определение операции сравнения `==` для пользовательского типа:**
```cpp
class VehiclePlate {
    // ... (поля: letters_, digits_, region_)
private:
    // Вспомогательный метод для представления объекта в виде кортежа
    auto AsTuple() const {
        return std::tie(letters_, digits_, region_);
    }
public:
    // Оператор сравнения на равенство, необходимый для unordered_set
    bool operator==(const VehiclePlate& other) const {
        return AsTuple() == other.AsTuple();
    }
};
```

**Создание собственного класса-хешера:**
```cpp
class VehiclePlateHasher {
public:
    // Оператор (), вычисляющий хеш для объекта VehiclePlate
    size_t operator()(const VehiclePlate& plate) const {
        return static_cast<size_t>(plate.Hash()); // Используем метод Hash() из класса
    }
};
```

**Использование пользовательского типа в `unordered_set` с указанием хешера:**
```cpp
// VehiclePlate - тип элементов, VehiclePlateHasher - класс для вычисления хеша
std::unordered_set<VehiclePlate, VehiclePlateHasher> plate_base;

plate_base.insert({'B','H', 840, 'E', 99});
// ... другие вставки

// Вывод элементов (порядок произвольный!)
for (const auto& plate : plate_base) {
    std::cout << plate << std::endl;
}
```
*Пояснение к коду: Мы явно указываем контейнеру, какую функцию использовать для вычисления хеша наших объектов. Без этого шаблон `std::hash` не знал бы, как обращаться с `VehiclePlate`.*

**Определение операции сравнения `<` для использования в `set`/`map`:**
```cpp
class VehiclePlate {
    // ... (поля и метод AsTuple)
public:
    // Оператор сравнения "меньше", необходимый для set/map
    bool operator<(const VehiclePlate& other) const {
        return AsTuple() < other.AsTuple();
    }
};

// Теперь можно использовать в set и map без указания компаратора
std::set<VehiclePlate> ordered_plate_base;
std::map<VehiclePlate, std::string> plate_to_owner;
```

---
#### 4. Важные заметки и подводные камни
*   **Всегда определяйте `operator==` для `unordered_set`/`unordered_map`.** Без него код не скомпилируется. Контейнер использует его для проверки равенства ключей внутри корзины.
*   **Хеш-функция должна быть эффективной.** Она будет вызываться часто (при каждой вставке, поиске, удалении).
*   **Хеш-функция должна быть равномерной.** Плохая хеш-функция, приводящая к частым коллизиям, сведет на нет преимущества `unordered`-контейнеров.
*   **Порядок элементов не гарантирован.** Не полагайтесь на порядок элементов в `unordered_set` или `unordered_map`. Он может меняться между запусками программы или при изменении контейнера.
*   **Для `set` и `map` требуется только `operator<`.** Стандартные компараторы для упорядоченных контейнеров используют именно его. Остальные операции сравнения (`>`, `<=`, `>=`) могут быть выведены из него.
*   **Компараторы и хешеры должны быть строгими.** Компаратор для упорядоченных контейнеров должен задавать **строгое слабое упорядочение**. Хешер для неупорядоченных контейнеров должен быть константным: для равных объектов (`a == b`) должен возвращать одинаковый хеш. Обратное не обязательно истинно (разные объекты могут иметь одинаковый хеш — это коллизия).

#### Пример.

```cpp
///korep06
#include <array>
#include <cassert>
#include <iomanip>
#include <iostream>
#include <sstream>
#include <string>
#include <tuple>
#include <unordered_map>
#include <vector>

using namespace std;

class VehiclePlate {
private:
    auto AsTuple() const {
        return tie(letters_, digits_, region_);
    }


public:
    bool operator==(const VehiclePlate& other) const {
        return AsTuple() == other.AsTuple();
    }


    VehiclePlate(char l0, char l1, int digits, char l2, int region)
        : letters_{ l0, l1, l2 }
        , digits_(digits)
        , region_(region) {
    }


    string ToString() const {
        ostringstream out;
        out << letters_[0] << letters_[1];

        // чтобы дополнить цифровую часть номера слева нулями
        // до трёх цифр, используем подобные манипуляторы:
        // setfill задаёт символ для заполнения,
        // right задаёт выравнивание по правому краю,
        // setw задаёт минимальное желаемое количество знаков

        out << setfill('0') << right << setw(3) << digits_;
        out << letters_[2] << setw(2) << region_;
        return out.str();
    }


    int Hash() const {
        return digits_;
    }


private:
    array<char, 3> letters_;
    int digits_;
    int region_;
};


ostream& operator<<(ostream& out, VehiclePlate plate) {
    out << plate.ToString();
    return out;
}


class VehiclePlateHasher {
public:
    size_t operator()(const VehiclePlate& plate) const {
        return static_cast<size_t>(hasher_(plate.ToString()));
    }

private:
    hash<string> hasher_;
};


class ParkingCounter {
public:
    // зарегистрировать парковку автомобиля
    void Park(VehiclePlate car) {
        ++car_to_parks_[move(car)];
    }


    // метод возвращает количество зарегистрированных 
    // парковок автомобиля
    int GetCount(const VehiclePlate& car) const {
        auto it = car_to_parks_.find(car);
        if (it != car_to_parks_.end()) {
            return it->second;
        }
        return 0;
    }


    auto& GetAllData() const {
        return car_to_parks_;
    }

private:
    unordered_map<VehiclePlate, int, VehiclePlateHasher> car_to_parks_;
};

int main() {
    ParkingCounter parking;

    parking.Park({ 'B', 'H', 840, 'E', 99 });
    parking.Park({ 'O', 'K', 942, 'K', 78 });
    parking.Park({ 'O', 'K', 942, 'K', 78 });
    parking.Park({ 'O', 'K', 942, 'K', 78 });
    parking.Park({ 'O', 'K', 942, 'K', 78 });
    parking.Park({ 'H', 'E', 968, 'C', 79 });
    parking.Park({ 'T', 'A', 326, 'X', 83 });
    parking.Park({ 'H', 'H', 831, 'P', 116 });
    parking.Park({ 'A', 'P', 831, 'Y', 99 });
    parking.Park({ 'P', 'M', 884, 'K', 23 });
    parking.Park({ 'O', 'C', 34, 'P', 24 });
    parking.Park({ 'M', 'Y', 831, 'M', 43 });
    parking.Park({ 'B', 'P', 831, 'M', 79 });
    parking.Park({ 'O', 'K', 942, 'K', 78 });
    parking.Park({ 'K', 'T', 478, 'P', 49 });
    parking.Park({ 'X', 'P', 850, 'A', 50 });

    assert(parking.GetCount({ 'O', 'K', 942, 'K', 78 }) == 5);
    assert(parking.GetCount({ 'A', 'B', 111, 'C', 99 }) == 0);

    for (const auto& [plate, count] : parking.GetAllData()) {
        cout << plate << " "s << count << endl;
    }
}
```
### Еще один

```cpp
#include <array>
#include <cassert>
#include <chrono>
#include <iomanip>
#include <iostream>
#include <sstream>
#include <string>
#include <tuple>
#include <unordered_map>
#include <vector>

using namespace std;

  
class VehiclePlate {
private:
    auto AsTuple() const {
        return tie(letters_, digits_, region_);
    }

public:

    bool operator==(const VehiclePlate& other) const {
        return AsTuple() == other.AsTuple();
    }


    VehiclePlate(char l0, char l1, int digits, char l2, int region)
        : letters_{l0, l1, l2}
        , digits_(digits)
        , region_(region) {
    }

  
    string ToString() const {
        ostringstream out;
        out << letters_[0] << letters_[1];
  

        // чтобы дополнить цифровую часть номера слева нулями
        // до трёх цифр, используем подобные манипуляторы:
        // setfill задаёт символ для заполнения,
        // right задаёт выравнивание по правому краю,
        // setw задаёт минимальное желаемое количество знаков
        out << setfill('0') << right << setw(3) << digits_;
        out << letters_[2] << setw(2) << region_;
        return out.str();
    }

  

private:
    array<char, 3> letters_;
    int digits_;
    int region_;
};

  
ostream& operator<<(ostream& out, VehiclePlate plate) {
    out << plate.ToString();
    return out;
}

  
class VehiclePlateHasher {
public:
    size_t operator()(const VehiclePlate& plate) const {
        return static_cast<size_t>(hasher_(plate.ToString()));
    }
private:
    hash<string> hasher_;
};


// выбросьте это исключение в случае ошибки парковки
struct ParkingException {};


template <typename Clock>
class Parking {
    // при обращении к типу внутри шаблонного параметра мы обязаны использовать
    // typename; чтобы этого избежать, объявим псевдонимы для нужных типов

    using Duration = typename Clock::duration;
    using TimePoint = typename Clock::time_point;

public:
    Parking(int cost_per_second) : cost_per_second_(cost_per_second) {}


    // запарковать машину с указанным номером
    void Park(VehiclePlate car) {
        auto it = now_parked_.find(car);

        if (it!=now_parked_.end()) {
            throw ParkingException();
        }

        now_parked_[move(car)] = Clock::now();
    }


    // забрать машину с указанным номером
    void Withdraw(const VehiclePlate& car) {
        auto it = now_parked_.find(car);

        if (it== now_parked_.end()) {
            throw ParkingException();
        }

        auto dur = Clock::now() - (it->second);
        complete_parks_[car] += dur;
        now_parked_.erase(it);
    }

  

    // получить счёт за конкретный автомобиль
    int64_t GetCurrentBill(const VehiclePlate& car) const {
        auto current_time = Clock::now();
        int64_t total_time = 0;
        auto complete_it = complete_parks_.find(car);

        if (complete_it != complete_parks_.end()) {
            auto seconds = chrono::duration_cast<chrono::seconds>(complete_it->second).count();
            total_time += seconds;
        }

        auto now_it = now_parked_.find(car);

        if( now_it != now_parked_.end()) {
            auto dur = current_time - (now_it->second);
            auto seconds = chrono::duration_cast<chrono::seconds>(dur).count();
            total_time += seconds;
        }

        return total_time * cost_per_second_;
    }


    // завершить расчётный период
    // те машины, которые находятся на парковке на данный момент, должны
    // остаться на парковке, но отсчёт времени для них начинается с нуля
    unordered_map<VehiclePlate, int64_t, VehiclePlateHasher> EndPeriodAndGetBills() {
        unordered_map<VehiclePlate, int64_t, VehiclePlateHasher> result;
        auto current_time = Clock::now();

        for (auto& [car , duration] : complete_parks_) {
            auto seconds = chrono::duration_cast<chrono::seconds>(duration).count();
            if (seconds > 0) {
                result[car] += seconds * cost_per_second_;
            }
        }

        for (auto& [car , start_time] : now_parked_) {
            auto seconds = chrono::duration_cast<chrono::seconds>(current_time - start_time).count();
            if (seconds > 0) {
                result[car] += seconds * cost_per_second_;
            }
            now_parked_[car] = current_time;
        }

        complete_parks_.clear();
        return result;
    }

  
    auto& GetNowParked() const {
        return now_parked_;
    }

  
    auto& GetCompleteParks() const {
        return complete_parks_;
    }

private:
    int cost_per_second_;
    unordered_map<VehiclePlate, TimePoint, VehiclePlateHasher> now_parked_;
    unordered_map<VehiclePlate, Duration, VehiclePlateHasher> complete_parks_;
};

  

// эти часы удобно использовать для тестирования
// они покажут столько времени, сколько вы задали явно
class TestClock {
public:

    using time_point = chrono::system_clock::time_point;
    using duration = chrono::system_clock::duration;

    static void SetNow(int seconds) {
        current_time_ = seconds;
    }

  
    static time_point now() {
        return start_point_ + chrono::seconds(current_time_);
    }

private:
    inline static time_point start_point_ = chrono::system_clock::now();
    inline static int current_time_ = 0;
};

  
int main() {
    Parking<TestClock> parking(10);
  
    TestClock::SetNow(10);
    parking.Park({'A', 'A', 111, 'A', 99});


    TestClock::SetNow(20);

    parking.Withdraw({'A', 'A', 111, 'A', 99});

    parking.Park({'B', 'B', 222, 'B', 99});

    TestClock::SetNow(40);

    assert(parking.GetCurrentBill({'A', 'A', 111, 'A', 99}) == 100);

    assert(parking.GetCurrentBill({'B', 'B', 222, 'B', 99}) == 200);

    parking.Park({'A', 'A', 111, 'A', 99});

    TestClock::SetNow(50);

    assert(parking.GetCurrentBill({'A', 'A', 111, 'A', 99}) == 200);

    assert(parking.GetCurrentBill({'B', 'B', 222, 'B', 99}) == 300);

    assert(parking.GetCurrentBill({'C', 'C', 333, 'C', 99}) == 0);

    parking.Withdraw({'B', 'B', 222, 'B', 99});

    TestClock::SetNow(70);

    {

        // проверим счёт

        auto bill = parking.EndPeriodAndGetBills();

        // так как внутри макроса используется запятая,

        // нужно заключить его аргумент в дополнительные скобки

        assert((bill

                == unordered_map<VehiclePlate, int64_t, VehiclePlateHasher>{

                   {{'A', 'A', 111, 'A', 99}, 400},

                   {{'B', 'B', 222, 'B', 99}, 300},
               }));
    }


    TestClock::SetNow(80);

    {

        // проверим счёт
        auto bill = parking.EndPeriodAndGetBills();

        // так как внутри макроса используется запятая,
        // нужно заключить его аргумент в дополнительные скобки

        assert((bill == unordered_map<VehiclePlate, int64_t, VehiclePlateHasher>{
                   {{'A', 'A', 111, 'A', 99}, 100},}));
    }

    try {
        parking.Park({'A', 'A', 111, 'A', 99});
        assert(false);
    }

    catch (ParkingException) {

    }
  
    try {
        parking.Withdraw({'B', 'B', 222, 'B', 99});
        assert(false);
    }
    catch (ParkingException) {
    }

    cout << "Success!"s << endl;

}
```
