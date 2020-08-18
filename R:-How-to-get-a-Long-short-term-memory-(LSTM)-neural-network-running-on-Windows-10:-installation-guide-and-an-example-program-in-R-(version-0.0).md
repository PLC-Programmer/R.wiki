keywords: R, Windows 10, python, miniconda, tensorflow, keras

Wikipedia: what is a LSTM? --> [Long short-term memory](https://en.wikipedia.org/wiki/Long_short-term_memory)


### (A) what are the prerequisites?

* the host CPU must support AVX2 instructions. So, a very old CPU cannot run tensorflow

 
### (B) on some preconditions:

* an existing python installation or enironment respectively, no matter in what form, doesn't hurt. So leave it as it is and do not try to get it running from your R installation
* the idea here is that the needed python environment will be installed while executing the R code (here R version 4.X.X)
* so, execute the R code until you come to this line:

_model <- keras_model_sequential()_


### (C) installing the needed python environment:

When above R code line has been entered, R probably cannot find the path to a suitable python environment and throws out these messages:

_No non-system installation of Python could be found._
_Would you like to download and install Miniconda?
...
Would you like to install Miniconda? [Y/n]:_

Now answer "Y". 

After a hopefully successful installation of Miniconda, a corresponding environment with name "r-reticulate" should exist in this Windows directory:

C:\Users\<user>\AppData\Local\r-miniconda\envs\r-reticulate


### (D) setting up the corresponding python environment:

Most probably the "tensorflow" package is still missing from this python environment.

So, you now leave your R environment for a while and turn to the needed python environment.
You do this for example by doing a Windows search for "miniconda" and open the App "Anaconda Prompt (Miniconda 3)".

Now you activate the "r-reticulate" environment:
_> conda activate r-reticulate_

If this doesn't work, then try with the absolute path:
_> conda activate C:\Users\<user>\AppData\Local\r-miniconda\envs\r-reticulate_



__under construction__