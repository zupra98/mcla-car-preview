# MCLA car previews

Pictures of MCLA add-on cars built by `port_car.py`, rendered **without the game** by
`tools/car_view.py`. The viewer applies the same moves the LARecomp loader applies:
`PlaceCar` (yaw / pitch / roll, scale, offset), each slot's donor bone frame, and the
donor's wheel positions (plain grey stand-in wheels: they sit where the game will put
the wheels, so the arches can be checked).

Folders named `*_ingame` hold real screenshots from the running game. The others are
previews of the built mod, not in-game screenshots.

## 2000 Audi S4 (vp_2000_audi_s4, donor vp_am_vantage_07) - alignment fix

Fixed: yaw = 180 now ships in parts.txt, every slot has the donor's real bone rest pose (bumper_f0 0 0.35645 -1.90051, hood0 0 0.872981 -0.690739, ...), and glass rides in fenders0 because the Vantage body draws no CarGlass in car space.

![4 views: front 3/4, rear 3/4, side, top](audi_s4/sheet.jpg)

More views: [front34](audi_s4/front34.jpg) | [rear34](audi_s4/rear34.jpg) | [side](audi_s4/side.jpg) | [top](audi_s4/top.jpg) | [front](audi_s4/front.jpg) | [rear](audi_s4/rear.jpg)

Build report:

```
    car vp_2000_audi_s4  donor vp_am_vantage_07  model 2000_audi_s4.glb
    turn yaw 180 pitch 0 roll 0  scale 0.99933  offset [0.0, 0.1176, 0.0317]
    frames: bumper_f0, bumper_r0, fenders0, headlight0, hood0, interior0, skirts0, taillight0
    passes 122  triangles 141311
```

![front34](audi_s4/front34.jpg)

![rear34](audi_s4/rear34.jpg)

## 2000 Audi S4 - IN GAME (rebuilt mod)

Real screenshots from the running game, made on 2026-12-28 after the rebuild.

![4 views: front 3/4, rear 3/4, side, top](audi_s4_ingame/sheet.jpg)

More views: [front34](audi_s4_ingame/front34.jpg) | [rear34](audi_s4_ingame/rear34.jpg) | [side](audi_s4_ingame/side.jpg) | [closeup_side](audi_s4_ingame/closeup_side.jpg) | [rear](audi_s4_ingame/rear.jpg)

Build report:

```
    MCLA in-game screenshots: 2000 Audi S4 (vp_2000_audi_s4), donor vp_am_vantage_07
    Game log: H:/games/MCLA/game/logs/larecomp_090.log (started 2026-12-28 20:30:37)
    Mod: rebuilt 2000_audi_s4 (yaw 180, real donor bone frames, glass in fenders0)
    
    Loader log for this car:
      placed at scale 0.9993, box (-0.95 0.01 -2.21) to (0.95 1.38 2.27)
      every slot written in its bone's frame, e.g. bumper_f0 box (-0.86 -0.23 -0.31)..(0.86 0.20 0.32)
      fenders0_lod_0 box (-0.95 0.14 -2.09)..(0.95 1.38 2.20)
      23 file(s) from donor vp_am_vantage_07
    Errors: body_lod_2 took no geometry at all (far-distance LOD of the trim group; body_lod_0/1 are fine).
    
    Pictures: front34 (garage), rear34 (street), side (street), rear (street), closeup_side (street).
```

![front34](audi_s4_ingame/front34.jpg)

![rear34](audi_s4_ingame/rear34.jpg)

