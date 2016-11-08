First, let's make a copy all ASCII data under a working directory. A batch processing script is created: binner/script/gmesht2b.sh. It call gmesht2b on all ASCII input files (*.in) under a directory and only convert the valid ones. gmeshorderv is also called to make sure of the correct vertex order. 

Except for rebinner itself, this step takes the longest amount of time in the whole pipeline. The binary files are all named *.inb (i.e. input-binary).

```
[user@localhost 800]$ ~/binner/script/gmesht2b.sh .
deleting all *.inb files ... done
./CNCS_800_bmesh0000.in --> ./CNCS_800_bmesh0000.inb: successful
./CNCS_800_bmesh0001.in --> ./CNCS_800_bmesh0001.inb: successful
./CNCS_800_bmesh0002.in --> ./CNCS_800_bmesh0002.inb: successful
./CNCS_800_bmesh0003.in --> ./CNCS_800_bmesh0003.inb: successful
./CNCS_800_bmesh0004.in --> ./CNCS_800_bmesh0004.inb: successful
./CNCS_800_bmesh0005.in --> ./CNCS_800_bmesh0005.inb: successful
./CNCS_800_bmesh0006.in --> ./CNCS_800_bmesh0006.inb: successful
./CNCS_800_bmesh0007.in --> ./CNCS_800_bmesh0007.inb: successful
./CNCS_800_bmesh0008.in --> ./CNCS_800_bmesh0008.inb: successful
./CNCS_800_bmesh0009.in --> ./CNCS_800_bmesh0009.inb: successful
./CNCS_800_bmesh0010.in --> ./CNCS_800_bmesh0010.inb: successful
./CNCS_800_bmesh0011.in --> ./CNCS_800_bmesh0011.inb: successful
./CNCS_800_bmesh0012.in --> ./CNCS_800_bmesh0012.inb: successful
......
./CNCS_bank001-006_conf.in --> ./CNCS_bank001-006_conf.inb: failed
./CNCS_bank007-012_conf.in --> ./CNCS_bank007-012_conf.inb: failed
./CNCS_bank013-018_conf.in --> ./CNCS_bank013-018_conf.inb: failed
./CNCS_bank019-024_conf.in --> ./CNCS_bank019-024_conf.inb: failed
./CNCS_bank025-030_conf.in --> ./CNCS_bank025-030_conf.inb: failed
./CNCS_bank031-036_conf.in --> ./CNCS_bank031-036_conf.inb: failed
```

Now, let's create an index file from all these files.

```
[user@localhost 800]$ gmeshindex *.inb > cncs_800.index
```

The content of cncs_800.index looks like the following. On each line, the fields are file name, number of pixels, xmin, xmax, ymin, ymax, zmin and zmax. Only listing the first 10 of the 160 files that are indexed.

```
[user@localhost 800]$ cat cncs_800.index | head -n 10
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0000.inb 32256 -1.461488e+00 -8.858569e-02 -3.543325e-01 3.543325e-01 -3.053443e-02 2.421656e+00
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0001.inb 32256 -1.458182e+00 -8.838440e-02 -3.535310e-01 3.535310e-01 -2.723511e-02 2.419408e+00
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0002.inb 32256 -1.454869e+00 -8.818266e-02 -3.527277e-01 3.527277e-01 -2.392829e-02 2.417156e+00
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0003.inb 32256 -1.451548e+00 -8.798045e-02 -3.519226e-01 3.519226e-01 -2.061392e-02 2.414898e+00
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0004.inb 32256 -1.448219e+00 -8.777778e-02 -3.511156e-01 3.511156e-01 -1.729195e-02 2.412636e+00
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0005.inb 32256 -1.444883e+00 -8.757464e-02 -3.503068e-01 3.503068e-01 -1.396233e-02 2.410368e+00
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0006.inb 32256 -1.441539e+00 -8.737102e-02 -3.494961e-01 3.494961e-01 -1.062501e-02 2.408094e+00
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0007.inb 32256 -1.438188e+00 -8.716693e-02 -3.486835e-01 3.486835e-01 -7.279925e-03 2.405816e+00
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0008.inb 32256 -1.434828e+00 -8.696236e-02 -3.478690e-01 3.478690e-01 -3.927026e-03 2.403532e+00
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0009.inb 32256 -1.431461e+00 -8.675731e-02 -3.470526e-01 3.470526e-01 -5.662586e-04 2.401243e+00
```

