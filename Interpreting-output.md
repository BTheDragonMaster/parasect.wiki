### Understanding web-app output

On the PARAS/PARASECT [web-app](paras.bioinformatics.nl), results for each A-domain are reported separately. Each result contains 5 fields:

#### 1. A-domain identifier

The A-domain identifier comprises the name of the protein as specified in the input .fasta or .gbk, followed by the domain index and the coordinates of the A-domain within the protein. 

Example: 
dptA domain 1 (611-944)

This is the first A-domain in the dptA protein, which spans residues 611-944.

#### 2. Active site signature

This field shows the 10 residues identified by [Stachelhaus et al.](https://pubmed.ncbi.nlm.nih.gov/10421756/) and [Challis et al.](https://pubmed.ncbi.nlm.nih.gov/10712928/) as specificity-conferring in the A-domain active site. Depending on user settings, these residues are extracted either with the profile HMM developed by [Rausch et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC1253831/) (default), or with [MUSCLE](https://pmc.ncbi.nlm.nih.gov/articles/PMC390337/), using a structure-guided profile alignment as guide. Note that PARAS and PARASECT use an extended, 34-amino acid signature to make predictions.

#### 3. Prediction dropdown menu

This field contains the name of the predicted substrate for the A-domain, as well as the prediction confidence on a scale from 0.0-1.0 of the prediction. For PARAS models trained on 34 substrates, prediction confidences of 0.5 and higher are 96.9% reliable. For PARASECT, the mean confidence of true positives was 0.91, compared to 0.63 for false positives. Due to limited training data for some substrate classes, we cannot make similar quantitative recommendations for the PARAS all-substrates model, and therefore advise users to consider the full biological system when interpreting low-confidence predictions. 

The predicted substrates are represented from high to low confidence in the drop-down menu. Note that for PARAS models, which are multi-class, all confidence scores sum to 1.0; this is not the case for PARASECT, which runs a binary classifier on each A-domain-substrate pair. Thus, PARASECT confidence scores can be thought of as an 'interaction probability' between the A-domain and the substrate.

#### 4. Graphical representation of the substrate

This field shows an image of the substrate that is selected in the dropdown menu in field 3.

#### 5. Buttons for copying protein sequences and SMILES

The field at the bottom consists of four buttons that copy the indicated sequence to the clipboard:

| Button | Description |
| :--- | :--- | 
| SEQUENCE  | core sequence of the A-domain extracted by the pHMM of [Rausch et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC1253831/) | 
| SIGNATURE | 10 specificity-conferring residues as identified by [Stachelhaus et al.](https://pubmed.ncbi.nlm.nih.gov/10421756/) and [Challis et al.](https://pubmed.ncbi.nlm.nih.gov/10712928/) | 
| SMILES | chemical structure of substrate selected under field 3 in [SMILES](https://www.daylight.com/dayhtml/doc/theory/theory.smiles.html) format | 
| EXT. SIGNATURE | 34-residue extended active site signature used to by PARAS and PARASECT to make a prediction |

#### JSON output

Users can also download all results in JSON format. This output is machine-readable, and is especially useful for large-scale analyses.

Example JSON output:

```
[
    {"domain_end":944,
     "domain_extended_signature":"LDQIFDVFVSEMSLIVGGEVNAYGPTETTVEATA",
     "domain_name":"dptA",
     "domain_nr":1,
     "domain_sequence":"KGVVVTHEGLATLAADQIRRYRTGPDARVLQFISPGFDVFVSELSMTLLSGGCLVIPPDGLTGRHLADFLAAEAVTTTSLTPGALATMPATDLPHLRTLIVGGEVCPPEIFDQWGRGRDIVNAYGPTETTVEATAWHRDGATHGPVPLGRPTLNRRGYVLDPALEPVPDGTTGELYLAGEGLARGYVAAPGPTAERFVADPFGPPGSRMYRTGDLVRRRSGGMLEFVGRADGQVKLRGFRIELGEVQAALTALPGVRQAGVLIREDRPGDPRLVGYIVPAPGAEPDAGELRAALARTLPPHMVPWALVPLPALPLTSNGKLDRAALPVPAARA",
     "domain_signature":"DVSSIGAVEK",
     "domain_start":611,
     "predictions":[
                       {"probability":"0.798",
                        "substrate_name":"tryptophan",
                        "substrate_smiles":"C1=CC=C2C(=C1)C(=CN2)C[C@@H](C(=O)O)N"},
                       {"probability":"0.046",
                        "substrate_name":"arginine",
                        "substrate_smiles":"C(C[C@@H](C(=O)O)N)CN=C(N)N"},
                       ...
                   ]
    },
...
]
``` 

### Understanding command line output

The command