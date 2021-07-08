# Example PIAACMC design

## Overviews of scripts

The top-level script is **coffee-runPIAACMCdesign**, which is used to set up examples (e option) or perform specific design stpes (m option).

The usual sequence of scripts is :

- **coffee-runPIAACMCdesign** called by user.
- **coffee-run** called by coffee-runPIAACMCdesign.
- **coffee-runopt** called by coffee-run.
- **coffee-sim** called by coffee-runopt.
- **coffee-runPIAACMC** called by coffee-sim.


The coronagraph design parameters are stored in the conf subdirectory.

To run design step xx :

	$ coffee-runPIAACMCdesign -m xx

Note that all steps from 0 to xx will be completed when running the command with argument xx.


## Set up example configuration

Choose example design parameters :

	$ coffee-runPIAACMCdesign -e 0

Check current settings/configuration :

	$ coffee-run -h

The following files and directories should appear:

- **pup_2048.fits** Input pupil
- **conf** Directory, containing text files for relevant design parameters




## Step 1: CREATE PIAACMC MONOCHROMATIC DESIGN

To run design step 1 :

	$ coffee-runPIAACMCdesign -m 1

An apodization function is created for the user-specified focal plane mask radius. The focal plane mask complex transmission is optimized along with the apodization profile, assuming a circular mask. All computations are done in monochromatic light for an annulus pupil fully defined by its inner and outer radii.

Runtime:

    coffee-runPIAACMCdesign -m 1  2771.29s user 23.61s system 645% cpu 7:13.15 tot

A monochromatic PIAACMC is produced with an ideal phase-shifting complex amplitude focal plane mask.

~~~
    FLUX   0    460340.0000 1.000000
    FLUX   1    460340.0000 1.000000
    FLUX   2    460340.0000 1.000000
    FLUX   3    460340.0000 1.000000
    FLUX   4    460340.0000 1.000000
    FLUX   5    460339.8624 1.000000
    FLUX   6    460339.8624 1.000000
    FLUX   7     91751.5104 0.199312
    FLUX   8      1743.8470 0.003788
    FLUX   9      1743.8470 0.003788
    FLUX  10      1743.8465 0.003788
    FLUX  11      1533.8068 0.003332
COMPUTING UNRESOLVED SOURCE PSF -*- [0.000000 x 0.000000]
SCORINGTOTAL = 2436.000000  2436.000000
Peak constrast (rough estimate)= 140779 -> 6.64323e-07
piaacmcopticalsystem.flux[0]  = 460340
SCORINGMASKTYPE = 0
[0] Total light in scoring field = 4.19682e+07, peak PSF = -1, SCOTINGTOTAL = 2436   -> Average contrast = 8.12991e-08

coffee-runPIAACMCdesign -m 1  2787.85s user 22.26s system 766% cpu 6:06.43 total
~~~


## Step 2: Compute on-axis PSF

	$ coffee-runPIAACMCdesign -m 2

This is a repeat of the PSF computation done at the end of previous step. Results should be identical.

~~~
    FLUX   0    460340.0000 1.000000
    FLUX   1    460340.0000 1.000000
    FLUX   2    460340.0000 1.000000
    FLUX   3    460340.0000 1.000000
    FLUX   4    460340.0000 1.000000
    FLUX   5    460339.8624 1.000000
    FLUX   6    460339.8624 1.000000
    FLUX   7     91751.5104 0.199312
    FLUX   8      1743.8470 0.003788
    FLUX   9      1743.8470 0.003788
    FLUX  10      1743.8465 0.003788
    FLUX  11      1533.8068 0.003332
COMPUTING UNRESOLVED SOURCE PSF -*- [0.000000 x 0.000000]
SCORINGTOTAL = 2436.000000  2436.000000
Peak constrast (rough estimate)= 140779 -> 6.64323e-07
piaacmcopticalsystem.flux[0]  = 460340
SCORINGMASKTYPE = 0
[0] Total light in scoring field = 4.19682e+07, peak PSF = -1, SCOTINGTOTAL = 2436   -> Average contrast = 8.12991e-08

coffee-runPIAACMCdesign -m 2  143.26s user 4.46s system 388% cpu 38.018 total
~~~


## Step 3: Specify input pupil geometry

	$ coffee-runPIAACMCdesign -m 3

The pupil (previously an annulus) is updated to the user-specified pupil.

~~~
coffee-runPIAACMCdesign -m 3  0.24s user 0.21s system 103% cpu 0.439 total
~~~


## Step 4: Compute on-axis PSF with final pupil geometry

	$ coffee-runPIAACMCdesign -m 4

~~~
    FLUX   0    414870.0000 1.000000
    FLUX   1    414870.0000 1.000000
    FLUX   2    414870.0000 1.000000
    FLUX   3    414870.0000 1.000000
    FLUX   4    414870.0000 1.000000
    FLUX   5    414869.8759 1.000000
    FLUX   6    414869.8759 1.000000
    FLUX   7    116026.7259 0.279670
    FLUX   8     35551.1242 0.085692
    FLUX   9     35551.1242 0.085692
    FLUX  10     35551.1137 0.085692
    FLUX  11     34896.2847 0.084114
COMPUTING UNRESOLVED SOURCE PSF -*- [0.000000 x 0.000000]
SCORINGTOTAL = 2436.000000  2436.000000
Peak constrast (rough estimate)= 3.62956e+08 -> 0.00210877
piaacmcopticalsystem.flux[0]  = 414870
SCORINGMASKTYPE = 0
[0] Total light in scoring field = 4.28616e+10, peak PSF = -1, SCOTINGTOTAL = 2436   -> Average contrast = 0.000102227

coffee-runPIAACMCdesign -m 4  146.13s user 4.00s system 405% cpu 36.994 total
~~~


## Step 5: Compute Lyot stops shapes and locations

Volume (3D) intensity cubes are computed near the Lyot stop position and then used to optimize Lyot stop(s) shape(s) and position(s).

To optimize the Lyot stop shape and location, intensity 3D cubes are computed for both on-axis point source (starlight) and incoherent off-axis light. The off-axis incoherent light is computed as the incoherent sum of light for a set of off-axis point source (18 sources, on two circles around the optical axis). This requires a large number of Fresnel propagations, so this step is quite time-consuming.

Once the on-axis and off-axis 3D cubes are computed, the Lyot stop(s) is/are optimized to reject on-axis light while transmitting off-axis light.

Main output files:

- **LcombOA.fits** off-axis light distribution.
- **LMintC_step004.fits** 3D intensity cube.
- **LyotStop0.fits** Lyot stop 0. If multiple Lyot stops, additional files present.


~~~

coffee-runPIAACMCdesign -m 5  2082.60s user 29.39s system 146% cpu 23:58.54 total
~~~

## Step 6


Lyot stop optimization
coffee-runPIAACMCdesign -m 6  2185.38s user 31.08s system 152% cpu 24:14.04 total

## Step 7

Lyot stop optimization
coffee-runPIAACMCdesign -m 7  2176.86s user 30.44s system 153% cpu 23:55.60 total

## Step 8

Lyot stop optimization
coffee-runPIAACMCdesign -m 8  2148.23s user 31.34s system 149% cpu 24:14.37 total




