# ATAV Diagnostic Analysis Workflow

## This diagnostic analysis workflow has been developed to filter for and prioritize pathogenic variation/mutation in patient samples. 

### Relevant reading material:
* Petrovski, Slavé, et al. "Whole-exome sequencing in the evaluation of fetal structural anomalies: a prospective cohort study." The Lancet (2019).
* Zhu X, et al. "Whole exome sequencing in undiagnosed genetic diseases: Interpreting 119 trios." Genetics in Medicine (2015).

### Requirements
* [ATAV CLI](https://github.com/nickzren/atav/blob/master/doc/AWS_EC2_SETUP.md) and [ATAV Database](https://github.com/nickzren/atav-database/tree/main/ec2) set up on AWS EC2.

### Initial setup
```
conda activate atav-cli
export ATAV_HOME=$(pwd)/atav/

# If you're not running on database server, update the database connection settings.
# For example, replace 127.0.0.1 with your server address (should look like
# ec2-1-1-1-1.compute-1.amazonaws.com) in this file:
# vi $ATAV_HOME/config/atav.dragen.system.config.properties

# Create an output directory; rename to your specific project.
mkdir atav_output
export PROJECT=atav_output
```

### Variant filtration:

![img](https://raw.githubusercontent.com/nickzren/atav/master/img/atav_variant_filtration_for_diagnostic_analysis.png)

### ATAV Commands:

#### Trio (or Duo) analysis

Rare variants:
```
java -jar $ATAV_HOME/atav_trunk.jar --list-trio --impact HIGH,MODERATE,LOW --min-ad-alt 3 --qual 30 --gq 20 --filter pass,likely,intermediate --max-default-control-af 0.01 --max-gnomad-exome-af 0.01 --max-gnomad-genome-af 0.01 --include-qc-missing --sample $SAMPLE --out $OUTPUT
```

Modifier known variants:
```
java -jar $ATAV_HOME/atav_trunk.jar --list-trio --known-var-pathogenic-only --modifier-only --min-ad-alt 3 --qual 30 --gq 20 --filter pass,likely,intermediate --include-qc-missing --sample $SAMPLE --out $OUTPUT
```

#### Singleton analysis

Rare variants:
```
java -jar $ATAV_HOME/atav_trunk.jar --list-singleton --impact HIGH,MODERATE,LOW --min-ad-alt 3 --qual 30 --gq 20 --filter pass,likely,intermediate --max-default-control-af 0.01 --max-gnomad-exome-af 0.01 --max-gnomad-genome-af 0.01 --include-qc-missing --sample $SAMPLE --out $OUTPUT
```

Modifier known variants:
```
java -jar $ATAV_HOME/atav_trunk.jar --list-singleton --known-var-pathogenic-only --modifier-only --min-ad-alt 3 --qual 30 --gq 20 --filter pass,likely,intermediate --include-qc-missing --sample $SAMPLE --out $OUTPUT
```

Coverage Summary (for trio & singleton):  

```
java -jar $ATAV_HOME/atav_trunk.jar --coverage-summary --gene-boundaries /nfs/goldstein/software/atav_home/data/ccds/addjusted.CCDS.genes.index.r20.hg19.txt --min-coverage 10 --percent-region-covered .9 --sample $SAMPLE --out $OUTPUT
```

_Note: all the external dataset are used in variant prioritization / tier classification will be included by default._

### Variant prioritization:

![img](https://raw.githubusercontent.com/nickzren/atav/master/img/atav_variant_prioritization_for_diagnostic_analysis.png)

### Variant reviewing SOP (adding soon)

### Prepare sample files
```
Columns:
1. Family ID: specify a family ID or use the same value as Individual ID to indicate this sample
 is being used as a non family sample
2. Individual ID: sample name
3. Paternal ID: either the father's sample ID, or 0 if run as singleton.
4. Maternal ID: either the mother's sample ID, or 0 if run as singleton.
5. Sex: 1 for male, 2 for female.
6. Phenotype: 1 for control, 2 for case.
7. Sample Type: Exome or genome.
8. Capture Kit: The sequencing capture kit.
```