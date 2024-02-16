The **Mappings Editor** is a web application designed to streamline the creation of _Mapping Files_. These files consist of _Mappings_, each of which associate a security control, vulnerability, or capability to an adversary behavior catalogued by [MITRE ATT&CK®](https://attack.mitre.org/). The Editor makes it easy to quickly create, edit, and review Mappings and includes several features specially engineered to enhance the mapping process.

With the [**Mappings Explorer Toolchain**](https://github.com/center-for-threat-informed-defense/mappings-explorer), a saved Mapping File can be exported to a plain .CSV, .JSON, .YAML, or Microsoft Excel (.XLSX) File, an [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) Layer, or a [Structured Threat Information Expression (STIX™)](https://oasis-open.github.io/cti-documentation/) Bundle.

# Getting Started

To get started, simply open the Editor in your browser of choice — no installation required:

[INSERT BUTTON HERE]

<img width="1362" alt="01_editor_interface" src="https://github.com/center-for-threat-informed-defense/mappings-editor/assets/79934822/5031939c-8a4c-4b9a-8fe7-217abf9bdeb9">

From here, you can either choose to open one of our [example Mapping Files]() or [create your own]().

## Example Mapping Projects

Click one of the following links to open an example Mapping File from our corpus:

<div align="center">

| Mapping Framework           | Framework Version | Technology Domain | ATT&CK Version | Link      |
|-----------------------------|-------------------|-------------------|----------------|-----------|
| Amazon Web Services (AWS)   | 09/21/2021        | Enterprise        | v9.0           | [Open Editor ↗]() |
| Microsoft Azure             | 06/29/2021        | Enterprise        | v8.2           | [Open Editor ↗]() |
| CVE                         | 10/21/2021        | Enterprise        | v9.0           | [Open Editor ↗]() |
| Google Cloud Platform (GCP) | 06/28/2022        | Enterprise        | v10.0          | [Open Editor ↗]() |
| NIST 800-53                 | Revision 5        | Enterprise        | v14.1          | [Open Editor ↗]() |
| VERIS                       | v1.3.7            | Enterprise        | v12.1          | [Open Editor ↗]() |

</div>

Or, if you prefer, you can download one of the many Mapping Files available from [our corpus](https://github.com/center-for-threat-informed-defense/mappings-explorer/tree/main/mappings).

## Create a New Mappings Project

Before work can begin in the Mappings Editor, a fresh Mapping File is needed. Currently, the best way to create one is by downloading a blank Mapping File and configuring it yourself. In the future, this process will be built directly into the Editor.

### 1. Download new Mapping File

Download a blank [Mapping File]() and open it in your text editor of choice. If you're unsure, simply use _Notepad_ if on Windows, _TextEdit_ if on MacOS, or _gedit_ if on Linux. Once open, the text file should look something like this:

```json
{
  "metadata": {
    "mapping_version": "1.0.0",
    "attack_version": "",
    "technology_domain": "",
    "mapping_framework": "",
    "mapping_framework_version": "",
    "mapping_types": {
      "example_type": {
        "name": "Example Mapping Type",
        "description": "Use this description to explain the semantics of the mapping type."
      }
    },
    "capability_groups": {
      "example_group": "Example Group"
    }
  }
}
```

### 2. Configure the File's Mapping Framework



### 3. Configure the File's ATT&CK Version



### 4. Configure the File's Mapping Types

### 5. Configure the File's Capability Groups

### 6. (Optional) Configure the File's Author

### 7. Open the File