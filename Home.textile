
# Welcome to the MP4 Merger Without Reencoding Wiki

## Overview

This wiki is dedicated to helping you use, configure, and customize the **MP4 Merger Without Reencoding** script. This tool allows users to combine multiple `.mp4` files into a single `.mp4` without reencoding, ensuring speed and retention of the original video quality. Additional features include optional `.ts` conversion, timestamp adjustment for GoPro files, and interactive file selection.

---

## Getting Started

### Prerequisites

Before running the script, ensure the following:

1. **PowerShell** (Version 5.1 or later) is installed on your system.
2. **FFmpeg** is installed and added to your system's PATH. You can download FFmpeg from [FFmpeg.org](https://ffmpeg.org/).

### Installation

1. Clone the repository or download the script:
   ```bash
   git clone https://github.com/yourusername/MP4-Merger-Without-Reencoding.git
   cd MP4-Merger-Without-Reencoding
   ```
2. Ensure the script is executable:
   ```powershell
   Unblock-File -Path .\mp4_merger.ps1
   ```

---

## Usage

1. **Run the script:**
   ```powershell
   ./mp4_merger.ps1
   ```
2. **Follow the interactive prompts:**
   - Confirm or change the input and output folders.
   - Include or exclude specific files.
   - Adjust timestamps for GoPro files if applicable.

3. **Output File Name:**
   - The final merged `.mp4` file will be saved in the specified output folder.
   - The merged file will adopt the name of the working folder.

---

## Features

- **Fast Merging Without Reencoding:** Combines `.mp4` files without altering their encoding, preserving quality and saving time.
- **Optional `.ts` Conversion:** Converts `.mp4` files to `.ts` format before merging.
- **Timestamp Adjustment:** Automatically adjusts timestamps for GoPro files (e.g., names starting with `GH0*`) by adding 4 hours.
- **Interactive File Selection:** Use a graphical file picker to include or exclude files.
- **Custom Directories:** Set input and output folders interactively or use defaults.
- **Temporary File Cleanup:** Optionally delete temporary `.ts` files after merging.

---

## Troubleshooting

- **FFmpeg Not Found:** Ensure FFmpeg is installed and properly added to your system's PATH.
- **Permission Issues:** Run PowerShell as an administrator if you encounter permission errors.
- **Incorrect File Order:** Ensure files are named sequentially (e.g., `file1.mp4`, `file2.mp4`) to maintain proper merging order.

---

## FAQs

### Can I use this script on Linux or macOS?
This script is designed for PowerShell on Windows. For other platforms, you can adapt the script or use similar tools like Bash scripts with FFmpeg.

### What happens if I quit the script?
The script includes confirmation steps before quitting. No changes will be made unless explicitly confirmed during the prompts.

### Will the merged file lose quality?
No. The script does not reencode the files, so the original quality is preserved.

---

## Contributions

We welcome contributions to improve this script! Feel free to fork the repository, make your changes, and submit a pull request.

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

## Additional Resources

- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)

---

Thank you for using the **MP4 Merger Without Reencoding**!
