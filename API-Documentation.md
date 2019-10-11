# Key interfaces and abstract classes

## IPackage

Allows you to add new types of packages.

**Implementation examples:** [SlamPackage](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Packages/SlamPackage.cs), [TrackingPackage](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Packages/TrackingPackage.cs).

### Properties:
```
    PackageType Type { get; }
    int Timestamp { get; }
    bool IsKey { get; }
```
The _IsKey_ property shows the key packages for which the information is required to be displayed on the panel.

## ICSConverter

Allows you to customize the transition from received coordinate systems to those displayed for different types of packages.
 
**Implementation examples:** [Camera2Unity3dPackageConverter](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Converters/Camera2Unity3dPackageConverter.cs).

### Methods:
```
    void Convert(ref Vector3 pos, ref Quaternion rot);
```

## IPackageViewUpdateCommand

Allows you to add new commands for managing the states of objects in the scene.

**Implementation examples:** [AddCommand](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/PackageViewUpdateCommandPattern/Slam/AddCommand.cs), [ClearCommand](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/PackageViewUpdateCommandPattern/Slam/ClearCommand.cs), [PostProcessingCommand](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/PackageViewUpdateCommandPattern/Slam/PostProcessingCommand.cs) and etc.

### Methods:
```
    void Execute();
    void UnExecute();
```
All commanders are inherited from abstract class _PackageViewUpdateCommander_. This commanders manages the calls of corresponding commands.

## IChainable< T >

This interface implements Chain of Responsibility between implementations of one interface or inheritors of one abstract class. 

**Implementation examples:** [DataParser](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Parsers/DataParser.cs), [PackagePresenter](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Presenters/PackagePresenter.cs), [SlamPackagePresenter (online)](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Online/Presenters/SlamPackagePresenter.cs) and etc.

### Methods:
```
    IChainable<T> SetSuccessor(IChainable<T> link);
```
## IPointsMeshObject

The minimal unit for drawing at the scene is a point. This interface allows you to describe classes of points and composite objects.

**Implementation examples:** [PointsMeshObject](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Clouds/Meshes/PointsMeshObject.cs), [TetrahedronsMeshObjects](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Clouds/Meshes/TetrahedronsMeshObject.cs).

### Properties and methods:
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

It describes a more high-level entity from objects that implement interface IPointsMeshObject.

**Implementation example:** [FastPointCloud](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Clouds/FastPointCloud.cs).

### Methods:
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

It describes container for managing the collection of objects displayed at the scene.

**Implementation examples:** [SlamPointsContainer](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Containers/SlamPointsContainer.cs), [SlamObservationsContainer](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Containers/SlamObservationsContainer.cs).

### Methods:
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

It describes a container for managing the collection of lines displayed at the scene.

**Implementation example:** [SlamLinesContainer](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Containers/SlamLinesContainer.cs).

### Methods:
```
    bool Exists(int id1, int id2);
    T Get(int id1, int id2);
    bool TryGet(int id1, int id2, out T line);
    void Remove(int id1, int id2);
```

## DataParser

Abstract class for creating of new implementations of parser for different types of packages.
**Implementation examples:** [SlamPackageParser](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Parsers/SlamPackageParser.cs), [TrackingPackageParser](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Common/Data/Parsers/TrackingPackageParser.cs).

### Fields and methods:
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

## RepaintablePackagePresenter

Abstract class that describes redrawing of scoreboard with values at the scene.

**Implementation examples:** [SlamPackageInfoPresenter (offline)](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Offline/Presenters/SlamPackageInfoPresenter.cs), [TrackingPackagePresenter (online)](https://github.com/dioram/Elektronik-Tools-2.0/blob/master/Assets/Scripts/Online/Presenters/TrackingPackagePresenter.cs).

### Methods:
```
    public abstract void Repaint();
    public abstract void Clear();
```
It inherits _Present_ function from _PackagePresenter_. This function should choose a presenter for drawing the information from package on scoreboard.
```
    public abstract void Present(IPackage package);
```

## Connections between basic elements of program

![](https://user-images.githubusercontent.com/29245436/61288206-4e957f80-a7cf-11e9-81bd-ea342c969c29.png)

