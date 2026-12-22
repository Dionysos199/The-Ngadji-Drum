# The Ngadji Drum

**A VR experience about a sacred drum that was taken from its people.**

The ngadji is a sacred drum of the Pokomo people of Kenya. British colonial officials seized it in 1902, and it has been in the British Museum since 1908. The Pokomo have asked for its return.

The experience sheds light on the historical and spiritual importance of the drum, and on the need for its return to its community.

[![Watch The Ngadji Drum](https://i.ytimg.com/vi/Tlzw69UCX1c/hqdefault.jpg)](https://www.youtube.com/watch?v=Tlzw69UCX1c)

*Click to watch the video (3:34).*

## The story

The ngadji is a sacred drum. Only an initiated few may play it, or even look at it. Because of that, and because it is hidden away from visitors, I wasn't sure I should represent it.

The story is inspired by myths that surround the drum and by animism, the belief that every object has a soul. Here the drum is alive. It tries to communicate with you, the visitor to the museum. It shows you where the stick is and encourages you to play, because only then does it have the power to break through the walls of the museum and force its way back to where it belongs.

![User journey, drawn as a storyboard](https://static.wixstatic.com/media/c708a3_ccfed1511c2249d1bb525521b7176946~mv2.png)

*The user journey.*

## The experience

The drum answers to how you play. Every few hits the space moves on to its next phase.

- Holding your hands near the drum triggers a response before you touch it.
- Harder hits make the museum lights fail for longer.
- Trees and roots grow into the room.
- The walls shake with the sound of the drum. A Fourier transform of the sound drives the movement.
- After enough strong hits, the cracked walls explode. They were fractured in Blender and are released as physics objects in Unity.
- Outside is the landscape the museum had shut out.

## How to play

1. Walk up to the drum and hold your hands over it.
2. Take the drumstick from the box beside it.
3. Hit the drum, lift the stick well away, and hit again. Keep going.

## Where to look in the code

| Path | Content |
|---|---|
| `Assets/Pokomo Ngaji Drum.unity` | Main scene |
| `Assets/Scripts/drumInteraction.cs` | Hit detection, hit force and phase changes |
| `Assets/Scripts/gameManager.cs` | The five phases |
| `Assets/Scripts/WallsReaction.cs` | Walls driven by the sound spectrum of the drum |
| `Assets/Scripts/rootsShaderScript.cs` | Growth of the trees |

## Setup

Unity 2021.2.8f1, URP, OpenXR. Originally built for the HTC Vive. Open the main scene and press Play with a headset connected.

## Team

A third-semester team project at Hochschule Darmstadt, winter 2021/22, by Ksenia, Philipp, Lena and Imad El Khechen. I worked mainly on the interaction: the drum, the phases and how the room reacts.

## Read more

[Ngadji (drum) on Wikipedia](https://en.wikipedia.org/wiki/Ngadji_(drum)) · [Project page](https://imadelkhechen.wixsite.com/portfolio/the-ngadji-drum)
