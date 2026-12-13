[README.md](https://github.com/user-attachments/files/36280883/README.md)
# Solar PV MPPT with a Boost Converter

This is a MATLAB/Simulink model of a standalone solar panel feeding a resistive load through a boost converter. A Perturb & Observe (P&O) controller keeps the panel close to its maximum power point.

## How to run it

You need MATLAB, Simulink, Simscape and Simscape Electrical. Open `PV_MPPT_SPS.slx`, press Run and open the Scope.

The model uses powergui (discrete, Ts = 5e-6 s) and the PV Array block with the 213 W 1Soltech 1STH-215-P module. It needs MATLAB R2025a or earlier.

## How the MPPT works

VPV and IPV are taken from a Bus Selector and passed through Unit Delays. Every 50 ms, the P&O block averages them and checks how power and voltage changed since last time.

If both went up or both went down, it raises Vref by 0.5 V. Otherwise it lowers Vref by 0.5 V. This way it keeps stepping towards the peak and then hovers around it.

A PI controller then works on VPV - Vref. When the panel voltage is too high, the duty cycle goes up and pulls it down. The duty is compared with a 5 kHz sawtooth to switch the MOSFET.

## Choosing L and C

At full sun the panel gives about 213 W at 29 V. With a 20 ohm load, Vout should be around 65 V, which needs a duty of about 0.56.

- **Inductor:** allowing 30% current ripple gives 1.47 mH, so I used 1.5 mH.
- **Output capacitor:** 1% voltage ripple needs about 560 uF, so I used 680 uF.
- **Input capacitor:** the minimum is about 190 uF. I used 470 uF to keep the panel voltage steadier.

## PI tuning

I used Kp = 0.01 and Ki = 2, with the duty limited between 0.05 and 0.9 (with anti-windup).

The input side (L and C_in) resonates at about 190 Hz, so the controller has to be much slower than that. These gains give a crossover of roughly 20 Hz, mostly from the integral term. That is still fast enough to settle before the next MPPT step.

## Results

![PPV and Vout](scope_sps.png)

PV power settles at about 213 W in roughly 0.25 s, and the load voltage at about 63-64 V. The first 50 ms or so show a start-up transient, where PV power swings widely and briefly goes negative. After settling, the small bursts in the plots come and go with the P&O steps.
