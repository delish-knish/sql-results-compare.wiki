**Create or update the SqlResultsCompare database**  
This must be executed prior to the first comparison being executed and after an update is applied. At a command prompt, enter the following command:  

    SqlResutlsCompare -i

**Execute all comparisons in the SqlResultsCompare database**  

    SqlResutlsCompare

**Execute all comparisons in the SqlResultsCompare database under a "Mailing List" category and with a filter applied**

    SqlResutlsCompare -c "Mailing List" -f "LEFT(Last_Name,1) = 'A'"

**Execute all comparisons in the SqlResultsCompare database and write the output to 'C:\OutputOverideDir\' instead of the directory configured in App.config**  

    SqlResutlsCompare -c "Mailing List" -o "C:\OutputOverideDir\"