## Regular Expression usage to analyse News article.
## Duties
 From the given News Article, I should
 1. Count the number of times a specific word has been used.
 2. Identify the most common word used
 3. Calculate the average length of the words
 4. Coun the number of paragraphs
 5. Count the number of sentences in the text

## Techniques deployed
 1. Regular Expressions(re): Extract words and split sentences
 2. collection.counter: Count the most common word from the Article
 3. list:Store words,paragraphs and sentences
 4. Loops and generator expressions:Calcualte the total number of characters in all the words
 5. String Methods: To convert texts to lower cases and split the paragraphs
 6. Functions deployed : len(), sum(),count_specific_word(),count_paragraphs(),most_common_word(),calculate_average_word_length(),count_number_sentences(),
 ## Why regex will be useful in this analysis

-Regex is ideal for extracting structured information from unstructured text.
-Common applications include:

1. Counting occurrences of specific words or phrases.
2. Extracting email addresses, phone numbers, URLs, and dates.
3. Identifying names, places, or organizations using capitalization patterns (with limitations).
3. Cleaning text by removing punctuation, extra whitespace, or unwanted characters.
4. Tokenizing text into words for frequency analysis.
5. Preparing articles for more advanced NLP techniques such as sentiment analysis, keyword extraction, or named entity recognition.