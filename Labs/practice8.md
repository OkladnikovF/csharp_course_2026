Для сдачи заданий этого блока заведите в проекте App директорию Lab8. **Апрув ревьюера на первую задачу не требуется.**

### Предисловие

«Чёрная пятница» уже на носу. Синхронный код, который мы писали раньше, просто положит сервера: потоки будут заблокированы ожиданием ответов от базы данных и платёжных шлюзов, пул потоков исчерпается, и новые запросы встанут в очередь. Вам предстоит перевести критически важные узлы маркетплейса на асинхронные рельсы.

*Требования ниже описывают **поведение**, а не реализацию.*

*Рядом лежит `practice8-hints.md` — ликбез по `IDisposable`, `Interlocked`, `CancellationToken` и подсказки. Читать не обязательно, но если что-то не получается — начните оттуда.*

### Задание 1 (2 балла). Ревью чужого кода

Коллега прислал PR перед Чёрной пятницей. Код компилируется и даже проходит ревью «на глаз». Но в каждом фрагменте есть проблема.

Создайте `Lab8/REVIEW.md` и по каждому фрагменту напишите 3–5 предложений: что не так, что произойдёт в рантайме и при каких условиях, как исправить. Исправленный код целиком приводить не обязательно, достаточно ключевого изменения.

#### Фрагмент 1

```csharp
public async void NotifyAsync(string email)
{
    await _smtp.SendAsync(email);   // может бросить SmtpException
}

// вызов:
try { NotifyAsync("user@example.com"); }
catch (Exception ex) { _logger.LogError(ex, "Не отправили письмо"); }
```

#### Фрагмент 2

```csharp
public IActionResult GetUser(int id)
{
    var user = _repository.LoadUserAsync(id).Result;
    return Ok(user);
}
```

#### Фрагмент 3

```csharp
public void WarmupCache(string[] urls)
{
    Parallel.ForEach(urls, url =>
    {
        var html = _http.GetStringAsync(url).GetAwaiter().GetResult();
        _cache.Set(url, html);
    });
}
```

#### Фрагмент 4

```csharp
public async Task ChargeAsync(decimal amount, CancellationToken ct)
{
    // _throttler это SemaphoreSlim
    try
    {
        await _throttler.WaitAsync(ct);
        await _gateway.SendAsync(amount, ct);
    }
    finally
    {
        _throttler.Release();
    }
}
```

### Задание 2 (2 балла). Фоновые уведомления

После оформления заказа маркетплейс отправляет Email-чек и Push. Отправки независимы и должны идти одновременно.

```csharp
public sealed class NotificationService
{
    public Task SendEmailAsync(string email, string message)      // симуляция: 800 мс
    {
        throw new NotImplementedException();
    }

    public Task SendPushAsync(string deviceId, string message)    // симуляция: 500 мс
    {
        throw new NotImplementedException();
    }

    public Task NotifyCheckoutSuccessAsync(string email, string deviceId)
    {
        throw new NotImplementedException();
    }
}
```

Поведение: метод инициирует обе отправки и дожидается обеих. Суммарное время — примерно самая долгая задача, а не их сумма. Задержки вынесите в параметры, чтобы выполнение теста могло укладываться в 30–50 мс.

Тесты (минимум два):
- отправки действительно проходят одновременно
- общее время заметно меньше суммы задержек.

### Задание 3 (4 балла). Платёжный шлюз

По контракту с внешним платёжным шлюзом нам запрещено отправлять больше 3 одновременных запросов — иначе блокируют IP. А ещё пользователь может закрыть вкладку, пока платёж висит, и мы должны уметь отменять ожидание.

```csharp
public sealed class PaymentGateway
{
    // processingMs — длительность симуляции платежа
    public PaymentGateway(int processingMs = 1000)
    {
        throw new NotImplementedException();
    }

    public Task ProcessPaymentAsync(decimal amount, CancellationToken cancellationToken = default)
    {
        throw new NotImplementedException();
    }
}
```

Поведение:
- одновременно обрабатывается не больше 3 платежей, остальные ждут очереди;
- отмена токена прерывает ожидание и сам платёж, выбрасывается OperationCanceledException;
- слот освобождается при любом исходе: успех, исключение, отмена.
- чтобы тест мог что-то проверить, шлюз должен уметь отдать наружу максимум одновременных обработок — например, публичным свойством. Как именно — решите сами :)

Тесты (минимум два):
- 10 платежей одновременно → максимум одновременных обработок равен 3.
- отмена в середине платежа → исключение отмены, и после этого пул снова принимает 3 платежа без задержки.

### Задание 4 (5 баллов). Пул соединений с БД

Создавать соединение на каждый запрос — непозволительная роскошь: TCP-хендшейк, аутентификация, аллокации. Поэтому в реальных системах используется пул: фиксированное число соединений создаётся заранее и переиспользуется.

Заглушку соединения напишите сами: `Id`, асинхронный `ExecuteQueryAsync` с небольшой задержкой, `IDisposable`.

```csharp
public sealed class AsyncConnectionPool : IDisposable
{
    public AsyncConnectionPool(int maxSize)
    {
        throw new NotImplementedException();
    }

    /// Занимает соединение. Если все заняты — асинхронно ждёт освобождения.
    public Task<SimulatedDbConnection> AcquireAsync(CancellationToken ct = default)
    {
        throw new NotImplementedException();
    }

    /// Возвращает соединение в пул.
    public void Release(SimulatedDbConnection connection)
    {
        throw new NotImplementedException();
    }

    public void Dispose()
    {
        throw new NotImplementedException();
    }
}
```

Поведение:
- в пуле ровно `maxSize` соединений, создаются заранее;
- одно соединение не может оказаться у двух арендаторов одновременно;
- если свободных нет — вызывающий ждёт асинхронно, не блокируя поток;
- отмена прерывает ожидание и не «съедает» слот: следующий вызов проходит нормально;
- `Release` возвращает соединение, и его получает кто-то из ожидающих.

Что делать при `Dispose`, если часть соединений на руках, а кто-то ещё ждёт — решите сами. Главное — не оставить людей висеть навсегда и быть готовым объяснить свой выбор.

Тесты (минимум четыре):
- выданы все соединения → следующий `AcquireAsync` не завершается;
- `Release` → ожидающий получает соединение;
- отмена ожидания → исключение, и слот не потерян;
- 50 задач «взять → запрос → вернуть» на пуле из 4 соединений: все прошли, одновременных запросов не больше 4.
