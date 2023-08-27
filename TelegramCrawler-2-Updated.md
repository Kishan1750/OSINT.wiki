refer below zip file

[TelegramCrawler-v2-main.zip](uploads/a5a6949c7d413ef2cc25153ac84c863d/TelegramCrawler-v2-main.zip)

## Introduction
The Telegram Crawler is a versatile Python-based script that empowers users to interact with the Telegram API and efficiently extract media files from Telegram channels and groups. This crawler serves as a valuable tool for Telegram users, enabling them to access and manage media content from various chats with ease.

## [Code](https://github.com/Kishan1750/TelegramCrawler-v2)

## Code Explanation
The Telethon Media Downloader is written in Python and makes use of the Telethon library for interacting with the Telegram API. The key components of the script are as follows:

- API Credentials: The script starts by collecting your API ID and API hash, which are necessary for establishing a connection with the Telegram API.
- Client Initialization: The initialize_client() function sets up the Telegram client using the provided API credentials. It also handles the loading of an existing session or creating a new one.
- Media Extraction and Analysis: The script interacts with Telegram chats to extract media files, such as images and documents. It then analyzes these files to gather useful information such as extensions, sizes, and filenames.
-  Media Download and Text Generation: Based on user preferences, the script allows you to download specific types of media files and even generate text files from the content of messages.
- User Interaction: The script provides a user-friendly interface for selecting chats, extensions, and actions. It ensures that the user can make choices easily and intuitively.

## Usefulness
The Telethon Media Downloader offers a range of practical applications:

- Media Archiving: Easily download and organize media files from your Telegram chats for archival purposes.
- Content Analysis: Extract text from media files to perform content analysis or sentiment analysis on messages.
- Research and Documentation: Download important documents, images, and files shared within your Telegram groups for research or documentation.
- Automation: The script's automation capabilities make it efficient for bulk downloading and processing of media files.
You can easily install these libraries via pip:

## Screenshots
Screenshot 1: (Session file is already exist) choose your chennal (o-one,m-multiple,a-all)
![image](https://github.com/Kishan1750/OSINT/assets/138795969/3806b05c-b4d3-4acf-b7e2-cbd0c73af314)Screenshot 2: Fetching all the extensions from all choosen chennals, then choose your extension (o-one,m-multiple,a-all)
![image](https://github.com/Kishan1750/OSINT/assets/138795969/fa4306c5-5ce2-4a20-b08c-db85e75f344c)Screenshot 3: Fetching files with matched extensions from first chennal and then downloading them , in last text files will be generated for the messages.
![image](https://github.com/Kishan1750/OSINT/assets/138795969/1d4f28d8-0516-407e-9aa1-338dcbce0840)Screenshot 4: Fetching files with matched extensions from second chennal and then downloading them , in last text files will be generated for the messages.
![image](https://github.com/Kishan1750/OSINT/assets/138795969/f434defc-dbf2-4b8b-8ce4-7869886173d8)

## Installation and Usage
1. Clone the repository and navigate to the project directory.
2. Run the script using python TelegramCrawler-v2.py.
3. Follow the prompts to input your API credentials and choose the desired chats, extensions, and actions.

## Features
1. Interactive command-line interface for easy interaction and customization.
2. Media downloading based on selected extensions for efficient storage.
3. Generation of text files for attached message related to that files.
4. Support for single and multiple chat selections.
5. Extension-specific filtering and download options.