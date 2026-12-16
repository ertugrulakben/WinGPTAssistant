# WinGPTAssistant

WinGPTAssistant is a GPT-4 assistant for Windows that works inside the program you are already using. Select text in any application, press a shortcut, and the answer is pasted in place of the selection. There is no browser tab to open and no window to switch to. It works in chat, email, text editors, WhatsApp, and anywhere else you can select text.

## Features
- Works in any application where text can be selected (WhatsApp, email, text editors, etc.)
- Adds the current date and local weather to the prompt when the selected text mentions "weather" or "date"
- `google search <query>` returns the top 5 Google results
- `search images <query>` opens a Google Images search in the browser
- `play song <name>` (also `play music`, `start music`) opens the song search on YouTube Music
- Selected text that starts with `http` is opened as a URL in the browser
- Uses the clipboard to read the selection and paste the answer

## Installation
### Prerequisites
1. **Python Installation**: Make sure you have Python installed on your system. You can download it from [Python's official website](https://www.python.org/downloads/).
2. **Windows aText Installation**: Install Windows aText from the Microsoft Store. You can get it [here](https://apps.microsoft.com/detail/9n68hc1srr0k).
3. **API keys**: An OpenAI API key, and an OpenWeatherMap API key for the weather feature.

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/ertugrulakben/WinGPTAssistant.git
   ```
2. Navigate to the project directory:
   ```bash
   cd WinGPTAssistant
   ```
3. Install the required Python packages:
   ```bash
   pip install -r requirements.txt
   ```
   Alternatively, you can install the packages manually:
   ```bash
   pip install "openai<1.0" pyperclip pyautogui requests google
   ```
   The script uses the legacy `openai.ChatCompletion` interface, so it needs an `openai` version below 1.0. The `google` package provides the `googlesearch` module used for Google search.
4. Configure `gpt_request.py`:
   ```python
   openai.api_key = "your-openai-api-key"
   weather_api_key = "your-weather-api-key"
   ```
   In the same file, also set:
   - `log_file_path`: a log file path inside a folder that exists on your machine
   - `city`: the city used for the weather lookup
   - the assistant name (`XXXX`) and the user description in the system prompt
5. Open `clipboard.ps1` and replace the two paths with the location of your Python executable and of `gpt_request.py`.

## Usage
To create a new snippet and assign a shortcut (e.g., Shift+J), follow these steps:

1. Open aText and go to the "New Snippet" option.
2. Choose "PowerShell" as the script type and use the contents of `clipboard.ps1` (shown below) as the script.
3. Assign a shortcut (e.g., Shift+J).
4. Write something in a text editor and select it.
5. Press the assigned shortcut (e.g., Shift+J).
6. After a few seconds, the GPT-4 generated response will be pasted in place of the selected text.

## PowerShell Script (clipboard.ps1)
```powershell
# Copy selected text to clipboard
Add-Type -AssemblyName System.Windows.Forms
[System.Windows.Forms.SendKeys]::SendWait("^c")
Start-Sleep -Milliseconds 300  # Increased wait time

# Get text from clipboard
$input_text = Get-Clipboard

# Run Python script and get the result
$output_text = & "C:/Users/$YOURNAME/AppData/Local/Programs/Python/Python312/python.exe" "C:/Users/$YOURNAME/WinGPTAssistant/gpt_request.py"

# Copying and pasting operations will be handled in the Python script
```

## License
MIT. See [LICENSE](LICENSE).
