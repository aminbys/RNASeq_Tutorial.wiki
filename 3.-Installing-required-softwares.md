These are steps that needs to be done.

### Install guest addition for linux
http://blog.nostopbutton.com/2013/08/24/setup-copy-and-paste-between-os-x-and-linux-virtualbox/
### Prepare environment
https://github.com/griffithlab/rnaseq_tutorial/wiki/Environment

Make a dir for working directory

```
mkdir -p ~/workspace/rnaseq/
```

Save all paths in ~/.bashrc

```
PATH=$PATH:~/bin/
export RNA_HOME=~/workspace/rnaseq
export RNA_DATA_DIR=$RNA_HOME/data
export RNA_DATA_TRIM_DIR=$RNA_DATA_DIR/trimmed
export RNA_REFS_DIR=$RNA_HOME/refs
export RNA_REF_INDEX=$RNA_REFS_DIR/chr22_with_ERCC92
export RNA_REF_FASTA=$RNA_REF_INDEX.fa
export RNA_REF_GTF=$RNA_REF_INDEX.gtf
export RNA_ALIGN_DIR=$RNA_HOME/alignments/hisat2
```

## Update the apt-get list

```
sudo apt-get update        # Fetches the list of available updates
sudo apt-get upgrade       # Strictly upgrades the current packages
sudo apt-get dist-upgrade  # Installs updates (new ones)
```

### Install softwares
- Install zlib
```
sudo apt-get install zlib1g-dev
```

- Install ncurses
```
sudo apt-get install libncurses5-dev libncursesw5-dev
```

- Install git
```
sudo apt-get install git
```

- Install cmake
```
sudo apt install cmake
```

- Install python-pip and numpy
```
sudo apt install python-pip
pip install --user numpy
```

- Install JRE
```
sudo apt install default-jre
```

- Install Fortran compiler
```
sudo apt-get install gfortran
```

- Install X-Windows, Aptitude and readline
```
sudo apt-get install xorg-dev
sudo apt-get install aptitude
sudo aptitude install libreadline-dev
```

- Install samtools
```
cd $RNA_HOME/tools/
wget https://github.com/samtools/samtools/releases/download/1.3.1/samtools-1.3.1.tar.bz2
bunzip2 samtools-1.3.1.tar.bz2
tar -xvf samtools-1.3.1.tar
cd samtools-1.3.1
make
./samtools
```

- Install bam-readcount
```
cd $RNA_HOME/tools/
mkdir git
cd git
git clone --recursive git://github.com/genome/bam-readcount.git
cd $RNA_HOME/tools/
mkdir bam-readcount
cd bam-readcount
export SAMTOOLS_ROOT=$RNA_HOME/tools/samtools-1.3.1
cmake $RNA_HOME/tools/git/bam-readcount
make
./bin/bam-readcount
```

- Install HiSat2
```
cd $RNA_HOME/tools/
wget ftp://ftp.ccb.jhu.edu/pub/infphilo/hisat2/downloads/hisat2-2.0.4-Linux_x86_64.zip
unzip hisat2-2.0.4-Linux_x86_64.zip
cd hisat2-2.0.4
./hisat2
```

- Install StringTie
```
cd $RNA_HOME/tools/
wget http://ccb.jhu.edu/software/stringtie/dl/stringtie-1.3.0.Linux_x86_64.tar.gz
tar -xzvf stringtie-1.3.0.Linux_x86_64.tar.gz
cd stringtie-1.3.0.Linux_x86_64
./stringtie
```

- Install gffcompare
```
cd $RNA_HOME/tools/
wget http://ccb.jhu.edu/software/stringtie/dl/gffcompare-0.9.8.Linux_x86_64.tar.gz
tar -xzvf gffcompare-0.9.8.Linux_x86_64.tar.gz
cd gffcompare-0.9.8.Linux_x86_64
./gffcompare
```

- Install htseq counts
```
cd $RNA_HOME/tools/
wget --no-check-certificate https://pypi.python.org/packages/source/H/HTSeq/HTSeq-0.6.1p1.tar.gz
tar -zxvf HTSeq-0.6.1p1.tar.gz
cd HTSeq-0.6.1p1/
python setup.py install --user
chmod +x scripts/htseq-count
./scripts/htseq-count
```

- Install FastQC
```
cd $RNA_HOME/tools/
wget http://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.11.5.zip
unzip fastqc_v0.11.5.zip
cd FastQC/
chmod 755 fastqc
./fastqc --help
```

- Install Picard
```
cd $RNA_HOME/tools/
wget https://github.com/broadinstitute/picard/releases/download/2.6.0/picard.jar -O picard.jar
java -jar $RNA_HOME/tools/picard.jar
```

- Install FlexBar
```
cd $RNA_HOME/tools/
wget https://github.com/seqan/flexbar/releases/download/v2.5.0/flexbar_v2.5_linux64.tgz
tar -xzvf flexbar_v2.5_linux64.tgz
cd flexbar_v2.5_linux64
export LD_LIBRARY_PATH=$RNA_HOME/tools/flexbar_v2.5_linux64:$LD_LIBRARY_PATH
./flexbar
```

- Install R
```
cd $RNA_HOME/tools/
export R_LIBS=
wget https://cran.r-project.org/src/base/R-3/R-3.2.3.tar.gz
tar -zxvf R-3.2.3.tar.gz
cd R-3.2.3
./configure --prefix=$RNA_HOME/tools/R-3.2.3/
make
make install
./bin/Rscript
```

- Install R packages (run these in the R environment)
```
R
install.packages(c("devtools","dplyr","gplots","ggplot2"),repos="http://cran.us.r-project.org")
source("http://bioconductor.org/biocLite.R")
biocLite(c("genefilter","ballgown","edgeR"))
quit(save="no")
