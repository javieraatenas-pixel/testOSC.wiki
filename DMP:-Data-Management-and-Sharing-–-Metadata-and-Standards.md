## DMP: Data Management and Sharing – Metadata and Standards

Effective data management and sharing are foundational to Open Science. Metadata and data standards provide the structures through which research data are described, interpreted, and reused across contexts.

## File Formats

Selecting appropriate file formats for your research data is a crucial aspect of data management. The formats you choose will affect how easily your data can be accessed, shared, preserved, and reused—both now and in the future.

This section of your DMP should specify the formats you intend to use for each dataset and explain why these formats are appropriate.

### What to Include

- **The file formats you will use for each dataset:**  
  Clearly list the formats for all types of data you will generate or collect (e.g., text, numerical data, images, audio, video, code, instrument outputs).

- **Rationale for choosing these formats:**  
  Explain why you selected these formats, focusing on openness, compatibility, long-term accessibility, and disciplinary norms.


## File Formats for Research Data

- **Survey Data:**  
  Saved as `.csv` (Comma Separated Values). This format is widely supported, open, and non-proprietary, ensuring long-term accessibility.

- **Interview Transcripts:**  
  Stored as `.txt` (plain text) for flexibility and future-proofing. For archiving and sharing, transcripts will also be saved as `.pdf` (PDF/A).

- **Images:**  
  Saved as `.tif` (TIFF), a high-quality, lossless archival format.

- **Audio Recordings:**  
  Saved in `.wav` format (uncompressed and widely supported).

- **Code and Scripts:**  
  Saved as `.py` (Python) or `.R` files, with documentation in `.txt` or `.md` (Markdown).

- **Numeric Data:**  
  Stored in `.csv` format for analysis and sharing, and in `.xlsx` for internal use. `.csv` serves as the primary archival format.

- **Video Data:**  
  Saved as `.mp4`, a widely supported format suitable for sharing.


## Best Practices for Open Science

- Use **open, non-proprietary formats** whenever possible.  
  Examples: `.csv`, `.txt`, `.pdf (PDF/A)`, `.tif`, `.wav`.

- Avoid formats that require specific proprietary software.  
  If proprietary formats (e.g., `.xlsx`, `.sav`) must be used, provide an open-format version as well.

- Follow **disciplinary standards** where applicable (e.g., FITS in astronomy, CIF in chemistry).

- Plan for **long-term preservation** by selecting stable, well-documented, and widely adopted formats.


## Summary Table

| Data Type            | Preferred Format(s)     | Rationale                                      |
|----------------------|------------------------|------------------------------------------------|
| Survey data          | `.csv`                 | Open, widely supported, suitable for analysis |
| Interview transcripts| `.txt`, `.pdf (PDF/A)` | Flexible text + archival standard             |
| Images               | `.tif`                 | High quality, lossless, archival              |
| Audio                | `.wav`                 | Uncompressed, high quality                   |
| Code/scripts         | `.py`, `.R`, `.txt`    | Open, readable, shareable                    |
| Video                | `.mp4`                 | Widely supported                             |


# Metadata

## What is Metadata?

Metadata is commonly described as *“data about data.”* In research, metadata provides structured information that describes, explains, locates, or makes it easier to retrieve, use, or manage a dataset.

Good metadata ensures research data can be understood, discovered, and reused by others.


## Why Use Metadata Standards?

Metadata standards ensure:

- Consistency  
- Interoperability  
- Discoverability  
- Reusability  

Many academic disciplines have developed their own metadata standards to address specific research needs.


## What to Include in Your DMP

- The **metadata standard(s)** you will use.
- A description of your metadata approach if no formal standard exists.


## Metadata Standards

A comprehensive directory of metadata standards by discipline is available from the **Digital Curation Centre (DCC)** and the RDA Metadata Standards Catalog.

### General Standards

- **Dublin Core**  
  https://www.dublincore.org/  
  Example fields: Title, Creator, Subject, Description, Publisher, Contributor, Date, Type, Format, Identifier, Rights.

- **DataCite Metadata Schema**  
  https://schema.datacite.org/  
  Used for datasets assigned a DOI.

### Discipline-Specific Standards

- **Data Documentation Initiative (DDI)**  
  https://www.dcc.ac.uk/resources/metadata-standards/ddi-data-documentation-initiative  

- **Ecological Metadata Language (EML)**  
  https://eml.ecoinformatics.org/  

- **Darwin Core**  
  https://dwc.tdwg.org/  

- **Text Encoding Initiative (TEI)**  
  https://tei-c.org/  

- **Content Standard for Digital Geospatial Metadata (CSDGM)**  
  https://www.fgdc.gov/metadata/csdgm-standard  

- **NetCDF Climate and Forecast (CF) Metadata Conventions**  
  https://cfconventions.org/cf-conventions/cf-conventions.html  

- **CERIF (Common European Research Information Format)**  
  https://eurocris.org/services/main-features-cerif  


# Access and Sharing

Your DMP should outline:

- Who will have access to the data and at what stages.
- How and when data will be shared.
- Any restrictions or embargo periods.

### Examples

> “Data will be shared publicly via the institutional repository following publication of the main findings, with a six-month embargo.”

> “Interview transcripts containing sensitive personal information will be accessible only to the core research team and stored in encrypted folders on secure university servers.”


# Anonymisation and Aggregation

Before sharing data involving human participants, it is often necessary to anonymise or aggregate the data to protect privacy and comply with legal and ethical standards.

- **Anonymisation:** Removing or modifying personal identifiers.
- **Aggregation:** Presenting data at group level to reduce identification risk.

*(Link here to: Data Anonymisation & De-identification in Research Guide)* in progress


## Best Practices for Anonymisation

### 1. Remove Direct Identifiers

- Names  
- Addresses  
- Email addresses  
- National Insurance numbers  
- Student/employee IDs  

Example: Replace “Jane Smith” with “Participant 01.”


### 2. Generalise or Mask Indirect Identifiers

Instead of:  
> “42-year-old nurse from Ipswich”

Use:  
> “Healthcare professional, aged 40–45, East of England.”


### 3. Use ISO Standards for Coding Categories

- **Country codes:** ISO 3166-1 alpha-2 (e.g., GB, FR)  
- **Language codes:** ISO 639-1 (e.g., en, es)  
- **Occupation codes:** ISCO-08  

Example structured data:

- Age group: 25–30  
- Gender: Male  
- Occupation: ISCO-08 code 2512  
- Location: GB  


### 4. Avoid Free-Text Fields for Sensitive Data

Review and redact identifiable content before sharing.


### 5. Document the Anonymisation Process

Describe anonymisation steps in metadata or supporting documentation.


# Technical Mechanisms for Sharing

- **Repositories:** Institutional repositories, Zenodo, Figshare, UK Data Service.
- **Data Portals:** Discipline-specific portals (e.g., OpenICPSR).
- **Access Controls:** Password protection, embargoes, data use agreements.
