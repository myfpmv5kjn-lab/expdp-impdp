# expdp-impdp

Copy full schemas or selected tables between Oracle PDBs with `expdp` and `impdp`.
Source and target can each be Autonomous Database or non-ADB (DBCS / Exadata).

Semaphore survey variables are the only runtime input.

## How each side is chosen

- If `*_adb_connect_string` is filled, that side is **ADB**.
  Work runs on the regional bastion. The bastion downloads the wallet, connects as `ADMIN`, and creates a temporary Object Storage credential from the bastion OCI CLI.
- If `*_host`, `*_cdb`, and `*_pdb` are filled, that side is **non-ADB**.
  The job SSHs to the DB host and connects locally. No wallet is needed.
- A side with both sets filled, or neither set filled, is rejected.
- Source and target can be different types.
- Fill either `source_schemas` or `source_tables`. Leave the other empty.
- Leave unused side-specific fields empty.
- The bastion OCI CLI is already configured. The job uses `oci_cli_config_file` and `oci_cli_profile` and does not create or rewrite that setup.
- The same config file path and profile must exist on every bastion that runs CLI commands. For a cross-region run, that is both the source bastion and the target bastion.
- The `key_file` path inside the profile must be readable on those bastions.
- `reference_remedy` is required and must be a Remedy ticket such as `INC43523452345`.
- Temporary resources use that ticket as their name: buckets, replication policy, Object Storage credential, and auth token description.
- Every working directory is `/tmp/<reference_remedy>/`. Example: `/tmp/INC43523452345/`.
- `expdp_dir_path` is optional. Leave it empty to write the export dump files directly to the source bucket URI.
- If `expdp_dir_path` is filled, the job creates `<expdp_dir_path>/<reference_remedy>/` and an Oracle directory object for that path. Example: `+DATA/datapump/INC43523452345/`. `expdp` writes the dump files there. Use this for a 19c non-ADB source, which can import from a bucket URI and cannot export to a bucket URI.
- When `expdp_dir_path` is filled, a separate step copies those dump files from `<expdp_dir_path>/<reference_remedy>/` to the source bucket, because import always reads from the bucket.
- `source_compartment` and `target_compartment` are the compartment OCIDs used to create the buckets.
- Cleanup deletes the temporary auth tokens created for this run.

## Survey variables

| Survey name | Fill when | Note |
| --- | --- | --- |
| `reference_remedy` | always | Remedy ticket. Example: `INC43523452345`. Used as the name of temporary resources such as buckets. Working directory: `/tmp/INC43523452345/`. |
| `oci_cli_config_file` | always | Default: `/tmp/ocicli/ociconfig.cfg`. Existing OCI CLI config file on the bastion. |
| `oci_cli_profile` | always | Default: `PAUL`. Profile name inside that config file. |
| `source_region` | always | `DUB1`, `DUB2`, `MIL1`, `MIL2`, `RAT1`, or `RAT2`. Used for bastion and bucket. |
| `source_compartment` | always | Source compartment OCID. Used to create the source bucket. |
| `source_adb_connect_string` | ADB | Wallet alias only. Example: `PDBSRC_high`, `PDBSRC_medium`, or `PDBSRC_low`. Leave empty for non-ADB. |
| `source_adb_admin_pass` | ADB | ADMIN password. Secret. Leave empty for non-ADB. |
| `source_host` | non-ADB | DB node1 host. Leave empty for ADB. |
| `source_cdb` | non-ADB | Source CDB instance1. Leave empty for ADB. |
| `source_pdb` | non-ADB | Source PDB name. Leave empty for ADB. |
| `expdp_dir_path` | optional | Export dump base directory. Example: `+DATA/datapump/`. If filled, the job creates `<expdp_dir_path>/<reference_remedy>/` and `expdp` writes the dump files there. Leave empty to write the dump files directly to the source bucket URI. |
| `source_schemas` | one of schemas/tables | Full schemas, comma-separated. Example: `SCHEMA1, SCHEMA2` |
| `source_tables` | one of schemas/tables | Example: `SCHEMA1.TABLE1, SCHEMA2.TABLE1, SCHEMA2.TABLE2` |
| `target_region` | always | Same region codes as source. |
| `target_compartment` | always | Target compartment OCID. Used to create the target bucket on a cross-region run. |
| `target_adb_connect_string` | ADB | Wallet alias only. Example: `PDBTGT_high`, `PDBTGT_medium`, or `PDBTGT_low`. Leave empty for non-ADB. |
| `target_adb_admin_pass` | ADB | ADMIN password. Secret. Leave empty for non-ADB. |
| `target_host` | non-ADB | DB node1 host. Leave empty for ADB. |
| `target_cdb` | non-ADB | Target CDB instance1. Leave empty for ADB. |
| `target_pdb` | non-ADB | Target PDB name. Leave empty for ADB. |
| `remap_schema` | optional | Destination schemas, comma-separated, 1:1 with the source schemas. In table mode this maps the distinct source schemas. Leave empty to keep original schema names. |
| `remap_table` | optional | Table mode only. Destination `schema.table` list, comma-separated, 1:1 and in the same order as `source_tables`. Leave empty to keep original table names. |
| `remap_tablespace` | optional | Destination tablespace for imported objects. Leave empty to keep original tablespace names. |

