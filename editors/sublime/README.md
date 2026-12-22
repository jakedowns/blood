# Blood for Sublime Text

Syntax highlighting (`source.blood`) for `.blood` files in Sublime Text, backed by the legacy TextMate grammar (`blood.tmLanguage`, XML plist).

Sublime Text loads `.sublime-syntax` and legacy `.tmLanguage` definitions, not VS Code's `.tmLanguage.json`. `blood.tmLanguage` is converted from `editors/textmate/blood.tmLanguage.json`:

- serialized as an XML property list (`.tmLanguage`);
- `fileTypes: ["blood"]` added so Sublime Text selects the syntax for `.blood` files;
- `$schema` and `comment` keys dropped.

When `editors/textmate/blood.tmLanguage.json` changes, regenerate `blood.tmLanguage` from it so the two stay in sync.

## Install

Copy (or symlink) `blood.tmLanguage` into Sublime Text's `Packages/User/` directory:

1. Open the Command Palette and run **Preferences: Browse Packages**.
2. Open the `User/` folder and copy `blood.tmLanguage` into it.
3. Open any `.blood` file. Sublime Text assigns **Blood** automatically from the `.blood` extension; use **View → Syntax → Blood** to assign it manually.

On macOS the User package lives at `~/Library/Application Support/Sublime Text 3/Packages/User/` (Sublime Text 4 keeps the legacy `Sublime Text 3` directory name).

The grammar uses standard TextMate scope names, so existing colour schemes highlight it. No language server configuration (`blood lsp`) is included.
