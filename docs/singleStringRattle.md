---
icon: simple/markdown
---

# Example sounds for single string connected to rattle

Parameters:

``` python
    params = dict(
        sr=44100.0,
        duration=15.0,
        f0=60.0,
        beta=0.6,
        t60_0=25,
        brightness=0.9,
        rm=10000.0,
        smoothing_mod=smoothings["absolute"])
    signals = dict(
        # rattle parameters (scalars -> constant over time)
        alphac=1.0,
        kc=1e8,
        higher_bound=1e-3,
        lower_bound=-1e-3,
        rattle_position=0.8,
        # excitation / listening
        input_force=input_force,
        ex_pos=0.2,
        left_pos=0.4,
        right_pos=0.6,
    )
```

Displacement:
![type:audio](./media/singleStringRattle/Displacement1.wav)
Velocity:
![type:audio](./media/singleStringRattle/Velocity1.wav)

With output position modulation

``` python
left_pos=0.4 + lfo(freq=2, amp=0.2),
right_pos=0.6 + lfo(freq=1.5, amp=0.2),
```

Displacement:
![type:audio](./media/singleStringRattle/Displacement1_posmod.wav)
Velocity:
![type:audio](./media/singleStringRattle/Velocity1_posmod.wav)

With rattle position modulation instead

``` python
rattle_position=0.8 + lfo(freq=0.8, amp=0.2),
```

Displacement:
![type:audio](./media/singleStringRattle/Displacement1_rattleposmod.wav)
Velocity:
![type:audio](./media/singleStringRattle/Velocity1_rattleposmod.wav)

If the rattle width is reduced to zero, slide guitar is obtained

``` python
higher_bound=0,
lower_bound=-0,
```

Displacement:
![type:audio](./media/singleStringRattle/Displacement1_slide.wav)
Velocity:
![type:audio](./media/singleStringRattle/Velocity1_slide.wav)

## Consistency of rattle stiffness setting in the zero length linear rattle force case

Using a given setting, for a zero length rattle with linear force, the stiffness changes the sound as follow (for two fundamental frequencies)

low:
![type:audio](./media/singleStringRattle/outVelocity50_constantk1.wav)
![type:audio](./media/singleStringRattle/outVelocity150_constantk1.wav)

medium low:
![type:audio](./media/singleStringRattle/outVelocity50_constantk2.wav)
![type:audio](./media/singleStringRattle/outVelocity150_constantk2.wav)

medium high:
![type:audio](./media/singleStringRattle/outVelocity50_constantk3.wav)
![type:audio](./media/singleStringRattle/outVelocity150_constantk3.wav)

high:
![type:audio](./media/singleStringRattle/outVelocity50_constantk4.wav)
![type:audio](./media/singleStringRattle/outVelocity150_constantk4.wav)

For low values of $k_c$, the string does not "see" the rattle. For medium values, there is a beating behavior. For high values, and if the value of $m$ is also high, the frequency shifts to that of the reduced length string.

# Sound map

<iframe src="./maps/map1.html" title="Sound map"
  style="width: 100%; height: 540px; border: 0;"></iframe>
