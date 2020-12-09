# Errors and replacements

List of errors and replacements that can easily happen on the CRMPath in airtable, together with regex formulas to spot them and replace them with the correct format

->
(?<!-)-> replace with -->

--->
(just replace ---> with -->)

" ["
\s(?=\[) replace with empty

"-->P"
->(?=\S) replace with "-> "

"6-->"
(?<!\s)--> replace with ' -->'

'p' vs P
p(?=\d) replace with 'P'

'→'
replace with '-->'

'dateTimeTime' 
replace with 'dateTime'

'time_span'
replace with 'time-span'