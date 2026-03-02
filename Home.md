<img height="58" alt="mapex_editor_logo" src="https://github.com/center-for-threat-informed-defense/mappings-editor/assets/79934822/f9927a25-9478-428a-8b80-0734e602f809">

The **Mappings Editor** is a web application designed to streamline the creation of _Mapping Files_. These files consist of _Mappings_, each of which associate a security control, vulnerability, or capability to an adversary behavior catalogued by [MITRE ATT&CK®](https://attack.mitre.org/). The Editor makes it quick and easy to create, edit, and review Mappings and includes several features specially engineered to enhance the mapping process.

Using the Mappings Editor, Mapping Files can even be exported as [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) Layers or as .CSV, .JSON, .YAML, or Microsoft Excel (.XLSX) Files.

# Getting Started

To get started, simply open the Editor in your browser of choice — no installation required:

[![button](https://github.com/center-for-threat-informed-defense/mappings-editor/assets/79934822/7775aca7-f851-4d39-968e-74e02b632142)](https://center-for-threat-informed-defense.github.io/mappings-editor/)

<img width="1356" alt="01_editor_interface" src="https://github.com/center-for-threat-informed-defense/mappings-editor/assets/79934822/827c3031-e1ed-4598-a8ff-ff6a0d3c0d52">

From here, you can either choose to open one of our [example Mapping Files](https://github.com/center-for-threat-informed-defense/mappings-editor/wiki/Overview#example-mappings-projects) or [create your own](https://github.com/center-for-threat-informed-defense/mappings-editor/wiki/Overview#create-a-new-mappings-project).

## Example Mappings Projects

Click one of the following links to open an example Mapping File from our corpus:

<div align="center">

| Mapping Framework           | Framework Version | Technology Domain | ATT&CK Version | Link      |
|-----------------------------|-------------------|-------------------|----------------|-----------|
| Amazon Web Services (AWS)   | 09/21/2021        | Enterprise        | v9.0           | [Open Editor ↗](https://center-for-threat-informed-defense.github.io/mappings-editor?src=https://raw.githubusercontent.com/center-for-threat-informed-defense/mappings-explorer/main/mappings/aws/attack-9.0/aws-09.21.2021/enterprise/aws-09.21.2021_attack-9.0-enterprise.json) |
| Microsoft Azure             | 06/29/2021        | Enterprise        | v8.2           | [Open Editor ↗](https://center-for-threat-informed-defense.github.io/mappings-editor?src=https://raw.githubusercontent.com/center-for-threat-informed-defense/mappings-explorer/main/mappings/azure/attack-8.2/azure-06.29.2021/enterprise/azure-06.29.2021_attack-8.2-enterprise.json) |
| CVE                         | 10/21/2021        | Enterprise        | v9.0           | [Open Editor ↗](https://center-for-threat-informed-defense.github.io/mappings-editor?src=https://raw.githubusercontent.com/center-for-threat-informed-defense/mappings-explorer/main/mappings/cve/attack-9.0/cve-10.21.2021/enterprise/cve-10.21.2021_attack-9.0-enterprise.json) |
| Google Cloud Platform (GCP) | 06/28/2022        | Enterprise        | v10.0          | [Open Editor ↗](https://center-for-threat-informed-defense.github.io/mappings-editor?src=https://raw.githubusercontent.com/center-for-threat-informed-defense/mappings-explorer/main/mappings/gcp/attack-10.0/gcp-06.28.2022/enterprise/gcp-06.28.2022_attack-10.0-enterprise.json) |
| M365                        | 12/11/2023        | Enterprise        | v14.1          | [Open Editor ↗](https://center-for-threat-informed-defense.github.io/mappings-editor?src=https://raw.githubusercontent.com/center-for-threat-informed-defense/mappings-explorer/main/mappings/m365/attack-14.1/m365-12.11.2023/enterprise/m365-12.11.2023_attack-14.1-enterprise.json) |
| NIST 800-53                 | Revision 5        | Enterprise        | v14.1          | [Open Editor ↗](https://center-for-threat-informed-defense.github.io/mappings-editor?src=https://raw.githubusercontent.com/center-for-threat-informed-defense/mappings-explorer/main/mappings/nist_800_53/attack-14.1/nist_800_53-rev5/enterprise/nist_800_53-rev5_attack-14.1-enterprise.json) |
| VERIS                       | v1.3.7            | Enterprise        | v12.1          | [Open Editor ↗](https://center-for-threat-informed-defense.github.io/mappings-editor?src=https://raw.githubusercontent.com/center-for-threat-informed-defense/mappings-explorer/main/mappings/veris/attack-12.1/veris-1.3.7/enterprise/veris-1.3.7_attack-12.1-enterprise.json) |

</div>

Or, if you prefer, you can download one of the many Mapping Files available from [our corpus](https://github.com/center-for-threat-informed-defense/mappings-explorer/tree/main/mappings).

## Create a New Mappings Project

Before work can start in the Mappings Editor, a fresh Mapping File is needed. Currently, the best way to create one is by downloading a blank Mapping File and configuring it yourself. In the future, this process will be built directly into the Editor.

### 1. Download a Blank Mapping File

Download a blank [Mapping File](https://raw.githubusercontent.com/center-for-threat-informed-defense/mappings-editor/main/docs/blank_mappings_file.json) and open it in your text editor of choice. If you're unsure, simply use _Notepad_ if on Windows, _TextEdit_ if on MacOS, or _gedit_ if on Linux. Once open, the text file should look something like this:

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

To start, configure the Mapping Framework's identifier and version. The Mapping Framework is the set of controls, vulnerabilities, or capabilities being mapped. For the purposes of this guide, we'll use NIST 800-53 (Revision 5).

```json
    "mapping_framework": "nist_800-53",
    "mapping_framework_version": "rev5",
```

The Mapping Framework's identifier (`mapping_framework`) should **ONLY** contain lowercase letters, numbers, or special characters and all spaces should be replaced with underscores (`_`).

The Mapping Framework's version (`mapping_framework_version`) should _uniquely_ identify the specific set of capabilities being mapped. When sourcing the Mapping Framework data, attempt to identify the framework's version number, document revision number, date of publication, or anything that can uniquely identify the _exact_ data being used. **If the Mapping Framework is not versioned by the publisher, use the date you accessed the data. (e.g. `"2/20/24"`)**

### 3. Configure the File's ATT&CK Version

Next, configure the Technology Domain and ATT&CK version being mapped to.

```json
    "technology_domain": "enterprise",
    "attack_version": "14.1",
```

Supported Technology Domains and ATT&CK Versions include:

<div align="center">

| `technology_domain` | `attack_version`                                                                                                           |
|---------------------|----------------------------------------------------------------------------------------------------------------------------|
| `enterprise`        | `18.1`, `18.0`, `17.1`, `17.0`, `16.1`, `16.0`, `15.1`, `15.0`,<br>`14.1`, `14.0`, `13.1`, `13.0`, `12.1`, `12.0`, `11.2`, <br> `11.1`, `11.0`, `10.1`, `10.0`, `9.0`, `8.2`, `8.1`, `8.0`         |
| `ics`               | `18.1`, `18.0`, `17.1`, `17.0`, `16.1`, `16.0`, `15.1`, `15.0`,<br>`14.1`, `14.0`, `13.1`, `13.0`, `12.1`, `12.0`, `11.3`, <br> `11.2`, `11.1`, `11.0`, `10.1`, `10.0`, `9.0`, `8.2`, `8.1`, `8.0` |
| `mobile`            | `18.1`, `18.0`, `17.1`, `17.0`, `16.1`, `16.0`, `15.1`, `15.0`,<br>`14.1`, `14.0`, `13.1`, `13.0`, `12.1`, `12.0`, `11.3`, <br> `10.1`, `10.0`, `9.0`, `8.2`, `8.1`, `8.0`                         |
</div>

### 4. Configure the File's Mapping Types

Next, decide the semantics of each valid _Mapping Type_. In this example, NIST 800-53 Controls are being mapped to ATT&CK (Enterprise) Techniques and each link (from a Control to a Technique) represents protection offered by a Control against a Technique.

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
      "[TYPE ID]": {
        "name": "[TYPE NAME]",
        "description": "[TYPE DESCRIPTION]"
      }
    },
```

- **`[TYPE ID]`**: The Mapping Type's machine-readable identifier. This ID should **ONLY** contain lowercase alphanumerics and all spaces should be replaced with underscores (`_`).
- **`[TYPE NAME]`**: The Mapping Type's human-readable name.
- **`[TYPE DESCRIPTION]`**: A description of the Mapping Type's semantics. 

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

The list of valid Mapping Types will appear between every Mapping:

<div align="center">
<img width="592" alt="02_mapping_types_interface" src="https://github.com/center-for-threat-informed-defense/mappings-editor/assets/79934822/dba55bc3-0903-4c24-871a-12328dc745f5">
</div>

### 5. Configure the File's Capability Groups

Finally, decide how to organize your Mappings. Mapping Files can contain thousands of individual Mappings. For this reason, the Mappings Editor allows you to collect Mappings into _Capability Groups_ (which act like folders). A Mapping can be placed into a single Capability Group and a Capability Group can contain any number of Mappings. It's up to _you_ to decide the best way to separate your Mappings and it will largely depend on the specifics of your Mappings Project.

NIST 800-53 already organizes its Controls into _Control Families_ so, for our example, it makes sense to organize the Mappings by those same families as well:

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

Notice, there are **two** pieces of information needed to properly define a Capability Group:

```json
    "capability_groups": {
      "[GROUP ID]": "[GROUP NAME]"
    }
```

- **`[GROUP ID]`**: The Capability Group's machine-readable identifier. This ID should **ONLY** contain alphanumerics and all spaces should be replaced with underscores (`_`).
- **`[GROUP NAME]`**: The Capability Group's human-readable name.

The list of Capability Groups will appear in the body of the Editor:

<div align="center">
<img width="833" alt="03_capability_groups" src="https://github.com/center-for-threat-informed-defense/mappings-editor/assets/79934822/6fb866ff-1dfc-4003-844e-44e160208982">
</div>

### 6. (Optional) Configure the File's Author

You can optionally configure the file's authorship by specifying one or more of the following properties:

```json
    "author": "Jane Doe"
    "contact": "ctid@mitre-engenuity.org",
    "organization": "Center for Threat Informed Defense",
```

### 7. Save the File

Save the configured Mapping File. In this example, it would look something like: 

```json
{
  "metadata": {
    "mapping_version": "1.0.0",
    "author": "Jane Doe"
    "contact": "ctid@mitre-engenuity.org",
    "organization": "Center for Threat Informed Defense",
    "technology_domain": "enterprise",
    "attack_version": "14.1",
    "mapping_framework": "nist_800-53",
    "mapping_framework_version": "rev5",
    "mapping_types": {
      "protects": {
        "name": "Protects",
        "description": "The benefit an adversary loses when the control is employed."
      }
    },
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
  }
}
```

Open the Mappings Editor, navigate to `File > Open Mapping File...`, select the saved Mapping File, and start mapping!