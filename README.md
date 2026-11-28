<div align="center"><img src="https://github.com/kumoishibo/Kumo-2.5/blob/main/Images/StampLogo.png?raw=true" width=20% alt="Kumo Logo" ></div>

# Kumo 2.5
A 2.5" drone frame. Star shaped dual arm design available both in printable and carbon fiber cut files in [STL](STL/) and [CAD](CAD/) formats.

This project was born out of the desire for building a robust freestyle 2.5" 2S quad. Something with a bit more power and wind resilience than a whoop, but still relatively quiet and durable against crashes. Since breaking an arm on a mono-body frame, would require a completely new base plate, I opted for an A frame limb which led to this star shape. 

My vision for this project was to create an open-source frame design that could be iterated and shared with accessible options. 

![](Images/FreestyleVsRaceMode.jpg)
## Contents

1. [Elements](#elements)
2. [Design](#design)
3. [3D_Print_Parts_Accessories](3D_Print_Parts_Accessories.md)
4. [Recommended Setup](#recommended-setup)
5. [Tune](#Tune)
6. [Videos](#Videos)
7. [Authors](#Authors)
8. [Versions](#Versions)
9. [Changelog](#Changelog)

## Elements

- Open Source as CC-BY 4.0
- Designed as a more robust toothpick with AIO or other light stacks. Primarily the HDZero AIO15
- Squished X geometry (4mm stubbier to get the props a bit less in frame)
- Slam deck to keep center of gravity along propeller line
- Rigid Design
- Camera mount designed for 25/35deg HDZero Lux. Also compatible with the [Kayoumini camera mounts ](https://www.printables.com/model/1330393-kayoumini-camera-tpu-print-support)
## Design
![](Images/Kumo-Beta.png)
### Name
With a total of 8 limbs, the name Kumo/くも (Spider in Japanese) came to mind.
### Frame Design
The objective of the dual arm 'A' frame helps distribute the load and brace against impacts and avoid stress concentrations. At the cost of weight and carbon alignment, the hollowed out A frame aims to allow low profile builds such as analog and HDZero AIO, or taller double stack digital builds. 

![](Images/Kumo_BetaDrawing.png)
### Freestyle vs Racing configuration
By using a standard 25.5mm camera canopy to sit on the AIO, the platform can be turned to a racing configuration with a cutout on the main plate for a battery strap or re-purpose the standoff holes for mounting a slide in battery bay.

![](Images/FreestyleVsRacingWeight.jpg)

### Slam Deck and Center of gravity
Keeping the center of gravity low with 8-12mm standoffs helps reduce effort in flips. Sweet spot for avoiding battery strikes with props sits around 10-11mm standoff while also providing plenty of room for wire routing. For a tighter fit, 8-9mm standoffs can be used. Photo below is of 11mm standoff.

![](Images/Center%20of%20Gravity.png)
### Printed frame vs Carbon Fiber
Original test builds used a variety of 3D printed versions yielding varying stiffness and weight. 
Thickened printed version in PETG-CF to increase stiffness and improve impact resilience. In this version I was still using the stick antenna from BetaFPV

![](Images/PrintedKumo-Bottom.jpg)

Stubby version of frame cut from 2.5mm Carbon Fiber with RHCP antenna for improved weight and video signal

![](Images/Kumo-Stubby-Assembled.jpg)

Noise comparison between tunes of 3D printed (blue) and Carbon Fiber (red) variants of frame. The CF frame seemed to produce close to 10dB less noise thus requiring much less filtering  to improve responsiveness.

![](Images/PETG-CF%20vs%20CarbonFiber.png)

Carbon Fiber Frame base 3mm vs 2.5mm weight:

![](Images/BaseFrameWeight.jpg)

For some additional details about carbon fiber and lessons learned, I compiled some additional thoughts here:  [Lessons_in_Carbon](Lessons_in_Carbon.md)
## [3D_Print_Parts_Accessories](3D_Print_Parts_Accessories.md)

## Recommended-Setup

> [!NOTE]
> *At this size, every gram counts, so tradeoffs must be made to manage durability, range, battery/flight time and flight dynamics.* 

Key considerations for building: 
1. **Weight** of components: Antenna type, TPU mounts and motor guards, battery size. My goal was to have a dry weight under 70g and an AUW of under 100g. I was able to get the build under 60g by using the 2.5mm thick frame with a dipole antenna.
2. **Power**: For motor and battery size considerations, I found the HDZero 15A felt solid with 2S in terms of maneuverability. 3S seemed to add quite a bit of weight which required much more throttle to power through sharp corners. With the 2S battery, finding a balance between 8000-11000kv would likely be ideal. I tried the T-Hobby 1104 7500kv which added 4g, but gave me a bit more control with over 12025 11000kv which felt faster but twitchier. I settled for Sparkhobby 1103 at 8500kv
3. **Props**: I tested with GF 2520, 2540 and AVAN Rush (1.9" pitch). By performance, it felt like the Gemfan 2520 yielded the best performance and was less noisy than the AVAN rush. As nice as the AVAN rush felt, it had a high pitched scream that was somewhat unpleasant (and may be a nuisance around others). The GF2540 was explosive in power and worked well with the 1104 motors, but seemed better suited for racing and higher speed lines.
4. **Antenna**: The default stick antenna that comes with the HDZero AIO15 caused a bunch of problems and no matter where I placed the antenna, I always seemed to struggle with noise and range issues. Opting for a circular polarized antenna that I could push further away from the body seemed to help quite a bit in transmission quality during punch-outs. I had tried other stick antennas such as a BetaFPV linear antenna for Air75, but performance still seemed quite bad. ![](Images/Antenna.png)
5. **Accessories**: The HDZero AIO15 does not come with a blackbox, which means if you wish to tune, you will need to attach an external recorder. I used a Flywoo OpenLager, which helped narrow down on some of the noise and responsiveness to cut down on propwash. I also added a simple buzzer as this tiny thing is super easy to lose. Adding 1g worth of wire/buzzer/ziptie is totally worth it in my book.
### Example build:
- HDZero AIO15 + Lux camera
- Sparkhobby 1103 8500kv
- Gemfan Hurricane 2520
- Stick dipole antenna or Newbeedrone RHCP Honey Dipper Antenna
- 2S battery (380-580mAh)
- Active Buzzer and Flywoo OpenLager blackbox
## Tune
Betaflight defaults were fairly decent for me, but minor tweaks have helped improve propwash. Carbon fiber frame also was less susceptible to vibrations and required less filters.

PID profile settings are almost stock. I used PIDToolbox and suggestions from [this video](https://www.youtube.com/watch?v=ehvQm8Rqrzk). Angle limit was set to 30 during auto-wobble script.

![](Images/PID_Profile.png)

For the filter, removing the first lowpass and tightening the notch filters helped reduce delay while still cleaning the noise.

![](Images/FilterSettings.png)

I also set the filter weights and q value to the following:
`rpm_filter_weights = 100,60,70`
`rpm_filter_q = 1000`

Resulting first harmonics were still present, with **Roll** requiring a bit more attention, yet fairly solid from what I can tell.

![](Images/NoiseFiltering.png)
## Videos

[![](Images/Kumo-FlightFootage.BetaProgram.png)](https://www.youtube.com/watch?v=Ny0fuRnUhSA)

[![](Images/KumoAlpha.png)](https://www.youtube.com/watch?v=yigupcZ6LEk)
## Authors
The Kumo project was designed and contributed by:
- [Kumoi](https://github.com/kumoishibo): primary designer
- [Auburn](https://github.com/Auburn): Slim 3D print version & design contributions to main
Special thanks to the test pilots who helped :
- [Jake](https://jake-white.com/): first test pilot
- J: Anonymous contributor
## Versions
For a list of past created iterations, here is a [Google sheet of various versions with specs, components and photos](https://docs.google.com/spreadsheets/d/1-7FYr2rQ0BzAxG1OKXEforiyXhu9mfht/edit?usp=sharing&ouid=105765567366009761045&rtpof=true&sd=true)
List of file versions in repo:
- Kumo Beta (latest version compatible with Freestyle and Racing)
- Kumo TrueX (Experimental carbon perfectly aligned with limbs)
- Outdated versions (single arm design):
	- Kumo Alpha
	- Kumo Slim (less material, more fragile)
	- Kumo Stubby (similar to sharp version with stubby motor mount)
	- Kumo Frog (quite heavy and poorly designed skeletonized parts)
	- Kumo ChunkyFrog (more material, more cutouts, poor access to usb port)
	- Kumo Offaxis (interesting attempt to merge top/bottom plate with flipped parts. Too heavy, poor skeletonization, no top/bottom usb access, no battery strap)
## Changelog
- 11-23-2026: Archived old versions of Kumo and promoted Beta version to current. Reorganized folder structure to improve navigation.
- 9-12-2026: Added TrueX version of Kumo
- 6-19-2026: Additions of new slim 3D printable versions by [Auburn](https://github.com/Auburn) 
- 5-21-2026: Added Git Discussion, fixed M2 clearance on bottom AIO hole (Thank you Auburn!)
- 5-19-2026: Completed Documentation V1 and published to Reddit
- 5-5-2026: CNC cut stubby frame (youtube video above)
- 4-24-2026: [Tested with 3S... a bit scary](https://www.reddit.com/r/fpv/comments/1suqytk/probably_wasnt_meant_for_3s/)
- 4-20-2026: First flight of Star shaped Kumo frame (youtube video above)
- 4-19-2026: 3D printed version of frame built![](Images/PrintedKumo-Built.jpg)
- 4-16-2026: Experimental version of 3D printed frame. Felt very flimsy, added some material around standoff mounts.
- 4-6-2026: Camera mount complete
- 3-28-2026: Experimenting with [Flipped Z design](/CAD/OutdatedDesigns/Frog_MainBody.step)
- 3-27-2026: Stress tests for impact yields concerns with single arm design![](Images/FrogFrameAnalysis%20v7.gif)
- 3-25-2026: First version of the frame (looks like a squished frog)
