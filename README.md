# 🎮 Dialogue Extraction & Gender Parity Analysis in Video Games
This project extracts dialogues from .txt script files of video games and performs a gender parity analysis based on character metadata. It produces  CSV datasets and generates graphs summarizing character distribution and speaking time by gender.

## 📁 Project Structure

```
project/
├── src/
│   └── transcripts/        ← Raw game script files (.txt)
├── results/
│   ├── transcripts/        ← Extracted dialogue transcripts (.csv)
│   ├── characters/         ← Character metadata files (.csv)
│   └── graphs/             ← Parity analysis bar charts (.png)
├── extraction.ipynb        ← Script for extracting dialogues & characters
├── analysis.ipynb          ← Script for gender parity statistics & graphs
└── README.md               ← Project documentation
```

## ⚙️ Requirements
- Python 3.7+
- Jupyter Notebook
- Required libraries - ```pip install pandas matplotlib numpy```

## 🧠 Script 1: extraction.ipynb
This script extracts:
- Dialogue lines (speaker + quote) from raw game scripts.
- A list of unique characters with editable metadata (gender, named, playable status).

### How It Works:
#### Input: 
- Raw .txt files in ```src/transcripts/```
- Regex Matching: Uses a configurable regex pattern to match dialogue lines.

#### Outputs:
- ```results/transcripts/{game_name}.csv```: Contains all dialogue lines (with speaker and quote).
- ```results/characters/characters_{game_name}.csv```: Character list for manual annotation.

#### Expected Format of Input Scripts:
For the default patern, your input .txt should ideally have lines like:
```
CHARACTER_NAME: This is their dialogue.

ANOTHER_CHARACTER: Another line here.
```
The script is somewhat resilient to stage directions and to some formating as long as they don't use the colon character.

#### Configuration
- Regex patterns can be customized per game in the ```get_patern()``` function.

- If needed, you might need to change ```CSV_SEPARATOR``` and ```TXT_ENCODING``` in the config class to suit your computer settings.

#### Running the Script:
1. In ```extraction.ipynb```, run all cells.
2. You will need to check both transcript and character CSVs for parsing errors and manualy correct them.
3. You will need to manually review the generated character CSVs to fill in Gender, Named, and Playable.


## 📊 Script 2: analysis.ipynb
This script generates gender parity bar charts for each game, including:
- Total male/female characters
- Named characters
- Total words spoken (speaking time)
- Playable characters


### Key Features:
- Supports characters with "Player choice" gender (split between genders).
- Uses visual bar plots with annotations.
- Produces one .png graph per game.

### How It Works:
#### Inputs:
1. Transcripts .csv from ```results/transcripts/```
2. Characters .csv from ```results/characters/```

#### Outputs:
- ```results/graphs/{game_name}.png```: Gender parity bar charts.

#### Running the Script:
1. Before running the script, make sure you've filled out character informations in the character CSVs.
2. Run all cells in ```analysis.ipynb```.

#### After running the Script:
Check ```results/graphs/``` for the output graphs.