# Hints for tiny systems
Embedded gcov has been used in boot code stored in PROM, where the image size is quite limited. Some hints for such uses:
* Do not compile all your source code for coverage at the same time. Compiling for coverage increases the size, and also when compiling for coverage you typically disable optimization (since that confuses the coverage stats versus your source files). So you may need to select only critical files for coverage, or assemble overall coverage from multiple partial coverages.
* GCC puts the directory path of your code in some places in the image, and more places if compiling for coverage. Compiling in a location with a short path (even via soft link to something like "/bld") can reduce the image size noticeably.
* Consider using binary memory output, to avoid bringing in file or serial functions. Consider disabling GCOV_OPT_PRINT_STATUS.
