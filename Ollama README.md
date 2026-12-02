# Local AI Coding Assistant on Windows 11

## Ollama + Qwen3 + Visual Studio Code (Continue)

This guide installs a local AI coding assistant on Windows 11. It uses
Ollama to run the Qwen3 model on your computer and Continue as the VS
Code interface.

> **Your current setup:** Ollama `0.40.16` and `qwen3:1.7b` were
> previously installed and working in PowerShell. You can start at
> **Step 4** if they are still working. The optional Qwen3 abliterated
> GGUF model is not included because its earlier download did not
> complete.

------------------------------------------------------------------------

## 1. Requirements

-   Windows 11, 64-bit
-   Internet connection for downloading Ollama, VS Code extensions, and
    the model
-   PowerShell
-   Visual Studio Code
-   Available disk space for Ollama and model files

Your laptop was previously reported to have about 8 GB RAM. The small
`qwen3:1.7b` model is a sensible starting point for that machine. Larger
models may be slow or may not fit comfortably in memory.

## 2. Install Visual Studio Code

1.  Open the official download page: https://code.visualstudio.com/
2.  Download the Windows installer.
3.  Run the installer and complete setup.
4.  Open VS Code.
5.  Open the integrated terminal with **Terminal → New Terminal**.

Check that the `code` command is available in PowerShell:

``` powershell
code --version
```

If PowerShell says `code` is not recognized, close and reopen PowerShell
or reinstall VS Code with the option to add it to PATH enabled.

## 3. Install Ollama

1.  Open the official Ollama download page: https://ollama.com/download
2.  Download the Windows version.
3.  Run the installer.
4.  Open a new PowerShell window.

Check the installation:

``` powershell
ollama --version
```

If PowerShell cannot find `ollama`, add its usual installation folder to
your user PATH:

``` powershell
$ollamaPath = "$env:LOCALAPPDATA\Programs\Ollama"
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")

if (($userPath -split ';') -notcontains $ollamaPath) {
    [Environment]::SetEnvironmentVariable("Path", "$userPath;$ollamaPath", "User")
}

$env:Path += ";$ollamaPath"
ollama --version
```

If Ollama was installed in a different folder, use that actual folder
instead.

## 4. Download and run Qwen3

Download the small Qwen3 model:

``` powershell
ollama pull qwen3:1.7b
```

List installed models:

``` powershell
ollama list
```

Start a test chat:

``` powershell
ollama run qwen3:1.7b
```

Try a prompt:

``` text
Write a simple Python program that prints Hello World.
```

To leave the model chat, type:

``` text
/bye
```

The model remains installed. You do not need to download it again every
time you use it.

## 5. Check that Ollama's local API is working

Ollama exposes a local API that VS Code extensions can connect to. The
default address is:

``` text
http://localhost:11434
```

In PowerShell, run:

``` powershell
Invoke-RestMethod http://localhost:11434/api/tags
```

You should see information about the models installed in Ollama,
including `qwen3:1.7b`.

If the request fails:

1.  Open the Ollama application from the Windows Start menu.
2.  Wait a few seconds.
3.  Run the API test again.

If Ollama is not already running as a background app/service, you can
try:

``` powershell
ollama serve
```

Keep that terminal open while testing. If it reports that the address is
already in use, an Ollama server is probably already running; do not
start a second one.

## 6. Install Continue in VS Code

Continue provides a chat and coding-assistant interface inside VS Code.

### Install from the Extensions view

1.  Open VS Code.
2.  Press **Ctrl + Shift + X**.
3.  Search for **Continue**.
4.  Check that the publisher is Continue.
5.  Select **Install**.
6.  Open the Continue view from the VS Code sidebar.

You can also try installing it from PowerShell:

``` powershell
code --install-extension Continue.continue
```

If the command cannot find the extension, install it from the Extensions
view instead.

Official project and documentation: - https://www.continue.dev/ -
https://docs.continue.dev/

## 7. Connect Continue to your local Qwen3 model

Continue's configuration screens and file format can change between
releases. Use the configuration editor shown by your installed Continue
version. If it supports the YAML configuration below, create or edit:

``` text
%USERPROFILE%\.continue\config.yaml
```

You can open that folder from PowerShell:

``` powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.continue"
notepad "$env:USERPROFILE\.continue\config.yaml"
```

For a Continue version that accepts the following YAML schema, use:

``` yaml
name: Local Qwen
version: 1.0.0
schema: v1

models:
  - name: Qwen3 Local
    provider: ollama
    model: qwen3:1.7b
    apiBase: http://localhost:11434
    roles:
      - chat
      - edit
      - apply
```

Save the file. Return to VS Code and reload the window:

1.  Press **Ctrl + Shift + P**.
2.  Search for **Developer: Reload Window**.
3.  Select it.
4.  Open Continue.
5.  Select **Qwen3 Local** in the model selector, if it appears.

