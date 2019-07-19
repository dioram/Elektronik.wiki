Work with Elektronik Tools 2.0 starts from the main menu.
![image](https://user-images.githubusercontent.com/8929511/61525196-95c67f00-aa20-11e9-9f2f-55bd3658db8b.png)

In the main menu you can select one of the modes of interaction with the Electronics.
1. [Online mode](https://github.com/dioram/Elektronik-Tools-2.0/wiki/Usage#Online) - data is transferred via TCP connection.
2. [Ofline mode](https://github.com/dioram/Elektronik-Tools-2.0/wiki/Usage#Offline) - data is read from file.

You can view the format of the input data on [this page](https://github.com/dioram/Elektronik-Tools-2.0/wiki/Data-transfer-protocol).

## Offline

When you select offline mode you will see the settings window.
![offline mode settings](https://user-images.githubusercontent.com/8929511/61525873-f73b1d80-aa21-11e9-88a7-36ff4d81be26.png)

In this window you can select file and specify the scaling factor which will be applied to read data.
After the file selection it is necessary to click Load button. If Load button is disabled it means that file was not found and you have to check path to it.

After successful file loading you will see the following window.

![image](https://user-images.githubusercontent.com/8929511/61530039-a3353680-aa2b-11e9-8c54-56641e8893bd.png)

If file is large enough it is necessary to wait until it is processed.

The picture above indicates the following controls and display information:

1. Start playing events from file. Playback can be quite slow because packages and information about them are redrawn for all packages. For fast rewind use slider (see p.16).
2. Pause playback.
3. Stop playback. It stops playing and clears the scene. Also you can use it just to clean scene. 
4. Rewind to previous key event.
5. Rewind to next key event.
6. Turn on/off display of the cloud points. Adding points to the cloud does not turn off.
7. Turn on/off display of the tracks (In developing).
8. Turn on/off display of the observations. Adding observations to the visibility graph does not turn off. 
9. Reserved.
10. Switch camera type (presently implemented only free camera).
11. Switch to VR mode (see [VR mode](https://github.com/dioram/Elektronik-Tools-2.0/wiki/Usage#vr-mode)).
12. Return to the offline mode settings menu.
13. Turn on/off tracking substitution (see [VR mode](https://github.com/dioram/Elektronik-Tools-2.0/wiki/Usage#vr-mode)).
14. Event information window.
15. Objects with "special" information will be listed in this area. Enumerations will be presented in the form of buttons, by clicking on which the camera will move to the object and information about this object will appear in the upper center of the screen.
16. Event rewind slider. With this slider you can rewind events. During rewind, information is not drawn for each of the rewind events. Redrawing occurs only on the event to which you want to rewind. Therefore, rewinding is faster than playing.

Also p.4 and p.5 can be applied by pressing `[` and `]` keys respectively.