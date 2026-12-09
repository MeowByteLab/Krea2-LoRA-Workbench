# Build the Windows executable

The repository provides two PyInstaller build modes for the Krea2 SVD LoRA
Workbench:

- **One-folder build (onedir)** — the executable and its supporting files are
  placed together in a folder. This is usually easier to inspect and
  troubleshoot.
- **One-file build (onefile)** — PyInstaller bundles the application into one
  EXE. It is easier to distribute as a single file, but startup can be slower
  because the bundled files are extracted to a temporary directory.

Both modes build the same GUI application from
Krea2_SVD_LoRA_Workbench.py.

## Before building

- Windows 10/11, 64-bit.
- Python available on PATH, with the project's runtime dependencies installed
  in the active environment: torch, safetensors, and ttkbootstrap.
- The build scripts use the Python environment selected by the python
  command. PyInstaller is installed automatically if it is missing.
- Prefer a separate virtual environment rather than Forge Neo's Python
  environment, so build dependencies are not installed into Forge Neo.
- Use a Python version supported by the installed PyTorch and PyInstaller.

The Workbench's integrated SVD Rank Advisor and SVD Resize GUI workflows use
the CPU. The merger also provides CPU thread controls. A CPU-only PyTorch build
is sufficient for these workflows and generally produces a smaller bundle than
a CUDA-enabled build.

## Choose a build mode

Run the selected batch file from the repository root. You can double-click it
in File Explorer or launch it from Command Prompt.

### Option 1: One-folder build (onedir)

Run either:

- build_exe.bat
- build_exe_in_dir.bat

These scripts currently perform the same one-folder build.

After a successful build, the application is located at:

    dist\Krea2_SVD_LoRA_Workbench\Krea2_SVD_LoRA_Workbench.exe

Keep the entire Krea2_SVD_LoRA_Workbench folder together when moving or
distributing this build. Do not copy the EXE out of the folder by itself:
PyInstaller places required runtime files alongside it.

### Option 2: One-file build (onefile)

Run:

- build_exe_One_file.bat

After a successful build, the single executable is located at:

    dist\Krea2_SVD_LoRA_Workbench.exe

This option is convenient when you want to distribute one file. The first
launch, and sometimes later launches, can take longer because PyInstaller
extracts bundled files into a temporary directory.

## Build process

1. Download or clone the repository and open its root folder.
2. Activate the Python environment containing the required runtime dependencies.
3. Confirm that python on PATH points to that environment.
4. Run the batch file for the desired build mode.
5. Wait for PyInstaller to finish. The first build can take several minutes,
   and the resulting package can be large because PyTorch and its dependencies
   are bundled.

Both build modes use the same application name:
Krea2_SVD_LoRA_Workbench.

## Test the build

- Launch the application on the build computer and check that the GUI opens.
- Perform a small test operation with test LoRAs and verify the resulting
  SafeTensors file and, where applicable, Forge Neo sidecar JSON.
- For the one-folder build, keep the complete output folder intact during
  testing and distribution.
- For a clean-machine test, copy the complete one-folder output directory or
  the one-file EXE to a Windows machine/VM without Python installed.
- The executable does not include your LoRA models, checkpoints, or personal
  data. Keep your original source files separately.

## Notes

- These are Windows builds; they do not create macOS or Linux executables.
- Antivirus software may take extra time to scan a newly built PyInstaller
  executable.
- A successful PyInstaller build is not by itself an integration test. Confirm
  that the application starts and completes the intended operation on the
  target computer.
