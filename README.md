# MP3 Album Metadata Editor

This is a very basic Python app for identifying and filling in the missing metadata across an MP3 music collection. The script scans a selected directory, identifies albums that have missing genre or release year fields, and then allows someone to update those fields.

# Requirements

* Python 3.8 or later
* Windows (the ```winsound``` module is used)

# Dependencies

```mutagen``` and ```Pillow``` are required, which can be installed using pip:

```
pip install mutagen Pillow
```

# Music Directory Structure

This script expects your MP3 files to be structured in separate artist and album directories. For example:

```
music/
└──
  ├── artist 1/
      ├── album 1/
          └── 01 - Track 1.mp3
          └── 02 - Track 2.mp3
          └── 03 - Track 3.mp3
      ├── album 2/
          └── 01 - Track 1.mp3
          └── 02 - Track 2.mp3
  ├── artist 2/
      ├── album 3/
          └── 01 - Track 1.mp3
          └── 02 - Track 2.mp3
          └── 03 - Track 3.mp3
          └── 04 - Track 4.mp3
```

# Available Genre Choices

Genre is chosen from a drop-down menu, using a list given in genres.txt. Genres not in the list can also be manually typed per album. New genres can be added to genres.txt by just adding them on a new line, ideally retaining the alphabetical order of the list for ease of use.
