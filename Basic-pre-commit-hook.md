**## read  file in bash**

#!/bin/bash
input="/path/to/txt/file"
while IFS= read -r line
do
  echo "$line"
done < "$input"

### **integrate with maven **

https://stackoverflow.com/questions/39087922/run-a-script-after-maven-install

https://stackoverflow.com/questions/3491937/i-want-to-execute-shell-commands-from-mavens-pom-xml