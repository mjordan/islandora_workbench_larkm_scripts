A set of scripts to use with Islandora Workbench to assign ARKs to objects created during Workbench `create` tasks and to automate population of larkm with those ARKs:

- `larkm_populate_node.py`: This CSV preproceessor script populates the input CSV with a larkm-compliant identifier for each node.
- `larkm_persist_to_queue.py`: This post-node-create script adds the node ID and data used in the ARK to a persistent queue.
- `larkm_populate_larkm.py`: This shutdown script iterates through the queue and registers the ARK with larkm. Can also be run outside of Workbench if desired; in this case the path to the Workbench configuration file is passed as the sole command-line argument to the script.

This three-stage approach to creating ARKs for Islandora objects (populating the input CSV with ARKs, storing node IDs and ARK metadata in a persistent queue, and in a final step populating larkm from that queue) is intended to provide a fault-tolerant approach to assigning ARKs as early as possible in the objects' lifecycle, specifically without having to generate the ARKs after they are created and then update the objects with them. The ARKs are minted, persited back to their target items in Islandora, and registered with larkm during the same Workbench job that creates the objects. The last step, registering the ARKs with larkm, can be separated from the first two steps, if desired.

## Requirements

- [Islandora Workbench](https://mjordan.github.io/islandora_workbench_docs/)
- An operational [larkm](https://github.com/mjordan/larkm) ARK manager/resolver

> [!IMPORTANT]
> In addition to these requirements and the configuration settings described below, you will need to make sure that the IP address of the computer running Islandora Workbench is included in the larkm configuration setting "trusted_ips".

## Installation

1. Clone the Github repo: `git clone https://github.com/mjordan/islandora_workbench_larkm_scripts.git`
2. Within the `islandora_workbench_larkm_scripts` directory, run `python -m pip install --target . -r requirements.txt`

This installs the libraries listed in "requirements.txt" into the `islandora_workbench_larkm_scripts` directory. This method of installing Python libraries is recommended due to the way Islandora Workbench calls hook scripts.

## Usage

All three of the included scripts are Islandora Workbench "[hook](https://mjordan.github.io/islandora_workbench_docs/hooks/)" scripts (one CSV preproceessor script, one post-node-create scripts, and one shutdown script). They are configured in your Workbench config file as documented below and work in tandem to populate your Islandora objects with ARKs and to also persist the ARKs in a larkm instance. When correctly configured, these scripts automate this process within the initial `create` Workbench job.

These scripts can live outside your `islandora_workbench` directory, as long as the paths to them are reflected in the hook configuration settings. Depending on your system, you may also need to include the `python` interpreter (specific to your system) within the hook configuration settings, as illustrated below.

## Configuration

Two sections of your Workbench config file need to be configured: 1) the hooks and 2) the settings for the hook scripts:

### 1. Configuring the hooks

This configuration is no different from configuring any other Workbench "hook" scripts.

```
preprocessors: [field_ark: 'python /home/mark/hacking/islandora_workbench_larkm_scripts/larkm_populate_node.py']
node_post_create: ['python /home/mark/hacking/islandora_workbench_larkm_scripts/larkm_persist_to_queue.py']
shutdown: ['python /home/mark/hacking/islandora_workbench_larkm_scripts/larkm_populate_larkm.py']
```

On Windows, your paths to the scripts can look like this:

```
preprocessors: [field_ark: 'python C:\LocalApps\islandora_workbench_larkm_scripts\larkm_populate_node.py']
node_post_create: ['python C:\LocalApps\islandora_workbench_larkm_scripts\larkm_persist_to_queue.py']
shutdown: ['python C:\LocalApps\islandora_workbench_larkm_scripts\larkm_populate_larkm.py']
```

`larkm_populate_larkm.py` can also be run as a standalone script, outside of Workbench if desired. In this case the path to the Workbench configuration file is passed as the sole command-line argument to the script. If run `larkm_populate_larkm.py` in this way, be sure the `larkm_queue_path` setting in your Workbench config specifies an absolute path.

### 2. Defining configuration settings for the scripts

The settings described below are not standard Workbench configuration settings; they need to be present in your Workbench config file only because the three scripts require them. Here is a block of sample settings, followed by an explanation of each setting:

```
arks_log_file_path: /home/mark/hacking/islandora_workbench_larkm_scripts/arks.log
drupal_ark_field: field_ark
drupal_when_field: field_edtf_date
drupal_who_field: field_linked_agent
larkm_host_local: https://mylarkmhost.org
ark_resolver_global: https://n2t.net
larkm_api_key: key_70e5bf0c-e930-42fb-b1f2-0c99f8197c4c
larkm_naan: 19837
larkm_shoulder: x2
larkm_queue_path: /home/mark/hacking/islandora_workbench_larkm_scripts/larkm_queue
larkm_multivalue_separator: |
```

