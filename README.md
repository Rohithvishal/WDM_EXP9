### EX9 Preprocessing on Twitter Data using Rapidminer
### DATE: 21.11.26
### AIM: To implement preprocessing technique on Twitter Data using Rapidminer
### Description: 
<div align = "justify">
RapidMiner provides data mining and machine learning procedures including: data loading and transformation (ETL), data preprocessing and visualization, 
predictive analytics and statistical modeling, evaluation, and deployment. RapidMiner is written in the Java programming language. 
RapidMiner provides a GUI to design and execute analytical workflows. Those workflows are called “Processes” in RapidMiner and they consist of multiple “Operators”. 
Each operator performs a single task within the process, and the output of each operator forms the input of the next one. Alternatively, the engine can be called from 
other programs or used as an API. Individual functions can be called from the command line. 
RapidMiner provides learning schemes, models and algorithms and can be extended using R and Python scripts.

### Procedure:

1) ***Import Twitter data:*** Import the Twitter data into RapidMiner. You can do this by selecting the appropriate
data source operator, such as "Read Excel" or "Read CSV," and specifying the location of your Twitter data
file.
2) ***Preprocess data:*** Preprocess the imported data to clean and prepare it for text processing. Use the following
operators for preprocessing:
    <p>a. Tokenize: Split the text into individual words or tokens.
    <p>b. Transform Cases: Convert the text to lowercase or uppercase to ensure consistency.
    <p>c. Remove Stopwords: Remove common words that do not provide much meaningful information.
    <p>d. Remove Special Characters: Eliminate special characters, such as punctuation marks or symbols.
    <p>e. Remove Numbers: Exclude numeric values from the text.
3) ***Stemming:*** Apply stemming to reduce words to their root forms. You can use operators like "Stem (Porter)"
for this purpose.


### Output:

<img width="1336" height="531" alt="644319130-b005b7f7-460f-480c-9029-edb29c49d446" src="https://github.com/user-attachments/assets/fc03e7be-7772-4987-8a5d-95e98b343df2" />

<img width="1335" height="512" alt="644319579-f149ff05-48e0-440f-a708-27e82e1416b8" src="https://github.com/user-attachments/assets/75228f28-ffe4-4d5a-8ced-b74d3cc343d7" />

<img width="1132" height="802" alt="644320129-8f243a72-a7fb-42d5-8f76-0088b8607169" src="https://github.com/user-attachments/assets/096c5c8a-1919-478f-9f06-8f36fe6f92c2" />


### Result:

Thus, the preprocessing technique on twitter data in Rapidminer has been implemented.
