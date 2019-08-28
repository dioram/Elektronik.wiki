## Data format compatible with Elektronik
Currently Elektronik supports 2 data types:
- SLAM algorithm map data _(SlamPackage)_
- data on track of the tracked object (for example, VR HMD) _(Tracking Package)_

### SlamPackage
The map consists of a cloud of points and a graph of connectedness of observations. The following is the format of the SLAM map data.

| **FIELD NAME**             | **SIZE**         | **DESCRIPTION**                                                           |
| ------------------------ | ------------------ | ---------------------------------------------------------------------- |
| TYPE                     | 1 BYTE             | Package type. *0x00 - SlamPackage, 0x01 - TrackingPackage*.            |
| TIMESTAMP                | 4 BYTES (INT32)    | Some package Id, for example, system timestamp.                        |
| ISKEY                    | 1 BYTE (BOOLEAN)   | It determines whether a given package is key or not. Key packages can be displayed in Elektronik in a special way.                                                                                |
| EVENT DESCRIPTION SIZE   | 4 BYTES (INT32)    | Size of the string containing description of the event in bytes.           |
| EVENT DESCRIPTION STRING (ASCII) | EVENT DESCRIPTION SIZE        | Description of the event contained in package.      |
| COUNT OF OBJECTS         | 4 BYTES (INT32)    | Count of objects in package (i.e. points + observations).              |
| OBJECTS                  | N/A                | Consistently located objects.                                          |

The map is built incrementally, so packages must contain only information about the objects on which operations are performed.
It should also be noted that the drawing of map in Elektronik take place in several stages:
1. adding new objects to the map;
2. update of the objects already added to the objects map (color change, moving, etc.);
3. postprocessing (deleting the objects to be deleted, changing color to the default color).

As mentioned earlier, map consists of two types of objects - points and observations.
The protocol provides a concept of actions, i.e. an object which is received along with some actions and their arguments. Thus in future we will be able to add actions to the list of objects.
A Description of these objects is presented in the following tables.

**SLAM Object**

| **FIELD NAME**           | **SIZE**           | **DESCRIPTION**                                                        |
| ------------------------ | ------------------ | ---------------------------------------------------------------------- |
| OBJECT ID                | 4 BYTES (INT32)    | Point ID.                                                              |
| OBJECT TYPE              | 1 BYTE             | *0х00 - point, 0х01 - observation.                                     |
| COUNT OF ACTIONS         | 1 BYTE             | Count of actions with the object.                                        |
| ACTIONS                  | N/A                | Consistently located actions.                                          |

**Actions with the point**

Any action consisis of an action identifier and its arguments, i.e. action can be written as \<ID\>\<ARG1\>\<ARG2\>\<ARG3\>..\<ARGN\>.

| **ACTION ID**   | **ACTION**               | **DESCRIPTION**                                                           |
| --------------- | ------------------------ | ------------------------------------------------------------------------- |
| 0x00            | CREATE(FLOAT3 vec, RGB color) | Create a point with the specified offset vector (`vec` - 3 float values XYZ) and default color (`color` - 3 bytes).                                                                              |
| 0x01            | TINT(RGB color)          | Repaint point in the specified color. (`color` - 3 bytes).                |
| 0x02            | MOVE(FLOAT3 vec)         | Move point to the specified offset. (`vec` - 3 float values XYZ).             |
| 0x03            | REMOVE()                 |                                                                           |
| 0x04            | FUSE(INT32 id, RGB color1, RGB color2) | Merge point with the point that has identifier `id`. Merging is presented as line connecting these points. `color1` and `color2` are colors of line ends which have gradient transition from one to another.                                                                                                     |
| 0x06            | MESSAGE(INT32 countOfMsgBytes, STR message) | Add message to the point. `countOfMsgBytes` contains message size in bytes, and the count of bytes shuld not exceed 128, `message` - string in ASCII encoding.                |

**Action with the observation**

Any action consists of an action identifier and its arguments, i.e. action can be written as \<ID\>\<ARG1\>\<ARG2\>\<ARG3\>..\<ARGN\>.