- `arks_log_file_path`: Absolute path to the log file created by the scripts.
- `drupal_ark_field`: The machine name of the field on your target content type where the node's ARK has been stored. Assumes that the ARK is the first (or only) value in the field.
- `drupal_when_field`: The machine name of the field on your target content type where the node's date is stored; multiple values from this field are joined into a single string using the character defined in the "larkm_multivalue_separator" setting. Assumes that the field is of EDTF type.
- `drupal_who_field`: The machine name of the field on your target content type where names are stored; multiple values from this field are joined into a single string using the character defined in the "larkm_multivalue_separator" setting. Assumes that the field is of typed relation type.
- `larkm_host_local`: The hostname of your local larkm server, including the leading "https://". A trailing `/` is ignored.
- `ark_resolver_global`: The hostname of the ARK resolver that you want to appear in the ARKs persisted back into the target nodes in Drupal, including the leading "https://". A trailing `/` is ignored. Most common value will be "https://n2t.net". This can be the same value that you assign to `larkm_host_local`, if you want your local larkm resolver to be the host that appears in the ARK strings stored in your Drupal nodes.
- `larkm_api_key`: The API key to use when creating ARKs in larkm. Note that you will need to make sure that the IP address of the computer running Islandora Workbench is included in the larkm configuration setting "trusted_ips". If you provide an absolute path to a single-line file containing an API key, the scripts will read the key from that file.
- `larkm_naan`: The NAAN to use.
- `larkm_shoulder`: The shoulder to use.
- `larkm_queue_path`: Absolute or relative (to the `islandora_workbench` directory) path to the persistent queue directory. Created automatically if doesn't exist.
- `larkm_multivalue_separator`: The character used to join repeated values in the "who" and "when" ARK fields. A character that is usually escaped within double quotes, such as a `|`, should be wrapped in single quotes.

A minimal, but complete, Workbench configuration file incorporating the two sections above is:

```
task: create
host: http://islandora.traefik.me/
username: admin
password: password
input_csv: metadata.csv
allow_adding_terms: true

preprocessors: [field_ark: "python /home/mark/hacking/islandora_workbench_larkm_scripts/larkm_populate_node.py"]
node_post_create: ["python /home/mark/hacking/islandora_workbench_larkm_scripts/larkm_persist_to_queue.py"]
shutdown: ["python /home/mark/hacking/islandora_workbench_larkm_scripts/larkm_populate_larkm.py"]

arks_log_file_path: /home/mark/hacking/islandora_workbench_larkm_scripts/arks.log
drupal_ark_field: field_ark
drupal_when_field: field_edtf_date
drupal_who_field: field_linked_agent
larkm_host_local: https://mylarkmhost.org
ark_resolver_global: https://n2t.net
larkm_api_key: key_70e5bf0c-e930-42fb-b1f2-0c99f8197c4c
# larkm_api_key: /home/mark/larkm_api.txt
larkm_naan: 19837
larkm_shoulder: x9
larkm_queue_path: larkm_queue
larkm_multivalue_separator: '|'
```

## Configuring Islandora Workbench to add the ARK field to your input CSV

You can use Islandora Workbench's [CSV field templates](https://mjordan.github.io/islandora_workbench_docs/field_templates/) to add a field to your Workbench input CSV in configuration, than populate that added field using the CSV field preprocessor configuration described above.

To add the new column to your input CSV, add the following csv_field_template to your Workbench config:

```yaml
csv_field_templates:
 - field_sfu_ark_pid: ''
 ```

Note that the new field is assigned an empty (`''`) value.

This configuration will add the column `field_sfu_ark_pid` to your input CSV with an empty value in each row, which is then populated by the `preprocessor` configuration:

```yaml
preprocessors: [field_sfu_ark_pid: 'python C:\LocalApps\islandora_workbench_larkm_scripts\larkm_populate_node.py']
```

## Populating larkm with ARKs for existing Islandora nodes

As explained above, configuring `larkm_populate_node.py`, `larkm_persist_to_queue.py`, and `larkm_populate_larkm.py` as Workbdench hook scripts registers ARKs in larkm immediately after the Islandora nodes are created. But what if you want to create ARKs for existing nodes and register them with larkm?

Populating larkm with ARKs in bulk can be accomplished by using the `mint_arks_from_csv.py` helper script that is [part of the larkm Github repo](https://github.com/mjordan/larkm/blob/main/extras/mint_arks_from_csv.py). That script takes a CSV file and either populates larkm via its REST interface or optionally directly populates the SQLite database that larkm uses as a datastore. That script is not specific to Islandora, but to generate the Islandora-specific input data for that script, included in this Github repository is an additional script, `get_ark_data.py`. In other words, `get_ark_data.py` extracts the Islandora-specific data, which can be used as input for the general-purpose `mint_arks_from_csv.py` script.

The `get_ark_data.py` script prompts the user for an Islandora hostname, then a start-of-range node ID, and finally an end-of-range node ID. Running the ouput from ths script through `mint_arks_from_csv.py` populates larkm, and also generates an output CSV file that can be used, with some modification, as the input CSV for a Workbench `update` task to persist the ARKs back into the Islandora objects. The specifics of this last step will depend on your local Islandora field configuration (e.g. which field to update with the ARKs) but all the necessary data is in the `mint_arks_from_csv.py` output CSV.

Note that if you are retroactively generating ARKs for a large number of nodes, using `mint_arks_from_csv.py` to populate the larkm SQLite database directly is substantially faster than using it to populate larkm's HTTP REST endpoint. Also note that extracting the data from Islandora using `get_ark_data.py` can be time consuming. Best to plan retroactive ARK creation projects accordingly.

## Using this approach with ARK managers other than larkm

This method of using Islandora Workbench's hooks to create ARKs and persist them to their nodes and to an ARK manager would work with ARK managers other than larkm. The only script that interacts with larkm is `larkm_populate_larkm.py`, and that interaction is limited to using larkm's REST interface to persist the ARKs. Adapting this pattern for use with other ARK managers with REST interfaces, such as UT Scarborough's [ARKs Service](https://github.com/digitalutsc/arks-service/wiki), will likely only require modifying the `larkm_populate_larkm.py` script to issue the required HTTP requests.


## License

MIT
