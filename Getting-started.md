**Welcome to the Rook wiki!** It will try to give You overview of how to use Rook with Blueprints and C++


# Before we start
## MyTestProject 
For wiki purpose we will have to setup new project (if You have Your own project, skip this part). If You don't want to use C++ use Blueprint type:

![](http://i.imgur.com/HpprSG3.png)
After Unreal creation of project close the editor.

## Getting plugin files
There are two ways of doing that. Either grabbing zip file from git Rook page by using "Clone or Download" button or clone it to directory using git. **Before doing that** I recommend to create "Plugins" directory in Your project

![](http://i.imgur.com/c7TZHDj.png)

In this directory You will have to create "Rook" folder and put files from zip file or clone project there.

![](http://i.imgur.com/vz8Axvq.png)

# Making and playing my first audio - my very first RookAudioController
If You got all needed files You are up and ready to use Rook.

## Blueprint way
To create audio blueprint just right click in folder that You will store them in

![](http://i.imgur.com/VLSObvn.png) 

Expand "All classes" and type in Rook

![](http://i.imgur.com/2zB0h4U.png)

Please select RookAudioController. New blueprint will be created and when You open it, You will see something like this, if You can adjust Your layout so "Details" panel is much wider.

![](http://i.imgur.com/5YdTbe4.png)

## C++ way
### First use in C++ project
It's very important to include Rook in Your project build file (for ex. MyProjectCode.Build.cs).
You need to add:

```c++
PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "Rook" });
```
and
```c++
PublicIncludePaths.AddRange(new string[] { "Rook/Public" });
```

Ok, lets setup RookAudioController. Well that is way easier then blueprint way. **You have to** remember to include RookAudioController.h 
Here is small example:

```c++
void UMyClass::CreateRookAudio() {`

    URookAudioController* RookAudio = NewObject<URookAudioController>(); // You may want to add Outer in as argument()
}
```

Of course You can have this pointer in the header file and if so do remember to mark this as UPROPERTY()

Ok, now let's go to [Rook Audio Controller](https://github.com/kamesenin/Rook/wiki/Rook-Audio-Controller)