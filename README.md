# Tolerant Patcher

A browser-based utility to apply unified diffs (`.patch` files) with fuzzy matching and detailed diagnostics. This tool is designed to help apply patches that might fail with standard command-line tools due to line number shifts or minor context changes.

![Screenshot of Tolerant Patcher UI](https://placehold.co/800x450/0d1117/c9d1d9?text=Tolerant+Patcher+UI)

## Why Use Tolerant Patcher?

Standard `patch` tools can be very strict. They often fail if line numbers don't match exactly or if there are small differences in the context lines. Tolerant Patcher is built to handle these situations gracefully.

It finds the best possible location for each change ("hunk") and provides clear feedback on what worked, what failed, and how much the code had to be shifted.

## Key Features

* **Apply Patches in the Browser:** No need for command-line tools or server-side processing. Everything runs locally on your machine.
* **Tolerant Matching Engine:** Successfully apply patches even when the source code has been modified.
* **Adjustable Options:** Fine-tune the patching process with settings like:
    * Fuzzy matching
    * Ignore whitespace & case
    * Loose context matching
    * Adjustable search window and mismatch tolerance
* **Side-by-Side Diff Viewer:** Instantly see the changes between the original and the patched result.
* **Detailed Reports:** Get a full report for each hunk, showing if it was applied, where it was applied (including any line offset), or why it failed.
* **In-Depth Diagnostics:** For failed hunks, the tool provides a detailed analysis of the closest near-miss to help you diagnose the issue.
* **Download Result:** Easily download the newly patched file.

## How to Use

Since this is a self-contained tool, usage is simple:

1.  Clone this repository or download the `index.html` file.
2.  Open `index.html` in any modern web browser (like Chrome, Firefox, or Edge).
3.  Drag and drop your **source file** into the designated area.
4.  Drag and drop your **`.patch` or `.diff` file** into the other area.
5.  Adjust the matching options if needed.
6.  Click the **"Apply patch"** button.
7.  Review the results in the diff viewer and report tabs.
8.  Click **"Download result"** to save the patched file.

## Technical Details

* **Pure Vanilla JavaScript:** No external libraries or frameworks.
* **Self-Contained:** All logic, styling, and HTML are in a single file.
* **Client-Side Only:** Your files are never uploaded to a server, ensuring your code remains private.

## License

This project is licensed under the [MIT License](LICENSE).