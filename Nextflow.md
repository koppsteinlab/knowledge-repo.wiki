# Nextflow

## What is Nextflow?
[Nextflow](https://www.nextflow.io/) is a workflow management system similar to [Snakemake](https://snakemake.readthedocs.io/en/stable/#). The bioinformatics community developed various computational [Nextflow](https://www.nextflow.io/) pipelines. These curated workflows are stored in a central locatio called nextflow core, also abbreviated as [nf-core](https://nf-co.re/). [nf-core](https://nf-co.re/) can be installed for example via the package manager [conda](https://nf-co.re/docs/nf-core-tools/installation).

## Setting up Nextflow on the DKFZ Cluster

To set up [Nextflow](https://www.nextflow.io/) on the DKFZ cluster, please install first [miniforge](https://github.com/conda-forge/miniforge). It comes with [conda](https://github.com/conda/conda) which includes nowadays the libmamba solver set as default, and [mamba](https://github.com/mamba-org/mamba). [Mamba](https://github.com/mamba-org/mamba) is just a fast drop in replacement for [conda](https://github.com/conda/conda) and it is able to resolve several dependency conflicts. It will automatically fetch the required versions of the tools. The commands of [mamba](https://github.com/mamba-org/mamba) and [conda](https://github.com/conda/conda) are similar, see also [here](https://www.biostars.org/p/9461665/) for more details. Make sure that you have your conda channel priorities (`conda-forge`, `bioconda`) correctly configured, have a brief look [here](https://bioconda.github.io/) on how to do this. Now you have all your things together and are ready to setup [Nextflow](https://www.nextflow.io/)!

Install a conda environment with [Nextflow](https://www.nextflow.io/) inside.

```bash
mamba create -n nextflow_env python mamba nextflow nf-core
```

Alternatively you could also create a YAML file which include the necessary dependencies and set up your conda environment with `conda env create -f nextflow.yaml`. The YAML file might look like this:

```yaml
name: nextflow_env
dependencies:
  - python
  - mamba
  - nextflow
  - nf-core
```

The advantage of a YAML file here clearly lies in improved readability and reproducibility of your conda environment. 
You can specify your versions in the given YAML file, i.e. with mamba=X.X.X and share then the YAML file with one of your colleagues to install the exact same conda environment.

*NOTE: X.X.X represents here the version of your tool. Be also aware of the two empty spaces in the YAML file!*

Great! Now you have access to [Nextflow](https://www.nextflow.io/) by activating the conda environment with `conda activate nextflow_env`.

Before, we can actually run [nf-core](https://nf-co.re/) pipelines, we have to make some changes to our `~/.bashrc`, which will save us some future headache. You can make changes to this file with your favorite terminal text editors such as `nano` or `vim` or IDEs such as `Visual Studio Code`. 

[nf-core](https://nf-co.re/) pipelines can depend on singularity images. Since you usually don't want to re-download these singularity images for each pipeline again, [Nextflow](https://www.nextflow.io/) has an option to store and pull previously downloaded singularity images from a local cache directory. This saves you some lifetime and storage. :)

To enable this option, add the following line to your `~/.bashrc`:

```bash
export MYHOME=/omics/groups/<group OE number>/internal/$USER
export NXF_SINGULARITY_CACHEDIR=$MYHOME/.cache/nxf_singularity
```

Note that the nxf_singularity folder should already exist in the given filepath, if not create the folder with:

`mkdir -p /omics/groups/<group OE number>/internal/$USER/nxf_singularity`

You can also use Apptainer instead of Singularity, then you might add this to your `~/.bashrc`:

```bash
export APPTAINER_CACHEDIR=$MYHOME/.apptainer/cache`
```

Generally, you have limited space in your home directory (the default location of nextflow is $HOME/.nextflow).
It is advisable to change the location of your default nextflow home directory in your `~.bashrc`, i.e. with

```bash
export NXF_HOME=/omics/groups/<group OE number>/internal/$USER/.nextflow
```

Note that the .nextflow folder should already exist in the given filepath, if not create the folder with:

`mkdir -p /omics/groups/<group OE number>/internal/$USER/.nextflow`

You can further include the following line in your `~/.bashrc` to enable pipeline debugging (there are different debugging levels!):

```bash
export NXF_DEBUG=1
export APPTAINERENV_NXF_DEBUG=1
```
