# Email Domain Replacement Script

A beginner Python command-line utility that accepts an email address and a replacement domain, then prints the resulting address.

## Project overview

The script separates the username portion of an email address from its current domain and combines the username with the replacement domain.

Example:
- Original address: `alex@example.com`
- Replacement domain: `@newexample.org`
- Result: `alex@newexample.org`

When prompted for the new domain, include the leading `@`.

## Run locally

1. Clone or download this repository.
2. Run the script with Python 3:

   ```bash
   python "replace domain"
   ```

3. Enter the email address and replacement domain when prompted.

No third-party packages are required.

## Repository contents

| File | Purpose |
|---|---|
| `replace domain` | Python script that performs the string operation |
| `README.md` | Project documentation |

## Skills demonstrated

- Python functions
- String slicing and searching
- User input and output
- Basic data transformation

## Current limitations

This is a learning exercise, not a production email-management tool. It does not send email, update accounts, or verify that an address or domain exists. Input validation can be improved to handle malformed email addresses and normalize domain input.

---
**Author:** Terrance Sutton  
*Educational project demonstrating Python string manipulation.*
