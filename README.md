# MCLA car previews

Pictures of MCLA add-on cars built by `port_car.py`, rendered **without the game** by
`tools/car_view.py`. The viewer applies the same moves the LARecomp loader applies:
`PlaceCar` (yaw / pitch / roll, scale, offset), each slot's donor bone frame, and the
donor's wheel positions (plain grey stand-in wheels: they sit where the game will put
the wheels, so the arches can be checked).

These are previews of the built mod, not in-game screenshots.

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

