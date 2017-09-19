## Installation

  1. Download the latest release from [https://github.com/nadiadavidson/necklace/releases]([https://github.com/nadiadavidson/necklace/releases])
  2. Unzip and untar the package in an appropriate directory:
  ```
  tar -zxvf <filename> 
  ```
  3. Change into the necklace subdirectory and run the install script for linux:
  ```
  ./install_linux64.sh
  ```
   This will install all required software, such as the HISTAT2 aligner, StringTie and Trinity assembler.
   4. Check that all tools were installed correctly
   ```
   cat tools.groovy
   ```
   All paths in this file should be set. If a path is missing, you will need to manually install the software the provide the path to the command in tools.groovy. If you wish to use a different version of a tools than those installed automatically, you can modify the path as needed (for example if you are running on a cluster with modules installed).

## Running

