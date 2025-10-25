# Conversation Export Processor

This Python script helps you turn exported conversation data from a JSON file into readable text files, and also creates a summary JSON file listing all the conversations. It is designed to be run from the command line.

## Features

- Reads conversations from a JSON file.
- Extracts messages and authors.
- Saves each conversation as a text file.
- Creates a summary JSON file for all conversations.
- Organizes files into folders by year and month.
- Handles Unicode and special characters in titles.

## Requirements

- Python 3.8 or higher
- No extra packages required (uses standard Python libraries)

## How to Use

1. Open a terminal or command prompt.
2. Run the script with the input JSON file and an output folder:

```bash
python script_name.py /path/to/conversations.json /path/to/output_directory
````

### Example

```bash
python script_name.py ./data/conversations.json ./output
```

After running:

* Each conversation will be saved as a text file in a folder named with the year and month of the conversation.
* A summary file `conversation_summary.json` will be created in the output folder.

## Notes

* Conversations without an `update_time` are skipped.
* File names are cleaned to remove characters that can’t be used in file names.
* Original source of the script: [OpenAI Community](https://community.openai.com/t/decoding-exported-data-by-parsing-conversations-json-and-or-chat-html/403144/5)

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.


