# Подсказки к лабораторной №8

Этот файл читать не обязательно. Но если вы пропустили последнюю лекцию или застряли — начните отсюда, а не с вопроса в чате.

Здесь есть ликбез по незнакомым API, разбор того, что от вас хотят в каждом задании, и готовые вспомогательные классы. Готовых решений нет — есть подсказки и объяснения.

---

## 0. Словарь

**Конкурентность** — сколько операций одновременно «в работе». Не путать с параллельностью: параллельность — это сколько ядер занято прямо сейчас. Операция может быть «в работе», но не занимать процессор, потому что ждёт ответ по сети.

**Слот** — разрешение на вход. Семафор на 3 слота означает: внутрь пускаем троих, остальные ждут снаружи, пока кто-то не выйдет.

**Захватить слот** — дождаться разрешения и войти (`WaitAsync`).
**Освободить слот** — выйти и вернуть разрешение (`Release`).

**Критическая секция** — участок кода, который не должен выполняться более чем N операциями одновременно. В задании 3 это отправка платежа, в задании 4 — работа с конкретным соединением.

---

## 1. IDisposable и using

Интерфейс с одним методом `void Dispose()`. Означает: «объект держит ресурс, который надо освободить явно и ровно один раз».

```csharp
public sealed class Resource : IDisposable
{
    public bool IsDisposed { get; private set; }
    public void Dispose() => IsDisposed = true;
}

using var r = new Resource();   // Dispose вызовется в конце области видимости
```

Три правила для задания 4:

1. **Идемпотентность.** Повторный `Dispose()` не бросает исключение и ничего не ломает.
2. **`ObjectDisposedException`.** Обращение к уже освобождённому объекту — ошибка вызывающего. В .NET 8 есть хелпер: `ObjectDisposedException.ThrowIf(IsDisposed, this);`
3. **`Dispose` не умеет ждать.** Он синхронный. Если объект держит асинхронные операции — разбудить или отменить их надо самому.

