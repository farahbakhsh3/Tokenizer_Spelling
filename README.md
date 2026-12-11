# Tokenizer and Spelling Helper

A legacy Windows Forms application written in Visual Basic .NET. It combines a Persian/English text tokenizer, an Access-backed token store, and an edit-distance spelling lookup.

## Features

- Tokenizes runs of Persian letters, Latin letters, and digits, including Persian digits.
- Recognizes a period between digit sequences as part of a decimal token.
- Supports unique-token listing and an option to display repeated tokens.
- Stores tokens in Microsoft Access (Database12.mdb).
- Can read rows from the saved Access query query2 and tokenize their text.
- Searches the token table using Levenshtein edit distance; the maximum accepted distance increases with input length.
- Includes a form action to calculate the edit distance between two strings.

## Project layout

- slnTokenizeSpelling.sln: Visual Studio solution.
- prjTokenizeSpelling/: Visual Basic Windows Forms project.
- frmTokenize.vb: tokenizer state machine and Access persistence.
- frmSpelling.vb: dictionary lookup and edit-distance implementation.
- Database12.mdb: Access database.
- prjTokenizeSpelling.exe: checked-in executable build.

## Requirements

- Windows and Visual Studio with support for the legacy Visual Basic project format.
- .NET Framework 4.0.
- Microsoft Jet OLE DB 4.0 provider for the .mdb database. The project targets x86, which is important because Jet is a 32-bit provider.

The connection string uses the DataDirectory application folder and expects Database12.mdb there. Keep the database in that location or adjust the connection string before running.

## Build and run

1. Clone the repository.
2. Open slnTokenizeSpelling.sln in Visual Studio.
3. Select the x86 platform configuration.
4. Confirm that Database12.mdb is present in the configured data directory.
5. Build and run the Windows Forms project.

## Limitations and cautions

- Tokenization is character-class based. It is not a full linguistic tokenizer and does not perform stemming, normalization, or sentence segmentation.
- Spelling lookup scans the token table and calculates edit distance for each row; large dictionaries may be slow.
- The database is expected to contain tblTokens (with the token in its first column) and the saved query query2.
- Back up the database before testing operations that insert tokens.
- This is a legacy Windows/.NET Framework application, not a cross-platform .NET project.

## License

GNU General Public License v3.0. See LICENSE.
