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

<!-- Displacement:
![type:audio](./media/singleStringRattle/Displacement1.wav)
Velocity:
![type:audio](./media/singleStringRattle/Velocity1.wav) -->
