# This page run a minimum cellranger-arc

First, if ReDeeM experimental protocol are followed, and foldes are created following XXX,
Go to /cellranger
```bash
$REDEEM/PrepData/makelibrary.sh

## Below run cell ranger
cellranger_path=~/Cellranger-arc/cellranger-arc-2.0.0/cellranger-arc
ref=/lab/solexa_weissman/cweng/Genomes/10X/refdata-cellranger-arc-GRCh38-2020-A/
Prefix=`dirname $(pwd) | xargs basename
bsub -R "rusage[mem=200000]" $cellranger_path  count --id=$Prefix --reference=$ref --libraries=Libraries --localcores=32 --localmem=128

