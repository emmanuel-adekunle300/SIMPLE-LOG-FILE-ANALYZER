# SIMPLE-LOG-FILE-ANALYZER
A Simple Log File Analyzer is a Python program that reads a log file and examines its contents to identify useful information, such as the number of errors, warnings, and informational messages. It helps users quickly understand what happened in a system by summarizing the log data instead of reading every line manually.

file = open("system.log", "r")

total_line=0
error_counter=0
warning_counter=0
info_counter=0

for line in file:
    total_line+=1

    if "ERROR" in line:
        error_counter+=1

    if "WARNING" in line:
        warning_counter+=1
    
    if "INFO" in line:
        info_counter+=1

file.close()

print("===== LOG FILE ANALYSIS REPORT =====")
print("Total line:", total_line)
print("Errors:", error_counter)
print("Warnings:", warning_counter)
print("Infos:", info_counter)
