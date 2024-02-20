The **Mappings Editor** is a web application designed to streamline the creation of _Mapping Files_. These files consist of _Mappings_, each of which associate a security control, vulnerability, or capability to an adversary behavior catalogued by [MITRE ATT&CK®](https://attack.mitre.org/). The Editor makes it quick and easy to create, edit, and review Mappings and includes several features specially engineered to enhance the mapping process.

With the [**Mappings Explorer Toolchain**](https://github.com/center-for-threat-informed-defense/mappings-explorer), a saved Mapping File can be exported to a plain .CSV, .JSON, .YAML, or Microsoft Excel (.XLSX) File, an [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) Layer, or a [Structured Threat Information Expression (STIX™)](https://oasis-open.github.io/cti-documentation/) Bundle.

# Getting Started

To get started, simply open the Editor in your browser of choice — no installation required:

[INSERT BUTTON HERE]

<img width="1362" alt="01_editor_interface" src="https://github.com/center-for-threat-informed-defense/mappings-editor/assets/79934822/5031939c-8a4c-4b9a-8fe7-217abf9bdeb9">

From here, you can either choose to open one of our [example Mapping Files]() or [create your own]().

## Example Mappings Projects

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

Before work can start in the Mappings Editor, a fresh Mapping File is needed. Currently, the best way to create one is by downloading a blank Mapping File and configuring it yourself. In the future, this process will be built directly into the Editor.

### 1. Download a Blank Mapping File

Download a blank [Mapping File]() and open it in your text editor of choice. If you're unsure, simply use _Notepad_ if on Windows, _TextEdit_ if on MacOS, or _gedit_ if on Linux. Once open, the text file should look something like this:

```json
{
  "metadata": {
    "mapping_version": "1.0.0",
    "technology_domain": "",
    "attack_version": "",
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

To start, configure the Mapping Framework's identifier and version. The Mapping Framework is the name of the set of controls, vulnerabilities, or capabilities being mapped. For the purposes of this guide, we'll use NIST 800-53 (Revision 5).

```json
    "mapping_framework": "nist_800-53",
    "mapping_framework_version": "rev5",
```

The Mapping Framework's identifier (`mapping_framework`) should **ONLY** contain lowercase letters, numbers, or special characters and all spaces should be replaced with underscores (`_`).

The Mapping Framework's version (`mapping_framework_version`) should _uniquely_ identify the specific set of capabilities being mapped. When sourcing the Mapping Framework data, attempt to identify the framework's version number, document revision number, date of publication, or anything that can be used to uniquely identify the data being used. **If the Mapping Framework is not versioned by the publisher, use the the most recent date you accessed the data as the version number. (e.g. `2/20/24`)**

### 3. Configure the File's ATT&CK Version

Next, select and configure the Technology Domain and ATT&CK version being mapped to.

```json
    "technology_domain": "enterprise",
    "attack_version": "14.1",
```

Supported Technology Domains and ATT&CK Versions include:

<div align="center">

| `technology_domain` | `attack_version`                                                                                                           |
|---------------------|----------------------------------------------------------------------------------------------------------------------------|
| `enterprise`        | `14.1`, `14.0`, `13.1`, `13.0`, `12.1`, `12.0`, `11.2`, <br> `11.1`, `11.0`, `10.1`, `10.0`, `9.0`, `8.2`, `8.1`, `8.0`         |
| `ics`               | `14.1`, `14.0`, `13.1`, `13.0`, `12.1`, `12.0`, `11.3`, <br> `11.2`, `11.1`, `11.0`, `10.1`, `10.0`, `9.0`, `8.2`, `8.1`, `8.0` |
| `mobile`            | `14.1`, `14.0`, `13.1`, `13.0`, `12.1`, `12.0`, `11.3`, <br> `10.1`, `10.0`, `9.0`, `8.2`, `8.1`, `8.0`                         |
</div>

### 4. Configure the File's Mapping Types

Next, decide the semantics of each valid _Mapping Type_. In this example, NIST 800-53 Controls are being mapped to ATT&CK (Enterprise) Techniques and each link (connecting a Control to a Technique) represents an ability an adversary **loses** when the associated control is employed. In this case, there's only one Mapping Type (`"protects"`) which indicates that a control "protects" against a technique.

```json
    "mapping_types": {
      "protects": {
        "name": "Protects",
        "description": "The benefit an adversary loses when the control is employed."
      }
    },
```

Notice, there are **three** pieces of information needed to properly define a Mapping Type:

```json
    "mapping_types": {
      "[MAPPING TYPE ID]": {
        "name": "[MAPPING TYPE NAME]",
        "description": "[MAPPING TYPE DESCRIPTION]"
      }
    },
```

- **`[MAPPING TYPE ID]`**: The Mapping Type's machine-readable identifier. This ID should **ONLY** contain lowercase alphanumerics and all spaces should be replaced with underscores (`_`).
- **`[MAPPING TYPE NAME]`**: The Mapping Type's human-readable name.
- **`[MAPPING TYPE DESCRIPTION]`**: A description of the Mapping Type's semantics. 

Keep in mind, you can define multiple link types (each with their own semantics) in a single Mapping File. For instance, CVE Mappings define three distinct link types.

```json
    "mapping_types": {
      "primary_impact": {
        "name": "Primary Impact",
        "description": "The initial benefit gained through exploitation of a vulnerability."
      },
      "secondary_impact": {
        "name": "Secondary Impact",
        "description": "What the adversary can do by gaining the benefit of the primary impact."
      },
      "exploitation_technique": {
        "name": "Exploitation Technique",
        "description": "The method used to exploit the vulnerability."
      }
    },
```

Once defined, your list of valid Mapping Types will appear between every Mapping:

<div align="center">
<img width="592" alt="02_mapping_types_interface" src="https://github.com/center-for-threat-informed-defense/mappings-editor/assets/79934822/dba55bc3-0903-4c24-871a-12328dc745f5">
</div>

### 5. Configure the File's Capability Groups

Finally, decide how you plan to organize your Mappings. Mapping Files can contain thousands of Mappings. Capability Groups allow you to organize your Mappings into "folders". NIST 800-53 already organizes its Controls into "Control Families":

```json
  "capability_groups": {
    "AC": "Access Control",
    "CA": "Security Assessment and Authorization",
    "CM": "Configuration Management",
    "SC": "System and Communications Protection",
    "SI": "System and Information Integrity",
    "CP": "Contingency Planning",
    "IA": "Identification and Authentication",
    "SA": "System and Services Acquisition",
    "RA": "Risk Assessment",
    "MP": "Media Protection",
    "SR": "Supply Chain Risk Management",
    "AU": "Audit and Accountability",
    "IR": "Incident Response"
  }
``` 

### 6. (Optional) Configure the File's Author

### 7. Open the File