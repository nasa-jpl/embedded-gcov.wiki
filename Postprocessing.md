## Ordinary gcov output

From the GNU gcc documentation (https://gcc.gnu.org/onlinedocs/gcc/Gcov-Data-Files.html#Gcov-Data-Files):

> The .gcno notes file is generated when the [each] source file is compiled with the GCC -ftest-coverage option. It contains information to reconstruct the basic block graphs and assign source line numbers to blocks. 

> The .gcda count data file is generated when a program containing object files built with the GCC -fprofile-arcs option is executed. **A separate .gcda file is created for each object file compiled with this option.** It contains arc transition counts, value profile counts, and some summary information. 

The coverage data output is in the form of a separate .gcda file for each source code file compiled for coverage.

## Embedded gcov output

The embedded gcov output is basically a concatenation of all the .gcda data files into one. Serial hexdump output is similar to

    gcov_exit  
    Emitting 0x00000038 bytes for /home/aa/gcov/objs/jump.gcda  
    00000000: 67 63 64 61 41 37 35 52 a8 c9 80 94 01 00 00 00  
    00000010: 00 00 00 03 1a 6f d1 de b7 0a cb b5 7c b3 4a f9  
    00000020: 01 a1 00 00 00 00 00 04 00 00 00 00 00 00 00 00  
    00000030: 00 00 00 00 00 00 00 00  
    /home/aa/gcov/objs/jump.gcda  
    …  
    Emitting 0x00000040 bytes for /home/aa/gcov/objs/sleepreset.gcda  
    00000000: 67 63 64 61 41 37 35 52 a8 c9 7c 99 01 00 00 00  
    00000010: 00 00 00 03 07 0d aa 51 ac fd 10 6f 49 ba a8 52  
    00000020: 01 a1 00 00 00 00 00 06 00 00 00 00 00 00 00 00  
    00000030: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  
    /home/aa/gcov/objs/sleepreset.gcda  
    Emitting 0x00000078 bytes for /home/aa/gcov/objs/autoboot.gcda  
    00000000: 67 63 64 61 41 37 35 52 a8 c9 7c 76 01 00 00 00  
    00000010: 00 00 00 03 46 6b 8c 1c e8 40 5e e7 f0 4a a9 37  
    00000020: 01 a1 00 00 00 00 00 14 00 00 00 00 00 00 00 00  
    00000030: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  
    00000040: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  
    00000050: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  
    00000060: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  
    00000070: 00 00 00 00 00 00 00 00  
    /home/aa/gcov/objs/autoboot.gcda  
    Gcov End  

and binary output formats are basically similar, except that there is no "Emitting 0xNNNNNNNN bytes for", there is the ASCII filename followed by the number of bytes as a binary 32-bit number (big-endian), followed by data bytes in plain binary instead of ASCII hexdump. The ASCII string "Gcov End" is written at the end of the binary output formats, so you can confirm that all the data was written.

Note that even if your embedded system has a file system so that you could use ordinary gcov, you might prefer to have the output in one concatenated file for extraction.

## Postprocessing

The first step is to separate the embedded gcov output into individual .gcda files for each source code file. 
Embedded gcov includes scripts to separate a serial hexdump file into individual .gcda files.
* gcov_convert.sh - removes non-printing characters and creates individual .gcda files in ../objs directory
* serial_split.awk - helper script called by gcov_convert.sh to actually do the splitting
(I have not created scripts to split the binary file or binary memory outputs, feel free to create nice ones and add them!)

After that splitting step, the coverage data can be processed in any way that ordinary gcov data can be processed.

Embedded gcov includes scripts to use the freely available tool "lcov" (https://github.com/linux-test-project/lcov) to parse the .gcno and .gcda files and produce html reports. You may want to customize these scripts (especially to specify your gcov executable, see below) or you may prefer a completely different method, not even using lcov. These scripts are just the way I display my results.
* lcov_baseline.sh - expects .gcno files in ../objs and creates lcov baseline in ../results (a baseline ensures that files that were never executed still show up in the report)
* lcov_newcoverage.sh - expects .gcno and .gcda files in ../objs and creates lcov new data file in ../results
* lcov_combine_new_base.sh - expects lcov baseline and lcov new data file in ../results and creates lcov total data file in ../results
* lcov_combine_new_total.sh - expects lcov total and lcov new data file in ../results and updates lcov total data file in ../results
* genhtml_report.sh - expects lcov total data file in ../results and creates html output in ../results/html.

View the results with any web browser.

### Typical usage example:
Assumes your .gcno files are in ../objs and you used the serial hexdump output to get file ../test01_serial_log_file.txt

    ./lcov_baseline.sh
    ./gcov_convert.sh ../test01_serial_log_file.txt
    ./lcov_newcoverage.sh test01
    ./lcov_combine_new_base.sh test01
    ./genhtml_report.sh test01
    Use web browser to open ../results/html_test01/index.html

### lcov specification of gcov executable
lcov uses gcov under the hood. To parse coverage data from your embedded system, lcov needs to use the gcov executable that came with your embedded system gcc cross compiler. So in the scripts above, if your cross compiler gcov is not just in your path as plain "gcov", you will need to edit the "--gcov-tool gcov" to specify the proper gcov executable (for example "--gcov-tool /opt/tools/target-tools/bin/sparc-rtems5-gcov").
