 

 

Variables:

Source ociid of pdb

source region

schema1.table_name1; schem1.table_name2; schema2.table_name3 …. etc

 

dest ociid of pdb

dest region

remap_tbs (optional)

remap_table (optional) schema_remap1.table_name_remap1; schem_remap1.table_name_remap2; schema_remap2.table_name_remap3 …. etc

 

 

if source_region=dest_region → step 1 create bucket; step 2  expdp;  step3 impdp; step 4 drop bucket

if source_region<>dest_region → step 1 create source bucket + create dest bucket + replication policy; step 2  expdp;  step3 impdp; step 4 drop bucket ( source + dest)

 

Below routing will be used:

 

source_host=region_source_hostname

dest_host=region_dest_hostname

 

Bastion hosts for access to Autonomous  DB

Hostname

FQDN

IP Address

Region

DRCC Jump

Cmd from sshgwne

rtr1ci00001do

rtr1ci00001do.snc1006.de1ds014001oci1.oraclevcn.com



RAT1

vg00033de

vg00034de

ssh -J vg00033de 

ssh -J vg00034de 

rtr2ci00001do

rtr2ci00001do.snc1006.de1ds014001oci2.oraclevcn.com



RAT2

vg00048de

ssh -J vg00048de 

rtm1ci00001do

rtm1ci00001do.snc1006.it1ds014001oci1.oraclevcn.com



MIL1

vg00004de

ssh -J vg00004de 

rtm2ci00001do

rtm2ci00001do.snc1006.it1ds014001oci2.oraclevcn.com



MIL2

vg00018de

ssh -J vg00018de 

rtd1ci00001do

rtd1ci00001do.snc1006.ie1ds014001oci1.oraclevcn.com



DUB1

vg00063de

ssh -J vg00063de 10.192.2.8

rtd2ci00001do

rtd2ci00001do.snc1006.ie1ds014001oci2.oraclevcn.com



DUB2

vg00078de

ssh -J vg00078de 

 

 

 

 

Download the priv/public key and save the configuration file generated. Update file below:


oracle@rtd1ci00001do:/tmp/expimp []# ls -ltra
-rw-------.  1 oracle dba  295 Dec  4 13:46 paul.conf <<<< config file goes inside here 
-rw-------.  1 oracle dba   84 Dec  4 14:03 private.pem  <<<< private key goes inside here

oracle@rtd1ci00001do:/tmp/expimp []# cat paul.conf
[PAUL]
user=ocid1.user.oc14..aaaaaaaarqzpbhs4slh5mdrxiidhqh6zop2svgv72pf3fjdnjstcw4irad2a
fingerprint=c4:a1:07:10:b6:17:aa:a4:94:0c:f5:e9:12:03:7c:f0
tenancy=ocid1.tenancy.oc14..aaaaaaaai6fgddx2xannjxnyvteo3mqvvkh6anqrik3ph7mba3mi7q2opq4a
region=eu-dcc-dublin-1
key_file=/tmp/expimp/private.pem


 

Create bucket:

oci os bucket create --config-file /tmp/expimp/paul.conf --profile PAUL --region eu-dcc-dublin-1 --namespace axcwyy84gh8y --compartment-id ocid1.compartment.oc14..aaaaaaaaffd2yuhswcfwvrgmgje2batcubt5d7rnf34hb5oqnoaoanjqm7nq --name paul-test


check if created:

oci os bucket get \
--config-file /tmp/expimp/paul.conf \
--profile PAUL \
--region eu-dcc-dublin-1 \
--namespace axcwyy84gh8y \
--bucket-name paul-test

 

delete it:
oci os bucket delete \
--config-file /tmp/expimp/paul.conf \
--profile PAUL \
--region eu-dcc-dublin-1 \
--namespace axcwyy84gh8y \
--bucket-name paul-test \
--force


 

 

………….

 

Create replicated bucket… this needs testing:

SRC=paul-src-$(date +%s); DST=paul-dst-$(date +%s); \
oci os bucket create --config-file /tmp/expimp/paul.conf --profile PAUL --region eu-dcc-dublin-1 --namespace axcwyy84gh8y --compartment-id ocid1.compartment.oc14..aaaaaaaaffd2yuhswcfwvrgmgje2batcubt5d7rnf34hb5oqnoaoanjqm7nq --name "$SRC" >/dev/null && \
oci os bucket create --config-file /tmp/expimp/paul.conf --profile PAUL --region eu-dcc-dublin-2 --namespace axcwyy84gh8y --compartment-id ocid1.compartment.oc14..aaaaaaaaffd2yuhswcfwvrgmgje2batcubt5d7rnf34hb5oqnoaoanjqm7nq --name "$DST" >/dev/null && \
DST_OCID=$(oci os bucket get --config-file /tmp/expimp/paul.conf --profile PAUL --region eu-dcc-dublin-2 --namespace axcwyy84gh8y --bucket-name "$DST" --query 'data.id' --raw-output) && \
oci os replication create --config-file /tmp/expimp/paul.conf --profile PAUL --region eu-dcc-dublin-1 --namespace axcwyy84gh8y --bucket-name "$SRC" --name d1-to-d2 --destination-region eu-dcc-dublin-2 --destination-bucket "$DST_OCID"
