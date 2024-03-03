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

"BOA App: Find Offers, Apply, Get Virtual Card for In-Store Rewards" 

"AI-Powered Rewards: BOA App's Generative ML Unleashes Instant Offers and Virtual Cards!"

"Unlock Exclusive Offers: BOA App - Apply, Shop, and Enjoy Instant Rewards!"

"BOA App: Your One-Stop Solution for Instant In-Store Rewards, AI-Boosted Offers, and Exclusive Benefits!"


#!/bin/bash

file_path="your_file.txt"  # Replace with your file path
patterns=("pattern1" "pattern2" "pattern3")

for line in $(cat "$file_path"); do
    all_patterns_present=true

    for pattern in "${patterns[@]}"; do
        if ! echo "$line" | grep -q "$pattern"; then
            all_patterns_present=false
            break
        fi
    done

    if $all_patterns_present; then
        echo "All patterns are present in the same line: $line"
        exit 0  # Exit with success
    fi
done

echo "Not all patterns are found in the same line."
exit 1  # Exit with an error code

.........
With method 

#!/bin/bash

check_patterns_in_line() {
    local file_path="$1"
    shift
    local patterns=("$@")

    for line in $(cat "$file_path"); do
        all_patterns_present=true

        for pattern in "${patterns[@]}"; do
            if ! echo "$line" | grep -q "$pattern"; then
                all_patterns_present=false
                break
            fi
        done

        if $all_patterns_present; then
            echo "All patterns are present in the same line: $line"
            exit 0  # Exit with success
        fi
    done

    echo "Not all patterns are found in the same line."
    exit 1  # Exit with an error code
}

# Example usage:
file_path="your_file.txt"  # Replace with your file path
patterns=("pattern1" "pattern2" "pattern3")
check_patterns_in_line "$file_path" "${patterns[@]}"



######

#!/bin/bash

given_string="your_given_string"
word_file="your_word_file.txt"

# Iterate through staged files
for staged_file in $(git diff --staged --name-only); do
    # Check if both the given string and any word from the word file are present in the same line
    if grep -q "$given_string" "$staged_file" && grep -q -f "$word_file" "$staged_file"; then
        echo "Both the given string '$given_string' and at least one word from '$word_file' are present in the same line of $staged_file."
        # Add further actions if needed
    fi
done

