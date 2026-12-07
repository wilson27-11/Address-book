# Address Book Management System in C

A menu-driven command-line Address Book application written in C that supports creating, searching, editing, deleting, listing, and saving contacts to a text file.

## Overview

The application stores up to 100 contacts in memory (`struct Addressbook`), loads existing records from `Addressbook.txt` on startup if present, and provides an interactive menu to manage contact entries and persist changes back to disk.

## Project Structure

- `main_5.c` — Data structures (`Contact`, `Addressbook`), file load/save routines, field validation and duplicate checks, search/edit/delete/list operations, and the interactive menu loop.

## Features

1. **Create Contact** — Validates name, 10-digit phone number, and `@gmail.com` email format while preventing duplicate phone numbers and emails.
2. **Search Contact** — Searches contacts by name (substring match), exact phone number, or exact email address.
3. **Edit Contact** — Locates a contact and updates its name, phone number, or email with validation and duplicate checks.
4. **Delete Contact** — Prompts for confirmation (`y`/`n`), shifts remaining entries in the array, and decrements the contact count.
5. **List All Contacts** — Displays all stored contacts or reports that the address book is empty.
6. **Save Contacts** — Writes the total count and comma-separated contact records to `Addressbook.txt`.
7. **Exit** — Exits the program.

## Compilation & Usage

### Compile

```bash
gcc main_5.c -o addressbook