| **ACTION ID**   | **ACTION**               | **DESCRIPTION**                                                           |
| --------------- | ------------------------ | ------------------------------------------------------------------------- |
| 0x00            | CREATE(FLOAT3 vec, FLOAT4 quat) | Create observation with the specified offset (`vec` - 3 float values XYZ) and rotation (`quat` - 4 float values WXYZ).                                                                        |
| 0x01            | TINT(RGB color)          | Redraw observation to the specified color (`color` - 3 bytes) (*currently not implemented*).                                                                                                       |
| 0x02            | MOVE(FLOAT3 vec, FLOAT4 quat) | Move observation to the specified offset (`vec` - 3 float values XYZ) and rotation (`quat` - 4 float values of quaternion in format WXYZ).                                                         |
| 0x03            | REMOVE()                 |                                                                           |
| 0x05            | CONNECT(INT32 id, INT32 sharedPointsCount) | Connect to observation with identifier `id`. Argument `sharedPointCount` contains count of points shared between these two observations.                                       |
| 0x06            | MESSAGE(INT32 countOfMsgBytes, STR message) | Add message to the observation. `countOfMsgBytes` contains message size in bytes, and count of number should not exceed 128, `message` - string in ASCII encoding.         |

### TrackingPackage

Tracking package contains information about the movement of the tracked object. VR Helmet can be such object. This package can contain information about several tracks at once, which allows analyzing the behavior of tracking algorithm relative to the reference track or track obtained using a different algorithm.

| **FIELD NAME**        | **SIZE**           | **DESCRIPTION**                                                        |
| --------------------- | ------------------ | ---------------------------------------------------------------------- |
| TYPE                  | 1 BYTE             | Package type. *0x00 - SlamPackage, 0x01 - TrackingPackage*.            |
| TIMESTAMP             | 4 BYTES (INT32)    | Some package identifier, for example, system timestamp.                |
| ISKEY                 | 1 BYTE (BOOLEAN)   | It determines whether a given package is key or not. Key packages can be displayed in elektronik in special way.                                                                               |
| COUNT OF TRACKS       | 4 BYTES (INT32)    | Count of tracks to change in this package.                             |
| TRACKS                | N/A                | Consistently located descriptions of changes of tracks.                 |

Presently, the tracking package is quite simple but in the future it is also planned to add to it the actions concept. In the following table track format is presented.

| **FIELD NAME**  | **SIZE**         | **DESCRIPTION**                                                                   |
| ----------------| ---------------- | ----------------------------------------------------------------------------------|
| ID              | 4 BYTES (INT32)  | Track identifier. Using the identifier you can select tracks to be modified. Each new identifier means creation of new track.                                                                              |
| POSITION        | 12 BYTES (FLOAT3)| Relative offset of tracked object.                                                |
| ROTATION        | 16 BYTES (FLOAT4)| Quaternion of relative offset of tracked object (WXYZ).                           |
| COLOR           | 3 BYTES (RGB)    | Each object leaves a trail when moving. This parameter means color of this trail. |

## File format for offline mode

The file format for offline mode is presented in the following table.

| **FIELD NAME**        | **SIZE**         | **DESCRIPTION**                                                           |
| --------------------- | ---------------- | ------------------------------------------------------------------------- |
| MAGIC NUMBER 1        | 4 BYTES (INT32)  | Magic number. Serves for checking the integrity of the file. *0xDEADBEEF* |
| DATA PACKAGES         | N/A              | Consistently located previously described data packages.                  |
| MAGIC NUMBER 2        | 4 BYTES (INT32)  | Magic number. Serves for checking the integrity of the file. *0xDEADBEEF* |
| COUNT OF PACKAGES     | 4 BYTES (INT32)  | Count of packages contained in the file.                                  |
| OFFSET TABLE          | 4 BYTES (INT32) * 'NUMBER OF PACKAGES' | The table contains package offsets in the file from the beginnig.                                                                                                              |
| OFFSET TO MAGIC NUMBER 2  | 4 BYTES (INT32) | Offset to the second magic number.                                     |

## Data transfer protocol in online mode

Online mode works via TCP connection because the map is updated incrementally and it is necessary to ensure the integrity and sequential order of packages. Packages transfer format is presented in the following table.

| **FIELD NAME **  | **SIZE**      |  **DESCRIPTION**                       |
| ------------- | ---------------- | -------------------------------------- |
| PACKAGE SIZE  | 4 BYTES (INT32)  | Size of received package in bytes.     |
| DATA PACKAGE  | 'PACKAGE SIZE'   | One of previously described packages. |