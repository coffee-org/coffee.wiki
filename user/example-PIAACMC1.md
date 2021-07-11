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


## Step 5: Compute Lyot stops shapes and locations (1st pass)

Volume (3D) intensity cubes are computed near the Lyot stop position and then used to optimize Lyot stop(s) shape(s) and position(s).

To optimize the Lyot stop shape and location, intensity 3D cubes are computed for both on-axis point source (starlight) and incoherent off-axis light. The off-axis incoherent light is computed as the incoherent sum of light for a set of off-axis point source (18 sources, on two circles around the optical axis). This requires a large number of Fresnel propagations, so this step is quite time-consuming.

Once the on-axis and off-axis 3D cubes are computed, the Lyot stop(s) is/are optimized to reject on-axis light while transmitting off-axis light.

Main output files:

- **LcombOA.fits** off-axis light distribution.
- **LMintC_step004.fits** 3D intensity cube.
- **LyotStop0.fits** Lyot stop 0. If multiple Lyot stops, additional files present.
- **piaacmcparams.conf** countains updated value for Lyot stop(s) location(s).


~~~
rsl = 15.617869  ->  0.587076 0.031514   (0.700000)
rsl = 14.056082  ->  0.777930 0.044381   (0.700000)
rsl = 15.461690  ->  0.604871 0.032659   (0.700000)
rsl = 13.915521  ->  0.786421 0.044988   (0.700000)
rsl = 15.307073  ->  0.620507 0.033675   (0.700000)
rsl = 13.776366  ->  0.794427 0.045566   (0.700000)
rsl = 15.154002  ->  0.637404 0.034785   (0.700000)
rsl = 13.638602  ->  0.801745 0.046100   (0.700000)
percentile 0.990000 = 0.000007 (4152361)
v0 = 0.000007
BEST SOLUTION: 0.000000000000 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.749914673301  0.051975844371
BEST SOLUTION: 1.200196976505 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.749899177406  0.051962661641
BEST SOLUTION: 1.500246220632 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.749409208589  0.051609591789
BEST SOLUTION: 1.800295464758 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.748264657383  0.050917992781
BEST SOLUTION: 2.100344708884 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.746985514741  0.050261951163
BEST SOLUTION: 2.400393953011 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.745622500622  0.049655813600
BEST SOLUTION: 2.700443197137 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.744115828575  0.049064521943
BEST SOLUTION: 3.000492441263 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.742374051217  0.048453269837
BEST SOLUTION: 3.300541685390 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.740325977390  0.047803284133
BEST SOLUTION: 3.600590929516 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.737747812066  0.047056758181
BEST SOLUTION: 3.900640173642 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.734710370260  0.046246763114
BEST SOLUTION: 4.200689417769 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.731454522529  0.045442670511
BEST SOLUTION: 4.500738661895 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.728263300907  0.044708641452
BEST SOLUTION: 4.800787906021 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.725254285137  0.044061444750
BEST SOLUTION: 5.100837150148 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.722515737655  0.043507798567
BEST SOLUTION: 5.400886394274 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.720065343048  0.043040697512
BEST SOLUTION: 5.700935638400 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.717854580198  0.042642166052
BEST SOLUTION: 6.000984882527 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.715910365842  0.042309662240
BEST SOLUTION: 6.301034126653 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.714257142129  0.042040746310
BEST SOLUTION: 6.601083370779 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.712701832217  0.041799506727
BEST SOLUTION: 6.901132614906 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.711287405359  0.041589864555
BEST SOLUTION: 7.201181859032 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.710038781998  0.041412644317
BEST SOLUTION: 7.501231103159 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.708788532778  0.041242565147
BEST SOLUTION: 7.801280347285 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.707588748737  0.041085641194
BEST SOLUTION: 8.101329591411 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.706409890345  0.040937387949
BEST SOLUTION: 8.401378835538 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.705226439799  0.040793926794
BEST SOLUTION: 8.701428079664 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.704082086842  0.040660061851
BEST SOLUTION: 9.001477323790 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.703007590948  0.040538646995
BEST SOLUTION: 9.301526567917 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.702039456093  0.040432796584
BEST SOLUTION: 9.601575812043 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.701177429066  0.040341570260
BEST SOLUTION: 9.901625056169 / 15.002462206317    0.000000272260 / 0.000007293567  -> 0.700421070845  0.040263977402
BEST SOLUTION: 14.702412962191 / 15.002462206317    0.000000392054 / 0.000007293567  -> 0.702036140701  0.039115706660

coffee-runPIAACMCdesign -m 5  7235.31s user 111.14s system 149% cpu 1:21:59.13 total
~~~

## Step 6: Optimize focal plane mask transmission

Focal plane transmission optimization.

Main output files:

- **result_fpmt.log** list of FPM transmission values evaluated and corresponding contrast.
- **piaacmcparams.conf** countains updated value for focal plane mask transmission.

~~~
TOTAL = 0.001120
    FLUX   0    414870.0000 1.000000
    FLUX   1    414870.0000 1.000000
    FLUX   2    414870.0000 1.000000
    FLUX   3    414870.0000 1.000000
    FLUX   4    414869.8759 1.000000
    FLUX   5    414866.0151 0.999990
    FLUX   6    130245.7007 0.313943
    FLUX   7       485.4733 0.001170
    FLUX   8       485.4731 0.001170
    FLUX   9       485.4730 0.001170
    FLUX  10       464.7442 0.001120
COMPUTING UNRESOLVED SOURCE PSF -*- [0.000000 x 0.000000]
SCORINGTOTAL = 2436.000000  2436.000000
Peak constrast (rough estimate)= 409083 -> 2.37677e-06
piaacmcopticalsystem.flux[0]  = 414870
SCORINGMASKTYPE = 0
[0] Total light in scoring field = 2.57842e+07, peak PSF = -1, SCOTINGTOTAL = 2436   -> Average contrast = 6.14968e-08

coffee-runPIAACMCdesign -m 6  5427.03s user 27.21s system 707% cpu 12:50.78 total
~~~




## Step 7: Compute Lyot stops shapes and locations, 2nd pass, LStransm0 throughput

Lyot stop optimization with higher throughput requirement.




