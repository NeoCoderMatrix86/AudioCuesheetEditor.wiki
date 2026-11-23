This section explains how to use the key features of the application, including opening files and exporting data.

# Opening Files

The application supports opening the following file types:
- **Project files** (`*.ace`)
- **Cue sheets** (`*.cue`)
- **Test files** (`*.txt`) (redirecting to import view)

Samples (Save without .txt):

[Sample_Project.ace](https://github.com/user-attachments/files/35270426/Sample_Project.ace.txt)

[Sample_Cuesheet.cue](https://github.com/user-attachments/files/35270405/Sample_Cuesheet.cue.txt)

## Steps to Open Files

1. Navigate to the **More menu** in the application (indicated by three dots):
   ![More menu](https://github.com/user-attachments/assets/f4d91df4-b550-48b1-ab66-57f9bd3538ee)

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

1. Navigate to the **Export Menu** in the application:
   ![Export menu](https://github.com/user-attachments/assets/dc98c222-5ff8-4d28-a6b7-42112b1aaf16)
2. Select the desired export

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

[Sample_Inputfile.txt](https://github.com/user-attachments/files/32334663/Sample_Inputfile.txt)

[Sample_Inputfile2.txt](https://github.com/user-attachments/files/32334666/Sample_Inputfile2.txt)

   1. Switch to the **Import View** mode:
![Import view](https://github.com/user-attachments/assets/0f52ccee-9aae-49c1-aafb-75b9510b7025)


   2. Load the text file via "Upload file" or paste the content into the input area.
![Loaded sample inputfile](https://github.com/user-attachments/assets/b03ca47d-9aef-4b57-a4e1-8a6bdf50b0e3)


   3. Define the matching rules:
      - Use **regular expressions** for advanced pattern matching.
   4. Press "Analyze" for analyzing the text and review of matching rules. Preview the matches inside the analysed content area.
![Analyzed content](https://github.com/user-attachments/assets/32d781ea-e118-4d6a-878e-42232b31b18e)


   5. Confirm the import to load the data into the application via Complete.

By using the **Import View**, users can efficiently bring external data into the application, ensuring compatibility and accuracy through customizable matching rules.

# Settings
![Settings dialog](https://github.com/user-attachments/assets/0b275f93-294f-4454-a832-ee6378b9ce05)

## Time input format
Using this setting you can customize how entered time spans are interpreted (e.g. begin, finish, length of track in track list). For example using a format like `Minutes:Seconds` will format an entered value of 63:12 to be 01:03:12.

## Time display format

Using this setting you can customize how time spans are displayed in lists (e.g. begin, finish, length of track in track list). This setting uses .NET Timespan format (see https://learn.microsoft.com/de-de/dotnet/standard/base-types/standard-timespan-format-strings). Default is empty.

## Minimum Loglevel
This setting can help to find problems in the application. Usually the loglevel should be Information and should not be changed, because this can reduce application performance.