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
- Temporary resources use that ticket as their name: buckets, replication policy, and Object Storage credential. Source and target auth token descriptions are `<reference_remedy>-SRC` and `<reference_remedy>-TGT`.
- Every working directory is `/tmp/<reference_remedy>/`. Example: `/tmp/INC43523452345/`.
- `expdp_dir_path` is optional. Leave it empty to write the export dump files directly to the source bucket URI. Leave it empty for an ADB source.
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
| `source_adb_admin_pass` | ADB | ADMIN password. Secret. Leave empty for non-ADB. Quotes are not allowed. `@`, `/`, and `&` are supported. |
| `source_host` | non-ADB | DB node1 host. Leave empty for ADB. |
| `source_cdb` | non-ADB | Source CDB instance1. Leave empty for ADB. |
| `source_pdb` | non-ADB | Source PDB name. Leave empty for ADB. |
| `expdp_dir_path` | optional | Export dump base directory. Example: `+DATA/datapump/`. If filled, the job creates `<expdp_dir_path>/<reference_remedy>/` and `expdp` writes the dump files there. Leave empty to write the dump files directly to the source bucket URI. |
| `source_schemas` | one of schemas/tables | Full schemas, comma-separated. Example: `SCHEMA1, SCHEMA2` |
| `source_tables` | one of schemas/tables | Example: `SCHEMA1.TABLE1, SCHEMA2.TABLE1, SCHEMA2.TABLE2` |
| `target_region` | always | Same region codes as source. |
| `target_compartment` | always | Target compartment OCID. Used to create the target bucket on a cross-region run. |
| `target_adb_connect_string` | ADB | Wallet alias only. Example: `PDBTGT_high`, `PDBTGT_medium`, or `PDBTGT_low`. Leave empty for non-ADB. |
| `target_adb_admin_pass` | ADB | ADMIN password. Secret. Leave empty for non-ADB. Quotes are not allowed. `@`, `/`, and `&` are supported. |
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

Each numbered step is a separate Semaphore tag, so a failed run can restart at that step. A skipped step still succeeds, so the step numbers stay the same for every source and target combination. A failed step stops the run. Cleanup stays last, so the buckets and dump files remain available for a restart.

### Always
Runs on every start, including a restart.
- Build the dynamic inventory. ADB work uses the regional bastion. Non-ADB work uses the DB host.
- Validate the survey. Each side must be ADB or non-ADB, not both and not neither.
- Require either `source_schemas` or `source_tables`, not both and not neither.
- Parse the schema or table list and the remap lists. `remap_table` is valid only with `source_tables`, and it must have the same number of entries in the same order.
- Create `/tmp/<reference_remedy>/` on each host that runs work.

### Steps
1. **Source wallet**  
   ADB only. Non-ADB skips this step. Find the source Autonomous Database in `source_compartment` from the PDB name in `source_adb_connect_string`. Download the wallet into `/tmp/<reference_remedy>/` and test the ADMIN connection with `source_adb_admin_pass`.

2. **Target wallet**  
   ADB only. Non-ADB skips this step. Find the target Autonomous Database in `target_compartment` from the PDB name in `target_adb_connect_string`. Download the wallet into `/tmp/<reference_remedy>/` and test the ADMIN connection with `target_adb_admin_pass`.

3. **Source precheck**  
   ADB: connect from the source bastion as ADMIN. Non-ADB: SSH to `source_host`, use `source_cdb` from `/etc/oratab`, and connect locally in `source_pdb`. Confirm the PDB is open. Confirm the requested schemas or tables exist and can be exported. Record their size. If `expdp_dir_path` is filled, confirm the base path exists and has space, then create `<expdp_dir_path>/<reference_remedy>/` and the Oracle directory object for that path. If the source is non-ADB and `expdp_dir_path` is empty, confirm `DBMS_CLOUD` and `$ORACLE_HOME/rdbms/lib/odm/libopcodm.so` are usable.

4. **Target precheck**  
   ADB: connect from the target bastion as ADMIN. Non-ADB: SSH to `target_host`, use `target_cdb` from `/etc/oratab`, and connect locally in `target_pdb`. Confirm the PDB is open. Confirm the destination schemas or tables are absent. In table mode, confirm the destination schemas already exist. Validate `remap_schema`, `remap_table`, and `remap_tablespace`. If `remap_tablespace` is filled, confirm that tablespace exists. Confirm free space for the recorded source size: database storage on ADB, destination tablespace space on non-ADB. If the target is non-ADB, confirm `DBMS_CLOUD` and `$ORACLE_HOME/rdbms/lib/odm/libopcodm.so` are usable.

5. **Bucket**  
   Use `oci_cli_config_file` and `oci_cli_profile`. Create or reuse the `reference_remedy` bucket in `source_compartment` and `source_region`. Cross-region runs also create the same bucket name in `target_compartment` and `target_region`, then create the replication policy named from `reference_remedy`. Same-region runs skip the target bucket and the replication policy. A CLI, profile, or permission problem fails this step.

