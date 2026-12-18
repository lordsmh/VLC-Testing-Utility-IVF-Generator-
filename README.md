Here is a comprehensive README.md tailored for your GitHub repository, keeping your persona ("lordsmh") in mind.

🛡️ VLC Testing Utility & IVF Generator (lordsmh)

GitHub License Python Version

Welcome. I am lordsmh, and this repository contains a highly specialized Python utility designed for the generation and analysis of video files (IVF format) intended for testing and deep-dive analysis of media playback software, specifically targeting reproducible reproduction scenarios.

This script generates a specific sample video file based on a known payload and provides execution wrappers to test how a media player (like VLC) handles this data.

⚙️ Overview

The primary function of this tool is:

1. To create a known, specific test file (.ivf) based on a fixed, verifiable base64 payload.
2. To execute a media player against this file, capturing the process's lifecycle (return codes, stdout/stderr, timing).

Key Features:
• IVF Generation: Creates the binary IVF file from a hardcoded, verified payload.
• VLC Execution Wrapper: Provides a robust method to launch VLC with minimal, controlled flags to play the generated file.
• Crash Code Analysis: Maps specific return codes to known crash types (access_violation, heap_corruption, etc.).
• Reproducibility: Ensures the generated sample file matches a specific SHA256 digest.

🛠️ Prerequisites

You must have Python 3 installed to run the generator script.

Crucially, if you intend to use the --vlc flag to test the generated file, you must have a compatible installation of VLC installed on the system where the script is executed.

🚀 Usage Guide

1. Generate the Test File (Generator Mode)
Run the script to generate the necessary IVF file. This locks the output to a specific SHA256 digest.

python script_name.py --output path/to/my_test_file.ivf

• --output: Specifies the path and filename for the generated IVF file. It defaults to vp9_reschange_64x64_to_64x8192_tc0.ivf.

Output: Upon successful execution, the script will print a JSON object to standard output containing:

• sample: The absolute path to the generated file.
• sha256: The verified SHA256 hash of the file.
• size: The exact byte size of the file.

2. Run Reproduction Test (Execution Mode)
To test how VLC handles the file, use the --vlc flag:

python script_name.py --output path/to/my_test_file.ivf --vlc /path/to/vlc_executable

Flags Explained:

• --output: The file to be generated/referenced.
• --vlc: (Required for testing) The path to the vlc.exe (or equivalent) executable.
• --timeout: (Optional) Sets the maximum time (in seconds) the script will wait for VLC to terminate (default is 8.0s).

Output: The script prints a detailed JSON object containing the execution results:

• status: clean, crash:access_violation, timeout, or nonzero.
• returncode: The numerical exit code from the subprocess.
• elapsed: How long the execution took.
• stdout_tail/stderr_tail: The end portions of the process outputs for debugging.

🧐 Technical Deep Dive (For Advanced Users)

The script performs several low-level operations:

• Payload Integrity: The SAMPLE_B64 decodes to the binary data whose SHA256 hash matches EXPECTED_SHA256.
• Crash Mapping: The CRASH_CODES dictionary maps specific OS/process termination codes to human-readable labels.
• VLC Flags: A specific command line is constructed for VLC to ensure a controlled, non-interactive playback session (--play-and-exit, --no-crashdump, etc.).

Developed by lordsmh.

📄 Contributing

If you wish to contribute or suggest improvements to the analysis methodology, please feel free to open an Issue or submit a Pull Request.
