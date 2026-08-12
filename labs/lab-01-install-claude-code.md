# Install Claude Code CLI (Cross-OS)

## Lab Objective

**Set up Claude Code CLI on your machine so you can use it throughout this course.**

The Claude Code CLI is the command-line tool you'll use in every lab. This lab walks you through installation, authentication, and verification so you're ready to start coding. The same installation command works on Windows, macOS, and Linux. You'll install the CLI, authenticate with your Anthropic account, test it by creating a simple Python script, and then clean up to prepare for the next lab.

In this lab, you will:
- Download and install Claude Code CLI using the official installation script
- Verify the installation and set your terminal theme
- Authenticate Claude Code with your Anthropic account
- Test Claude Code by creating and verifying a simple Python script
- Clean up your test environment

After this lab, you'll have a fully functional Claude Code CLI ready to use for hands-on development work.

## Procedure

1. We'll download and run the official Claude Code installation script. This script installs Claude Code and all its dependencies in one command, and it works the same way on Windows, macOS, and Linux.

    `student@bchd:~$` `curl -fsSL https://claude.ai/install.sh | bash`

    ```
    Installing Claude Code CLI...
    ✓ Installation complete
    ```

    The installation may take 30–60 seconds depending on your internet speed. If you're prompted to enter your password, this is normal—the installer needs elevated privileges to set up the CLI.

0. Verify that the installation completed successfully by checking the Claude Code version.

    `student@bchd:~$` `claude --version`

    ```
    x.y.abc (Claude Code)
    ```

    > If you get "command not found," try closing and reopening your terminal to reload your shell profile, then re-run the command.

0. We'll create a test directory for this lab so we have a clean workspace to verify Claude Code is working.

    `student@bchd:~$` `mkdir ~/test && cd ~/test`

0. Start Claude Code by running the `claude` command. This will launch the interactive Claude Code interface and you'll see a theme selection menu.

    `student@bchd:~$` `claude`

    ```
    Let's get started.

    Choose the text style that looks best with your terminal
    To change this later, run /theme

      1. Auto (match terminal)
    ❯ 2. Dark mode ✔
      3. Light mode
      4. Dark mode (colorblind-friendly)
      5. Light mode (colorblind-friendly)
      6. Dark mode (ANSI colors only)
      7. Light mode (ANSI colors only)
    ```

    > Select option 2 (Dark mode) by pressing `enter`. You can change this anytime by running `/theme` inside Claude Code.

0. Claude Code will now prompt you to select a login method. You'll see options for Claude subscription accounts, Console accounts, and third-party platforms. Select option 1 for your Claude subscription account.

    ```
    Claude Code can be used with your Claude subscription or billed based on API usage through your Console account.

    Select login method:

    ❯ 1. Claude account with subscription · Pro, Max, Team, or Enterprise
      2. Anthropic Console account · API usage billing
      3. 3rd-party platform · Amazon Bedrock, Microsoft Foundry, or Vertex AI
    ```

    > Press `enter` to select option 1.

0. Claude Code will display an authentication URL. Copy this URL and paste it into your browser to authorize Claude Code. You'll be prompted to log in with your Anthropic account and grant Claude Code the necessary permissions (access to your profile, sessions, connectors, etc.). Click `Authorize` when prompted.

0. After authorizing in your browser, you'll receive an authentication code. Copy this code and return to your terminal where it will ask you to paste the code.

    ```
    Paste code here if prompted >
    ```

    Paste your code and Press `enter`. You should see:

    ```
    Logged in as xyz@abc.com
    Login successful. Press Enter to continue…
    ```

0. Claude Code will display security notes reminding you that Claude can make mistakes and that you should review its work. Press `enter` to acknowledge and continue.

    ```
    Security notes:

    1. Claude can make mistakes.
       You're responsible for Claude's actions and should always
       review them, especially when running code.

    2. Due to prompt injection risks, only use it with code you trust
       Learn more: https://code.claude.com/docs/en/security

    Press Enter to continue…
    ```

0. Claude Code will ask if you trust the current directory. Since this is a brand new test directory that you just created, select option 1 to trust it and continue.

    ```
    Accessing workspace:

    /<your>/<directory>/test

    Quick safety check: Is this a project you created or one you trust? (Like your own code, a well-known open source project, or work from your team). If not, take a moment to review what's in this folder first.

    Claude Code'll be able to read, edit, and execute files here.

    ❯ 1. Yes, I trust this folder
      2. No, exit

    Enter to confirm · Esc to cancel
    ```

0. Now that Claude Code is authenticated and running, we'll test it by asking it to create a simple Python script. This demonstrates that Claude Code can generate and write code to your current directory. Type the following prompt at the Claude Code prompt:

    `Prompt:` `Write a hello world python script to my current directory. Name it hello.py`

    > Claude will create a file named `hello.py` in your current directory. When prompted to confirm creation, select option `1. Yes` to accept.

0. Exit Claude Code by typing `/exit` at the prompt. This returns you to your terminal command line.

    `Prompt:` `/exit`

0. Verify that Claude Code successfully created the Python script by displaying its contents. This proves that Claude Code can generate and write code to files.

    `student@bchd:~$` `cat hello.py`

    ```
    print("Hello, World!")
    ```

    You've now confirmed that Claude Code is installed, authenticated, and able to generate code successfully.

0. Clean up the test directory now that we've verified everything works. We'll move up one directory level and delete the test folder so it doesn't interfere with upcoming labs.

    `student@bchd:~$` `cd .. && rm -rf test/`

## Conclusion

You have successfully installed Claude Code CLI, configured your terminal theme, and authenticated with your Anthropic account. You created a Python script to verify that Claude Code can generate and write code to your file system. You're now ready to use Claude Code to write, review, and run code in every lab that follows.