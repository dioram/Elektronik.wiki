# Key interfaces and abstract classes

## IPackage

Allows you to add new types of packages.

**Implementation examples:** SlamPackage, TrackingPackage.

### Properties:
```
    PackageType Type { get; }
    int Timestamp { get; }
    bool IsKey { get; }
```
The _IsKey_ property shows the key packages for which the information is required to be displayed on the panel.

## ICSConverter

Allows you to customize the transition from received coordinate systems to those displayed for different types of packages.
 
**Implementation examples:** Camera2Unity3dPackageConverter.

### Methods:
```
    void Convert(ref Vector3 pos, ref Quaternion rot);
```

## IPackageViewUpdateCommand

Allows you to add new commands for managing the states of objects in the scene.

**Implementation examples:** AddCommand, ClearCommand, PostProcessingCommand and etc.

### Methods:
```
    void Execute();
    void UnExecute();
```
All commanders are inherited from abstract class _PackageViewUpdateCommander_. This commanders manages the calls of corresponding commands.

## IChainable< T >

This interface implements Chain of Responsibility between implementations of one interface or inheritors of one abstract class. 

**Implementation examples:** DataParser, PackagePresenter and etc.

### Methods:
```
    IChainable<T> SetSuccessor(IChainable<T> link);
```
## IPointsMeshObject

The minimal unit for drawing at the scene is a point. This interface allows you to describe classes of points and composite objects.

**Implementation examples:** PointsMeshObject, TetrahedronsMeshObjects.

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

**Implementation example:** FastPointCloud.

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

**Implementation examples:** SlamPointsContainer, SlamObservationsContainer.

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

**Implementation example:** SlamLinesContainer.

### Methods:
```
    bool Exists(int id1, int id2);
    T Get(int id1, int id2);
    bool TryGet(int id1, int id2, out T line);
    void Remove(int id1, int id2);
```

## DataParser

Abstract class for creating of new implementations of parser for different types of packages.
**Implementation examples:** SlamPackageParser, TrackingPackageParser.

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

**Implementation examples:** SlamPackageInfoPresenter, TrackingPackagePresenter.

### Methods:
```
    _public abstract void Repaint();
    _public abstract void Clear();
```
It inherits _Present_ function from _PackagePresenter. This function should choose a presenter for drawing the information from package on scoreboard.
```
    public abstract void Present(IPackage package);
```

## Connections between basic elements of program

![](https://user-images.githubusercontent.com/29245436/61288206-4e957f80-a7cf-11e9-81bd-ea342c969c29.png)

