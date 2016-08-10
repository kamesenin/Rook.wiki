Welcome to the Rook wiki! It will try to give You overview of how to use Rook with Blueprints and C++


# Before we start
## MyTestProject 
For wiki purpose we will have to setup new project (if You have Your own project, skip this part). If You don't want to use C++ use Blueprint type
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
To create audio blueprint just right click in folder that You will store them

![](http://i.imgur.com/VLSObvn.png) 

Expand "All classes" and type in Rook

![](http://i.imgur.com/2zB0h4U.png)

Please select RookAudioController. New blueprint will be created and when You open it, You will see something like this, if You can adjust Your layout so "Details" panel is much wider.

![](http://i.imgur.com/5YdTbe4.png)

## C++ way
Well that is way easier. **You have to** remember to include RookAudioController.h 
Here is small example:

` void UMyClass::CreateRookAudio() {`

    URookAudioController* RookAudio = NewObject<URookAudioController>(); //You may add Outer in ()

 `}`

Of course You can have this pointer in header file and if so do remember to mark this as UPROPERTY()

## Let's play
With ready RookAudioController we can finally start filling needed fields.
First and very important propriety is **AudioBus**
Here is list of available audio buses:
**Ambience, EFX, EFX3D, Foley, Foley3D, HUD, Music, SFX, SFX3D, Voice, Voice3D**
As You may noticed they are separated to by 3D and 2D (without 3D suffix). It's very important to choose proper AudioBus.
Next are **Multichannel Assets** and **Mono Assets** . They are arrays of audio assets that You would like to use.
### Multichannel Assets
MultichannelAudioModel has only two entries:
AudioAsset - here You put audio asset with more than two channels (up to 7.1). How to create proper for ex. 5.1 file go to [Epic Wiki](https://docs.unrealengine.com/latest/INT/Engine/Audio/WAV/index.html)
Decibels - it's float value from 0.0f to -100.0f [Wikipedia](https://en.wikipedia.org/wiki/Decibel)

### Mono Asset
MonoAudioModel has only two entries:
AudioAsset - it has to be mono file
SurfaceAffectingAudio - its [Unreal SurfaceType](https://docs.unrealengine.com/latest/INT/Engine/Physics/PhysicalMaterials/HowTo/AddSurfaceType/index.html)

### Playback Option
Rook currently supports different playback options like:
- Single - will play olny once
- Loop - audio will loop until user will stop it
- Random - random audio source will be selected and after finish it will select new one
- SingleRandom - random audio source will be selected, however it will not set new one after finish - use has to Play again
- Sequence - audio assets will play in sequence one after another (when it's finished)
- SingleSequence - audio assets will play in sequence only when user will use Play after audio finishes play

### Random pitch
If You want to have random pitch on Your audio asset just check this box and set **TopRandomPitchValue** and **BottomRandomPitchValue**

### AudioSource EAX
Thanks to [OpenAL Soft](http://kcat.strangesoft.net/openal.html) we can use [EAX](https://en.wikipedia.org/wiki/Environmental_Audio_Extensions) . It also should work with multichannel audio. Please also remember to set **AudioSourceEAXGain**. 
Here is the list of available EAX:

GenericEffect, PaddedCell, Room, Bathroom, Livingroom, StoneRoom, Auditorium,
ConcertHall, Cave, Arena, Hangar, CarpetedHallway, Hallway, StoneCorridor, Alley,
Forest, City, Mountains, Quarry, Plain, ParkingLot, SewerPipe, Underwater, Drugged,
Dizzy, Psychotic, DustyRoom, Chapel, SmallWaterRoom, CastleSmallRoom, CastleMediumRoom,
CastleLargeRoom, CastleShortPassage, CastleLongPassage, CastleHall, CastleCupBoard,
CastleCourtyard, CastleAlcove, FactorySmallRoom, FactoryMediumRoom, FactoryLargeRoom,
FactoryShortPassage, FactoryLongPassage, FactoryHall, FactoryCupBoard, FactoryCourtyard,
FactoryAlcove, IcePalaceSmallRoom, IcePalaceMediumRoom, IcePalaceLargeRoom,
IcePalaceShortPassage, IcePalaceLongPassage, IcePalaceHall, IcePalaceCupBoard,
IcePalaceCourtyard, IcePalaceAlcove, SpaceStationSmallRoom, SpaceStationMediumRoom,
SpaceStationLargeRoom, SpaceStationShortPassage, SpaceStationLongPassage,
SpaceStationHall, SpaceStationCupBoard, SpaceStationAlcove, WoodenSmallRoom,
WoodenMediumRoom, WoodenLargeRoom, WoodenShortPassage, WoodenLongPassage, WoodenHall,
WoodenCupBoard, WoodenCourtyard, WoodenAlcove, SportEmptyStadium, SportFullStadium,
SportStadiumTannoySpeaker, SportSquashCourt, SportSmallSwimmingPool,
SportLargeSwimmingPool, SportGymnasium, DomeTomb, DomeSaintPauls, PipeSmall, PipeLarge,
PipeLongThin, PipeResonant, OutdoorsBackyard, OutdoorsRollingPlains, OutdoorsDeepCanyon,
OutdoorsCreek, OutdoorsValley, MoodHeaven, MoodHell, MoodMemory, DrivingCommentator,
DrivingPitGarage, DrivingInCarRacer, DrivingInCarSports, DrivingInCarLuxury,
DrivingFullGrandstand, DrivingEmptyGrandstand, DrivingTunnel,
CityStreet, CitySubway, CityMuseum, CityLibrary, CityUnderpass, CityAbandoned

###VolumeOverDistanceCurve 
If You are using 3D audio this curve is very important. Rook checks current distance from audio listener to audio source and then looks up position on curve and apply volume. 
To create float curve You need to right click in folder where You want to store it and select

![](http://i.imgur.com/Th6HU8o.png)

Basic curve looks like that:

![](http://i.imgur.com/Fnl2p0s.png)

Please do remember that **Time** is **Distance** and **Value** is **Volume**

###LowpassOverDistanceCurve and BandassOverDistanceCurve
They are not necessary however if You want used them setup is the same as Volume Curve. Please do remember they are only for 3D audio.

###UseVelocity
If You want to audio asset be affected by it's velocity check this box.

###UseRaytrace
This is rather experimental feature. It will do simple raytrace, use STC and SAC + distance to create dynamic audio feedback. Curves for volume, lowpass and bandpass will be ignored. 

###PlayLimit
It limits Play request. For ex. if there are currently playing 10 ambulance sounds with the same RookAudioController the 11th will be not played if Play Limit is set to 10.