6. **Source Object Storage credential**  
   Runs only when `expdp_dir_path` is empty. Create a temporary auth token with the bastion CLI, then create the source DBMS_CLOUD credential named from `reference_remedy`. ADB does this as ADMIN. Non-ADB does this on the source database. If `expdp_dir_path` is filled, skip this step. A restart of step 7 also reruns this step, because the source auth token is deleted after a successful URI export.

7. **Export**  
   Run `expdp` for `source_schemas` or `source_tables`. Non-ADB connects locally with OS authentication and `ORACLE_PDB_SID` set to `source_pdb`. Write the log to `/tmp/<reference_remedy>/` and print the full log in the Semaphore task output. If `expdp_dir_path` is filled, write the dump files to `<expdp_dir_path>/<reference_remedy>/`. If it is empty, write the dump files directly to the source bucket URI with the source credential. Fail the step if Data Pump reports errors.

8. **Copy export files to bucket**  
   Runs only when `expdp_dir_path` is filled. Otherwise skip this step. Copy the dump files from `<expdp_dir_path>/<reference_remedy>/` to the source bucket. If that path is ASM, read the files on the source host first, then upload them.

9. **Wait for replication**  
   Record the dump object names in the source bucket when export wrote to the bucket URI. Cross-region runs then wait until every dump file is present in the target bucket. Same-region runs skip the wait and import from the source bucket.

10. **Target Object Storage credential**  
    Required for ADB and non-ADB, because import reads from the bucket. Create a temporary auth token with the bastion CLI, then create the target DBMS_CLOUD credential named from `reference_remedy`.

11. **Import**  
    Run `impdp` from the bucket with the target credential. Non-ADB connects locally with OS authentication and `ORACLE_PDB_SID` set to `target_pdb`. Same-region runs read the source bucket. Cross-region runs read the target bucket. Apply `remap_schema`, `remap_table`, and `remap_tablespace` when those fields are filled. Write the log to `/tmp/<reference_remedy>/` and print the full log in the Semaphore task output. Fail the step if Data Pump reports errors.

12. **Cleanup**  
    Drop the temporary DBMS_CLOUD credentials and delete the temporary auth tokens created for this run. Delete wallets, `/tmp/<reference_remedy>/`, dump objects, the replication policy, and the temporary buckets. If `expdp_dir_path` was used, also delete `<expdp_dir_path>/<reference_remedy>/` and its Oracle directory object.

## Bastion routing

ADB work runs on the bastion for `source_region` / `target_region`.
Bucket create, replicate, and delete also run from those bastions. The bastions already have OCI CLI configured.
Every CLI call uses `--config-file` from `oci_cli_config_file` and `--profile` from `oci_cli_profile`.
The job passes `--region` from the source or target region code, because one profile default region is not enough for a cross-region run.
Namespace is read with `oci os ns get`. The user OCID for the temporary auth token is read from the profile.

## Playbooks

`main.yml` builds the dynamic inventory, then imports these files:

| Tag | Playbook | Step |
| --- | --- | --- |
| `always` | `validate_survey.yml` | Validate and parse the survey |
| `always` | `prepare_workdir.yml` | Create `/tmp/<reference_remedy>/` |
| `step1` | `step1_source_wallet.yml` | Source wallet |
| `step2` | `step2_target_wallet.yml` | Target wallet |
| `step3` | `step3_source_precheck.yml` | Source precheck |
| `step4` | `step4_target_precheck.yml` | Target precheck |
| `step5` | `step5_bucket.yml` | Bucket |
| `step6` | `step6_source_credential.yml` | Source Object Storage credential |
| `step7` | `step7_export.yml` | Export |
| `step8` | `step8_copy_export.yml` | Copy export files to bucket |
| `step9` | `step9_wait_replication.yml` | Wait for replication |
| `step10` | `step10_target_credential.yml` | Target Object Storage credential |
| `step11` | `step11_import.yml` | Import |
| `step12` | `step12_cleanup.yml` | Cleanup |

| Region | Bastion host | FQDN |
| --- | --- | --- |
| RAT1 | rtr1ci00001do | rtr1ci00001do.snc1006.de1ds014001oci1.oraclevcn.com |
| RAT2 | rtr2ci00001do | rtr2ci00001do.snc1006.de1ds014001oci2.oraclevcn.com |
| MIL1 | rtm1ci00001do | rtm1ci00001do.snc1006.it1ds014001oci1.oraclevcn.com |
| MIL2 | rtm2ci00001do | rtm2ci00001do.snc1006.it1ds014001oci2.oraclevcn.com |
| DUB1 | rtd1ci00001do | rtd1ci00001do.snc1006.ie1ds014001oci1.oraclevcn.com |
| DUB2 | rtd2ci00001do | rtd2ci00001do.snc1006.ie1ds014001oci2.oraclevcn.com |
