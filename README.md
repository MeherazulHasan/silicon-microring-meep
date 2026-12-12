# 2D Silicon Microring Resonator (MIT MEEP)

This is a simple 2D FDTD simulation of an SOI microring resonator around 1550 nm using `pymeep`.

## Main settings
- Silicon index : `3.48`
- Cladding index : `1.44`
- Waveguide width: `0.45` 
- Ring radius : `3.5` 
- Gap: `0.15` 
- Resolution: `25`
- Cell size: `13.44 x 14.64` 

## How I ran it
```bash
pixi run python ring_sim.py
