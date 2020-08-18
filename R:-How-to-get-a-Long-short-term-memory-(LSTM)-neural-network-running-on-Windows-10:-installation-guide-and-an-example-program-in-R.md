keywords: R, Windows 10, python, miniconda, tensorflow, keras

Wikipedia: what is a LSTM? --> [Long short-term memory](https://en.wikipedia.org/wiki/Long_short-term_memory)


### (A) what are the prerequisites?

* the host CPU must support AVX2 instructions. So, a very old CPU cannot run tensorflow

 
### (B) on some preconditions:

* an existing python installation, no matter in what form, doesn't hurt. So leave it as it is and do not try to get it running from your R installtion
* the idea here is that the needed python environment will be installed while executing the R code (here R version 4.X.X)
* so execute the R code until you come to this line:

_model <- keras_model_sequential()_


__under construction__