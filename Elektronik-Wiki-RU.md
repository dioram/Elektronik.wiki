# Документация API
### Обзор
<требует написания>Про оффлайн и онлайн версию, и еще про преимущества этого API</требует написания>

### Оффлайн версия
Оффлайн версия предназначена для обработки файлов, которые хранят в заданном формате данные, полученные при трекинге. Особенность этой версии состоит в возможности перематывания времени назад, что позволяет лучше анализировать происходящее на сцене.

### Онлайн версия
Онлайн версия предназначена для получения пакетов через TCP. В ней нет возможности отматывать время, отображение принятых пакетов на сцене происходит в режиме риалтайм.

### Быстрый старт
<требует написания>Небольшой пример кода с подробным описанием + описание UI</требует написания>

## Ключевые интерфейсы и абстрактные классы
- **IPackage**

Позволяет добавлять новые типы пакетов. 

**Примеры реализаций:** SlamPackage, TrackingPackage.

**Свойства:**
```
    PackageType Type { get; }
    int Timestamp { get; }
    bool IsKey { get; }
```
Свойство _Timestamp_ содержит временную метку, а свойство _IsKey_ показывает ключевые пакеты, для которых необходим вывод информации на табло.

- **ICSConverter**

Дает возможность настраивать переход между системами координат из полученных в отображаемые для различных видов пакетов.
 
**Пример реализации:** Camera2Unity3dPackageConverter.

**Методы:**
```
    void Convert(ref Vector3 pos, ref Quaternion rot);
```

- **IPackageViewUpdateCommand**

Позволяет добавлять новые команды для управления состояниями объектов на отображаемой сцене.

**Примеры реализации:** AddCommand, ClearCommand, PostProcessingCommand и др.

**Методы:**
```
    void Execute();
    void UnExecute();
```
За управление вызовами команд отвечают соответствующие коммандеры, унаследованные от абстрактного класса _RepaintablePackageViewUpdateCommander_.

- **IChainable< T >**

Интерфейс для реализации цепочки обязанностей между реализациями одного интерфейса или наследниками одного абстрактного класса.

**Примеры реализации:** DataParser, PackagePresenter и др.

**Методы:**
```
    IChainable<T> SetSuccessor(IChainable<T> link);
```
- **IPointsMeshObject**

Минимальная единица для отрисовки на сцене – точка. Этот интерфейс позволяет описать как классы самих точек, так и составные из них объекты.

**Примеры реализации:** PointsMeshObject, TetrahedronsMeshObjects.

**Свойства и методы:**
```
    int MaxPointsCount { get; }
    void Get(int idx, out Vector3 tetrahedronCG, out Color color);
    void Set(int idx, Matrix4x4 offset, Color color);
    void Set(int idx, Color color);
    void Set(int idx, Matrix4x4 offset);
    bool Exists(int idx);
    void Repaint();
    void GetAll(out Vector3[] tetrahedronsCGs, out Color[] colors);
    void Clear();
```

- **IFastPointsCloud**

Описывает более высокоуровневую сущность над объектами, реализующими интерфейс IPointsMeshObject. 

**Пример реализации:** FastPointCloud.

**Методы:**
```
    bool Exists(int idx);
    void Get(int idx, out Vector3 position, out Color color);
    void Set(int idx, Matrix4x4 offset, Color color);
    void Set(int idx, Color color);
    void Set(int[] idxs, Matrix4x4[] offsets, Color[] colors);
    void SetActive(bool value);
    void Clear();
    void Repaint();
    void GetAll(out int[] indices, out Vector3[] positions, out Color[] colors);
```

- **ICloudObjectsContainer<T> : IEnumerable<T>, IEnumerable**

Описание контейнера для управления коллекцией объектов, отображающихся на сцене. 

**Примеры реализации:** SlamPointsContainer, SlamObservationsContainer.

**Методы:**
```
    int Add(T obj);
    void AddRange(T[] objects);
    void ChangeColor(T obj);
    void Clear();
    bool Exists(T obj);
    bool Exists(int objId);
    T this[int id] { get; set; }
    T this[T obj] { get; set; }
    T[] GetAll();
    void Remove(int id);
    void Remove(T obj);
    void Repaint();
    bool TryGet(int idx, out T current);
    bool TryGet(T obj, out T current);
    void Update(T obj);
```

- **ISlamLinesContainer<T> : ICloudObjectsContainer<T>**

Описание контейнера для управления коллекцией линий, отображающихся на сцене. 

**Пример реализации:** SlamLinesContainer.

**Методы:**
```
    bool Exists(int id1, int id2);
    T Get(int id1, int id2);
    bool TryGet(int id1, int id2, out T line);
    void Remove(int id1, int id2);
```

- **DataParser**

Абстрактный класс для создания новых реализаций парсинга для разных типов пакетов.

**Примеры реализации:** SlamPackageParser, TrackingPackageParser.

**Поля и методы:**
```
    protected ICSConverter m_converter;
    protected DataParser m_successor;

    public DataParser(ICSConverter converter)
    {
        m_converter = converter;
    }

    public IChainable<DataParser> SetSuccessor(IChainable<DataParser> parser)
    {
        Debug.Assert(parser != this, "[DataParser.SetSuccessor] Cyclic reference!");
        m_successor = parser as DataParser;
        return m_successor;
    }
    public abstract int Parse(byte[] data, int startIdx, out IPackage result);
```

- **RepaintablePackageViewUpdateCommander** //ЭТОТ ФУНКЦИОНАЛ ДОЛЖЕН БЫТЬ РЕАЛИЗОВАН В MAP.CS, ЧТОБЫ КОММАНДЕР НЕ ОТВЕЧАЛ ЗА ПЕРЕРИСОВКУ

Абстрактный класс, описывающий отрисовку на сцене отдельной группы объектов. 

**Примеры реализации:** SlamPackageCommander, TrackingPackageCommander.

**Методы:**
```
    public abstract void Repaint();
    public abstract void Clear();
```
Также наследует из _PackageViewUpdateCommander_ функцию _GetCommands_, задача которой – описать правила выбора и запуска последовательных команд, и вернуть их пользователю.
```
    public abstract LinkedList<IPackageViewUpdateCommand> GetCommands(IPackage pkg);
```

- **RepaintablePackagePresenter**

Абстрактный класс, описывающий перерисовку на сцене табло с значениями. 

**Примеры реализации:** SlamPackageInfoPresenter, TrackingPackagePresenter. 

**Методы:**
```
    public abstract void Repaint();
    public abstract void Clear();
```
Также наследует из _PackagePresenter_ функцию _Present_, задача которой – выбрать презентера для отрисовки информации из пакета на табло. 
```
    public abstract void Present(IPackage package);
```

### Связи основных элементов системы

![](https://user-images.githubusercontent.com/29245436/61288206-4e957f80-a7cf-11e9-81bd-ea342c969c29.png)