Now you can run queries on the index file to tell which data to rebin based on spatial bounds. In the following, it is a case that narrows down from 160 to 47 files to rebin.

```
[user@localhost 800]$ gmeshquery -x -1.8e0 -1.3e0 < cncs_800.index | wc -l
47
```

You do not have to provide bounds in all three dimensions. As in the above case, only bounds in X-dimension was specified. The syntax of gmeshquery is quite simple:

```
$ gmeshquery [-x xmin xmax] [-y ymin ymax] [-z zmin zmax]
```

The output of gmeshquery is (showing only the first 5) the following. 

```
[user@localhost 800]$ gmeshquery -x -1.8e0 -1.3e0 < cncs_800.index | head -n 5
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0000.inb 32256
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0001.inb 32256
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0002.inb 32256
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0003.inb 32256
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0004.inb 32256
```

The output shows the files that overlaps the requested bounds and how many pixels are in each file. Both fields would be useful, but if only the file name is needed, just do a cut.

```
[user@localhost 800]$ gmeshquery -x -1.8e0 -1.3e0 < cncs_800.index | cut -d" " -f1
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0000.inb
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0001.inb
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0002.inb
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0003.inb
....
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0044.inb
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0045.inb
/SNS/users/jhm/binner/tests/800/CNCS_800_bmesh0046.inb
```

To send only the chosen files to rotator, just do:

```
[user@localhost 800]$ cat `gmeshquery -x -1.8e0 -1.3e0 < cncs_800.index | cut -d" " -f1` | gmeshrot3 0 1 0 -10 > output
```

gmeshrot3 has the following syntax:

```
$ gmeshrot3 axis_x axis_y axis_z angle
```

As shown below, selecting these 47 files and rotating them takes around one second on outback. Rebinning still takes as long as before, but now the I/O bottleneck is largely resolved.

```
[user@localhost 800]$ time cat `gmeshquery -x -1.8e0 -1.3e0 < cncs_800.index | cut -d" " -f1` | gmeshrot3 0 1 0 -10 > /dev/null

real	0m0.966s
user	0m0.447s
sys	0m0.489s
```

To send rotated data straight to rebinner, just replace "> output" with a pipe to gmeshrebiner2. gmeshrebin2 has the following syntax. The batchsize is defaulted to 1000. This parameter is only important if we are running many threads on many-cores that share the same memory space. batchsize limits the memory footprint of each rebinner. But if only one rebinner process is run, this parameter is not important to performance (as shown by initial tests).

```
$ gmeshrebin2 [-b batchsize] [-t threshold] xmin xmax xspacing ymin ymax yspacing zmin zmax zspacing
```

Please note, the order of [-b batchsize] and [-t threshold] does not matter, but they, if specified, must come before the dimension specifications. "batchsize" and "threshold" both can be specified as 100000 or 1e5 and take the same effect. Please note, "threshold" ideally should be a very small number such as 1e-10. Default values of batchsize is 1e4, default for threshold is 1e-16.

In order to handle large amounts of output data, one more trick can be used. That is, instead of:

```
$ gmeshrebin2 [-b batchsize] [-t threshold] xmin xmax xspacing ymin ymax yspacing zmin zmax zspacing > output.in
```

use:

```
$ gmeshrebin2 [-b batchsize] [-t threshold] xmin xmax xspacing ymin ymax yspacing zmin zmax zspacing | gzip -c > output.in.Z
```

Reading the output is quite easy. Instead of using "cat" as we have been, just do "zcat". The command looks like this:

```
$ cat output.in | more processing
$ zcat output.in.Z | more processing
```

This significantly cuts down "output time" and the amount of network bandwidth that is consumed in output process. It trades a little bit of CPU time in "zcat", which turns out to be very minor in my initial testing.