## Examples

### ADB to Exadata, full schemas

```text
reference_remedy           = INC43523452345
oci_cli_config_file        = /tmp/ocicli/ociconfig.cfg
oci_cli_profile            = PAUL
source_region              = DUB1
source_compartment         = ocid1.compartment.oc1..source
source_adb_connect_string  = PDBSRC_high
source_adb_admin_pass      = ********
source_host                =
source_cdb                 =
source_pdb                 =
expdp_dir_path             =
source_schemas             = SCHEMA1, SCHEMA2
source_tables              =
target_region              = MIL1
target_compartment         = ocid1.compartment.oc1..target
target_adb_connect_string  =
target_adb_admin_pass      =
target_host                = target-exa-node1
target_cdb                 = CDBTGT1
target_pdb                 = PDBTGT
remap_schema               = NEWSCHEMA1, NEWSCHEMA2
remap_table                =
remap_tablespace           = DATA
```

### Exadata to ADB, selected tables

```text
reference_remedy           = INC43523452345
oci_cli_config_file        = /tmp/ocicli/ociconfig.cfg
oci_cli_profile            = PAUL
source_region              = DUB1
source_compartment         = ocid1.compartment.oc1..source
source_adb_connect_string  =
source_adb_admin_pass      =
source_host                = source-exa-node1
source_cdb                 = CDBSRC1
source_pdb                 = PDBSRC
expdp_dir_path             = +DATA/datapump/
source_schemas             =
source_tables              = SCHEMA1.TABLE1, SCHEMA2.TABLE2
target_region              = MIL1
target_compartment         = ocid1.compartment.oc1..target
target_adb_connect_string  = PDBTGT_high
target_adb_admin_pass      = ********
target_host                =
target_cdb                 =
target_pdb                 =
remap_schema               =
remap_table                = SCHEMA1.TABLE1_COPY, SCHEMA2.TABLE2_COPY
remap_tablespace           =
```

### ADB to ADB, full schemas

```text
reference_remedy           = INC43523452345
oci_cli_config_file        = /tmp/ocicli/ociconfig.cfg
oci_cli_profile            = PAUL
source_region              = DUB1
source_compartment         = ocid1.compartment.oc1..source
source_adb_connect_string  = PDBSRC_high
source_adb_admin_pass      = ********
source_host                =
source_cdb                 =
source_pdb                 =
expdp_dir_path             =
source_schemas             = SCHEMA1, SCHEMA2
source_tables              =
target_region              = DUB2
target_compartment         = ocid1.compartment.oc1..target
target_adb_connect_string  = PDBTGT_high
target_adb_admin_pass      = ********
target_host                =
target_cdb                 =
target_pdb                 =
remap_schema               =
remap_table                =
remap_tablespace           =
```

### Exadata to Exadata, selected tables

```text
reference_remedy           = INC43523452345
oci_cli_config_file        = /tmp/ocicli/ociconfig.cfg
oci_cli_profile            = PAUL
source_region              = MIL1
source_compartment         = ocid1.compartment.oc1..source
source_adb_connect_string  =
source_adb_admin_pass      =
source_host                = source-exa-node1
source_cdb                 = CDBSRC1
source_pdb                 = PDBSRC
expdp_dir_path             = +DATA/datapump/
source_schemas             =
source_tables              = SCHEMA1.TABLE1, SCHEMA2.TABLE1, SCHEMA2.TABLE2
target_region              = MIL1
target_compartment         = ocid1.compartment.oc1..target
target_adb_connect_string  =
target_adb_admin_pass      =
target_host                = target-exa-node1
target_cdb                 = CDBTGT1
target_pdb                 = PDBTGT
remap_schema               =
remap_table                =
remap_tablespace           = DATA
```

