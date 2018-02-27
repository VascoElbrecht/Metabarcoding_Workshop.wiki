Welcome to the Metabarcoding_Workshop wiki! Please make sure to install the following software on your Mac or Linux system.

**1)** The following software comes as pr complied packages and does not have to be installed via the command line. Download the app and place it into your applications folder. Any of the latest versions should be fine, does not have to be the exact version noted here.
* [Geneious v10.0.5](https://www.geneious.com/download/). The normal base version will work, but feel free to activate the 14-day trial version before the course if you want to edit and export sequence data.
* [Google Chrome v63.0.3239.132](https://www.google.com/chrome/)
* [FastQC v0.11.7](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [R v3.4.3](https://cran.uni-muenster.de/) and/or [R studio v1.1.423](https://www.rstudio.com/products/rstudio/download/). We will be using the base R version on Mac, but anything with a graphical user interface should work.

**2)** Please also install the following R packages using the following commands in R:
```
install.packages(c("bold", "XML", "rentrez", "seqinr"), dependencies=T)
```

The [JAMP](https://github.com/VascoElbrecht/JAMP) and [PrimerMiner](https://github.com/VascoElbrecht/PrimerMiner) package has to be downloaded from GitHub and installed locally. Please download the latest release from [JAMP v0.35](https://github.com/VascoElbrecht/JAMP/releases) and [PrimerMiner v0.15](https://github.com/VascoElbrecht/PrimerMiner/releases), extract the zip/gz folder (double lick) and set the directory to the file.
```
setwd("~/Documents/UNI_und_VORLESUNGEN/GitHub/PrimerMiner")
install.packages("PrimerMiner", repos = NULL, type="source", dependencies=T)
install.packages("JAMP", repos = NULL, type="source")
```

**3)** We also need some command line tools. These can be installed using the terminal.
* Install [Cutadapt v1.15](http://cutadapt.readthedocs.io/en/stable/installation.html) for primer trimming. Run the following command in the terminal:
```
sudo pip install cutadapt
```
If you have problems installing cutadapt type `sudo su` in the terminal and then run the command above again.

* Next we want to install [Usearch](https://www.drive5.com/usearch/manual/install.html) and [Vsearch v2.6.2](https://github.com/torognes/vsearch/releases) which can be downloaded as already compiled programs. The 32 bit version of usearch is free, but you have to [register](https://www.drive5.com/usearch/download.html) on the website (the download link will be provided to you per mail). However, you have to move them to a folder to make them executable from the Terminal ([path variable](https://en.wikipedia.org/wiki/PATH_(variable))). You might need to change the file permissions, and also change the file name to Usearch / Vserch.
Rename the usearch file to "usearch" and move it e.g. to the folder "/usr/local/bin/". Make sure you give the system permission to run the file with `chmod`(in the terminal):
```
cd path/to/usearch/file/on/your/computer # navigate to file
sudo mv usearch /usr/local/bin           # move it into the right place
chmod +x /usr/local/bin/usearch          # Allow your computer to use it
```
The same has to be done for vsearch. You can check if all programs are installed correctly by typing `vsearch`, `usearch` or `cutadapt in the terminal.

**4)** For sequence identification, it would also good if you have a [bold account](http://www.boldsystems.org/). We will likely also have time to take a look at the new online tool [mBRAVE](http://mbrave.net/), which will allow you to automatically analyse your metabarcoding data in the cloud and identify taxonomy directly using BOLD. Feel free to also an account and [write me](mailto:luckylion07@googlemail.com) your full names (First and Family name), then I add you to the mBRAVE project we have created for the course.

**5)** Should you run into trouble, please write Vasco an [e-mail](mailto:luckylion07@googlemail.com). Looking forward to having you in the course!
