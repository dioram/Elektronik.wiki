# API Documentation
### Overview
< required to write > overview </ required to write >

### Offline version
Offline version is designed to process files that store data, obtained by tracking. That files has special format. The perculiarity of this version is possibility of rewinding time ago. This allows you to better analyze what is happening on scene.

### Online version
Offline version is designed to recieve packages via TCP. In this version you can not rewind time back. Drawing received packets on the scene takes place in realtime.

### Quick start
< required to write > tutorial </ required to write >

## Basic interfaces and abstract classes
- **IPackage**

Allows you to add new types of packages.

**Implementation examples:** SlamPackage, TrackingPackage.

**Properties:**
```
    PackageType Type { get; }
    int Timestamp { get; }
    bool IsKey { get; }
```
The _IsKey_ property shows key packages for which information is required to display on the panel.

- **ICSConverter**

Allows you to customize the transition between coordinate systems from received to displayed for different types of packages.
 
**Implementation examples:** Camera2Unity3dPackageConverter.

**Methods:**
```
    void Convert(ref Vector3 pos, ref Quaternion rot);
```

- **IPackageViewUpdateCommand**

Allows you to add new commands for manage the states of objects in the scene.

**Implementation examples:** AddCommand, ClearCommand, PostProcessingCommand and etc.

**Methods:**
```
    void Execute();
    void UnExecute();
```
All commanders are inherited from abstract class _RepaintablePackageViewUpdateCommander_. This commanders manages the calls of corresponding commands.

- **IChainable< T >**

This interface implements Chain of Responsibility between implementations of one interface or inheritors of one abstract class. 

**Implementation examples:** DataParser, PackagePresenter and etc.

**Methods:**
```
    IChainable<T> SetSuccessor(IChainable<T> link);
```
- **IPointsMeshObject**

The minimal unit for drawing on scene is a point. This interface allows you describe classes of points and composite objects.

**Implementation examples:** PointsMeshObject, TetrahedronsMeshObjects.

**Properties and methods:**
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

It describes more high-level entity from objects that implement interface IPointsMeshObject.

**Implementation example:** FastPointCloud.

**Methods:**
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

It describe container for manage the collection of objects displayed on scene.

**Implementation examples:** SlamPointsContainer, SlamObservationsContainer.

**Methods:**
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

It describe container for manage the collection of lines displayed on scene.

**Implementation example:** SlamLinesContainer.

**Methods:**
```
    bool Exists(int id1, int id2);
    T Get(int id1, int id2);
    bool TryGet(int id1, int id2, out T line);
    void Remove(int id1, int id2);
```

- **DataParser**

Abstract class for creating of new implementations of parser for different types of packages.
**Implementation examples:** SlamPackageParser, TrackingPackageParser.

**Fields and methods:**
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
//TODO: DELETE
> _- **RepaintablePackageViewUpdateCommander**_

> _Абстрактный класс, описывающий отрисовку на сцене отдельной группы объектов. _

> _**Примеры реализации:** SlamPackageCommander, TrackingPackageCommander._

> _**Методы:**_
> _```_
>     _public abstract void Repaint();_
>     _public abstract void Clear();_
> _```_
> _Также наследует из _PackageViewUpdateCommander_ функцию _GetCommands_, задача которой – описать правила выбора и запуска последовательных команд, и вернуть их пользователю._
> _```_
>     _public abstract LinkedList<IPackageViewUpdateCommand> GetCommands(IPackage pkg);_
> _```_

> _//TODO: check to delete_
> _- **RepaintablePackagePresenter**_

> _Абстрактный класс, описывающий перерисовку на сцене табло с значениями. _

> _**Примеры реализации:** SlamPackageInfoPresenter, TrackingPackagePresenter. _

> _**Методы:**_
> _```_
>     _public abstract void Repaint();_
>     _public abstract void Clear();_
> _```_
> _Также наследует из _PackagePresenter_ функцию _Present_, задача которой – выбрать презентера для отрисовки информации из пакета на табло. _
> _```_
>     _public abstract void Present(IPackage package);_
> _```_

### Connections between basic elements of program

![](https://user-images.githubusercontent.com/29245436/61288206-4e957f80-a7cf-11e9-81bd-ea342c969c29.png)

