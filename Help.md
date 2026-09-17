This section explains how to use the key features of the application, including opening files and exporting data.

# Opening Files

The application supports opening the following file types:
- **Project files** (`*.ace`)
- **Cue sheets** (`*.cue`)

Samples (Save without .txt):

[Sample_Project.ace](https://github.com/user-attachments/files/20572761/Sample_Project.ace.txt)

[Sample_Cuesheet.cue](https://github.com/user-attachments/files/20572685/Sample_Cuesheet.cue.txt) 

## Steps to Open Files

1. Navigate to the **More menu** in the application (indicated by three dots):
   ![More menu](https://github.com/user-attachments/assets/60d62a17-d54f-47b6-b5b8-74ad43fd8fe4)

Once selected, the application will load and display the content of the file.

---

# Exporting Files

The application allows you to export data in multiple formats, providing flexibility for different use cases and workflows.

## Export Options

1. **Cuesheet File Export (`*.cue`)**
   - This option allows you to export the data as a cuesheet file, which is commonly used for organizing and referencing tracks or sections within audio projects.
   - The output can be used in media players or other software supporting the cuesheet format.

2. **Project File Export (`*.ace`)**
   - Save your current progress and settings in a project file format. 
   - Project files can be reopened later to continue working from the exact state they were saved.

3. **Textfile Export with Export Profiles**
   - Export your data as a text file using customizable export profiles.
   - **Export Profiles**: These are templates that define the structure and content of the exported text file. Users can customize the following sections:
     - **Header**: Define how the file should start, including any metadata or introductory text.
     - **Body**: Specify how data records are formatted, including placeholders that are replaced by the actual data.
     - **Footer**: Add closing remarks or summaries at the end of the file.
   - Placeholders can be selected and replaced dynamically with existing data during the export process.

## Steps to Export Files

1. Navigate to the **File Menu** in the application:
   ![File menu](https://github.com/user-attachments/assets/4fb0d820-614c-41b5-bbde-332c8f8152da)

2. Select the desired export via the export menu:
   ![Export menu](https://github.com/user-attachments/assets/cf03b357-9335-4941-b764-2e21ca6fb05f)

---

# Importing Data

The application supports the import of text-based data using the **Import View** mode. This feature provides flexibility in parsing and loading data that matches specific patterns or criteria.

## Import View

1. **Overview**:
   - The **Import View** mode is designed to process and import structured or semi-structured text data.
   - Data can be matched using either **regular expressions** or **simple expressions**, allowing for both complex and straightforward import scenarios.
   - There is the possibility to save import profiles for fast switch.

2. **Steps to Import Text Data**:

Sample input files:

[Sample_Inputfile.txt](https://github.com/user-attachments/files/20572565/Sample_Inputfile.txt)

[Sample_Inputfile2.txt](https://github.com/user-attachments/files/20572567/Sample_Inputfile2.txt)


   1. Switch to the **Import View** mode:
![Import view](https://github.com/user-attachments/assets/da43b6f1-7b46-4bf9-bdc3-52d75a7c88b7)


   2. Load the text file via "Upload file" or paste the content into the input area.
![Loaded sample inputfile](https://github.com/user-attachments/assets/152d183a-598a-47ed-9145-a6aaef793100)


   3. Define the matching rules:
      - Use **regular expressions** for advanced pattern matching.
   4. Press "Analyze" for analyzing the text and review of matching rules. Preview the matches inside the analysed content area.
![Analyzed content](https://github.com/user-attachments/assets/ae134786-19f8-418d-b8f4-b33e6b0aebee)


   5. Confirm the import to load the data into the application via Complete.


By using the **Import View**, users can efficiently bring external data into the application, ensuring compatibility and accuracy through customizable matching rules.

# Settings
![Settings dialog](https://github.com/user-attachments/assets/0b275f93-294f-4454-a832-ee6378b9ce05)

## Time input format
Using this setting you can customize how entered time spans are interpreted (e.g. begin, end, length of track in track list). For example using a format like `Minutes:Seconds` will format an entered value of 63:12 to be 01:03:12.

## Time display format

Using this setting you can customize how time spans are displayed in lists (e.g. begin, end, length of track in track list). This setting uses .NET Timespan format (see https://learn.microsoft.com/de-de/dotnet/standard/base-types/standard-timespan-format-strings). Default is empty.

## Minimum Loglevel
This setting can help to find problems in the application. Usually the loglevel should be Information and should not be changed, because this can reduce application performance.