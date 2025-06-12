# Task

The task is to write a well-documented Python program to print the top 10th to 20th words in [The Art of Public Speaking](https://www.gutenberg.org/cache/epub/16317/pg16317.txt) by frequency. Third party libraries are not allowed.

# Sample output

```
Words ranked from 10th to 20th by frequency:
you: 1500
for: 1300
as: 1200
be: 1100
not: 1050
he: 1000
with: 900
his: 800
are: 700
i: 600
```

# Analyzing the Problem

At a high level, the task is to write a Python script that parses text data from an external url source, and count the frequency of each word in the text data. Once every word is counted, the final step is to print the top 10th to 20th most frequent words.

To implement a valid solution, we need to first scope the built-in Python libraries that we are allowed to use.

## Core Libraries

The following core libraries are used to implement the working solution:
- `urllib.request` - An extensible library for opening URLs using a variety of protocols
- `re` - A regular expressions module useful to clean text data
- `string` - A collection of string constants for common string operations
- `collections` - A module that provides specialized container datatypes such as `defaultdict` which is useful to count the frequency of each word

## Additional Libraries

For the purpose of extensibility and application tracing, the following additional libraries were considered:
- `configparser` - Built-in configuration parser module
- `logging` - Built-in logging module used to log the program's execution

# Solution

```mermaid
graph TD
    A[Start] --> B[Setup environment]
    B --> C[Fetch URL content]
    C --> D[Count words]
    D --> E[Print word counts]
    E --> F[End]
```

# Further Details

For further details, please refer to the following [README.md](https://github.com/hangwl/TA_09062025/tree/main/P1).