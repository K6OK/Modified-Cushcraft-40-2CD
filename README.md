# Modified 2-Element 40 Meter Yagi (Cushcraft 40-2CD)

Ham radio DIY project detailing modifications to a **Cushcraft 40-2CD** 2-element 40-meter (7 MHz) HF Yagi beam antenna. Installed at 65 ft on a Rohn 25G tower, this modification replaces the stock loading coils for improved efficiency. Also improvements to boom/element connections to increase high-wind survivability.

In 2016 I purchased a well-worn 40-2CD. I cleaned up the stock loading coils and replaced rusty hardware and installed it. After using it in its stock configuration I decided to make two improvements: replace the stock loading coils and make it more wind resistant.

## Loading coils

The stock OEM coils use closely wound enameled wire on a solid form:

| Parameter | Value |
|-----------------|--------------------------|
| Form            | 0.75 in solid fiberglass |
| Wire            | 12 AWG copper, enameled  |
| Coil Length     | 5.76 in                  |
| Turns           | 67                       |
| Coil L/D ratio  | 7.6                      |
| Inductance      | 11.5 uH                  |
| ESR             | 1.5 ohm                  |
| Q (theoretical) | ~ 295                    |

![Figure 1: OEM stock loading coils](images/figure-1-oem-loading-coils.png)

*Figure 1: OEM stock loading coils*

In general, a loading coil for an HF antenna should have a L/D ratio between 0.5 and 2, use large conductors and have turns spaced roughly twice the wire diameter. This will increase the magnetic field coupling, reduce stray capacitance, reduce resistance losses and result in a higher Q.

The best solutions are the W6NL Moxon or to make air coils out of 0.25-in copper brake line, but both of those require considerable material and fabrication. I wanted something cheap, easy and lightweight while leaving most of the original antenna intact.  So I came up with this compromise:

![Figure 2: Homebrew lightweight higher Q loading coil](images/figure-2-homebrew-coil.png)

*Figure 2: Homebrew lightweight higher Q loading coil*

**Description**

| Parameter | Value |
|-----------------|-----------------------------------------------|
| Form            | 4.0 in diameter 2mm wall PVC sewer drain pipe |
| Wire            | 9 AWG aluminum “craft” wire                   |
| Coil Length     | 4.5 in                                        |
| Turns           | 12.3                                          |
| Coil L/D ratio  | 1.1                                           |
| Inductance      | 11.5 uH                                       |
| ESR             | 0.7 ohm                                       |
| Q (theoretical) | ~ 650                                         |

- I opted for aluminum wire because it’s light and eliminates the copper-to-Al corrosion issue.
- The 9 AWG alum wire has ~ 25% less DC resistance vs the 14 AWG copper it replaced.
- “Craft” wire is easy to form and bend, but once bent, holds its shape.
- The pipe is NOT 3.5 in (nominal 4.0 in) Sched 40 sprinkler pipe – too heavy, has 0.23 in thick walls. Dielectric losses is a function of wall thickness.
- The factory coils were unwound and the bare OEM 0.5 in fiberglass rod is kept as is. The new coil assembly is bolted to it.
- The rectangular cut-outs (one each side) are there to reduce wind lift and drag.

Four identical coils were made. Each made with 12.3 turns and measured/adjusted to provide 11.5 uH, to match the OEM inductance. I used a RigExpert AA-30 to measure inductance.

The antenna is optimized for maximum gain and F/B ratio for the CW and FT8 portion of the band. A 4NEC2 model was run, using the new coils (z=65 ft):

![Figure 3: 4NEC2 model at 7075 kHz where peak gain and F/B occur](images/figure-3-4nec2-model.png)

*Figure 3: 4NEC2 model at 7075 kHz where peak gain and F/B occur*

In the plot above, f = 7075 kHz, gain 10.4 dB (3.9 dBd), F/B = 19.6 dB. SWR 1.3.

Note that in these antennas the peak gain and F/B occur below where SWR is lowest. And so I adjusted the outer element tips for minimum SWR about 100 kHz higher than where max gain and F/B are expected to be.

As expected with any shortened antenna with loading coils, the bandwidth doesn’t cover the whole band:

| Freq (kHz) | SWR |
|------------|-----|
| 7000       | 2.4 |
| 7040       | 2.0 |
| 7075       | 1.3 |
| 7150       | 1.0 |
| 7300       | 2.1 |

## Structural Improvements

The factory 40-2CD relies on U-bolts for mast-to-boom and element-to-boom connections. In gusty high winds the friction provided by the U-bolts isn’t high enough and parts and the elements would slip and rotate.

![Figure 4: Telephoto of the factory driven element to boom connection](images/figure-4-factory-connection.png)

*Figure 4: Telephoto of the factory driven element to boom connection*

The feedpoint was upgraded by adding a plate and Stauff clamps. Not visible but the plate is pinned to the boom to prevent rotation around the boom. In the factory configuration the elements hang unsupported and are “floppy” in any breeze or wind. Struts were added and Mastrant-M (3mm) low-creep rope was used to provide truss support to help limit flapping.

![Figure 5: Element support truss](images/figure-5-element-support-truss.png)

*Figure 5: Element support truss*

![Figure 6: Feedpoint strengthened using a plate and Stauff clamps. Two aluminum angle struts were added to provide truss support with ropes.](images/figure-6-feedpoint.png)

*Figure 6: Feedpoint strengthened using a plate and Stauff clamps. Two aluminum angle struts were added to provide truss support with ropes.*

## Performance

I didn’t have the ability to measure the before and after performance. With coils where Q is more than 2x better than the OEMs, a gain of 2 to 3 dB is the expected result. Higher Q coils on the reflector will improve the F/B ratio and give a deeper null. Subjectively I feel the antenna transmits and hears better now.

After nearly two years in place, structurally it remains stable and hasn’t had boom or element slippage since installation. Note: I live in the relatively mild climate of Northern California. Using the lightweight PVC coil form might not hold up in severe climates, especially if there’s heavy ice accumulation.

Below is a map of 1669 QSOs that have been made since the beam was modified:

![Figure 7: Map of 1,669 QSOs made with the modified Cushcraft 40-2CD](images/figure-7-qso-map.png)

*Figure 7: Map of 1,669 QSOs made with the modified Cushcraft 40-2CD*

So far I’m happy with how this project turned out.

Good DX and 73

Jim K6OK
