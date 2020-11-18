## Let's prepare our RookAudioController
With our RookAudioController ready we can finally start filling needed fields.

### AudioBus
This is a very important property. Here is list of available audio buses:
**Ambience, EFX, EFX3D, Foley, Foley3D, HUD, Music, SFX, SFX3D, Voice, Voice3D**
As You may noticed they are separated to by 3D and 2D (without 3D suffix). It's very important to choose proper AudioBus.
Next are **Multichannel Assets** and **Mono Assets**. They are arrays of audio assets that You would like to use.

### Multichannel Assets
MultichannelAudioModel has only two entries:
AudioAsset - here You put audio asset with more than two channels (up to 7.1). How to create a proper e.g. 5.1 file go to [Epic Wiki](https://docs.unrealengine.com/latest/INT/Engine/Audio/WAV/index.html)

### Decibels

It's a float value from 0.0f to -100.0f [Wikipedia](https://en.wikipedia.org/wiki/Decibel)

### Mono Asset
MonoAudioModel has only two entries:
AudioAsset - it has to be mono file
SurfaceAffectingAudio - its [Unreal SurfaceType](https://docs.unrealengine.com/latest/INT/Engine/Physics/PhysicalMaterials/HowTo/AddSurfaceType/index.html)

### Playback Option
Rook currently supports different playback options like:
- Single - will play only once
- Loop - audio will loop until stopped by the user
- Random - a random audio source will be selected and after it's done it will select a new one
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

### VolumeOverDistanceCurve 
If You are using 3D audio this curve is very important. Rook checks the current distance from audio listener to audio source and then looks up the position on the curve and applies the given volume.
To create the float curve You need to right click in the folder that You'd like it to be stored in and select

![](http://i.imgur.com/Th6HU8o.png)

Basic curve looks like that:

![](http://i.imgur.com/Fnl2p0s.png)

Please do remember that **Time** is **Distance** and **Value** is **Volume**

### LowpassOverDistanceCurve and BandassOverDistanceCurve
They are not necessary. However, if You want to use them setup is the same as Volume Curve. Please do remember they are only for 3D audio.

### UseVelocity
If You want the audio asset to be affected by it's velocity, check this box.

### UseRaytrace
This is rather experimental feature. It will do simple raytrace, use STC and SAC + distance to create dynamic audio feedback. Curves for volume, lowpass and bandpass will be ignored. 

### PlayLimit
This limits play requests. If there are currently playing 10 ambulance sounds with the same RookAudioController the 11th will not be not played if PlayLimit is set to 10.

## Let's Play

There are three ways to play audio on RookAudioController
- by Blueprints
- by C++
- by AnimationNotification

### Blueprints
With your RookAudioController ready, let's just open the level blueprint. Right click on it and look in context menu for Rook. Expanded Rook category should look like that:

![](http://i.imgur.com/OHQJkzn.png)

Now select Play. Here You need to provide a blueprint with our RookAudioController and a Parent. Parent has to be actor and for test purposes. You can drag and drop EmptyActor on scene, go back to the blueprint and with right click choose [Reference](https://docs.unrealengine.com/latest/INT/Gameplay/HowTo/ReferenceAssets/Blueprints/). Now add Event BeginPlay node, connect nodes so it should more or less look like this:

![](http://i.imgur.com/diph6Mo.png)

You can also play the same RookAudioController blueprint with different actors - useful with 3D sounds

![](http://i.imgur.com/0gaN1XN.png)

### C++

Please remember to include important headers. Example below is just a test to show how play Rook audio in C++.

Header file:
```c++
#pragma once

#include "GameFramework/Actor.h"
#include "TestActor.generated.h"

UCLASS()
class MYPROJECTCODE_API ATestActor : public AActor
{
	GENERATED_BODY()
	
public:	
	// Sets default values for this actor's properties
	ATestActor();

	// Called when the game starts or when spawned
	virtual void BeginPlay() override;
	
	// Called every frame
	virtual void Tick( float DeltaSeconds ) override;

	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "TestActor")
	class USoundWave* Audio;
	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "TestActor")
	class UCurveFloat* Curve;

	class URookAudioController* RookAudio = nullptr;
	
private:
	FTimerHandle TimeHanlder;
	void CreateRookAudio();
	void PlayAudio();
	void StopAudio();
};
```

CPP file:
```c++
#include "MyProjectCodePrivatePCH.h"
#include "MyProjectCode.h"
#include "TestActor.h"
#include "RookAudioController.h"
#include "RookEnums.h"
#include "RookStructs.h"
#include "Runtime/Engine/Classes/Sound/SoundWave.h"
#include "Runtime/Engine/Classes/Curves/CurveFloat.h"

// Sets default values
ATestActor::ATestActor()
{
 	// Set this actor to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;

}

// Called when the game starts or when spawned
void ATestActor::BeginPlay()
{
	Super::BeginPlay();
	CreateRookAudio();
}

void ATestActor::CreateRookAudio() {
	if ( Audio && Curve ) {
		RookAudio = NewObject<URookAudioController>( this );
		FMonoAudioModel MonoAssts;
		MonoAssts.AudioAsset = Audio;
		RookAudio->AudioSourceModel.MonoAssets.Add( MonoAssts );
		RookAudio->AudioSourceModel.VolumeOverDistanceCurve = Curve;
		RookAudio->AudioSourceModel.PlaybackOption = EPlayback::Loop;
		
		GetWorld()->GetTimerManager().SetTimer( TimeHanlder, this, &ATestActor::PlayAudio, 3.0f, false );
	}	
}

void ATestActor::PlayAudio() {
	RookAudio->Play( this );
	GetWorld()->GetTimerManager().SetTimer( TimeHanlder, this, &ATestActor::StopAudio, 3.0f, false );
}

void ATestActor::StopAudio() {
	RookAudio->Stop();
}

// Called every frame
void ATestActor::Tick( float DeltaTime )
{
	Super::Tick( DeltaTime );

}
```
### AnimationNotification

For test purpose You should create new project based on ThirdPersonPerspective example since it already has character with animation. Now find manequin Run animation. On the timeline right click and expand Add Notify

![](http://i.imgur.com/6ok8siC.png)

Select RookPlayAudioNotification and click on it. You will see in details (on the right side) a simple setup where You can place an audio blueprint, e.g. footstep.

![](http://i.imgur.com/3z0TMtR.png)

Now every time animation hits this key it will play audio with Your setup.

## Additional

### Stop node
You can stop audio from blueprint Stop node using Rook context menu

![](http://i.imgur.com/EpX3YIR.png)

### Pause node
You can pause audio from blueprint Pause node using Rook context menu

![](http://i.imgur.com/ukqqlSr.png)

### Debug lines node
By using this node and setting it as Enable You will see serunding 'spheres' around the actor which has this particle 3D RookAudioController. Audio Gain (Volume) has blue color, for Lowpass it's yellow and for Bandpass it's green. Note that this feature is just for editor.

![](http://i.imgur.com/q4kkZmC.png) 

### Changing EAX node
Whenever You want to change EAX on RookAudioController, You can use this node for that. Be aware that in future there will be also an EAX Volume Boxes (not yet implemented).

![](http://i.imgur.com/nPFLQjP.png)

### Change Surface node
If You want to change current Surface type for ex. while character steps on metal/wood/stone floor, You can use this node to set current Surface.

![](http://i.imgur.com/C7lEJQ9.png)

### Changing dB
This node is used for changing multichannel audio decibels. Be aware that in future there will be music system and mixer which will change this value on runtime.

![](http://i.imgur.com/Q5WgIyB.png) 