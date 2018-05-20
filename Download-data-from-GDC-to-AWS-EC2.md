#### 1. Data source:

[GDC repository open access files](https://portal.gdc.cancer.gov/repository?filters=%7B%22op%22%3A%22and%22%2C%22content%22%3A%5B%7B%22op%22%3A%22in%22%2C%22content%22%3A%7B%22field%22%3A%22files.access%22%2C%22value%22%3A%5B%22open%22%5D%7D%7D%5D%7D)

For data downloading, apply filters and download:

- **JSON file:** contatins case id and other meta information about all the datasets filtered
- **manifest file:** contains md5 for downloading datasets

Then, download the [GDC data transfer tool](https://gdc.cancer.gov/access-data/gdc-data-transfer-tool)

Reference genome:

[Description](http://www.ensembl.org/info/data/ftp/index.html) and [Download](ftp://ftp.ensembl.org/pub/release-92/embl/homo_sapiens/)

#### 2. Information transfer

Setup connection with AWS control machine via FileZilla ([Tutorial](https://stackoverflow.com/questions/16744863/connect-to-amazon-ec2-file-directory-using-filezilla-and-sftp))

Transfer gdc-client to control machine

Transfer manifest and JSON files to control machine

#### 3. Dataset download

On control machine:

`path/to/gdc-client download -m path/to/manifest/files .`