If your installed Continue version uses a different configuration editor
or rejects this YAML, follow the current configuration instructions in
the official Continue documentation. Do not create several competing
config files; use the configuration method shown by your installed
version.

## 8. Test the assistant in VS Code

1.  Open a project folder in VS Code: **File → Open Folder**.
2.  Open the Continue panel.
3.  Select your local Qwen model.
4.  Ask it:

``` text
Explain this project structure and suggest one beginner-friendly improvement.
```

You can also select code and ask Continue to explain or edit it. Review
generated changes before accepting them, and run your tests.

## 9. Optional: create a Python project to test

In PowerShell:

``` powershell
mkdir local-ai-test
cd local-ai-test
code .
```

Create a file named `hello.py`:

``` python
def main():
    print("Hello from my local AI coding setup!")


if __name__ == "__main__":
    main()
```

Run it:

``` powershell
python hello.py
```

Ask Continue to explain the code or help add a feature.

## 10. Troubleshooting

### `ollama` is not recognized

Open a new PowerShell window. If needed, add the Ollama installation
folder to PATH using the commands in Step 3.

### `ollama pull` cannot download the model

Check your internet connection and try again:

``` powershell
ollama pull qwen3:1.7b
```

If a download is interrupted, repeat the command; Ollama can usually
continue or retry the download.

### The local API does not respond

Start the Ollama application from the Start menu, then test:

``` powershell
Invoke-RestMethod http://localhost:11434/api/tags
```

### Continue cannot connect to Ollama

-   Confirm that `ollama list` shows `qwen3:1.7b`.
-   Confirm that `http://localhost:11434/api/tags` responds in
    PowerShell.
-   Confirm Continue is configured to use `http://localhost:11434`.
-   Check Continue's current configuration instructions if its settings
    interface differs from this guide.

### The model is slow

The computer has about 8 GB RAM, so keep expectations modest. Close
unnecessary applications and use the small model. Local model speed
depends on available memory, CPU, and hardware acceleration.

### `ollama create` reports an invalid model name

You do not need `ollama create` for the standard Qwen3 model. Run it
directly with:

``` powershell
ollama run qwen3:1.7b
```

Only use `ollama create` when you have a valid local model file and a
correctly configured Modelfile.

## 11. Optional: Qwen3 Abliterated GGUF model

This is optional and is not required for the setup in this README. A
previous attempt to download an abliterated GGUF file failed before
completion, so do not assume that model is installed.

If you later obtain a complete, compatible GGUF file, place it in a
folder such as:

``` text
C:\AI\Models\
```

Create a file named `Modelfile` in that folder. Example:

``` text
FROM C:/AI/Models/qwen3-abliterated.gguf
PARAMETER num_ctx 2048
PARAMETER temperature 0.7
```

Make sure the GGUF filename in the `FROM` line exactly matches the file
that exists on your computer. Then create the Ollama model:

``` powershell
ollama create qwen3-abliterated -f C:\AI\Models\Modelfile
```

Test it:

``` powershell
ollama run qwen3-abliterated
```

If the GGUF download is incomplete or the file path is wrong, model
creation will fail. The standard `qwen3:1.7b` setup does not depend on
this optional section.

## 12. Useful commands

  -----------------------------------------------------------------------------------------
  Task                                Command
  ----------------------------------- -----------------------------------------------------
  Show Ollama version                 `ollama --version`

  List installed models               `ollama list`

  Download Qwen3                      `ollama pull qwen3:1.7b`

  Run Qwen3 in terminal               `ollama run qwen3:1.7b`

  Remove a model                      `ollama rm qwen3:1.7b`

  Check local API                     `Invoke-RestMethod http://localhost:11434/api/tags`

  Install Continue extension          `code --install-extension Continue.continue`
  -----------------------------------------------------------------------------------------

## 13. Security and privacy notes

-   Ollama runs the model locally on your computer, and the local API is
    normally available at `localhost`.
-   Do not expose port `11434` to the public internet.
-   Do not paste passwords, API keys, private keys, or customer secrets
    into prompts.
-   Review AI-generated code before running or deploying it.
-   Keep Windows, Ollama, VS Code, and extensions updated.

## 14. Final checklist

-   [ ] VS Code installed
-   [ ] Ollama installed
-   [ ] `ollama --version` works
-   [ ] `qwen3:1.7b` downloaded
-   [ ] `ollama run qwen3:1.7b` works
-   [ ] Local API responds at `http://localhost:11434/api/tags`
-   [ ] Continue installed in VS Code
-   [ ] Continue configured to use local Ollama
-   [ ] Successfully tested a prompt inside VS Code

------------------------------------------------------------------------

**Result:** You have a local Qwen3 coding assistant running through
Ollama and accessible from Visual Studio Code using Continue.
