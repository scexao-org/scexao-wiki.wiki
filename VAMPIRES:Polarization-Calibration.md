# VAMPIRES Polarization Calibration

❓ TODO: Should we Gen2 archive these cals?

## AO188 HWP and Image Rotator Calibrations

When a PDI run is done on VAMPIRES an associated set of Mueller matrix calibration data should be taken using the AO188 flat lamp. This ensures accurate correction of the instrumental polarization and crosstalk.

To perform PDI calibrations, VAMPIRES must be behind AO188 and an operator or day-crew member must be at the summit to enable the AO188 calibration source. The total time to take calibration data for all filters is 2.5 - 3 hours.

> 🤝 **FastPDI**
> 
> These calibrations are valuable for FastPDI, too. Consider coordinating with Kudo-san for FastPDI or attempting yourself, since you can archive FastPDI in the background of VAMPIRES without too much hassle.

### Setup

Ahead of time decide which HWP angles and image rotator angles you want to test. For now, these must be hand-written inside vControl- talk to Miles or Barnaby for help. Set up the AO188 flat lamp at a higher amplitude, typically 2.6 amps. Test the exposure settings- you'll want to keep the exposure time between 10 and 100 ms.

#### Calibration data

Take darks for the exposure settings used for each filter, at least one for each EM gain level. This can be done after the cal source is removed. You can take flats with the polarizer removed, or you can create a master flat from a set of flats from different HWP angles.

### Procedure

#### 1. Insert the polarizer

Insert the linear polarizer using the WPU on garde- use `Select Operation > Move In` and then `Move / Exec`
<img width="778" alt="image" src="https://user-images.githubusercontent.com/14099459/220768191-a5e38c8a-9fce-4dc7-82c3-8697ac0ee181.png">

#### 2. Insert the HWP

From the same WPU dialog as the polarizer, insert the HWP stage- `Select Operation > Move In` and then `Move / Exec`

<img width="772" alt="Screen Shot 2023-02-22 at 11 55 20" src="https://user-images.githubusercontent.com/14099459/220768500-ec727181-c1d6-4563-b6f4-23baa3c95879.png">


#### 3. Run automated procedure

There is an automated function `Run AO188 HWP Cal` inside vControl which iterates through image rotator and HWP angle combinations. 

![Screen Shot 2023-02-13 at 01 05 09](https://user-images.githubusercontent.com/14099459/218441594-e94f4f1f-e513-4c70-86e2-529f6e1a2dc1.png)

You will have to manually execute it for each filter you want to test. You set the data type to "FLAT". You will be prompted to make sure the polarizer is in and you can see the estimated time without overheads to image each rotator and HWP position with the current exposure settings.

> ⛔️ **Abort**
>
> If you need to abort, press "abort" and all loops will stop. If you start the cal again, it will start from the beginning of all the image rotator and HWP angle combinations.


## SCExAO QWP Calibrations

To be written!