# CyberDrishti – Windows Event Log Investigation and Data Analysis

## Project Summary

This project focuses on Windows Event Log Investigation and Data Analysis using Microsoft Excel. The main objective is to understand, analyse and visualise Windows System and Application Event Logs to identify event patterns, errors, warnings and other system activities.

The project uses a **synthetic Windows Event Log dataset** for educational and practical analysis. The datasets are processed to understand how event logs can help in system monitoring, troubleshooting and cybersecurity investigations.

## Student Information

- **Student Name:** Aman Nadaf
- **Programme:** [Enter Your Programme Name]
- **Project Title:** Windows Event Log Investigation and Data Analysis
- **Dataset Type:** Synthetic Dataset
- **Tools Used:** Microsoft Excel, CSV, GitHub and AI-assisted learning
- **Submission Date:** 12 December 2026

## Project Objectives

1. To collect and organise Windows System and Application Event Log datasets.
2. To understand the purpose of different event log columns.
3. To identify the total number of rows and columns.
4. To detect missing and blank values.
5. To sort events from newest to oldest.
6. To filter Information, Warning, Error and Critical events.
7. To calculate the frequency of Event IDs and event levels.
8. To identify the top 10 frequently occurring Event IDs.
9. To identify the top five event providers.
10. To calculate Error and Warning event percentages.
11. To identify the date with the highest number of recorded events.
12. To compare System and Application logs using charts and tables.
13. To investigate selected Event IDs and understand their significance.

## Dataset Description

The project uses a synthetic dataset containing Windows Event Log records.

The original dataset contains 100,000 records. For this assignment, the following samples were selected:

| Dataset | Number of Records |
|---|---:|
| System Log | 500 |
| Application Log | 500 |
| Total Analysed Records | 1,000 |

The analysis focuses on System and Application logs. Security log records are excluded.

### Important Dataset Columns

- **TimeCreated:** Date and time when the event was recorded.
- **LogName:** Category of the event log.
- **ProviderName:** Name of the component or application generating the event.
- **Id:** Unique Event ID used to identify the event type.
- **LevelDisplayName:** Severity level such as Information, Warning, Error or Critical.
- **Computer:** Name of the computer associated with the event.
- **UserName:** User account associated with the event, where available.
- **SourceIP:** IP address associated with the event, where available.
- **Activity:** Description of the event activity.
- **Outcome:** Result of the activity, such as Success or Failure.

## Tools and Technologies Used

1. **Microsoft Excel:** Used for data cleaning, sorting, filtering, calculations, PivotTables and chart creation.
2. **CSV Files:** Used to store and organise the System and Application datasets.
3. **GitHub:** Used to maintain project files, documentation and analysis results.
4. **Microsoft Learn:** Used to research Windows Event IDs and understand their meanings.
5. **AI Tools:** Used for conceptual guidance, understanding event log concepts and organising documentation. Results were checked against the dataset and relevant documentation.

## Data Analysis Performed

The following operations were performed using Microsoft Excel:

- Total row and column identification.
- Missing and blank value detection.
- Sorting events from newest to oldest.
- Filtering Information, Warning, Error and Critical events.
- Event level frequency calculation.
- Unique Event ID identification.
- Top 10 Event ID frequency analysis.
- Top five event provider identification.
- Error and Warning percentage calculation.
- Daily event frequency analysis.
- System and Application log comparison.

## Data Visualisation

The following charts were generated:

1. **Event ID Frequency – Bar Chart:** Displays the most frequently occurring Event IDs.
2. **Event Level Distribution – Pie Chart:** Represents the distribution of Information, Warning, Error and Critical events.
3. **Top Five Event Providers – Horizontal Bar Chart:** Identifies the providers generating the highest number of events.
4. **Daily Event Frequency – Line Chart:** Displays the number of recorded events by date.
5. **System and Application Log Comparison – Bar Chart:** Compares the number of records in both datasets.

## Event ID Investigation

Selected Event IDs were researched to understand their meanings, responsible components and possible causes.

The investigation includes:

- **Event ID 41:** Kernel-Power – Unexpected system shutdown or restart.
- **Event ID 6008:** EventLog – Previous system shutdown was unexpected.
- **Event ID 7036:** Service Control Manager – A Windows service changed its state.
- **Event ID 1000:** Application Error – Application crash.
- **Event ID 1002:** Application Hang – Application became unresponsive.
- **Event ID 10016:** DistributedCOM – DCOM permission or activation event.

These events may represent normal activity or system and application issues. Error and Warning events are not automatically considered cyberattacks. Further investigation and event context are necessary.

## Key Findings

1. The analysis includes 1,000 records, consisting of 500 System and 500 Application events.
2. The combined sample contains seven unique Event IDs.
3. Event ID 1000 is the most frequently occurring Event ID in the analysed sample.
4. Application Error is the most frequently occurring event provider.
5. The busiest recorded date in the combined sample is 30 November 2026.
6. Unexpected shutdown events can help identify system stability and power-related problems.
7. Application Error and Application Hang events can help identify application reliability issues.
8. The analysis demonstrates how Excel can be used to organise and understand event log information.

## Learning Outcomes

Through this project, I learned:

- How Windows Event Logs are structured.
- How to analyse System and Application logs.
- How to identify missing values and perform data cleaning.
- How to use Excel filters, sorting and PivotTables.
- How to calculate event frequencies and percentages.
- How to create meaningful charts and visualisations.
- How to research Event IDs and understand their significance.
- How event log analysis supports cybersecurity monitoring and troubleshooting.
- How to organise project documentation using GitHub.

## Repository Structure

```text
CyberDrishti-Windows-Log-Analysis/
│
├── Dataset/
│   ├── System_Log_Sample_Sanitised.csv
│   └── Application_Log_Sample_Sanitised.csv
│
├── Excel_Analysis/
│   └── Windows_Event_Log_Analysis.xlsx
│
├── Charts/
│   ├── Event_ID_Frequency.png
│   ├── Event_Level_Distribution.png
│   ├── Top_Five_Providers.png
│   ├── Daily_Event_Frequency.png
│   └── System_Application_Comparison.png
│
├── Screenshots/
│   └── Practical_Implementation/
│
├── Event_ID_Investigation/
│   └── Event_ID_Findings.md
│
├── Report/
│   └── Windows_Event_Log_Investigation_Report.pdf
│
└── README.md
```

## Conclusion

This project provided practical knowledge of Windows Event Log Investigation and Data Analysis using Microsoft Excel. By analysing System and Application logs, I learned how to identify event patterns, calculate frequencies, detect missing values, compare event categories and investigate important Event IDs.

The project demonstrates how event log analysis can support system monitoring, troubleshooting and cybersecurity investigations.

**Dataset Disclaimer:** This project uses synthetic educational data. It does not represent actual Windows Event Viewer exports or verified activity from a real computer. The results are intended for learning and demonstration purposes only.

## References

- Microsoft Learn – https://learn.microsoft.com/
- Windows Event Log Documentation – https://learn.microsoft.com/en-us/windows/win32/wes/windows-event-log
- Microsoft Excel – https://www.microsoft.com/microsoft-365/excel
- GitHub Documentation – https://docs.github.com/
