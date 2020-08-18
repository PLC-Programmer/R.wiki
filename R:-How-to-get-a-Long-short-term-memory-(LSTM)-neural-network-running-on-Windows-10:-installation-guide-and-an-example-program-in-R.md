keywords: R, Windows 10, python, miniconda, tensorflow, keras

Wikipedia: what is a LSTM? --> [Long short-term memory](https://en.wikipedia.org/wiki/Long_short-term_memory)

### (A) what are the prerequisites?

* the host CPU must support AVX2 instructions. So, a very old CPU cannot run tensorflow because trying to load the native TensorFlow runtime will fail. At this point you are required to look for another piece of hardware.
 
### (B) on some preconditions:

* an existing python installation or environment respectively, no matter in what form, doesn't hurt. So leave it as it is and do not try to get it running from your R installation
* the idea here is that the needed python environment will be installed (efficiently) while executing the R code (here R version 4.X.X)
* so, execute the R code (from the "**LSTM test.R**" program) until you come to this line:

_model <- keras_model_sequential()_

### (C) installing the needed python environment:

When above R code line has been entered (to be executed), R probably cannot find the path to a suitable python environment and throws out these messages:

_No non-system installation of Python could be found._

_Would you like to download and install Miniconda?_

...

_Would you like to install Miniconda? [Y/n]:_

Now answer "Y". 
 
After a hopefully successful installation of Miniconda, a corresponding environment with name "r-reticulate" should exist in this Windows directory:

_C:\Users\<user>\AppData\Local\r-miniconda\envs\r-reticulate_

### (D) setting up the corresponding python environment:

Most probably the "tensorflow" package is still missing from the python environment with name "r-reticulate".

So, you now leave your R environment for a while and turn to this python environment.
You do this for example by doing a Windows search for "miniconda" and open the App "Anaconda Prompt (Miniconda 3)".

***
 
Now you activate the "r-reticulate" environment:

_> conda activate r-reticulate_

If this doesn't work, then try with the absolute path:

_> conda activate C:\Users\<user>\AppData\Local\r-miniconda\envs\r-reticulate_


***

  
Now you install tensorflow:

_(r-reticulate) C:\Users\<user>> pip install tensorflow_

A note: tensorflow might not like the latest python version!!
* at the moment Python 3.7.7 is OK

***

At this point you can make some very simple tests for tensorflow in this python environment:

_(r-reticulate) C:\Users\<user>> python_

_>>> import tensorflow as tf_

=> this import command must not fail!

A reason for failure could be a missing Visual C++ Redistributable on your Window host.

Installing "Visual C++ Redistributable 2019, 64Bit" will fix this problem. So, install on your Window host:

_https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads_

***

Now try again:

_>>> import tensorflow as tf_

(do not worry here for a potential error message like this: "Could not load dynamic library 'cudart64_101.dll'; dlerror: cudart64_101.dll not found". This only works on a host with a GPU. If not available, tensorflow will use the CPU.)

_>>> import tensorflow.compat.v1 as tfc_

_>>> sess = tfc.InteractiveSession()_

_>>> my_tensor1 = tfc.random_uniform((4, 4), 0, 1)_

_>>> print(my_tensor1)_

_>>> my_tensor2 = tfc.constant('Hello World')_

_>>> print(my_tensor2)_

***

Now exit python (_quit()_) and return to the miniconda prompt to install some other packages:

_(r-reticulate) C:\Users\<user>> conda install libpython_

_(r-reticulate) C:\Users\<user>> conda install m2w64-toolchain_

_(r-reticulate) C:\Users\<user>> conda install pip install --upgrade keras_


***

At last return to python and test Keras:

_>>> from keras import backend_

_>>> dir(backend)_

(this dir command should result in a meaningful answer)

_>>> quit()_

At last deactivate the current python environment:
_(r-reticulate) C:\Users\<user>> conda deactivate_

Now you can close this miniconda prompt.

### (E) finally make it all happen in R!

Whenever you run R code which makes calls to the "r-reticulate" python environment, it happens automatically (from now on).

Or in other words: from now on you can concentrate on the R code. There's no need to open miniconda again and manually activate the "r-reticulate" python environment or operations like this.
 
***

Now return to your R environment and run again above command and after that just go on with the remaining "LSTM test.R" program:

_model <- keras_model_sequential()_

=> it should all sail smoothly on:

![Hardcopy plot of a program run (#1)](https://user-images.githubusercontent.com/11808242/90571886-09523700-e1b3-11ea-929a-bf99b24609ad.png)

![Hardcopy plot of a program run (#2)](https://user-images.githubusercontent.com/11808242/90571888-09eacd80-e1b3-11ea-92ae-64b0eb579e01.png)

![Hardcopy plot of a program run (#3)](https://user-images.githubusercontent.com/11808242/90571890-0a836400-e1b3-11ea-9f92-cd654eb88cd9.png)

__end