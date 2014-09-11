<h3>Installation</h3>
Dependancies include: matlab, java, and python (numpy and pandas). If you have these already installed, and this repository forked, you only need to compile the java files:

```
javac *.java
```

<h4>Matlab</h4>
Reading in the cwa-files relies on some compiled c-code. There are some binaries included which should do the trick. If not, you can compile these yourself. In matlab, just change to 'matlab/lib/AX3_readFile_v0.1' and run these commands (requires a suitable build-environment, e.g. gcc):
```
mex parseDate.c; mex parseValueBlock.c;
```
If this does not work for you the code can be changed to use native matlab code, which works fine but is significantly slower. In calls to AX3_readFile (in readInterpolateCalibrate.m) simply change the 'useC' flag from '1' to '0'.