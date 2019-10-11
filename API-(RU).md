# Ключевые интерфейсы и абстрактные классы

## IPackage

Позволяет добавлять новые типы пакетов. 

**Примеры реализаций:** [SlamPackage](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Packages/SlamPackage.cs), [TrackingPackage](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Packages/TrackingPackage.cs).

### Свойства:
```
    PackageType Type { get; }
    int Timestamp { get; }
    bool IsKey { get; }
```
Свойство _Timestamp_ содержит временную метку, а свойство _IsKey_ показывает ключевые пакеты, для которых необходим вывод информации на табло.

## ICSConverter

Дает возможность настраивать переход между системами координат из полученных в отображаемые для различных видов пакетов.
 
**Пример реализации:** [Camera2Unity3dPackageConverter](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Converters/Camera2Unity3dPackageConverter.cs).

### Методы:
```
    void Convert(ref Vector3 pos, ref Quaternion rot);
```

## IPackageViewUpdateCommand

Позволяет добавлять новые команды для управления состояниями объектов на отображаемой сцене.

**Примеры реализации:** [AddCommand](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/PackageViewUpdateCommandPattern/Slam/AddCommand.cs), [ClearCommand](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/PackageViewUpdateCommandPattern/Slam/ClearCommand.cs), [PostProcessingCommand](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/PackageViewUpdateCommandPattern/Slam/PostProcessingCommand.cs) и др.

### Методы:
```
    void Execute();
    void UnExecute();
```
За управление вызовами команд отвечают соответствующие коммандеры, унаследованные от абстрактного класса _PackageViewUpdateCommander_.

## IChainable< T >

Интерфейс для реализации цепочки обязанностей между реализациями одного интерфейса или наследниками одного абстрактного класса.

**Примеры реализации:** [DataParser](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Parsers/DataParser.cs), [PackagePresenter](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Presenters/PackagePresenter.cs), [SlamPackagePresenter (online)](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Online/Presenters/SlamPackagePresenter.cs) и др.

### Методы:
```
    IChainable<T> SetSuccessor(IChainable<T> link);
```
## IPointsMeshObject

Минимальная единица для отрисовки на сцене – точка. Этот интерфейс позволяет описать как классы самих точек, так и составные из них объекты.

**Примеры реализации:** [PointsMeshObject](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Clouds/Meshes/PointsMeshObject.cs), [TetrahedronsMeshObjects](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Clouds/Meshes/TetrahedronsMeshObject.cs).

### Свойства и методы:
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

## IFastPointsCloud

Описывает более высокоуровневую сущность над объектами, реализующими интерфейс IPointsMeshObject. 

**Пример реализации:** [FastPointCloud](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Clouds/FastPointCloud.cs).

### Методы:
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

## ICloudObjectsContainer<T> : IEnumerable<T>, IEnumerable

Описание контейнера для управления коллекцией объектов, отображающихся на сцене. 

**Примеры реализации:** [SlamPointsContainer](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Containers/SlamPointsContainer.cs), [SlamObservationsContainer](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Containers/SlamObservationsContainer.cs).

### Методы:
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

## ISlamLinesContainer<T> : ICloudObjectsContainer<T>

Описание контейнера для управления коллекцией линий, отображающихся на сцене. 

**Пример реализации:** [SlamLinesContainer](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Containers/SlamLinesContainer.cs).

### Методы:
```
    bool Exists(int id1, int id2);
    T Get(int id1, int id2);
    bool TryGet(int id1, int id2, out T line);
    void Remove(int id1, int id2);
```

## DataParser

Абстрактный класс для создания новых реализаций парсинга для разных типов пакетов.

**Примеры реализации:** [SlamPackageParser](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Parsers/SlamPackageParser.cs), [TrackingPackageParser](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Parsers/TrackingPackageParser.cs).

### Поля и методы:
```
    protected ICSConverter m_converter;
    protected DataParser m_successor;

    public DataParser(ICSConverter converter);
    public IChainable<DataParser> SetSuccessor(IChainable<DataParser> parser);
    public abstract int Parse(byte[] data, int startIdx, out IPackage result);
```

## RepaintablePackagePresenter

Абстрактный класс, описывающий перерисовку на сцене табло с значениями. 

**Примеры реализации:** [SlamPackageInfoPresenter (offline)](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Offline/Presenters/SlamPackageInfoPresenter.cs), [TrackingPackagePresenter (online)](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Online/Presenters/TrackingPackagePresenter.cs). 

### Методы:
```
    public abstract void Repaint();
    public abstract void Clear();
```
Также наследует из _PackagePresenter_ функцию _Present_, задача которой – выбрать презентера для отрисовки информации из пакета на табло. 
```
    public abstract void Present(IPackage package);
```

## Связи основных элементов системы

![](https://user-images.githubusercontent.com/29245436/61288206-4e957f80-a7cf-11e9-81bd-ea342c969c29.png)
