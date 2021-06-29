# Example PIAACMC design


## Set up example configuration

Choose example design parameters :

	$ coffee-runPIAACMCdesign -e 0

Check current settings/configuration :

	$ coffee-run -h

The following files and directories should appear:

- **pup_2048.fits** Input pupil
- **conf** Directory, containing text files for relevant design parameters


## Step 1

Run design step 1 :

	$ coffee-runPIAACMCdesign -m 1

Running time 31mn.
Results:

	FLUX   0    460340.0000 1.000000
    FLUX   1    460340.0000 1.000000
    FLUX   2    460340.0000 1.000000
    FLUX   3    460340.0000 1.000000
    FLUX   4    460339.8619 1.000000
    FLUX   5    460335.1030 0.999989
    FLUX   6     83619.8799 0.181648
    FLUX   7      1746.9934 0.003795
    FLUX   8      1746.9934 0.003795
    FLUX   9      1746.9929 0.003795
    FLUX  10      1541.0586 0.003348

	[0] Total light in scoring field = 4.1722e+07, peak PSF = -1, SCOTINGTOTAL = 2436   -> Average contrast = 8.08222e-08



## Step 2