## Flow

Inventory build and survey validation run on every start, including a restart. A failed step stops the run. Cleanup stays last, so the buckets and dump files remain available for a restart.

1. **Source wallet**  
   ADB only. Download the source wallet into `/tmp/<reference_remedy>/` and test the ADMIN connection.

2. **Target wallet**  
   ADB only. Download the target wallet into `/tmp/<reference_remedy>/` and test the ADMIN connection.

3. **Source precheck**  
   Log in to the source, confirm the PDB is open, and confirm the requested schemas or tables exist and can be exported. Record their size. If `expdp_dir_path` is filled, confirm the base path exists and has space, then create `<expdp_dir_path>/<reference_remedy>/` and the Oracle directory object for that path. If the source is non-ADB and `expdp_dir_path` is empty, confirm `DBMS_CLOUD` and the Object Store library are usable.

4. **Target precheck**  
   Log in to the target, confirm the PDB is open, confirm the destination objects are absent, validate remaps, and confirm there is enough free space for the import. If the target is non-ADB, confirm `DBMS_CLOUD` and the Object Store library are usable.

5. **Bucket**  
   Create or reuse the `reference_remedy` bucket in `source_compartment`. Cross-region runs also create the target bucket in `target_compartment` and the replication policy.

6. **Source Object Storage credential**  
   Create a temporary auth token and the source DBMS_CLOUD credential when export writes directly to the bucket URI.

7. **Export**  
   Run `expdp`. If `expdp_dir_path` is filled, write the dump files to `<expdp_dir_path>/<reference_remedy>/`. If it is empty, write the dump files directly to the source bucket URI. Fail the step if Data Pump reports errors.

8. **Copy export files to bucket**  
   Runs only when `expdp_dir_path` is filled. Copy the dump files from `<expdp_dir_path>/<reference_remedy>/` to the source bucket.

9. **Wait for replication**  
   Cross-region only. Wait until the dump files are in the target bucket.

10. **Target Object Storage credential**  
    Create a temporary auth token and the target DBMS_CLOUD credential.

11. **Import**  
    Run `impdp` from the bucket with the remaps. Same-region runs read the source bucket. Cross-region runs read the target bucket. Fail the step if Data Pump reports errors.

12. **Cleanup**  
    Drop temporary credentials and delete the temporary auth tokens created for this run. Delete wallets, `/tmp/<reference_remedy>/`, dump objects, the replication policy, and the temporary buckets. If `expdp_dir_path` was used, also delete `<expdp_dir_path>/<reference_remedy>/` and its Oracle directory object.

## Bastion routing

ADB work runs on the bastion for `source_region` / `target_region`.
Bucket create, replicate, and delete also run from those bastions. The bastions already have OCI CLI configured.
Every CLI call uses `--config-file` from `oci_cli_config_file` and `--profile` from `oci_cli_profile`.
The job passes `--region` from the source or target region code, because one profile default region is not enough for a cross-region run.
Namespace is read with `oci os ns get`. The user OCID for the temporary auth token is read from the profile.

| Region | Bastion host | FQDN |
| --- | --- | --- |
| RAT1 | rtr1ci00001do | rtr1ci00001do.snc1006.de1ds014001oci1.oraclevcn.com |
| RAT2 | rtr2ci00001do | rtr2ci00001do.snc1006.de1ds014001oci2.oraclevcn.com |
| MIL1 | rtm1ci00001do | rtm1ci00001do.snc1006.it1ds014001oci1.oraclevcn.com |
| MIL2 | rtm2ci00001do | rtm2ci00001do.snc1006.it1ds014001oci2.oraclevcn.com |
| DUB1 | rtd1ci00001do | rtd1ci00001do.snc1006.ie1ds014001oci1.oraclevcn.com |
| DUB2 | rtd2ci00001do | rtd2ci00001do.snc1006.ie1ds014001oci2.oraclevcn.com |
