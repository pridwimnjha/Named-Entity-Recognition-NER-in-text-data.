### **Name Entity Recognition (NER) with spaCy** 🔎

This repository contains Python code demonstrating **Named Entity Recognition (NER)**, a technique in Natural Language Processing (NLP) that identifies and classifies named entities in text into predefined categories. The code uses the popular `spaCy` library to perform two main tasks: standard NER and custom NER.

---

### **1. Standard NER**

This section of the code uses a pre-trained `spaCy` model (`en_core_web_sm`) to automatically identify and categorize common entities in a given text. This is a powerful, out-of-the-box solution for tasks like extracting people's names, organizations, locations, and monetary values.

**How it works:**

* The script first installs the `spaCy` library and the pre-trained English model.
* It then loads the model and processes a sample text containing information about companies, people, dates, and money.
* The code iterates through the identified entities, extracting details such as the entity's text, its assigned label (e.g., `PERSON`, `ORG`, `DATE`), and a human-readable explanation of that label.
* Finally, it presents the results in a well-formatted table and uses `displacy` to create a visual representation of the entities within the original text.

**Example output:**

The output shows how the model correctly identifies and categorizes entities like "Elon Musk" as a `PERSON`, "NASA" and "Apple Inc." as `ORG` (organization), "2002" and "2025" as `DATE`, and "$2.9 billion" and "$1 trillion" as `MONEY`.


---

### **2. Custom NER**

While standard NER is great for general-purpose tasks, you often need to recognize specific, non-standard patterns that aren't included in a pre-trained model. This section shows how to create a custom entity recognizer using `spaCy`'s **Matcher** class.

**How it works:**

* This part of the code initializes the `spaCy` model and a `Matcher` object.
* It defines a custom pattern using a regular expression (`REGEX`) to find any text that starts with "BATCH-" followed by one or more digits.
* The pattern is then added to the `Matcher`, assigning it the custom label `BATCH_ID`.
* When a new text is processed, the `Matcher` finds any tokens that fit this specific pattern.
* The results are then printed in a table, displaying the matched text and its custom label.

**Example output:**

The code successfully identifies "BATCH-2025" as a custom `BATCH_ID` entity, demonstrating how you can extend the model's capabilities to meet your specific needs. This is useful for recognizing things like product IDs, order numbers, or other unique identifiers.

