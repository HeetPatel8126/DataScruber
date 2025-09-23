# 🧼 Data Scrubber - Secure Wipe Utility
A secure, cross-platform utility (Linux) to permanently erase data from your drives, making it completely unrecoverable. It uses a friendly Node.js menu and a powerful Python engine.

## ⚠️ CRITICAL WARNING ⚠️
This tool permanently destroys data. Once you confirm a wipe, it's gone forever. Use with extreme caution. We are not responsible for any data loss.

## ✨ Features
🖥️ Interactive Menu: Easy-to-use, no complex commands needed.

💻 Cross-Platform: Works on Windows, Linux.

💿 Drive Scanning: Automatically finds your drives to prevent mistakes.

💥 Multiple Wipe Modes: Choose from Quick, Secure, or Paranoid level wiping.

⏱️ Live Progress & ETA: See a real-time progress bar and get an ETA for the wipe.

🚫 Graceful Cancellation: Safely stop the process anytime with ```Ctrl+C```.

🛡️ No Admin Needed: Runs without administrator/root privileges for safety.

## ⚙️ Requirements
Node.js (v14+)

Python (v3.6+)

## 🚀 Getting Started
Clone the code:

```git clone https://github.com/HeetPatel8126/DataScruber.git```<br>

Install dependencies:

```npm install```<br>

Use this cmd to download node modules<br>

```npm install inquirer@8.2.4 chalk@4.1.2 ``` <br>

Run this command in cmd to install Node.js dependencies for this application.

Python dependencies that are used in it are alreay installed so no need to install them.


## ▶️ How to Run

After you have cloned the folder into your device navigate to the folder using,<br><br>
```cd DataScruber ```

After navigating to it check if all the files are there must include **index.js and main.py**. 

After confirming it run this command in terminal<br><br>
```sudo node index.js```

NOTE: **It may ask for root privileges and you must give the privileges when you are running the application just be carefull that you don't select the drive that has the important data.**

## 💥 Wipe Modes Explained
🐇 Quick Wipe: Fast but insecure. Deletes files, but they can be recovered.<br>

🛡️ Secure Wipe (Recommended): Overwrites all data once. Defeats all software recovery tools.<br>

💀 Paranoid Wipe (Very Slow): Overwrites files three times. For maximum security.
