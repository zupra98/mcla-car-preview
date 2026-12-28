# MCLA car previews

Pictures of MCLA add-on cars built by `port_car.py`, rendered **without the game** by
`tools/car_view.py`. The viewer applies the same moves the LARecomp loader applies:
`PlaceCar` (yaw / pitch / roll, scale, offset), each slot's donor bone frame, and the
donor's wheel positions (plain grey stand-in wheels: the donor wheels sit where the
game will put them, so the arches can be checked).

These are previews of the built mod, not in-game screenshots.

## 2000 Audi S4 (`vp_2000_audi_s4`, donor `vp_am_vantage_07`) - alignment fix

Build: `yaw = 180` (model nose was at +z), `scale = 0.99933`,
`offset = 0 0.1176 0.0317`. Every slot has a donor bone rest pose frame
(`bumper_f0`, `bumper_r0`, `skirts0`, `hood0`, `headlight0`, `taillight0`,
`interior0`, `fenders0`).

![4 views: front 3/4, rear 3/4, side, top](audi_s4/sheet.jpg)

- Front 3/4: [audi_s4/front34.jpg](audi_s4/front34.jpg)
- Rear 3/4: [audi_s4/rear34.jpg](audi_s4/rear34.jpg)
- Side: [audi_s4/side.jpg](audi_s4/side.jpg)
- Top: [audi_s4/top.jpg](audi_s4/top.jpg)
- Front: [audi_s4/front.jpg](audi_s4/front.jpg)
- Rear: [audi_s4/rear.jpg](audi_s4/rear.jpg)
- Build report: [audi_s4/report.txt](audi_s4/report.txt)

On the Vantage donor the body drawable draws no `CarGlass` in car space, so the
windows travel with the shell in the `fenders0` slot (which does draw `CarGlass`),
and `body_lod_0` takes the black trim, frames and undercarriage parts the body draws
in car space. 11 materials use a substitute effect the donor drawable really renders
(listed in the build log).
