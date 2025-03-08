## Running PARAS from the command line

After installing, PARAS can be run on Windows, MacOS, and Linux systems. A standard run takes ~3ms per A-domain to run. Note that the first run after loading the environment may be significantly slower as all libraries need to be loaded in.

### Arguments
Required arguments:

```
-h, --help        show this help message and exit
  -i I              Path to input fasta or gbk file.
  -o O              Path to output directory.
```

Optional arguments:

```
  -h, --help        Show help message and exit
  -v                Verbose: If given, print progress

  -n N              Number of top predictions to report. Default: 1
  -p                Use structure-guided profile alignment instead of HMM for active site extraction
  -all_substrates   If specified, PARAS classifier that was trained on all 252 substrates is used. 
                    Default uses classifier trained on 34 validated structures.

  -j J              Job name (string), pasted at the start of each output file produced by PARAS. Especially important
                    if other PARAS/PARASECT runs already exist in the output folder.


  -save_extended    If given, save extended 34 amino acid signatures to file.
  -save_signatures  If given, save short 10 amino acid signatures to file ('Stachelhaus code')
  -save_domains     if given, save full a domain sequences to file ('Stachelhaus code')

  -s1 S1            If specified, use as this as a separator in the header. Default: '|'
  -s2 S2            If specified, use as this as a separator between domain text and number in the header. Default: '_'
  -s3 S3            If specified, use as this as a separator between the A-domain coordinates in the header. Default: '-'

  -one_hot          If given, PARAS uses one-hot encoding instead of physicochemical properties to make predictions

  -c C              Path to custom model to run. Must be trained with scikit-learn v1.2.0 on a valid protein sequence.
  -l L              Length of input sequences. Only required when custom model is run.


```


Standard PARAS run:
```
paras -i paras/data/sequence_data/sequences/reference_sequence.fasta -o ../test
```

PARAS run with structure-guided feature extraction:
```
paras -i paras/data/sequence_data/sequences/reference_sequence.fasta -o ../test -j structure_extraction -p
```



## Running PARAS on the web page

### Options

### Advanced options