Подробнее: [Implementing Dispose](https://learn.microsoft.com/dotnet/standard/garbage-collection/implementing-dispose).

---

## 2. Interlocked

`counter++` — это три действия: прочитать, увеличить, записать. Два потока могут потерять одно увеличение. `Interlocked` делает это одной неделимой операцией:

```csharp
int newValue = Interlocked.Increment(ref _counter);   // атомарный ++, возвращает новое значение
Interlocked.Decrement(ref _counter);
Interlocked.Add(ref _total, 5);
```

Читать значение тоже аккуратно: `Volatile.Read(ref _counter)`.

---

## 3. CancellationToken

Отмена в .NET **кооперативная**: никто не убивает вашу задачу силой. Вы сами обязаны проверять токен и передавать его дальше.

```csharp
using var cts = new CancellationTokenSource();
cts.CancelAfter(TimeSpan.FromMilliseconds(500));

await Task.Delay(5000, cts.Token);   // бросит через 500 мс
```

Важные детали:

- `Task.Delay` при отмене бросает **`TaskCanceledException`**, который наследуется от `OperationCanceledException`. Ловить и проверять в тестах надо базовый тип.
- Токен, отменённый **до** входа в метод, — это тоже отмена, а не «повезло, проскочили».
- Связать два токена: `CancellationTokenSource.CreateLinkedTokenSource(a, b)`.
- Если вы поймали отмену и проглотили — вызывающий никогда не узнает, что операция не выполнена. В этой лабораторной отмена должна лететь наружу.

---

## 4. TaskCompletionSource (для бонуса)

Способ сделать `Task` из чего угодно, например из колбэка. Вы сами решаете, когда задача завершится:

```csharp
var tcs = new TaskCompletionSource<int>(TaskCreationOptions.RunContinuationsAsynchronously);
tcs.TrySetResult(42);
tcs.TrySetCanceled();
tcs.TrySetException(ex);
```

Почему `TrySet...`, а не `Set...`? Подумайте, что будет, если задачу уже завершил кто-то другой — например, отмена и выдача соединения случились одновременно.

Про `RunContinuationsAsynchronously`: без этого флага продолжение ожидающего выполнится **синхронно на том потоке, который вызвал `TrySetResult`**. То есть ваш `Release` внезапно начнёт выполнять чужую работу.

---

## 5. ConcurrencyMeter

**Это не класс из .NET.** Это наша самоделка, её нет в документации. Можно написать свою (это 10 строк), а можно взять готовую ниже.

**Зачем он нужен.** В задании 3 требуется доказать, что одновременно обрабатывается не больше 3 платежей. Чем это измерять?

- ID потока не подходит: после `await` продолжение может уехать на другой поток, а две операции могут выполниться на одном. Номер потока не считает операции.
- Секундомер подходит плохо: «уложилось за 4 секунды» — косвенный признак, который зависит от машины.

Самый прямой способ — счётчик: вошли в секцию → `+1`, вышли → `-1`, и запоминаем максимум.

```csharp
public sealed class ConcurrencyMeter
{
    private int _current;                       // сколько сейчас внутри
    private int _max;                           // максимум за всё время
    private readonly object _maxLock = new();

    public int Current => Volatile.Read(ref _current);

    public int Max
    {
        get { lock (_maxLock) return _max; }
    }

    /// Вызвать сразу после входа в защищённую секцию.
    public void Enter()
    {
        int now = Interlocked.Increment(ref _current);
        lock (_maxLock)
        {
            if (now > _max) _max = now;
        }
    }

    /// Вызвать в finally при выходе из секции.
    public void Exit() => Interlocked.Decrement(ref _current);
}
```

Почему счётчик на `Interlocked`, а максимум под `lock`: «сравнить текущий максимум и обновить его» — составное действие, одной атомарной операцией не выражается.

---

## 6. Подсказки по заданиям

### Задание 2

Обе операции независимы — значит, их надо **запустить**, а потом дождаться вместе.

Как проверить одновременность: пусть симуляторы пишут события «start» и «finish» в потокобезопасную коллекцию (колбэк можно в конструктор запихнуть). Оба «start» обязаны оказаться в логе раньше первого «finish». Это не зависит от миллисекунд вообще.

Тонкость: `await` пробрасывает лишь первое исключение, остальные лежат в `task.Exception`.

### Задание 3 — что вообще от вас хотят

**Сценарий, который должен получиться.** Вы зовёте `ProcessPaymentAsync` 10 раз одновременно. Внутри шлюза в этот момент обрабатываются 3 платежа, остальные 7 стоят в очереди на семафоре. Через секунду первые три заканчивают, входят следующие три. И так далее.

Методы `SendEmailAsync` и `SendPushAsync` можно сделать виртуальными для удобства тестирования

**Три вещи, которые нужно сделать:**

1. **Ограничить вход.** Семафор на 3 слота внутри шлюза. Захватываем перед обработкой, освобождаем после — при любом исходе: успех, исключение, отмена.

2. **Дать тесту возможность это проверить.** Шлюз должен уметь сообщить наружу, сколько платежей он обрабатывал одновременно. Например, публичное свойство `MaxConcurrent`, или счётчик, переданный через конструктор. Без этого ваш тест ничего не проверит — он просто вызовет метод 10 раз и увидит, что все вернулись.

3. **Не потерять слот при отмене.** Если платёж отменили, слот обязан вернуться, иначе следующий вызов будет ждать вечно.

**Куда ставить счётчик.** Вот это главное. Скелет:

```csharp
public sealed class PaymentGateway
{
    private readonly SemaphoreSlim _throttler = new(3, 3);
    private readonly ConcurrencyMeter _meter = new();
    private readonly int _processingMs;

    public PaymentGateway(int processingMs = 1000) => _processingMs = processingMs;

    public int MaxConcurrent => _meter.Max;

    // 1. Асинхронно дождаться свободного слота.
    // 2. Вернуть слот — при любом исходе.
    public async Task ProcessPaymentAsync(decimal amount, CancellationToken ct = default)
    {
        try
        {
            _meter.Enter();                       // мы внутри секции — считаем
            await Task.Delay(_processingMs, ct);
        }
        finally
        {
            _meter.Exit();
        }
    }
}
```

**Как НЕ надо измерять:**

```csharp
// НЕПРАВИЛЬНО: счётчик в тесте, вокруг вызова
Interlocked.Increment(ref inFlight);
await gateway.ProcessPaymentAsync(100m);
Interlocked.Decrement(ref inFlight);
```

Так вы измеряете число отправленных вызовов, **включая стоящие в очереди**. Получится 10, а не 3, и тест не проверит ничего. Считать надо внутри защищённой секции, то есть внутри шлюза.

**Почему в тесте `== 3`, а не `<= 3`.** Шлюз с лимитом 1 тоже пройдёт проверку «не больше 3». Равенство доказывает, что лимит именно 3 и что он реально используется.

**Как проверить, что слот не утёк.** Два способа:

- отдать наружу `AvailableSlots => _throttler.CurrentCount` и после отмены проверить, что там снова 3;
- поведенчески: после отменённого платежа запустить 3 платежа по 200 мс и замерить общее время. Если все слоты на месте — примерно 200 мс, если один утёк — две волны, примерно 400 мс. Границу берите с запасом, например 350 мс.

### Задание 4

**Слот и соединение — разные сущности.** Семафор считает *права взять*, коллекция хранит *сами объекты*. Считать их надо отдельно: семафор на `maxSize`, свободные соединения в `ConcurrentQueue` или `ConcurrentStack`.

Рабочая схема `AcquireAsync`: дождаться слота → достать соединение из свободных → вернуть его.
Рабочая схема `Release`: положить соединение в свободные → отпустить слот.

**Порядок в `Release` важен.** Сначала кладём, потом отпускаем. Если наоборот — разбуженный ожидающий успеет поискать свободное соединение раньше, чем мы его положили, и не найдёт ничего. Это хороший вопрос самому себе: «что будет, если поменять эти две строки местами?»

**Про `Dispose`.** Не рассчитывайте, что `Dispose()` семафора сам разбудит ожидающих. Если хотите будить — заведите собственный `CancellationTokenSource`, отменяйте его в `Dispose` и связывайте с токеном вызывающего через `CreateLinkedTokenSource`. Тогда в `catch` вы различите три случая: пул закрыли, отменил пользователь, истёк таймаут.

После `Dispose` не вызывайте `Release()` у семафора — он уже освобождён.

**Про двойной `Release`.** Подумайте, что произойдёт, если одно соединение вернут дважды: оно окажется в очереди в двух экземплярах и уедет двум арендаторам. Защищаться или нет — решайте сами, но будьте готовы объяснить.

Хотите сделать утечки наблюдаемыми в тестах — вынесите создание соединения в фабрику, передаваемую в конструктор. Необязательно, но это хороший приём тестируемости.

---

## 7. Как писать тесты, чтобы они были стабильны и предсказуемы

1. **Никогда не сравнивайте время точно.** `Assert.That(ms, Is.EqualTo(800))` — гарантированный красный тест на загруженной машине. Проверяете что заняло меньше верхней границы с небольшим запасом
2. **Структурные проверки лучше таймингов.** «Оба старта раньше первого финиша» и «максимум одновременных равен 3» стабилен. «Уложилось за 800 мс» — не стабилен.
3. **Таймер имеет гранулярность.** На Windows по умолчанию около 15 мс. Если в тесте измеряется гонка двух задержек — разрыв стоит делать не меньше 200–300 мс, а не 5 мс.
4. **Предохранитель от зависания.** `[Test, Timeout(5000)]` или `await task.WaitAsync(TimeSpan.FromSeconds(2))` в каждом тесте с ожиданием. Так ошибка не повесит всё на свете)
5. **Для отмены — `Assert.CatchAsync`, а не `Assert.ThrowsAsync`.** `ThrowsAsync<T>` требует точного типа, а `Task.Delay` бросает `TaskCanceledException` — производный от `OperationCanceledException`. Подойдёт и `Throws.InstanceOf<OperationCanceledException>()`.
6. **Никаких `Thread.Sleep` в тестах** и никакой зависимости тестов друг от друга.
7. Для замера времени — `Stopwatch`, а не `DateTime.Now`.
8. Прогоните тесты 5 раз подряд. Мигают — ищите структурную проверку взамен тайминга.

