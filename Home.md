**Language Detection Project Wiki**

**Overview**

The Language Detection Project is a Python-based application that detects the language of a given text input. It uses Natural Language Processing (NLP) techniques and machine learning models to identify languages accurately.

**Features**

✅ Detects the language of a given text

✅ Supports multiple languages

✅ Fast and accurate results

✅ Can be integrated into web applications

✅ Command-line and GUI (if implemented)


**Tech Stack**

Programming Language: Python

Libraries Used:

langdetect – To detect the language

textblob – Alternative language detection

flask (if web-based) – For a web interface

tkinter (if GUI-based) – For a graphical interface

**Project Structure**


![Screenshot 2025-03-16 111047](https://github.com/user-attachments/assets/b359d4d5-fb6d-4945-8e9f-3abbabc8200f)

language_detection/
│── main.py              # Main script to detect language  
│── config.py            # Configuration settings  
│── requirements.txt     # List of dependencies  
│── README.md            # Project documentation  
│── static/              # CSS, JS files (if web-based)  
│── templates/           # HTML templates (if using Flask)  
Installation & Setup




**Clone the Repository**


git clone https://github.com/kalingapatnamsantoshi/language_detection.git

cd language_detection


**Install Dependencies**

pip install -r requirements.txt


**Run the Application**

For Command-line Interface (CLI)

python main.py



For Flask Web App:

flask run



**Usage**
* Enter text, and the program will detect its language.
* Returns the language name and confidence score.
* Handles errors for empty inputs or unsupported languages.


**Example Output**

* Input: "Bonjour, comment ça va?"
* Detected Language: French (fr)
* Confidence: 98%