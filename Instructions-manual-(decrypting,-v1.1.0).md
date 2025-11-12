Here's a step-by-step manual to decrypt a file with
GoFileEncoder (version 1.1.0)

If you have an older version, or just don't have GoFileEncoder,
you should get or update GoFileEncoder; get the latest release
[here](https://github.com/eliotttak/GoFileEncoder/releases/tag/v1.1.0).

> [!NOTE]
> The manual is made for English speakers, so the user interface
> is in English. If you speak another language, the steps are
> the same - just the text changes. Get translations
> [here](https://github.com/eliotttak/GoFileEncoder/tree/master/translationFiles/).

## 1. Start GoFileEncoder
The way to do it may vary depending of your OS. On Windows,
simply double-click on the executable file.

## 2. Choose an action
A window with this content should open:
```plaintext
What would you like to do?
 - Encode a file (e)
 - Decode a file (d)
 - Read the license (l)
(e/d/l)>>>
```
Press <kbd>d</kbd>, then <kbd>Enter</kbd> to select
`Decode a file`.

## 3. Select the encrypted file
This text appears:
```plaintext
Press [Enter] to select a file...
```
Press back <kbd>Enter</kbd>. A popup should open: Select the
file you want to decrypt, and valid.

## 4. Set the password
This prompt should display:
```plaintext
Enter the password:
```
Enter the password used to encrypt the file, and press
<kbd>Enter</kbd>.

> [!WARNING]
> Warning: There is no password verification. If you enter the
> wrong password, there won't be any error. However, the file
> will be corrupted. **Make sure to verify if you can open the
> decrypted file, before deleting the encrypted file.**

> [!NOTE]
> To be sure nobody can read the password, it won't be displayed
> on your screen. It's totally normal.

## 4. Save the output file
This text appears:
```plaintext
Press [Enter] to save a file...
```
Press back <kbd>Enter</kbd>. A popup should open: Select the
file you want to save, and valid.

## 5. Wait
The program is decrypting your file. Please wait, and don't
close the window.

## 6. End
When the file is decrypted, the window closes automatically. 