---

## 8. Шаблоны тестов

```csharp
[TestFixture]
public class PaymentGatewayTests
{
    [Test, Timeout(10000)]
    public async Task Ten_Payments_Never_Exceed_Three()
    {
        var gateway = new PaymentGateway(processingMs: 100);

        await Task.WhenAll(
            Enumerable.Range(0, 10).Select(_ => gateway.ProcessPaymentAsync(100m)));

        Assert.That(gateway.MaxConcurrent, Is.EqualTo(3));
    }

    [Test, Timeout(5000)]
    public async Task Cancelled_Payment_Frees_The_Slot()
    {
        var gateway = new PaymentGateway(processingMs: 200);
        using var cts = new CancellationTokenSource(50);

        Assert.That(async () => await gateway.ProcessPaymentAsync(100m, cts.Token),
                    Throws.InstanceOf<OperationCanceledException>());

        var sw = Stopwatch.StartNew();
        await Task.WhenAll(Enumerable.Range(0, 3).Select(_ => gateway.ProcessPaymentAsync(100m)));

        Assert.That(sw.ElapsedMilliseconds, Is.LessThan(350));
    }
}

[TestFixture]
public class ConnectionPoolTests
{
    [Test, Timeout(5000)]
    public async Task Waiter_Gets_Released_Connection()
    {
        using var pool = new AsyncConnectionPool(2);
        var c1 = await pool.AcquireAsync();
        var c2 = await pool.AcquireAsync();

        var pending = pool.AcquireAsync();
        var winner = await Task.WhenAny(pending, Task.Delay(300));
        Assert.That(winner, Is.Not.SameAs(pending), "Третий acquire не должен завершаться");

        pool.Release(c1);
        var c3 = await pending.WaitAsync(TimeSpan.FromSeconds(2));
        Assert.That(c3.Id, Is.EqualTo(c1.Id));

        pool.Release(c2);
        pool.Release(c3);
    }
}
```
